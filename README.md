
# InspectionRegistry — Praktikum Blockchain Minggu 10

## 1. Identitas Mahasiswa

| Keterangan | Informasi |
|---|---|
| Nama | Dimas Wahyu Saputra |
| NIM | 2413000012 |
| Program Studi | Sistem Informasi |
| Mata Kuliah | Blockchain & Distributed Ledger Technology |
| Praktikum | Minggu 10 |
| Topik | Correctness dan Role-Based Access Control |
| Repository | https://github.com/didimsi/inspection-registry |
| Branch | praktikum/minggu-10 |
| Commit baseline | 9d67eda67736bcbd4f44e7148026d5de3d644fb7 |
| Commit final | Dicantumkan pada tautan commit pengumpulan |

## 2. Deskripsi Project

InspectionRegistry merupakan smart contract untuk mencatat dan mengelola hasil inspeksi menggunakan teknologi blockchain.

Praktikum minggu ke-10 merupakan pengembangan dari InspectionRegistry V1 pada minggu ke-9. Pengembangan V2 berfokus pada kontrol akses berbasis role, validasi input, penanganan error, state transition, serta pencatatan event untuk kebutuhan audit.

Kontrak dan pengujian V1 tetap dipertahankan sebagai baseline tanpa menimpa implementasi sebelumnya.

## 3. Environment dan Teknologi

| Komponen | Versi |
|---|---|
| Environment | Ubuntu WSL2 |
| Node.js | v22.23.4 |
| npm | 10.9.9 |
| Hardhat | 3.25.0 |
| Solidity | 0.8.34 |
| OpenZeppelin Contracts | 5.4.0 |
| Hardhat Toolbox Viem | 5.0.7 |
| Production Optimizer | Enabled, 200 runs |
| Pengujian | Solidity Test dan Node.js Test |
| Demonstrasi | Remix VM |
| Code Editor | Visual Studio Code |

## 4. Struktur Project

Struktur file utama yang digunakan dalam praktikum:

```text
inspection-registry/
├── contracts/
│   ├── Counter.sol
│   ├── Counter.t.sol
│   ├── InspectionRegistry.sol
│   ├── InspectionRegistry.t.sol
│   ├── InspectionRegistryV2.sol
│   └── InspectionRegistryV2.t.sol
├── docs/
│   └── screenshots/
├── hardhat.config.ts
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## 5. Panduan Instalasi dan Pengujian

Instalasi dependency berdasarkan package-lock.json:

```bash
npm ci
```

Compile smart contract:

```bash
npx hardhat compile
```

Menjalankan pengujian Solidity:

```bash
npx hardhat test solidity
```

Menjalankan seluruh pengujian:

```bash
npx hardhat test
```

Hasil akhir yang diharapkan:

```text
33 passing (31 solidity, 2 nodejs)
```

Pengujian dilakukan pada jaringan simulasi lokal tanpa menggunakan aset atau private key nyata.

## 6. Perubahan InspectionRegistry V1 ke V2

| Aspek | V1 | V2 |
|---|---|---|
| Kontrol akses | Regulator tetap | OpenZeppelin AccessControl |
| Hak submit | Address umum | VENDOR_ROLE |
| Hak approve | Regulator | REGULATOR_ROLE |
| Pengelolaan role | Tidak tersedia | grantRole dan revokeRole |
| Validasi status | Pemeriksaan dalam fungsi | Modifier atStatus |
| Error otorisasi | Unauthorized | AccessControlUnauthorizedAccount |
| Error status | InvalidStatus | InvalidStatus dengan ID, expected, dan actual |
| Event status | Status akhir | Status awal, status akhir, dan actor |
| Alasan pencabutan | Belum tersedia | revocationReasons |
| Validasi input | Terbatas | EmptyId, EmptyEvidence, EmptyReason, ZeroAddress |

### Perubahan ABI

Perubahan ABI pada V2 meliputi:

- Constructor menerima alamat admin dan regulator.
- Penambahan fungsi grantRole, revokeRole, renounceRole, hasRole, dan getRoleAdmin melalui AccessControl.
- Penambahan getter DEFAULT_ADMIN_ROLE, VENDOR_ROLE, dan REGULATOR_ROLE.
- Fungsi revoke menerima parameter ID dan reasonHash.
- Penambahan getter revocationReasons.
- Custom error InvalidStatus memiliki parameter ID, expected status, dan actual status.
- Event StatusChanged mencatat ID, status awal, status akhir, dan actor.
- Penambahan event InspectionRevoked.
- Fungsi reject dan resubmit dari challenge V1 belum diintegrasikan ke V2.

### Hubungan dengan Challenge Minggu 9

Challenge resubmission minggu ke-9 tetap dipertahankan pada V1, termasuk mekanisme versioning dan evidence history.

Pengembangan selanjutnya dapat mengintegrasikan versioning ke V2 dengan menyimpan histori bukti inspeksi berdasarkan versi serta mencatat setiap perubahan melalui event audit.

Integrasi tersebut harus mempertahankan histori record, tidak menimpa bukti lama, dan tidak mengubah penomoran status yang sudah tersedia tanpa analisis.

## 7. Role Matrix

| Aksi | Admin | Vendor | Regulator | Stranger |
|---|---|---|---|---|
| Memberikan role | Ya | Tidak | Tidak | Tidak |
| Mencabut role | Ya | Tidak | Tidak | Tidak |
| Submit inspeksi | Tidak | Ya | Tidak | Tidak |
| Approve inspeksi | Tidak | Tidak | Ya | Tidak |
| Revoke inspeksi | Tidak | Tidak | Ya | Tidak |
| Membaca record | Ya | Ya | Ya | Ya |

Admin tidak otomatis memiliki hak bisnis vendor atau regulator, kecuali diberikan role tersebut secara terpisah.

Role matrix menggambarkan hak setiap akun apabila hanya memiliki satu role. AccessControl memungkinkan satu address memiliki lebih dari satu role.

## 8. State Transition

| Nilai | Status | Keterangan |
|---|---|---|
| 0 | NONE | Record belum tersedia |
| 1 | SUBMITTED | Inspeksi diajukan |
| 2 | APPROVED | Inspeksi disetujui |
| 3 | REVOKED | Persetujuan inspeksi dicabut |

```mermaid
stateDiagram-v2
    [*] --> NONE
    NONE --> SUBMITTED: submit - Vendor
    SUBMITTED --> APPROVED: approve - Regulator
    APPROVED --> REVOKED: revoke - Regulator
```

| State Awal | Aksi | Actor | State Akhir |
|---|---|---|---|
| NONE | submit | Vendor | SUBMITTED |
| SUBMITTED | approve | Regulator | APPROVED |
| APPROVED | revoke | Regulator | REVOKED |

Perubahan status di luar alur tersebut akan ditolak oleh modifier atStatus.

Record dengan status REVOKED tidak dapat diajukan atau disetujui kembali menggunakan ID yang sama.

## 9. Pengujian Baseline V1

Pengujian baseline dilakukan sebelum implementasi V2 untuk memastikan kontrak dan pengujian minggu ke-9 tetap berjalan.

| Pengujian | Passing |
|---|---:|
| InspectionRegistry V1 | 10 |
| Counter Solidity | 3 |
| Total | 13 |

Bukti pengujian:

![Baseline V1](docs/screenshots/M10_01_Baseline_V1.png)

## 10. Pengujian Manual Remix

Pengujian dilakukan menggunakan empat akun pada Remix VM:

- Account 1: Admin.
- Account 2: Vendor.
- Account 3: Regulator.
- Account 4: Stranger.

| No. | State Awal | Actor | Aksi | Expected Result | Actual Result | Bukti |
|---|---|---|---|---|---|---|
| 1 | NONE | Stranger | submit | Unauthorized, record tetap NONE | PASS | M10_03, M10_03b |
| 2 | NONE | Vendor | submit | SUBMITTED | PASS | M10_04, M10_04b |
| 3 | SUBMITTED | Vendor | approve | Unauthorized, record tetap | PASS | M10_05, M10_05b |
| 4 | SUBMITTED | Regulator | revoke | InvalidStatus | PASS | M10_06, M10_06b |
| 5 | SUBMITTED | Regulator | approve | APPROVED | PASS | M10_07, M10_07b |
| 6 | APPROVED | Regulator | revoke dengan alasan kosong | EmptyReason, record tetap | PASS | M10_08, M10_08b |
| 7 | APPROVED | Regulator | revoke dengan alasan valid | REVOKED dan alasan tersimpan | PASS | M10_09, M10_09b, M10_09c |
| 8 | REVOKED | Vendor | submit ID duplikat | InvalidStatus, record tetap | PASS | M10_10, M10_10b |
| 9 | REVOKED | Admin | revokeRole vendor | hasRole menjadi false | PASS | M10_11, M10_11b |
| 10 | NONE pada ID baru | Vendor tanpa role | submit ID baru | Unauthorized, record tidak terbentuk | PASS | M10_12, M10_12b |

Seluruh dokumentasi pengujian tersedia pada folder [docs/screenshots](docs/screenshots).

## 11. Pengujian Otomatis V2

| Nama Test | State Awal | Actor | Aksi | Expected Result | Actual |
|---|---|---|---|---|---|
| testSubmitStoresRecord | NONE | Vendor | submit | Field record sesuai | PASS |
| testHappyPathThroughRevoke | NONE | Vendor dan regulator | submit, approve, revoke | REVOKED dan alasan tersimpan | PASS |
| testUnregisteredVendorCannotSubmit | NONE | Stranger | submit | Unauthorized | PASS |
| testVendorCannotApprove | SUBMITTED | Vendor | approve | Unauthorized, record tetap | PASS |
| testApproveUnknownRevertsWithExactError | NONE | Regulator | approve | InvalidStatus | PASS |
| testDuplicateCannotOverwriteRecord | SUBMITTED | Vendor | submit ulang | InvalidStatus, record tetap | PASS |
| testEmptyIdReverts | NONE | Vendor | submit ID kosong | EmptyId | PASS |
| testEmptyEvidenceReverts | NONE | Vendor | submit evidence kosong | EmptyEvidence | PASS |
| testRevokeBeforeApprovalReverts | SUBMITTED | Regulator | revoke | InvalidStatus | PASS |
| testEmptyReasonLeavesApprovedRecordUnchanged | APPROVED | Regulator | revoke alasan kosong | EmptyReason, record tetap | PASS |
| testRevokedRecordCannotBeApprovedAgain | REVOKED | Regulator | approve | InvalidStatus | PASS |
| testVendorCannotGrantItselfRegulatorRole | Vendor aktif | Vendor | grantRole | Unauthorized | PASS |
| testRevokedVendorCannotSubmitNewRecord | Role vendor dicabut | Vendor | submit ID baru | Unauthorized | PASS |
| testAdminCanReplaceRegulator | SUBMITTED | Admin dan regulator | Ganti regulator dan approve | Regulator baru berhasil approve | PASS |
| testApprovalEmitsExactAuditEvent | SUBMITTED | Regulator | approve | Event audit sesuai | PASS |
| testUnauthorizedCallLeavesNoContractLogs | SUBMITTED | Vendor | approve | Unauthorized, tanpa event | PASS |

Seluruh 16 test referensi V2 berhasil dijalankan.

Bukti pengujian:

![Test V2](docs/screenshots/M10_02_Test_V2.png)

## 12. Bukti Failure dan Record Unchanged

Pada pengujian vendor melakukan approve, transaksi ditolak karena vendor tidak memiliki REGULATOR_ROLE.

Error yang diharapkan adalah AccessControlUnauthorizedAccount.

| Field | Sebelum | Sesudah |
|---|---|---|
| Vendor | Account 2 | Account 2 |
| evidenceHash | 0xaaaa...aaaa | 0xaaaa...aaaa |
| Status | SUBMITTED (1) | SUBMITTED (1) |
| updatedAt | 1798017948 | 1798017948 |

Hasil tersebut menunjukkan bahwa transaksi yang gagal tidak mengubah record inspeksi.

### Kondisi Sebelum Transaksi

![Record Submitted](docs/screenshots/M10_04b_Record_Submitted.png)

### Transaksi Ditolak

![Vendor Approve Rejected](docs/screenshots/M10_05_Vendor_Approve_Rejected.png)

### Kondisi Setelah Transaksi

![Record Unchanged](docs/screenshots/M10_05b_Record_Unchanged.png)

## 13. Mutation Testing

Mutation testing dilakukan untuk membuktikan bahwa pengujian otomatis mampu mendeteksi hilangnya kontrol keamanan pada smart contract.

Pengujian dilakukan dengan menghapus sementara modifier onlyRole(REGULATOR_ROLE) pada fungsi approve, sedangkan modifier atStatus tetap dipertahankan.

### Kondisi Sebelum Mutation

```solidity
function approve(bytes32 id)
    external
    onlyRole(REGULATOR_ROLE)
    atStatus(id, Status.SUBMITTED)
{
```

### Kondisi Saat Mutation

```solidity
function approve(bytes32 id)
    external
    atStatus(id, Status.SUBMITTED)
{
```

### Hasil Mutation Testing

| Kondisi | Passing | Failing |
|---|---:|---:|
| Sebelum mutation | 29 | 0 |
| Setelah mutation | 26 | 3 |
| Setelah pemulihan | 29 | 0 |

Dari tiga test yang gagal, dua test yang terlihat pada dokumentasi adalah:

- testVendorCannotApprove
- testUnauthorizedCallLeavesNoContractLogs

Kedua test tersebut menghasilkan pesan:

```text
Error: call should revert
```

Nama test ketiga tidak terlihat pada screenshot dokumentasi.

Hasil mutation menunjukkan bahwa penghapusan kontrol akses menyebabkan perilaku kontrak tidak sesuai dengan hasil yang diharapkan oleh test suite.

Setelah pengujian, modifier onlyRole(REGULATOR_ROLE) dikembalikan dan seluruh test kembali lulus.

Versi kontrak yang digunakan untuk pengumpulan adalah versi aman yang telah dipulihkan.

### Bukti Mutation Gagal

![Mutation Failed](docs/screenshots/M10_13_Mutation_Test_Failed.png)

### Bukti Pemulihan

![Mutation Restored](docs/screenshots/M10_14_Mutation_Test_Restored.png)

## 14. Tantangan Individu — Pilihan C

### Pemulihan Hak Vendor (Regrant Vendor Role)

Tantangan ini bertujuan memastikan admin dapat memberikan kembali hak akses vendor yang sebelumnya dicabut tanpa mengubah histori inspeksi.

### Expected Behavior

1. Admin mencabut VENDOR_ROLE.
2. Vendor gagal melakukan submit ID baru.
3. Admin memberikan kembali VENDOR_ROLE.
4. Vendor berhasil melakukan submit ID baru.
5. Record inspeksi lama dan alasan pencabutannya tetap utuh.
6. Non-admin tidak dapat memberikan kembali role vendor.

### Pengujian Tambahan

| Nama Test | Jenis | State Awal | Actor | Aksi | Expected Result | Actual |
|---|---|---|---|---|---|---|
| testAdminCanRegrantVendorRole | Positif | Role vendor dicabut | Admin dan vendor | Regrant dan submit | Role pulih, submit berhasil, histori tetap | PASS |
| testNonAdminCannotRegrantVendorRole | Negatif | Role vendor dicabut | Vendor | grantRole | Unauthorized, role tetap dicabut | PASS |

### Alasan Desain

Fungsi grantRole dan revokeRole dari OpenZeppelin AccessControl sudah menyediakan mekanisme pengelolaan hak akses. Oleh karena itu, tantangan ini tidak memerlukan penambahan fungsi bisnis baru pada smart contract.

Pengujian tambahan dilakukan untuk memastikan mekanisme pemulihan role berjalan sesuai aturan otorisasi dan tidak mengubah histori inspeksi.

Pemulihan role vendor berbeda dengan pemulihan status inspeksi. Regrant hanya mengembalikan hak vendor untuk melakukan submit baru, sedangkan inspeksi yang sudah REVOKED tetap berada pada status tersebut.

### Hasil Pengujian

| Kelompok Pengujian | Passing |
|---|---:|
| Counter Solidity | 3 |
| InspectionRegistry V1 | 10 |
| InspectionRegistry V2 Referensi | 16 |
| Tantangan Individu C | 2 |
| Total | 31 |

Bukti pengujian:

![Individual Challenge C](docs/screenshots/M10_15_Individual_Challenge_C.png)

## 15. Analisis Checks-Effects-Interactions (CEI)

Checks-Effects-Interactions merupakan pola pengembangan smart contract yang mengatur urutan pemeriksaan, perubahan state, dan interaksi eksternal untuk mengurangi risiko reentrancy.

Penerapan pada InspectionRegistry V2:

- Checks: pemeriksaan role, status, dan validasi input.
- Effects: perubahan status, timestamp, dan penyimpanan alasan pencabutan.
- Interactions: tidak terdapat pemanggilan kontrak eksternal dalam fungsi bisnis saat ini.

Emit event bukan interaksi eksternal yang menyerahkan kontrol eksekusi kepada kontrak lain.

### Analisis Callback pada Fungsi Approve

Jika notify contract dipanggil sebelum status berubah menjadi APPROVED, kontrak tersebut dapat mencoba memanggil kembali fungsi approve.

Pada callback, msg.sender adalah alamat notify contract. Apabila kontrak tersebut tidak memiliki REGULATOR_ROLE, pemanggilan akan ditolak oleh AccessControl.

Namun, apabila notify contract memiliki REGULATOR_ROLE, status inspeksi yang masih SUBMITTED dapat menyebabkan pemeriksaan atStatus kembali terpenuhi. Hal tersebut berpotensi menimbulkan eksekusi berulang, event ganda, atau perubahan state yang tidak sesuai.

Pencegahannya adalah memperbarui status terlebih dahulu sebelum melakukan external call, mengikuti pola CEI, menangani hasil external call, serta mempertimbangkan ReentrancyGuard apabila diperlukan.

Setelah status berubah menjadi APPROVED, pemanggilan ulang approve terhadap ID yang sama akan ditolak oleh atStatus karena status yang diperlukan adalah SUBMITTED.

CEI mengurangi risiko reentrancy, tetapi tidak menggantikan analisis keamanan lintas fungsi dan kontrak.

## 16. Keterbatasan Sistem

- Sistem belum memverifikasi kebenaran dokumen inspeksi di luar blockchain.
- Pemisahan role berdasarkan address belum menjamin pemisahan identitas manusia atau organisasi.
- Keamanan masih bergantung pada pengelolaan akun admin.
- Fitur versioning dan resubmission V1 belum diintegrasikan ke V2.
- Pengujian dilakukan pada lingkungan simulasi, bukan jaringan produksi.
- Instalasi dependency sebelumnya melaporkan 12 temuan high severity dari npm audit. Temuan tersebut belum dianalisis dan diperbaiki secara menyeluruh.
- Keberhasilan seluruh test tidak menjamin smart contract bebas dari seluruh kemungkinan kerentanan.

## 17. Hasil Pengujian Akhir

Pengujian akhir dilakukan menggunakan perintah:

```bash
npx hardhat test
```

| Kelompok Pengujian | Passing |
|---|---:|
| InspectionRegistry V1 | 10 |
| Counter Solidity | 3 |
| InspectionRegistry V2 Referensi | 16 |
| Tantangan Individu C | 2 |
| Counter Node.js | 2 |
| Total | 33 |

Hasil terminal:

```text
33 passing (31 solidity, 2 nodejs)
```

Seluruh pengujian berhasil tanpa test yang gagal.

Bukti pengujian akhir:

![Final All Tests](docs/screenshots/M10_16_Final_All_Tests.png)

## 18. Deklarasi Penggunaan AI

Dalam pengerjaan praktikum ini, ChatGPT digunakan untuk membantu memahami panduan, menyusun langkah implementasi, menjelaskan kode, menangani error, menyusun pengujian tambahan, dan membuat dokumentasi README.

Kode dan hasil pengujian diverifikasi melalui eksekusi langsung menggunakan Hardhat pada Ubuntu WSL2 serta demonstrasi manual melalui Remix VM.

Hasil pengujian didokumentasikan melalui screenshot yang tersedia pada folder docs/screenshots.

## 19. Refleksi Individu

Pada praktikum minggu ke-10, saya memahami bahwa pengelolaan hak akses merupakan bagian penting dalam keamanan smart contract. Pada V1, regulator ditentukan secara tetap, sedangkan V2 menggunakan AccessControl sehingga hak vendor dan regulator dapat dikelola oleh admin. Pengujian testVendorCannotApprove menunjukkan bahwa vendor tidak boleh menyetujui inspeksi. Ketika modifier onlyRole pada fungsi approve dihapus sementara, beberapa pengujian gagal sehingga membuktikan pentingnya kontrol akses. Melalui tantangan individu testAdminCanRegrantVendorRole, saya memahami bahwa pemulihan hak vendor tidak mengubah histori inspeksi yang telah tercatat. Meskipun seluruh pengujian berhasil, masih terdapat risiko penyalahgunaan akun admin dan keterbatasan dalam memverifikasi kebenaran dokumen inspeksi di luar blockchain. Praktikum ini membantu saya memahami hubungan antara validasi, otorisasi, perubahan status, dan pengujian keamanan smart contract secara lebih terstruktur.

## 20. Kesimpulan

Implementasi InspectionRegistry V2 berhasil menerapkan Role-Based Access Control, validasi input, state transition, custom error, dan event audit.

Kontrak dan pengujian V1 tetap dipertahankan sebagai baseline. Seluruh skenario pengujian manual Remix, mutation testing, serta tantangan individu pilihan C telah dilaksanakan.

Pengujian akhir menghasilkan 33 passing, terdiri dari 31 pengujian Solidity dan 2 pengujian Node.js, tanpa test yang gagal.
