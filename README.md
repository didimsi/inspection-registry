# Praktikum Blockchain Minggu 11
## Automated Testing pada InspectionRegistryV2

## 1. Identitas Mahasiswa

| Keterangan | Informasi |
|---|---|
| Nama | Dimas Wahyu Saputra |
| NIM | 2413000012 |
| Program Studi | Sistem Informasi |
| Praktikum | Blockchain Minggu 11 |
| Repository | https://github.com/didimsi/inspection-registry |
| Branch | `praktikum/minggu-11` |
| Baseline commit | `cc0964e1d826241cbcd60b8f939063f0dc873e36` |
| Final commit | Dicantumkan pada tautan commit pengumpulan |

## 2. Deskripsi Praktikum

Praktikum Minggu 11 merupakan kelanjutan dari praktikum Minggu 10 dengan fokus pada penguatan pengujian smart contract InspectionRegistryV2. Kontrak bisnis V2 tetap dipertahankan tanpa perubahan aturan bisnis.

Pengujian meliputi state-operation matrix, edge case, fuzz testing, mock testing, integration testing, coverage, mutation testing, serta regression test individual.

## 3. Environment dan Tools

| Tools | Versi |
|---|---|
| Sistem operasi | Ubuntu WSL |
| Node.js | v22.23.4 |
| npm | 10.9.9 |
| Hardhat | 3.25.0 |
| Solidity Compiler | 0.8.34 |
| OpenZeppelin Contracts | 5.4.0 |
| Code Editor | Visual Studio Code |
| Version Control | Git dan GitHub |

## 4. Struktur Repository

```text
inspection-registry/
├── contracts/
│   ├── Counter.sol
│   ├── Counter.t.sol
│   ├── InspectionRegistry.sol
│   ├── InspectionRegistry.t.sol
│   ├── InspectionRegistryV2.sol
│   ├── InspectionRegistryV2.t.sol
│   ├── InspectionRegistryWeek11.t.sol
│   └── InspectionRegistryMockWeek11.t.sol
├── docs/
│   └── screenshots/
│       └── minggu-11/
├── test/
├── hardhat.config.ts
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

Kontrak V1, V2, dan pengujian sebelumnya tetap dipertahankan. Dua file pengujian baru ditambahkan untuk memenuhi kebutuhan praktikum Minggu 11.

## 5. Panduan Menjalankan Project

Clone repository:

```bash
git clone https://github.com/didimsi/inspection-registry.git
cd inspection-registry
git switch praktikum/minggu-11
```

Instalasi dependency:

```bash
npm ci
```

Compile smart contract:

```bash
npx hardhat compile
```

Menjalankan Solidity test:

```bash
npx hardhat test solidity
```

Menjalankan seluruh pengujian:

```bash
npx hardhat test
```

Menjalankan coverage:

```bash
npx hardhat test solidity --coverage
```

Membuka laporan coverage melalui Windows dari WSL:

```bash
explorer.exe coverage/html
```

## 6. Baseline Testing

Baseline menggunakan hasil praktikum Minggu 10 yang telah disimpan pada commit:

`cc0964e1d826241cbcd60b8f939063f0dc873e36`

| Tahapan | Solidity test passing |
|---|---:|
| Baseline Minggu 10 | 31 |
| Penambahan matrix, edge case, dan fuzz | 39 |
| Penambahan mock dan integration | 43 |
| Penambahan regression test individual | 44 |

Bukti: [Baseline Testing](docs/screenshots/minggu-11/M11_01_Baseline.png)

## 7. State-Operation Test Matrix

Pengujian menggunakan empat status utama:

- NONE
- SUBMITTED
- APPROVED
- REVOKED

Setiap skenario menggunakan fixture terpisah, actor dengan role yang sesuai, dan input yang valid.

| Requirement | State awal | Actor | Input/Aksi | Expected | Actual |
|---|---|---|---|---|---|
| Submit inspeksi baru | NONE | Vendor | submit(ID, EVIDENCE) | SUBMITTED | Pass |
| Larangan approve ID baru | NONE | Regulator | approve(ID) | InvalidStatus | Pass |
| Larangan revoke ID baru | NONE | Regulator | revoke(ID, REASON) | InvalidStatus | Pass |
| Larangan duplicate submit | SUBMITTED | Vendor | submit(ID, EVIDENCE) | InvalidStatus | Pass |
| Persetujuan inspeksi | SUBMITTED | Regulator | approve(ID) | APPROVED | Pass |
| Larangan revoke sebelum approve | SUBMITTED | Regulator | revoke(ID, REASON) | InvalidStatus | Pass |
| Larangan submit ulang | APPROVED | Vendor | submit(ID, EVIDENCE) | InvalidStatus | Pass |
| Larangan approve ulang | APPROVED | Regulator | approve(ID) | InvalidStatus | Pass |
| Pencabutan inspeksi | APPROVED | Regulator | revoke(ID, REASON) | REVOKED | Pass |
| Larangan submit setelah revoke | REVOKED | Vendor | submit(ID, EVIDENCE) | InvalidStatus | Pass |
| Larangan approve setelah revoke | REVOKED | Regulator | approve(ID) | InvalidStatus | Pass |
| Larangan revoke ulang | REVOKED | Regulator | revoke(ID, REASON) | InvalidStatus | Pass |

Seluruh 12 skenario diperiksa melalui fungsi `testAllTwelveStateOperationPairs()`.

Terdapat tiga transisi yang sah dan sembilan operasi yang harus ditolak.

## 8. Edge Case dan Fuzz Testing

File: `contracts/InspectionRegistryWeek11.t.sol`

| Nama Test | Tujuan | Hasil |
|---|---|---|
| testConstructorRejectsZeroAdmin | Menolak alamat admin kosong | Pass |
| testConstructorRejectsZeroRegulator | Menolak alamat regulator kosong | Pass |
| testAllTwelveStateOperationPairs | Memeriksa 12 kombinasi state dan operasi | Pass |
| testRevokeAuditEventAndReason | Memeriksa event dan alasan pencabutan | Pass |
| testSameTimestampDoesNotImplyWrongOrder | Memastikan timestamp sama tidak mengganggu transisi | Pass |
| testUnauthorizedBeforeStateValidation | Memeriksa urutan validasi akses dan status | Pass |
| testFuzzTwoRecordsRemainIndependent | Memastikan dua record tidak saling memengaruhi | Pass |
| testFuzzDuplicateCannotChangeEvidence | Memastikan duplicate submit tidak mengubah record | Pass |

### Analisis Fuzz Testing

Kedua fuzz test menjalankan masing-masing 256 sampel pada pengujian yang dilakukan.

`testFuzzTwoRecordsRemainIndependent()` menggunakan dua ID bertipe bytes32 yang disesuaikan agar tidak kosong dan tidak sama.

`testFuzzDuplicateCannotChangeEvidence()` menggunakan replacement evidence acak untuk memastikan pengajuan ulang dengan ID yang sama tetap ditolak dan record awal tidak berubah.

Fuzz testing meningkatkan variasi input, tetapi tidak membuktikan seluruh kemungkinan input telah diperiksa.

Bukti: [Matrix dan Fuzz Testing](docs/screenshots/minggu-11/M11_02_Matrix_Fuzz.png)

## 9. Mock dan Integration Testing

File: `contracts/InspectionRegistryMockWeek11.t.sol`

| Nama Test | Skenario | Expected | Actual |
|---|---|---|---|
| testMockApprovedAccepted | Mock berstatus APPROVED | true | Pass |
| testMockRevokedRejected | Mock berstatus REVOKED | NotApproved | Pass |
| testMockDependencyFailurePropagates | Dependency mengalami kegagalan | DependencyUnavailable | Pass |
| testGateAgainstRealRegistry | Integrasi dengan registry nyata | APPROVED diterima, REVOKED ditolak | Pass |

Mock digunakan untuk mengisolasi perilaku consumer dari kontrak registry. Integration testing digunakan untuk memastikan consumer dapat berinteraksi dengan getter pada InspectionRegistryV2 yang sebenarnya.

Pengujian integrasi dilakukan secara lokal dan belum mencakup frontend, API, oracle, maupun jaringan blockchain publik.

Bukti: [Mock dan Integration Testing](docs/screenshots/minggu-11/M11_03_Mock_Integration.png)

## 10. Coverage Testing

Coverage dijalankan menggunakan:

```bash
npx hardhat test solidity --coverage
```

### Hasil Coverage Akhir

| File | Line Coverage | Statement Coverage |
|---|---:|---:|
| Counter.sol | 60,00% | 60,00% |
| InspectionRegistry.sol | 80,43% | 79,25% |
| InspectionRegistryV2.sol | 100,00% | 100,00% |
| Total | 86,42% | 84,71% |

Branch coverage tidak tersedia pada ringkasan pengujian yang ditampilkan.

### Analisis Coverage

Coverage 100% pada InspectionRegistryV2.sol menunjukkan seluruh line dan statement yang diukur pada kontrak bisnis V2 telah dieksekusi.

Persentase total menggunakan cakupan tiga file source yang ditampilkan pada laporan, bukan seluruh dependency atau test contract.

Salah satu baris yang diperiksa adalah:

```solidity
emit InspectionRevoked(id, reasonHash, msg.sender);
```

Fungsi `testRevokeAuditEventAndReason()` memeriksa jumlah event, signature, ID inspeksi, actor, reasonHash, serta kesesuaian alasan pencabutan dengan storage.

Coverage 100% tidak menjamin kontrak bebas bug atau seluruh kombinasi input, actor, dan urutan transaksi telah diperiksa.

Bukti:

- [Coverage Awal](docs/screenshots/minggu-11/M11_04_Coverage.png)
- [Final Coverage](docs/screenshots/minggu-11/M11_11_Final_Coverage.png)

## 11. Mutation Testing

Mutation testing dilakukan dengan menghilangkan kontrol tertentu secara sementara untuk menguji kemampuan test suite dalam mendeteksi kesalahan.

### M1 — Authorization Approve Dihilangkan

Kode awal:

```solidity
external onlyRole(REGULATOR_ROLE) atStatus(id, Status.SUBMITTED)
```

Kode mutasi:

```solidity
external atStatus(id, Status.SUBMITTED)
```

Hasil pengujian:

| Keterangan | Hasil |
|---|---|
| Passing | 39 |
| Failing | 4 |

Test yang gagal:

- `testUnauthorizedBeforeStateValidation`
- `testVendorCannotApprove`
- `testUnauthorizedCallLeavesNoContractLogs`
- `testAdminCanReplaceRegulator`

Kegagalan terjadi karena pembatasan akses regulator dihilangkan. Beberapa pengujian mendeteksi keberhasilan akses yang seharusnya ditolak, sedangkan pengujian urutan validasi mendeteksi perubahan error.

Modifier dikembalikan setelah eksperimen.

Bukti:

- [M1 Failed](docs/screenshots/minggu-11/M11_05_Mutation_M1_Failed.png)
- [M1 Restored](docs/screenshots/minggu-11/M11_06_Mutation_M1_Restored.png)

### M2 — Event Pencabutan Dihilangkan

Kode yang dinonaktifkan sementara:

```solidity
emit InspectionRevoked(id, reasonHash, msg.sender);
```

Perubahan status dan penyimpanan alasan pencabutan tetap dipertahankan.

Test yang ditargetkan untuk mendeteksi mutasi adalah `testRevokeAuditEventAndReason()` karena test tersebut memeriksa kelengkapan event audit.

Hasil eksperimen dan pemulihan didokumentasikan pada screenshot berikut. Jumlah kegagalan aktual perlu dicocokkan dengan bukti terminal.

- [M2 Failed](docs/screenshots/minggu-11/M11_07_Mutation_M2_Failed.png)
- [M2 Restored](docs/screenshots/minggu-11/M11_08_Mutation_M2_Restored.png)

Event pencabutan telah dikembalikan pada versi akhir.

Eksperimen ini merupakan mutation check terbatas, bukan pengukuran mutation score secara menyeluruh.

## 12. Peer Review dan Regression Test Individual

### Catatan Review

| Keterangan | Isi |
|---|---|
| Calon reviewer | Jeffry Malik |
| Status peer review | Menunggu konfirmasi |
| Temuan self-review | Diperlukan pengujian khusus terhadap vendor yang mencoba melakukan revoke pada inspeksi APPROVED |
| Usulan | Memeriksa exact error dan memastikan seluruh data inspeksi tidak berubah |
| Respons | Menambahkan regression test individual |
| Nama test | testVendorCannotRevokeApprovedInspection |
| Hasil akhir | Pass |

### Regression Test Individual

Regression test memastikan vendor tidak dapat mencabut inspeksi yang telah disetujui.

Pengujian menggunakan pendekatan Arrange, Act, Assert:

- Arrange: membuat inspeksi dan mengubah status menjadi APPROVED.
- Act: vendor mencoba melakukan revoke.
- Assert: transaksi ditolak dengan AccessControlUnauthorizedAccount dan snapshot record tetap sama.

Pengujian ini berbeda dari test sebelumnya karena secara khusus memeriksa authorization pada fungsi revoke dengan kondisi awal APPROVED.

### Pengujian Mutasi Regression

Modifier `onlyRole(REGULATOR_ROLE)` pada fungsi revoke dihilangkan sementara untuk menguji kemampuan regression test mendeteksi kelemahan authorization.

Bukti:

- [Regression Failed](docs/screenshots/minggu-11/M11_09_Regression_Failed.png)
- [Regression Passed](docs/screenshots/minggu-11/M11_10_Regression_Passed.png)

Detail kegagalan aktual dapat diperiksa pada screenshot eksperimen. Modifier telah dikembalikan dan seluruh pengujian versi akhir berhasil.

Pemeriksaan berikut tidak menghasilkan output, sehingga kontrak V2 tidak memiliki perubahan terhadap baseline:

```bash
git diff -- contracts/InspectionRegistryV2.sol
```

## 13. Hasil Akhir Pengujian

Perintah:

```bash
npx hardhat test
```

| Jenis Pengujian | Passing |
|---|---:|
| Solidity baseline | 31 |
| Matrix, edge case, dan fuzz | 8 |
| Mock dan integration | 4 |
| Regression test individual | 1 |
| Total Solidity test | 44 |
| Node.js test | 2 |
| Total keseluruhan | 46 |
| Failing | 0 |

Seluruh pengujian versi akhir berhasil dijalankan dengan hasil:

```text
46 passing (44 solidity, 2 nodejs)
```

Bukti: [Final All Tests](docs/screenshots/minggu-11/M11_12_Final_All_Tests.png)

## 14. Dokumentasi Pengujian

Seluruh bukti pengujian Minggu 11 disimpan pada direktori `docs/screenshots/minggu-11/`.

| No. | Nama File | Keterangan |
|---|---|---|
| 1 | M11_01_Baseline.png | Baseline testing |
| 2 | M11_02_Matrix_Fuzz.png | Matrix, edge case, dan fuzz |
| 3 | M11_03_Mock_Integration.png | Mock dan integration |
| 4 | M11_04_Coverage.png | Coverage awal |
| 5 | M11_05_Mutation_M1_Failed.png | Mutasi authorization approve |
| 6 | M11_06_Mutation_M1_Restored.png | Pemulihan M1 |
| 7 | M11_07_Mutation_M2_Failed.png | Mutasi event revoke |
| 8 | M11_08_Mutation_M2_Restored.png | Pemulihan M2 |
| 9 | M11_09_Regression_Failed.png | Mutasi regression test |
| 10 | M11_10_Regression_Passed.png |