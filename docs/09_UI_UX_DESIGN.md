# 09 — UI/UX DESIGN
## Zombie Survival 3D

**Dokumen:** UI/UX Design
**Versi:** 1.0.0
**Status:** Draft
**Engine:** Godot 4.x
**Platform:** Android
**Genre:** Action / Survival / Sandbox
**Perspective:** Full 3D Side Scrolling
**Visual Style:** Stylized 3D
**Orientation:** Landscape
**Default Language:** Bahasa Indonesia

---

# 1. Tujuan

Dokumen ini mendefinisikan desain antarmuka dan pengalaman pengguna dalam permainan.

UI harus memberikan informasi yang dibutuhkan pemain tanpa menghalangi area gameplay.

Cakupan:
- UI visual style.
- Color palette.
- Typography.
- Main menu.
- HUD.
- Character status.
- Inventory.
- Equipment.
- Crafting.
- Building.
- World map.
- Survivor management.
- Settings.
- Mobile controls.
- Navigation.
- UX guidelines.
- Technical architecture.

---

# 2. UI/UX Design Principles

Prinsip utama desain:

1. Mobile-first design.
2. Mudah digunakan dengan touchscreen.
3. Informasi penting mudah ditemukan.
4. UI tidak menghalangi gameplay.
5. Navigasi sederhana dan konsisten.
6. Bahasa Indonesia sebagai bahasa default.
7. Ukuran tombol sesuai layar Android.
8. Mengutamakan readability.
9. Menghindari terlalu banyak informasi dalam satu layar.
10. Mendukung berbagai resolusi perangkat.

---

# 3. Visual Design

## 3.1 UI Style

Konsep visual menggunakan:

**Modern Survival UI**

Karakteristik:
- Minimalis.
- Dark interface.
- Semi-transparent panels.
- Clean layout.
- Rounded corners secukupnya.
- Clear iconography.
- High contrast.
- Subtle animations.

UI harus terlihat modern tetapi tetap sesuai dengan suasana zombie apocalypse.

## 3.2 Color Palette

| Color | Hex | Usage |
|---|---|---|
| Background | #171A1C | Background utama |
| Panel | #252A2D | Panel UI |
| Secondary Panel | #30373A | Panel sekunder |
| Primary | #78966B | Tombol utama |
| Secondary | #8C9AA0 | Informasi sekunder |
| Text Primary | #F2F2F0 | Teks utama |
| Text Secondary | #AEB5B5 | Teks sekunder |
| Danger | #C65B52 | Health dan bahaya |
| Warning | #D6A64D | Peringatan |
| Success | #75A879 | Status berhasil |
| Water | #65A9C7 | Thirst |
| Stamina | #D6BD65 | Stamina |

Warna dapat disesuaikan selama pengembangan.

## 3.3 Typography

Gunakan font yang:
- Mudah dibaca pada layar kecil.
- Mendukung karakter Bahasa Indonesia.
- Memiliki variasi Regular, Medium, dan Bold.
- Tidak terlalu dekoratif.

Hierarki teks:

| Element | Style |
|---|---|
| Screen Title | Bold |
| Section Title | Semi Bold |
| Button | Medium |
| Body Text | Regular |
| Description | Regular |
| Status Value | Bold |
| Warning | Semi Bold |

## 3.4 Iconography

Ikon harus:
- Mudah dikenali.
- Memiliki gaya konsisten.
- Tidak terlalu detail.
- Tetap terbaca pada ukuran kecil.
- Menggunakan simbol yang familiar.

Contoh:
- Health: Heart.
- Stamina: Lightning.
- Hunger: Food.
- Thirst: Water Drop.
- Inventory: Backpack.
- Crafting: Hammer.
- Building: House.
- Map: Location.
- Survivor: People.
- Settings: Gear.

---

# 4. Screen Resolution & Layout

## 4.1 Orientation

Game menggunakan orientasi landscape.

Alasan:
- Area pandang horizontal lebih luas.
- Cocok untuk gameplay side-scrolling.
- Memberikan ruang untuk kontrol kiri dan kanan.
- Memudahkan penempatan HUD.

## 4.2 Responsive Layout

UI harus menyesuaikan:
- Resolusi layar.
- Aspect ratio.
- Safe area.
- Ukuran touchscreen.
- Posisi elemen gameplay.

## 4.3 Safe Area

Elemen penting tidak boleh berada terlalu dekat dengan tepi layar.

Perhatikan:
- Status bar perangkat.
- Navigation area.
- Rounded screen corners.
- Display cutouts.

Game harus tetap dapat digunakan pada perangkat dengan rasio layar berbeda.

---

# 5. Main Menu

## 5.1 Main Menu Layout

Main Menu merupakan layar pertama setelah game dibuka.

Elemen:

```text
MAIN MENU
│
├── Background
│   ├── Abandoned Environment
│   ├── Atmospheric Effects
│   └── Game Logo
│
├── Menu Buttons
│   ├── Lanjutkan
│   ├── Permainan Baru
│   ├── Muat Permainan
│   ├── Pengaturan
│   └── Keluar
│
└── Footer
    ├── Version
    └── Copyright
````

### 5.2 Main Menu Functions

| Button         | Function                  |
| -------------- | ------------------------- |
| Lanjutkan      | Melanjutkan save terakhir |
| Permainan Baru | Memulai permainan baru    |
| Muat Permainan | Memilih save              |
| Pengaturan     | Membuka settings          |
| Keluar         | Menutup permainan         |

### 5.3 New Game Flow

```text
Permainan Baru
      |
      v
Pilih Lokasi Markas
      |
      v
Lihat Informasi Lokasi
      |
      v
Konfirmasi
      |
      v
Mulai Permainan
```

### 5.4 Location Selection UI

Informasi yang ditampilkan:

* Nama lokasi.

* Gambar lokasi.

* Deskripsi.

* Keunggulan.

* Kekurangan.

* Kondisi awal markas.

* Tingkat ancaman.

* Area pembangunan.

Pemain harus dapat membandingkan lokasi sebelum memulai permainan.

### 6\. In-Game HUD

### 6.1 HUD Overview

HUD menampilkan informasi penting ketika pemain sedang bermain.

HUD harus sederhana dan tidak mengganggu pandangan.

### 6.2 HUD Layout

```text
┌──────────────────────────────────────────────┐
│ [HP] [STAMINA]       [TIME]       [MAP] [MENU]│
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│ [JOYSTICK]                    [ACTION BUTTONS]│
└──────────────────────────────────────────────┘
```

Layout merupakan konsep awal dan dapat disesuaikan melalui pengujian.

### 6.3 HUD Elements

| Element             | Function                  |
| ------------------- | ------------------------- |
| Health Bar          | Menampilkan Health        |
| Stamina Bar         | Menampilkan Stamina       |
| Hunger Indicator    | Menampilkan Hunger        |
| Thirst Indicator    | Menampilkan Thirst        |
| Fatigue Indicator   | Menampilkan Fatigue       |
| Infection Indicator | Menampilkan Infection     |
| Time Display        | Menampilkan waktu         |
| Weather Indicator   | Menampilkan cuaca         |
| Mini Map            | Menampilkan area sekitar  |
| Interaction Prompt  | Menampilkan interaksi     |
| Weapon Information  | Menampilkan senjata aktif |

### 6.4 Survival Status

Indikator survival harus memberikan informasi secara jelas.

| Status    | Visual Feedback    |
| --------- | ------------------ |
| Health    | Bar kesehatan      |
| Stamina   | Bar stamina        |
| Hunger    | Ikon dan indikator |
| Thirst    | Ikon dan indikator |
| Fatigue   | Ikon dan indikator |
| Infection | Ikon dan indikator |

Indikator tambahan dapat disembunyikan ketika kondisinya normal untuk mengurangi kepadatan HUD.

### 6.5 Warning Notifications

Peringatan ditampilkan ketika:

* Health rendah.

* Stamina hampir habis.

* Hunger tinggi.

* Thirst tinggi.

* Infection meningkat.

* Inventory penuh.

* Zombie mendekat.

* Markas diserang.

Peringatan tidak boleh muncul terlalu sering.

### 7\. Mobile Controls

### 7.1 Control Layout

Kontrol menggunakan touchscreen.

```text
┌──────────────────────────────────────────────┐
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│                                              │
│ [JOYSTICK]                  [ATTACK] [JUMP]  │
│                             [AIM]    [DODGE]  │
│                             [RELOAD] [CROUCH]│
└──────────────────────────────────────────────┘
```

### 7.2 Movement Controls

| Control          | Function                   |
| ---------------- | -------------------------- |
| Virtual Joystick | Bergerak ke kiri dan kanan |
| Jump             | Melompat                   |
| Dodge            | Menghindari serangan       |
| Crouch           | Merunduk                   |

### 7.3 Combat Controls

| Control      | Function            |
| ------------ | ------------------- |
| Attack       | Serangan melee      |
| Heavy Attack | Serangan berat      |
| Aim          | Mengarahkan senjata |
| Shoot        | Menembak            |
| Reload       | Mengisi amunisi     |
| Block        | Menahan serangan    |

Tombol harus menyesuaikan senjata yang sedang digunakan.

### 7.4 Interaction Controls

Tombol Interact muncul ketika karakter berada dekat objek yang dapat digunakan.

Contoh:

* Membuka pintu.

* Mengambil item.

* Membuka container.

* Menggunakan fasilitas.

* Berbicara dengan survivor.

* Mengaktifkan objek.

### 7.5 Control Customization

Pemain dapat mengatur:

* Ukuran tombol.

* Posisi tombol.

* Transparansi tombol.

* Sensitivitas joystick.

* Posisi layout.

Customization dapat ditambahkan setelah kontrol dasar stabil.

### 8\. Inventory UI

### 8.1 Inventory Layout

Inventory menampilkan seluruh item yang dibawa karakter.

```text
┌──────────────────────────────────────────────┐
│ INVENTORI                         [X]         │
├──────────────────────────────────────────────┤
│ [SEMUA] [SENJATA] [MAKANAN] [MEDIS] [LAINNYA]│
│                                              │
│ [ITEM] [ITEM] [ITEM] [ITEM] [ITEM]           │
│ [ITEM] [ITEM] [ITEM] [ITEM] [ITEM]           │
│ [ITEM] [ITEM] [ITEM] [ITEM] [ITEM]           │
│                                              │
├──────────────────────────────────────────────┤
│ Kapasitas: 25 / 40 kg                        │
│                                              │
│ Item Terpilih                                │
│ Nama Item                                    │
│ Deskripsi                                    │
│                                              │
│ [GUNAKAN] [PASANG] [BUANG]                   │
└──────────────────────────────────────────────┘
```

### 8.2 Inventory Information

Menampilkan:

* Item icon.

* Item name.

* Quantity.

* Weight.

* Durability.

* Rarity.

* Description.

### 8.3 Inventory Actions

* Gunakan.

* Pasang.

* Lepas.

* Pindahkan.

* Bagi.

* Gabungkan.

* Buang.

* Periksa.

### 8.4 Inventory UX

* Item dapat dipilih melalui touchscreen.

* Item terpilih memiliki highlight.

* Informasi item muncul pada panel detail.

* Item yang tidak dapat digunakan memiliki indikator.

* Inventory penuh harus memberikan peringatan.

### 9\. Equipment UI

Equipment UI menampilkan perlengkapan yang sedang digunakan.

### 9.1 Equipment Layout

```text
┌──────────────────────────────────────────────┐
│ PERLENGKAPAN                      [X]         │
├──────────────────────────────────────────────┤
│                                              │
│              [CHARACTER]                     │
│                                              │
│ [HEAD]                 [MAIN HAND]           │
│ [BODY]                 [OFF HAND]            │
│ [HANDS]                                      │
│ [LEGS]                                       │
│ [FEET]                                       │
│ [BACKPACK]                                   │
│                                              │
├──────────────────────────────────────────────┤
│ Statistik Perlengkapan                       │
│ Pertahanan: 25                               │
│ Berat: 12 kg                                 │
└──────────────────────────────────────────────┘
```

### 9.2 Equipment Information

* Equipment slot.

* Item name.

* Defense.

* Weight.

* Durability.

* Special effects.

### 10\. Crafting UI

### 10.1 Crafting Layout

```text
┌──────────────────────────────────────────────┐
│ CRAFTING                          [X]        │
├──────────────────────────────────────────────┤
│ [SEMUA] [SENJATA] [MEDIS] [BANGUNAN]         │
│                                              │
│ [RECIPE 1]                                   │
│ [RECIPE 2]                                   │
│ [RECIPE 3]                                   │
│                                              │
├──────────────────────────────────────────────┤
│ Item: Wooden Spear                           │
│                                              │
│ Material:                                    │
│ Kayu        5 / 5                             │
│ Batu        2 / 3                             │
│                                              │
│ Waktu: 10 detik                              │
│                                              │
│             [BUAT]                           │
└──────────────────────────────────────────────┘
```

### 10.2 Crafting Information

Menampilkan:

* Nama recipe.

* Icon item.

* Deskripsi.

* Material requirements.

* Crafting time.

* Required facility.

* Required skill.

* Output quantity.

### 10.3 Crafting UX

* Recipe yang belum terbuka memiliki indikator.

* Material yang kurang ditandai.

* Tombol Craft hanya aktif ketika persyaratan terpenuhi.

* Progress crafting ditampilkan dengan jelas.

* Hasil crafting masuk ke inventory atau output storage.

### 11\. Building UI

### 11.1 Building Menu

Menu pembangunan dibagi menjadi kategori:

* Fondasi.

* Dinding.

* Pintu.

* Lantai.

* Atap.

* Pertahanan.

* Penyimpanan.

* Produksi.

* Utilitas.

* Furnitur.

### 11.2 Building Placement UI

Ketika pemain memilih bangunan:

* Building preview muncul.

* Pemain mengatur posisi.

* Pemain dapat memutar bangunan.

* Sistem memvalidasi posisi.

* Pemain mengonfirmasi pembangunan.

### 11.3 Placement Feedback

| Condition              | Feedback      |
| ---------------------- | ------------- |
| Valid Position         | Preview hijau |
| Invalid Position       | Preview merah |
| Insufficient Materials | Warning       |
| Outside Build Area     | Invalid       |
| Collision Detected     | Invalid       |

### 11.4 Building Actions

Ketika memilih struktur yang sudah dibangun:

* Informasi struktur.

* Health.

* Durability.

* Repair.

* Upgrade.

* Move jika diizinkan.

* Destroy.

### 12\. World Map UI

### 12.1 Map Layout

World Map menampilkan lokasi yang telah ditemukan.

Informasi:

* Main Base.

* Exploration Locations.

* Discovered Locations.

* Locked Locations.

* Current Location.

* Travel Information.

### 12.2 Location Information

Ketika memilih lokasi, tampilkan:

* Nama.

* Deskripsi.

* Ancaman.

* Resource potensial.

* Jenis zombie.

* Status eksplorasi.

* Biaya perjalanan jika tersedia.

### 12.3 Map Actions

* Pilih lokasi.

* Lihat informasi.

* Tandai lokasi.

* Mulai perjalanan.

* Kembali ke markas.

### 13\. Survivor Management UI

### 13.1 Survivor Overview

Menu Survivor menampilkan seluruh survivor yang telah direkrut.

Informasi:

* Nama.

* Kondisi.

* Health.

* Hunger.

* Thirst.

* Fatigue.

* Skill.

* Job.

* Equipment.

### 13.2 Survivor Management Layout

```text
┌──────────────────────────────────────────────┐
│ SURVIVOR                         [X]         │
├──────────────────────────────────────────────┤
│ [SURVIVOR 1]                                 │
│ Nama: Alex                                   │
│ Pekerjaan: Guard                             │
│ Health: 100                                  │
│ Kondisi: Sehat                               │
│                                              │
│ [SURVIVOR 2]                                 │
│ Nama: Maria                                  │
│ Pekerjaan: Medic                             │
│ Health: 85                                   │
│ Kondisi: Terluka                             │
├──────────────────────────────────────────────┤
│ [DETAIL] [TUGASKAN] [EQUIPMENT]              │
└──────────────────────────────────────────────┘
```

Nama pada contoh hanya placeholder.

### 13.3 Job Assignment UI

Pemain dapat memilih pekerjaan survivor:

* Guard.

* Farmer.

* Crafter.

* Medic.

* Scavenger.

* Repairman.

UI harus menampilkan:

* Skill yang relevan.

* Efektivitas pekerjaan.

* Kebutuhan fasilitas.

* Status pekerjaan.

### 14\. Base Management UI

Base Management menampilkan kondisi markas.

### 14.1 Base Overview

Informasi:

* Jumlah survivor.

* Food.

* Water.

* Wood.

* Stone.

* Metal.

* Fuel.

* Components.

* Building Status.

* Defense Status.

### 14.2 Facility Management

Pemain dapat:

* Melihat fasilitas.

* Melihat kapasitas.

* Mengelola produksi.

* Menugaskan survivor.

* Mengatur prioritas produksi.

* Melakukan upgrade.

### 14.3 Base Alerts

Peringatan:

* Persediaan makanan rendah.

* Persediaan air rendah.

* Survivor sakit.

* Bangunan rusak.

* Zombie mendekati markas.

* Markas sedang diserang.

### 15\. Pause Menu

### 15.1 Pause Layout

```text
┌──────────────────────────────────────────────┐
│                 JEDA                         │
│                                              │
│              [LANJUTKAN]                     │
│              [INVENTORI]                     │
│              [PETA]                          │
│              [PENGATURAN]                    │
│              [SIMPAN PERMAINAN]              │
│              [KELUAR KE MENU]                │
│                                              │
└──────────────────────────────────────────────┘
```

### 15.2 Pause Functions

| Button           | Function             |
| ---------------- | -------------------- |
| Lanjutkan        | Kembali bermain      |
| Inventori        | Membuka inventory    |
| Peta             | Membuka world map    |
| Pengaturan       | Membuka settings     |
| Simpan Permainan | Menyimpan game       |
| Keluar ke Menu   | Kembali ke main menu |

Game harus menggunakan sistem pause yang konsisten untuk semua menu.

### 16\. Settings UI

### 16.1 Settings Categories

| Category      | Options                       |
| ------------- | ----------------------------- |
| Graphics      | Quality, Resolution Scale     |
| Audio         | Master, Music, SFX            |
| Controls      | Button Layout, Joystick       |
| Gameplay      | Difficulty, Damage Indicators |
| Language      | Bahasa Indonesia, English     |
| Accessibility | Text Size, UI Scale           |

### 16.2 Graphics Settings

Pengaturan grafis:

* Low.

* Medium.

* High.

Parameter tambahan jika diperlukan:

* Shadow Quality.

* Effects Quality.

* Render Scale.

* Anti-Aliasing.

Pengaturan harus mempertimbangkan kemampuan perangkat.

### 16.3 Audio Settings

Pemain dapat mengatur:

* Master Volume.

* Music Volume.

* SFX Volume.

* Ambient Volume.

### 16.4 Language Settings

Bahasa default:

\- Bahasa Indonesia.

Bahasa tambahan:

\- English.

Semua teks UI harus menggunakan sistem localization, bukan teks yang ditulis langsung di banyak script.

### 17\. Notification System

Notifikasi digunakan untuk memberikan informasi penting.

### 17.1 Notification Types

| Type           | Example                      |
| -------------- | ---------------------------- |
| Information    | Item berhasil diambil        |
| Warning        | Inventory hampir penuh       |
| Danger         | Zombie mendekat              |
| Success        | Crafting selesai             |
| Base Alert     | Markas diserang              |
| Survivor Alert | Survivor membutuhkan bantuan |

### 17.2 Notification Rules

* Notifikasi harus singkat.

* Tidak boleh menutupi kontrol.

* Notifikasi memiliki durasi tampil.

* Notifikasi penting dapat bertahan lebih lama.

* Notifikasi serupa tidak boleh muncul berulang tanpa batas.

### 18\. Interaction System

### 18.1 Interaction Targets

Pemain dapat berinteraksi dengan:

* Doors.

* Containers.

* Loot Items.

* Crafting Facilities.

* Storage.

* NPC Survivors.

* Vehicles.

* Building Structures.

* Resource Nodes.

### 18.2 Interaction Flow

```text
Player Near Object
       |
       v
Check Interaction Range
       |
       v
Display Interaction Prompt
       |
       v
Player Presses Interact
       |
       v
Execute Interaction
       |
       v
Update UI
```

### 18.3 Interaction UX

* Prompt hanya muncul ketika objek dapat digunakan.

* Nama objek ditampilkan.

* Tombol interaksi harus mudah dijangkau.

* Interaksi yang membutuhkan waktu menampilkan progress.

* Interaksi yang tidak valid memberikan alasan singkat.

### 19\. Accessibility

Fitur accessibility yang direncanakan:

* Pengaturan ukuran UI.

* Pengaturan transparansi tombol.

* Pengaturan ukuran teks.

* Pengaturan volume terpisah.

* Indikator visual untuk informasi audio penting.

* Kontras warna yang cukup.

* Tidak mengandalkan warna sebagai satu-satunya indikator.

Fitur tambahan dapat dikembangkan berdasarkan kebutuhan pengujian.

### 20\. UX Performance

UI harus tetap responsif pada perangkat Android.

Aturan:

* Hindari animasi UI berlebihan.

* Hindari membuka terlalu banyak panel sekaligus.

* Gunakan icon texture yang dioptimalkan.

* Gunakan virtualized list untuk daftar panjang jika diperlukan.

* Hindari refresh seluruh UI setiap frame.

* Update hanya elemen yang berubah.

* Gunakan texture atlas jika sesuai.

* Batasi penggunaan efek transparansi yang mahal.

### 21\. Technical Architecture

Implementasi UI menggunakan Godot 4.x.

### 21.1 Suggested Folder Structure

```text
UI/
├── MainMenu/
│   ├── MainMenu.tscn
│   └── MainMenu.gd
├── HUD/
│   ├── HUD.tscn
│   └── HUD.gd
├── Inventory/
│   ├── InventoryUI.tscn
│   └── InventoryUI.gd
├── Equipment/
│   ├── EquipmentUI.tscn
│   └── EquipmentUI.gd
├── Crafting/
│   ├── CraftingUI.tscn
│   └── CraftingUI.gd
├── Building/
│   ├── BuildingUI.tscn
│   └── BuildingUI.gd
├── WorldMap/
│   ├── WorldMapUI.tscn
│   └── WorldMapUI.gd
├── Survivors/
│   ├── SurvivorUI.tscn
│   └── SurvivorUI.gd
├── BaseManagement/
│   ├── BaseManagementUI.tscn
│   └── BaseManagementUI.gd
├── Settings/
│   ├── SettingsUI.tscn
│   └── SettingsUI.gd
└── Components/
    ├── ButtonComponent.tscn
    ├── ItemSlot.tscn
    ├── ProgressBar.tscn
    ├── Notification.tscn
    └── InteractionPrompt.tscn
```

### 21.2 UI Architecture Rules

* Setiap layar memiliki scene tersendiri.

* UI tidak boleh mengelola gameplay logic secara langsung.

* UI membaca data dari sistem gameplay.

* Perubahan UI harus memperbarui state yang sesuai.

* Gunakan signal untuk komunikasi antar-komponen.

* Hindari ketergantungan langsung antar-scene yang tidak diperlukan.

* Gunakan reusable components.

* Semua teks harus mendukung localization.

### 21.3 Suggested Autoload Managers

Manager yang dapat digunakan:

| Manager             | Responsibility             |
| ------------------- | -------------------------- |
| UIManager           | Mengatur panel dan layar   |
| AudioManager        | Mengatur audio             |
| LocalizationManager | Mengatur bahasa            |
| SaveManager         | Mengelola penyimpanan      |
| GameManager         | Mengelola status permainan |

Autoload hanya digunakan jika memang dibutuhkan. Hindari membuat terlalu banyak singleton.

### 22\. Development Priority

| Phase | Feature                | Priority |
| ----- | ---------------------- | -------- |
| 1     | Main Menu              | P0       |
| 2     | Basic HUD              | P0       |
| 3     | Mobile Controls        | P0       |
| 4     | Interaction Prompt     | P0       |
| 5     | Pause Menu             | P0       |
| 6     | Inventory UI           | P0       |
| 7     | Health & Stamina UI    | P0       |
| 8     | Notification System    | P1       |
| 9     | Equipment UI           | P1       |
| 10    | Crafting UI            | P1       |
| 11    | Building UI            | P1       |
| 12    | World Map UI           | P1       |
| 13    | Survivor Management UI | P2       |
| 14    | Base Management UI     | P2       |
| 15    | Settings UI            | P1       |
| 16    | Localization           | P1       |
| 17    | Accessibility          | P2       |
| 18    | UI Customization       | P2       |

### 23\. MVP UI Scope

UI minimum untuk MVP:

* Main Menu.

* New Game.

* HUD.

* Health Bar.

* Stamina Bar.

* Virtual Joystick.

* Attack Button.

* Jump Button.

* Dodge Button.

* Interact Button.

* Inventory.

* Loot UI.

* Pause Menu.

* Basic Settings.

Fitur lain dapat ditambahkan setelah gameplay dasar stabil.

### 24\. Testing Checklist

### Main Menu

* Main Menu tampil dengan benar.

* Tombol berfungsi.

* New Game dapat dimulai.

* Load Game bekerja.

* Settings dapat dibuka.

### HUD

* Health tampil dengan benar.

* Stamina tampil dengan benar.

* Status survival diperbarui.

* Waktu tampil dengan benar.

* Warning muncul sesuai kondisi.

### Mobile Controls

* Joystick bekerja.

* Attack bekerja.

* Jump bekerja.

* Dodge bekerja.

* Interact bekerja.

* Input bersamaan berjalan normal.

### Inventory

* Item ditampilkan dengan benar.

* Item dapat dipilih.

* Item dapat digunakan.

* Item dapat dipindahkan.

* Kapasitas diperbarui.

* Inventory penuh memberikan peringatan.

### Crafting

* Recipe tampil.

* Material diperiksa.

* Crafting dapat dimulai.

* Progress tampil.

* Hasil crafting masuk ke inventory.

### Building

* Building menu tampil.

* Preview muncul.

* Posisi dapat diubah.

* Rotasi bekerja.

* Validasi placement bekerja.

### Responsive UI

* UI tidak terpotong.

* UI sesuai landscape.

* Safe area diperhitungkan.

* Tombol nyaman digunakan.

* Teks dapat dibaca pada layar kecil.

### Localization

* Bahasa Indonesia menjadi default.

* Tidak ada teks UI yang belum diterjemahkan.

* Pergantian bahasa bekerja.

* Teks tidak terpotong setelah pergantian bahasa.

### 25\. Definition of Done

Sistem UI/UX dianggap selesai untuk MVP apabila:

* Main Menu berfungsi.

* HUD menampilkan informasi utama.

* Kontrol touchscreen bekerja.

* Inventory dapat digunakan.

* Loot UI berfungsi.

* Interaksi objek memiliki prompt.

* Pause Menu berfungsi.

* UI responsif terhadap berbagai ukuran layar.

* Bahasa Indonesia menjadi default.

* Tidak terdapat bug UI yang mengganggu gameplay.

### 26\. Development Rules

* Prioritaskan HUD dan kontrol sebelum menu kompleks.

* Gunakan desain mobile-first.

* Pertahankan konsistensi visual.

* Pisahkan UI dan gameplay logic.

* Gunakan reusable components.

* Hindari terlalu banyak informasi dalam satu layar.

* Semua tombol harus memiliki feedback.

* Semua teks harus mendukung localization.

* Uji UI pada perangkat Android nyata.

* Jangan menambahkan animasi yang mengganggu responsivitas.

### 27\. Current Status

| System             | Status      |
| ------------------ | ----------- |
| UI Concept         | Planned     |
| Main Menu          | Not Started |
| HUD                | Not Started |
| Mobile Controls    | Not Started |
| Inventory UI       | Not Started |
| Equipment UI       | Not Started |
| Crafting UI        | Not Started |
| Building UI        | Not Started |
| World Map UI       | Not Started |
| Survivor UI        | Not Started |
| Base Management UI | Not Started |
| Settings           | Not Started |
| Localization       | Not Started |
| Responsive Layout  | Not Started |

Overall Status: Planning