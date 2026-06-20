# 2. Flowchart Sistem Berdasarkan ERD Lengkap

## Flowchart Sistem Manajemen Aset Kantor (Classic Style)

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}, 'theme': 'default'}}%%
flowchart TD
    Start([START: Sistem Manajemen Aset Kantor])
    
    Start --> Auth["🔐 Login Pengguna<br/>Cek Kredensial di Tabel PENGGUNA"]
    Auth --> AuthCheck{Login<br/>Berhasil?}
    AuthCheck -->|Tidak| Auth
    AuthCheck -->|Ya| Dashboard["📊 Dashboard Utama<br/>Tampilkan Menu Sesuai Role"]
    
    Dashboard --> MainMenu{"Pilih Menu<br/>Utama"}
    
    MainMenu -->|1| DataMgmt["📋 Manajemen Data<br/>Master"]
    MainMenu -->|2| LoanMgmt["🔄 Manajemen<br/>Peminjaman"]
    MainMenu -->|3| Report["📈 Laporan &<br/>Analisis"]
    MainMenu -->|4| Settings["⚙️ Pengaturan<br/>Sistem"]
    
    %% ===== DATA MANAGEMENT FLOW =====
    DataMgmt --> DataChoice{"Pilih Data<br/>Master"}
    
    DataChoice -->|Pegawai| DM1["👤 Kelola PEGAWAI<br/>CRUD: id_pegawai, nama, nip, bagian, email, dll"]
    DataChoice -->|Aset| DM2["🏢 Kelola ASET<br/>CRUD: id_aset, kode_aset, kategori, harga, kondisi"]
    DataChoice -->|Barang| DM3["📦 Kelola BARANG<br/>CRUD: id_barang, kode_barang, stok, harga_satuan"]
    DataChoice -->|Kategori| DM4["🏷️ Kelola KATEGORI<br/>CRUD: id_kategori, nama_kategori, deskripsi"]
    DataChoice -->|Lokasi| DM5["📍 Kelola LOKASI<br/>CRUD: id_lokasi, nama_lokasi, lantai, ruangan"]
    DataChoice -->|Kondisi| DM6["✅ Kelola KONDISI_ASET<br/>CRUD: id_kondisi, nama_kondisi, poin_kondisi"]
    
    DM1 --> Validate1{"Data Valid?"}
    DM2 --> Validate2{"Data Valid?"}
    DM3 --> Validate3{"Data Valid?"}
    DM4 --> Validate4{"Data Valid?"}
    DM5 --> Validate5{"Data Valid?"}
    DM6 --> Validate6{"Data Valid?"}
    
    Validate1 -->|Ya| Save1["💾 Simpan ke Database"]
    Validate1 -->|Tidak| Error1["❌ Tampilkan Error"]
    Validate2 -->|Ya| Save2["💾 Simpan ke Database"]
    Validate2 -->|Tidak| Error2["❌ Tampilkan Error"]
    Validate3 -->|Ya| Save3["💾 Simpan ke Database"]
    Validate3 -->|Tidak| Error3["❌ Tampilkan Error"]
    Validate4 -->|Ya| Save4["💾 Simpan ke Database"]
    Validate4 -->|Tidak| Error4["❌ Tampilkan Error"]
    Validate5 -->|Ya| Save5["💾 Simpan ke Database"]
    Validate5 -->|Tidak| Error5["❌ Tampilkan Error"]
    Validate6 -->|Ya| Save6["💾 Simpan ke Database"]
    Validate6 -->|Tidak| Error6["❌ Tampilkan Error"]
    
    Error1 --> DataChoice
    Error2 --> DataChoice
    Error3 --> DataChoice
    Error4 --> DataChoice
    Error5 --> DataChoice
    Error6 --> DataChoice
    
    Save1 --> RecordLog1["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    Save2 --> RecordLog2["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    Save3 --> RecordLog3["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    Save4 --> RecordLog4["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    Save5 --> RecordLog5["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    Save6 --> RecordLog6["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    
    RecordLog1 --> DataChoice
    RecordLog2 --> DataChoice
    RecordLog3 --> DataChoice
    RecordLog4 --> DataChoice
    RecordLog5 --> DataChoice
    RecordLog6 --> DataChoice
    
    %% ===== LOAN MANAGEMENT FLOW =====
    LoanMgmt --> LoanChoice{"Pilih Aksi<br/>Peminjaman"}
    
    LoanChoice -->|Ajukan| AjukanLoan["➕ Ajukan Peminjaman<br/>Input: PEGAWAI + ASET"]
    LoanChoice -->|Lihat| ViewLoan["👁️ Lihat Daftar Peminjaman<br/>Filter: Status, Pegawai, Tanggal"]
    LoanChoice -->|Kembalikan| ReturnLoan["↩️ Proses Pengembalian<br/>Update Status & Kondisi"]
    
    AjukanLoan --> SelectPegawai["Pilih PEGAWAI"]
    SelectPegawai --> SelectAset["Pilih ASET"]
    SelectAset --> CheckAvail{"ASET<br/>Tersedia?"}
    
    CheckAvail -->|Tidak| RejectLoan["❌ Tolak Peminjaman<br/>ASET sedang digunakan"]
    RejectLoan --> LoanChoice
    
    CheckAvail -->|Ya| CreatePeminjaman["✅ Buat Record PEMINJAMAN_ASET<br/>- tgl_peminjaman: hari ini<br/>- status: DIPINJAM"]
    CreatePeminjaman --> UpdateAsetStatus["🔄 Update ASET<br/>status: DIPINJAM"]
    UpdateAsetStatus --> LogLoan1["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    LogLoan1 --> ConfirmLoan["✅ Konfirmasi Peminjaman<br/>Cetak Bukti"]
    ConfirmLoan --> LoanChoice
    
    ViewLoan --> LoanChoice
    
    ReturnLoan --> InputReturn["Input Tanggal Pengembalian"]
    InputReturn --> InputCondition["Masukkan Kondisi ASET<br/>Pilih dari KONDISI_ASET"]
    InputCondition --> ConditionCheck{"Kondisi<br/>Normal?"}
    
    ConditionCheck -->|Normal| UpdateAsetStatus2["🔄 Update ASET<br/>status: TERSEDIA"]
    ConditionCheck -->|Rusak/Perbaikan| CreateMaint["🔧 Buat Record MAINTENANCE<br/>- jenis_perbaikan: [deskripsi]<br/>- status: PENDING"]
    CreateMaint --> UpdateAsetStatus3["🔄 Update ASET<br/>status: MAINTENANCE"]
    
    UpdateAsetStatus2 --> UpdatePeminjaman["📋 Update PEMINJAMAN_ASET<br/>- tgl_pengembalian: input<br/>- status: DIKEMBALIKAN"]
    UpdateAsetStatus3 --> UpdatePeminjaman
    
    UpdatePeminjaman --> LogLoan2["📝 Catat di LOG_AKTIVITAS<br/>& RIWAYAT_PERUBAHAN"]
    LogLoan2 --> ConfirmReturn["✅ Konfirmasi Pengembalian"]
    ConfirmReturn --> LoanChoice
    
    %% ===== REPORT FLOW =====
    Report --> ReportChoice{"Pilih Laporan"}
    
    ReportChoice -->|Aset| Rep1["📊 Laporan DATA ASET<br/>Query: ASET + KATEGORI + LOKASI"]
    ReportChoice -->|Barang| Rep2["📦 Laporan DATA BARANG<br/>Query: BARANG + KATEGORI"]
    ReportChoice -->|Peminjaman| Rep3["🔄 Laporan PEMINJAMAN<br/>Query: PEMINJAMAN_ASET + PEGAWAI + ASET"]
    ReportChoice -->|Maintenance| Rep4["🔧 Laporan MAINTENANCE<br/>Query: MAINTENANCE + ASET"]
    ReportChoice -->|Riwayat| Rep5["📝 Laporan RIWAYAT_PERUBAHAN<br/>Query: Semua perubahan data"]
    ReportChoice -->|Log Aktivitas| Rep6["📋 Laporan LOG_AKTIVITAS<br/>Query: Aktivitas PENGGUNA"]
    
    Rep1 --> Export1{"Format<br/>Export?"}
    Rep2 --> Export2{"Format<br/>Export?"}
    Rep3 --> Export3{"Format<br/>Export?"}
    Rep4 --> Export4{"Format<br/>Export?"}
    Rep5 --> Export5{"Format<br/>Export?"}
    Rep6 --> Export6{"Format<br/>Export?"}
    
    Export1 -->|PDF| GenPDF1["📄 Generate PDF"]
    Export1 -->|Excel| GenExcel1["📊 Generate Excel"]
    Export2 -->|PDF| GenPDF2["📄 Generate PDF"]
    Export2 -->|Excel| GenExcel2["📊 Generate Excel"]
    Export3 -->|PDF| GenPDF3["📄 Generate PDF"]
    Export3 -->|Excel| GenExcel3["📊 Generate Excel"]
    Export4 -->|PDF| GenPDF4["📄 Generate PDF"]
    Export4 -->|Excel| GenExcel4["📊 Generate Excel"]
    Export5 -->|PDF| GenPDF5["📄 Generate PDF"]
    Export5 -->|Excel| GenExcel5["📊 Generate Excel"]
    Export6 -->|PDF| GenPDF6["📄 Generate PDF"]
    Export6 -->|Excel| GenExcel6["📊 Generate Excel"]
    
    GenPDF1 --> Download1["⬇️ Download Laporan"]
    GenExcel1 --> Download1
    GenPDF2 --> Download2["⬇️ Download Laporan"]
    GenExcel2 --> Download2
    GenPDF3 --> Download3["⬇️ Download Laporan"]
    GenExcel3 --> Download3
    GenPDF4 --> Download4["⬇️ Download Laporan"]
    GenExcel4 --> Download4
    GenPDF5 --> Download5["⬇️ Download Laporan"]
    GenExcel5 --> Download5
    GenPDF6 --> Download6["⬇️ Download Laporan"]
    GenExcel6 --> Download6
    
    Download1 --> ReportChoice
    Download2 --> ReportChoice
    Download3 --> ReportChoice
    Download4 --> ReportChoice
    Download5 --> ReportChoice
    Download6 --> ReportChoice
    
    %% ===== SETTINGS FLOW =====
    Settings --> SettChoice{"Pilih Pengaturan"}
    
    SettChoice -->|User| ManageUser["👥 Kelola PENGGUNA<br/>CRUD: username, password, role, status"]
    SettChoice -->|Role| ManageRole["🔐 Kelola Role & Permission<br/>Assign akses ke menu"]
    
    ManageUser --> ValidateUser{"Data Valid?"}
    ManageRole --> ValidateRole{"Data Valid?"}
    
    ValidateUser -->|Ya| SaveUser["💾 Simpan ke PENGGUNA"]
    ValidateUser -->|Tidak| ErrorUser["❌ Tampilkan Error"]
    ValidateRole -->|Ya| SaveRole["💾 Simpan Permission"]
    ValidateRole -->|Tidak| ErrorRole["❌ Tampilkan Error"]
    
    ErrorUser --> SettChoice
    ErrorRole --> SettChoice
    
    SaveUser --> LogSet1["📝 Catat di LOG_AKTIVITAS"]
    SaveRole --> LogSet2["📝 Catat di LOG_AKTIVITAS"]
    
    LogSet1 --> SettChoice
    LogSet2 --> SettChoice
    
    %% ===== BACK TO DASHBOARD & EXIT =====
    DataChoice -->|Kembali| Dashboard
    LoanChoice -->|Kembali| Dashboard
    ReportChoice -->|Kembali| Dashboard
    SettChoice -->|Kembali| Dashboard
    
    Dashboard --> ExitChoice{"Keluar Sistem?"}
    ExitChoice -->|Tidak| Dashboard
    ExitChoice -->|Ya| Logout["🔓 Logout<br/>Update status_pengguna: OFFLINE"]
    Logout --> End(["END: Berhasil Logout"])
    
    style Start fill:#4CAF50,stroke:#2E7D32,stroke-width:3px,color:#fff
    style End fill:#f44336,stroke:#c62828,stroke-width:3px,color:#fff
    style Dashboard fill:#2196F3,stroke:#1565c0,stroke-width:2px,color:#fff
    style Auth fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
    style MainMenu fill:#9C27B0,stroke:#6A1B9A,stroke-width:2px,color:#fff
    
    style DataMgmt fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style LoanMgmt fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style Report fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style Settings fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    
    style RecordLog1 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style RecordLog2 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style RecordLog3 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style RecordLog4 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style RecordLog5 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style RecordLog6 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    
    style LogLoan1 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style LogLoan2 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style LogSet1 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
    style LogSet2 fill:#FFC107,stroke:#F57F17,stroke-width:2px,color:#000
```

## Keterangan Flowchart

### Alur Utama:
1. **Login** → Validasi kredensial di tabel PENGGUNA
2. **Dashboard** → Menampilkan 4 menu utama berdasarkan role user
3. **4 Menu Pilihan:**
   - 📋 **Manajemen Data** → CRUD untuk 6 tabel master
   - 🔄 **Manajemen Peminjaman** → Ajukan, lihat, dan kembalikan aset
   - 📈 **Laporan** → Generate dan export laporan dalam format PDF/Excel
   - ⚙️ **Pengaturan** → Kelola user dan permission

### Fitur Audit Trail:
- ✅ Setiap perubahan data dicatat di **LOG_AKTIVITAS**
- ✅ Riwayat perubahan disimpan di **RIWAYAT_PERUBAHAN**
- ✅ Semua aksi pengguna tertrack untuk keperluan audit

### Relasi Database yang Digunakan:
- **PEGAWAI ←→ PEMINJAMAN_ASET ←→ ASET** (1:M:1)
- **KATEGORI ←→ ASET/BARANG** (1:M)
- **LOKASI ←→ ASET/BARANG** (1:M)
- **KONDISI_ASET ←→ ASET** (1:M)
- **ASET ←→ MAINTENANCE** (1:M)
- **PENGGUNA ←→ LOG_AKTIVITAS** (1:M)
- **ASET ←→ RIWAYAT_PERUBAHAN** (1:M)

---

**Total Proses: 27+**  
**Validasi Point: 8 (Data Valid Check)**  
**Log Point: 8 (Catat Aktivitas)**
