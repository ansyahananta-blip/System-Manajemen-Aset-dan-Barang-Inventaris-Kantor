# 2. Flowchart Sistem Berdasarkan ERD Lengkap

## Flowchart Sistem Manajemen Aset Kantor (Versi Sedang)

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'htmlLabels': true}, 'theme': 'default'}}%%
flowchart TD
    Start([START]) --> Auth["🔐 Login"]
    Auth --> AuthCheck{Berhasil?}
    AuthCheck -->|Tidak| Auth
    AuthCheck -->|Ya| Dashboard["📊 Dashboard"]
    
    Dashboard --> MainMenu{"Menu<br/>Utama"}
    
    MainMenu -->|1| DataMgmt["📋 Data Master"]
    MainMenu -->|2| LoanMgmt["🔄 Peminjaman"]
    MainMenu -->|3| Report["📈 Laporan"]
    MainMenu -->|4| Settings["⚙️ Setting"]
    
    %% DATA MANAGEMENT
    DataMgmt --> DChoice{"Pilih<br/>Data"}
    DChoice -->|Pegawai| D1["👤 PEGAWAI<br/>CRUD"]
    DChoice -->|Aset| D2["🏢 ASET<br/>CRUD"]
    DChoice -->|Barang| D3["📦 BARANG<br/>CRUD"]
    DChoice -->|Kategori| D4["🏷️ KATEGORI<br/>CRUD"]
    DChoice -->|Lokasi| D5["📍 LOKASI<br/>CRUD"]
    DChoice -->|Kondisi| D6["✅ KONDISI<br/>CRUD"]
    
    D1 --> V1{Valid?}
    D2 --> V2{Valid?}
    D3 --> V3{Valid?}
    D4 --> V4{Valid?}
    D5 --> V5{Valid?}
    D6 --> V6{Valid?}
    
    V1 -->|Ya| S1["💾 Simpan"]
    V1 -->|Tidak| E1["❌ Error"]
    V2 -->|Ya| S2["💾 Simpan"]
    V2 -->|Tidak| E2["❌ Error"]
    V3 -->|Ya| S3["💾 Simpan"]
    V3 -->|Tidak| E3["❌ Error"]
    V4 -->|Ya| S4["💾 Simpan"]
    V4 -->|Tidak| E4["❌ Error"]
    V5 -->|Ya| S5["💾 Simpan"]
    V5 -->|Tidak| E5["❌ Error"]
    V6 -->|Ya| S6["💾 Simpan"]
    V6 -->|Tidak| E6["❌ Error"]
    
    E1 --> DChoice
    E2 --> DChoice
    E3 --> DChoice
    E4 --> DChoice
    E5 --> DChoice
    E6 --> DChoice
    
    S1 --> L1["📝 Log"]
    S2 --> L2["📝 Log"]
    S3 --> L3["📝 Log"]
    S4 --> L4["📝 Log"]
    S5 --> L5["📝 Log"]
    S6 --> L6["📝 Log"]
    
    L1 --> DChoice
    L2 --> DChoice
    L3 --> DChoice
    L4 --> DChoice
    L5 --> DChoice
    L6 --> DChoice
    
    %% LOAN MANAGEMENT
    LoanMgmt --> LChoice{"Pilih<br/>Aksi"}
    LChoice -->|Ajukan| LA["➕ Ajukan"]
    LChoice -->|Lihat| LV["👁️ Lihat"]
    LChoice -->|Kembali| LR["↩️ Kembalikan"]
    
    LA --> LP["Pilih Pegawai<br/>& Aset"]
    LP --> LC{Tersedia?}
    LC -->|Tidak| LR1["❌ Tolak"]
    LR1 --> LChoice
    LC -->|Ya| LC1["✅ Buat Record"]
    LC1 --> LU["🔄 Update Status"]
    LU --> LL1["📝 Log"]
    LL1 --> LChoice
    
    LV --> LChoice
    
    LR --> LI["Input Kondisi"]
    LI --> LCK{Normal?}
    LCK -->|Ya| LU2["Update ASET"]
    LCK -->|Tidak| LM["🔧 Maintenance"]
    LM --> LU3["Update ASET"]
    LU2 --> LU4["Update Peminjaman"]
    LU3 --> LU4
    LU4 --> LL2["📝 Log"]
    LL2 --> LChoice
    
    %% REPORT
    Report --> RChoice{"Laporan"}
    RChoice -->|Aset| R1["📊 Data Aset"]
    RChoice -->|Barang| R2["📦 Data Barang"]
    RChoice -->|Peminjaman| R3["🔄 Peminjaman"]
    RChoice -->|Maintenance| R4["🔧 Maintenance"]
    RChoice -->|Riwayat| R5["📝 Riwayat"]
    RChoice -->|Log| R6["📋 Log"]
    
    R1 --> EX1{"Format?"}
    R2 --> EX2{"Format?"}
    R3 --> EX3{"Format?"}
    R4 --> EX4{"Format?"}
    R5 --> EX5{"Format?"}
    R6 --> EX6{"Format?"}
    
    EX1 -->|PDF| D1_P["📄 PDF"]
    EX1 -->|Excel| D1_E["📊 Excel"]
    EX2 -->|PDF| D2_P["📄 PDF"]
    EX2 -->|Excel| D2_E["📊 Excel"]
    EX3 -->|PDF| D3_P["📄 PDF"]
    EX3 -->|Excel| D3_E["📊 Excel"]
    EX4 -->|PDF| D4_P["📄 PDF"]
    EX4 -->|Excel| D4_E["📊 Excel"]
    EX5 -->|PDF| D5_P["📄 PDF"]
    EX5 -->|Excel| D5_E["📊 Excel"]
    EX6 -->|PDF| D6_P["📄 PDF"]
    EX6 -->|Excel| D6_E["📊 Excel"]
    
    D1_P --> DL1["⬇️ Download"]
    D1_E --> DL1
    D2_P --> DL2["⬇️ Download"]
    D2_E --> DL2
    D3_P --> DL3["⬇️ Download"]
    D3_E --> DL3
    D4_P --> DL4["⬇️ Download"]
    D4_E --> DL4
    D5_P --> DL5["⬇️ Download"]
    D5_E --> DL5
    D6_P --> DL6["⬇️ Download"]
    D6_E --> DL6
    
    DL1 --> RChoice
    DL2 --> RChoice
    DL3 --> RChoice
    DL4 --> RChoice
    DL5 --> RChoice
    DL6 --> RChoice
    
    %% SETTINGS
    Settings --> SChoice{"Pilih"}
    SChoice -->|User| SU["👥 Kelola User"]
    SChoice -->|Role| SR["🔐 Kelola Role"]
    
    SU --> SVU{Valid?}
    SR --> SVR{Valid?}
    
    SVU -->|Ya| SSU["💾 Simpan"]
    SVU -->|Tidak| SEU["❌ Error"]
    SVR -->|Ya| SSR["💾 Simpan"]
    SVR -->|Tidak| SER["❌ Error"]
    
    SEU --> SChoice
    SER --> SChoice
    SSU --> SLU["📝 Log"]
    SSR --> SLR["📝 Log"]
    SLU --> SChoice
    SLR --> SChoice
    
    %% BACK TO DASHBOARD
    DChoice -->|Kembali| Dashboard
    LChoice -->|Kembali| Dashboard
    RChoice -->|Kembali| Dashboard
    SChoice -->|Kembali| Dashboard
    
    Dashboard --> Exit{Keluar?}
    Exit -->|Tidak| Dashboard
    Exit -->|Ya| Logout["🔓 Logout"]
    Logout --> End(["END"])
    
    style Start fill:#4CAF50,stroke:#2E7D32,stroke-width:2px,color:#fff
    style End fill:#f44336,stroke:#c62828,stroke-width:2px,color:#fff
    style Dashboard fill:#2196F3,stroke:#1565c0,stroke-width:2px,color:#fff
    style Auth fill:#FF9800,stroke:#E65100,stroke-width:2px,color:#fff
    
    style DataMgmt fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style LoanMgmt fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style Report fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    style Settings fill:#00BCD4,stroke:#00838f,stroke-width:2px,color:#fff
    
    style L1 fill:#FFC107,color:#000
    style L2 fill:#FFC107,color:#000
    style L3 fill:#FFC107,color:#000
    style L4 fill:#FFC107,color:#000
    style L5 fill:#FFC107,color:#000
    style L6 fill:#FFC107,color:#000
    style LL1 fill:#FFC107,color:#000
    style LL2 fill:#FFC107,color:#000
    style SLU fill:#FFC107,color:#000
    style SLR fill:#FFC107,color:#000
```

## Keterangan Singkat

### 4 Menu Utama:
1. **📋 Data Master** - CRUD Pegawai, Aset, Barang, Kategori, Lokasi, Kondisi
2. **🔄 Peminjaman** - Ajukan, lihat, dan kembalikan aset  
3. **📈 Laporan** - Export ke PDF/Excel
4. **⚙️ Setting** - Kelola user dan role

### Fitur Utama:
- ✅ Validasi data pada setiap input
- 📝 Audit log untuk semua aktivitas
- 🔄 Update status real-time
- 🔧 Maintenance tracking untuk aset rusak

---

**Relasi Database:**
- PEGAWAI ↔ PEMINJAMAN_ASET ↔ ASET (1:M:1)
- KATEGORI/LOKASI/KONDISI ↔ ASET/BARANG (1:M)
- ASET ↔ MAINTENANCE (1:M)
- PENGGUNA ↔ LOG_AKTIVITAS (1:M)
