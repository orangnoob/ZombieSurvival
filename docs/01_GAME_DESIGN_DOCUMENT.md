### Game Design Document (GDD) v1.0

### Zombie Survival 3D — Android

Dokumen ini menjadi acuan utama pengembangan game menggunakan Godot 4.x dan GDScript.

Tujuan pengembangan adalah membuat game survival zombie 3D side-scrolling dengan eksplorasi, pertarungan manual, pembangunan markas, dan pengelolaan survivor.

Status: Draft spesifikasi awal.

### 1\. Game Overview

| Elemen             | Spesifikasi               |
| ------------------ | ------------------------- |
| Nama proyek        | Zombie Survival 3D        |
| Platform           | Android                   |
| Engine             | Godot 4.x                 |
| Bahasa pemrograman | GDScript                  |
| Genre              | Action, Survival, Sandbox |
| Perspektif         | Full 3D Side Scrolling    |
| Visual             | Stylized 3D               |
| Mode               | Single Player Offline     |
| Internet           | Tidak diperlukan          |
| Orientasi          | Landscape                 |
| Target FPS         | 60 FPS, fallback 30 FPS   |

### Core concept

Pemain harus bertahan hidup di dunia yang dikuasai zombie. Pemain memiliki satu markas utama yang dipilih pada awal permainan.

Untuk bertahan hidup, pemain harus:

* Mencari makanan, air, obat, dan material.

* Melawan atau menghindari zombie.

* Menjelajahi berbagai lokasi.

* Membuat senjata dan perlengkapan.

* Membangun pertahanan markas.

* Merekrut survivor.

* Mengelola sumber daya dan kebutuhan kelompok.

* Bertahan dari serangan zombie.

### 2\. Core Gameplay Loop

```mermaid

flowchart TD
    A["Persiapan di Markas"] --> B["Memilih Lokasi Eksplorasi"]
    B --> C["Berangkat"]
    C --> D["Exploration"]
    D --> E["Combat / Stealth"]
    E --> F["Looting Resources"]
    F --> G{"Kembali atau Lanjut?"}
    G -->|Lanjut| D
    G -->|Kembali| H["Kembali ke Markas"]
    H --> I["Storage dan Inventory"]
    I --> J["Crafting dan Building"]
    J --> K["Mengelola Survivor"]
    K --> L["Base Defense"]
    L --> A
```

### 3\. Character System

Pemain menggunakan satu karakter utama.

### Atribut karakter

| Atribut   | Fungsi            |
| --------- | ----------------- |
| Health    | Kondisi kesehatan |
| Stamina   | Aktivitas fisik   |
| Hunger    | Kebutuhan makanan |
| Thirst    | Kebutuhan air     |
| Fatigue   | Tingkat kelelahan |
| Infection | Risiko infeksi    |

### Movement

* Idle

* Walk

* Run

* Jump

* Crouch

* Dodge

* Climb (opsional)

* Interact

### Equipment

* Head

* Body

* Backpack

* Primary Weapon

* Secondary Weapon

* Melee Weapon

* Consumable

### 4\. Camera & Control System

### Kamera

* Kamera mengikuti karakter.

* Sudut pandang utama dari samping.

* Sedikit rotasi untuk memperlihatkan kedalaman lingkungan.

* Pergerakan kamera halus.

* Kamera tidak berputar bebas 360 derajat.

### Kontrol Android

| Kontrol          | Fungsi            |
| ---------------- | ----------------- |
| Virtual Joystick | Bergerak          |
| Attack           | Serangan          |
| Aim              | Membidik          |
| Jump             | Melompat          |
| Dodge            | Menghindar        |
| Reload           | Mengisi peluru    |
| Interact         | Interaksi         |
| Inventory        | Membuka inventory |

### 5\. Combat System

Combat menggunakan kontrol manual.

Melee

* Light Attack.

* Heavy Attack.

* Combo.

* Block.

* Dodge.

* Knockback.

Ranged

* Manual Aim.

* Shooting.

* Reload.

* Recoil.

* Ammunition.

* Weapon Durability.

Combat mechanics

* Hitbox dan damage detection.

* Critical hit.

* Stagger.

* Knockback.

* Zombie attack animation.

* Serangan dari beberapa zombie.

### 6\. Zombie System

Zombie memiliki variasi kemampuan dan tingkat ancaman.

| Tipe     | Kemampuan               | Ancaman       |
| -------- | ----------------------- | ------------- |
| Walker   | Berjalan lambat         | Rendah        |
| Runner   | Mengejar dengan cepat   | Tinggi        |
| Crawler  | Menyerang dari bawah    | Sedang        |
| Tank     | HP dan damage tinggi    | Sangat tinggi |
| Screamer | Memanggil zombie lain   | Tinggi        |
| Spitter  | Serangan jarak jauh     | Tinggi        |
| Armored  | Pertahanan tubuh tinggi | Tinggi        |
| Mutant   | Kemampuan khusus        | Sangat tinggi |

### Zombie AI

Setiap zombie memiliki state:

```text
IDLE
  ↓
PATROL
  ↓
DETECT PLAYER
  ↓
CHASE
  ↓
ATTACK
  ↓
RECOVER
```

Kemampuan tambahan:

* Mendeteksi suara tembakan.

* Mendeteksi pergerakan pemain.

* Mengejar pemain.

* Menyerang barricade.

* Berkelompok dalam zombie horde.

* Kehilangan target jika pemain berhasil bersembunyi.

### 7\. World & Exploration

Dunia dibagi menjadi beberapa map terpisah.

### Daftar lokasi

| Lokasi           | Resource utama       | Bahaya        |
| ---------------- | -------------------- | ------------- |
| Town             | Barang kebutuhan     | Tinggi        |
| Supermarket      | Makanan              | Tinggi        |
| Hospital         | Obat-obatan          | Tinggi        |
| Forest           | Kayu dan tanaman     | Sedang        |
| Farm             | Makanan dan benih    | Sedang        |
| Gas Station      | Bahan bakar          | Tinggi        |
| Warehouse        | Material             | Tinggi        |
| Military Base    | Perlengkapan militer | Sangat tinggi |
| Residential Area | Peralatan rumah      | Sedang        |
| Industrial Area  | Material industri    | Sangat tinggi |

Setiap map memiliki:

* Loot yang berbeda.

* Jumlah zombie berbeda.

* Bangunan yang bisa dijelajahi.

* Area tersembunyi.

* Tempat berbahaya.

* Potensi menemukan survivor.

### 8\. Base System

Pemain memilih satu lokasi markas sebelum memulai permainan.

### Pilihan markas awal

| Base             | Keunggulan               | Kekurangan                    |
| ---------------- | ------------------------ | ----------------------------- |
| Suburban House   | Seimbang                 | Ruang terbatas                |
| Forest Cabin     | Kayu mudah diperoleh     | Jauh dari kota                |
| Farmhouse        | Potensi produksi makanan | Area terbuka                  |
| Gas Station      | Bahan bakar              | Pertahanan lemah              |
| Warehouse        | Ruang luas               | Banyak ancaman                |
| Military Outpost | Pertahanan kuat          | Resource awal sulit diperoleh |

### Base facilities

Living

* Bed.

* Sleeping Area.

* Storage.

Production

* Workshop.

* Furnace.

* Farm.

* Water Collector.

Defense

* Wooden Wall.

* Metal Wall.

* Gate.

* Watchtower.

* Spike Trap.

* Electric Trap.

Utility

* Generator.

* Medical Station.

* Radio Station.

### 9\. Grid Building System

Sistem pembangunan menggunakan grid 3D.

Mekanisme:

* Pemain membuka Build Mode.

* Memilih bangunan.

* Preview bangunan muncul.

* Bangunan mengikuti posisi grid.

* Sistem memeriksa tabrakan dan ketersediaan area.

* Pemain mengonfirmasi pembangunan.

* Material dikurangi.

### Building progression

| Level  | Material          | Contoh                |
| ------ | ----------------- | --------------------- |
| Tier 1 | Kayu              | Wooden Wall           |
| Tier 2 | Batu dan kayu     | Reinforced Wall       |
| Tier 3 | Metal             | Metal Wall            |
| Tier 4 | Advanced Material | Reinforced Metal Wall |

Bangunan dapat mengalami kerusakan dan membutuhkan perbaikan.

### 10\. Inventory & Loot System

Inventory menggunakan sistem slot.

Kategori item:

| Kategori      | Contoh                    |
| ------------- | ------------------------- |
| Food          | Canned Food, Meat         |
| Drink         | Water, Juice              |
| Medical       | Bandage, Medkit           |
| Material      | Wood, Stone, Metal        |
| Weapon        | Axe, Pistol, Rifle        |
| Ammunition    | Pistol Ammo, Rifle Ammo   |
| Tool          | Hammer, Wrench            |
| Miscellaneous | Battery, Fuel, Components |

### Item rarity

* Common

* Uncommon

* Rare

* Epic

* Legendary

Rarity tidak harus menentukan kekuatan semua item. Material dasar dan kebutuhan sehari-hari sebaiknya tetap bisa ditemukan secara konsisten.

### 11\. Crafting System

Pemain bisa membuat berbagai perlengkapan.

Contoh resep:

| Item            | Material         |
| --------------- | ---------------- |
| Wooden Wall     | Wood             |
| Wooden Door     | Wood, Metal      |
| Bandage         | Cloth            |
| Wooden Spear    | Wood, Stone      |
| Storage Box     | Wood             |
| Campfire        | Wood, Stone      |
| Water Collector | Wood, Components |
| Basic Trap      | Wood, Metal      |

Crafting tingkat lanjut membutuhkan Workshop.

### 12\. NPC Survivor System

NPC merupakan bagian penting dari perkembangan markas.

### Recruitment

Survivor dapat ditemukan melalui:

* Eksplorasi bangunan.

* Misi penyelamatan.

* Random encounters.

* Radio distress signals.

### Survivor attributes

| Atribut    | Fungsi                     |
| ---------- | -------------------------- |
| Health     | Kondisi fisik              |
| Hunger     | Kebutuhan makanan          |
| Thirst     | Kebutuhan air              |
| Combat     | Kemampuan bertarung        |
| Crafting   | Kemampuan produksi         |
| Farming    | Kemampuan pertanian        |
| Medical    | Kemampuan medis            |
| Scavenging | Kemampuan mencari resource |

### Survivor jobs

* Guard.

* Farmer.

* Crafter.

* Medic.

* Scavenger.

* Repairman.

Survivor memiliki kebutuhan hidup sehingga pemain harus mengelola makanan, air, dan kapasitas tempat tinggal.

### 13\. Survival & Death System

### Survival

Pemain harus mengelola:

* Health.

* Hunger.

* Thirst.

* Stamina.

* Fatigue.

* Infection.

Jika kebutuhan tidak terpenuhi, performa karakter menurun.

### Death

Ketika pemain mati:

* Pemain kembali ke markas.

* Sebagian item yang dibawa hilang.

* Sebagian item dapat tertinggal di lokasi kematian.

* Base tidak ikut hilang.

* Survivor tetap menjalankan aktivitasnya.

Sistem ini menghindari permadeath, tetapi tetap memberikan konsekuensi atas kesalahan pemain.

### 14\. Time & Event System

Sistem waktu terdiri dari siang dan malam.

| Waktu | Kondisi                 |
| ----- | ----------------------- |
| Pagi  | Eksplorasi relatif aman |
| Siang | Aktivitas utama         |
| Sore  | Persiapan kembali       |
| Malam | Zombie lebih berbahaya  |

Event tambahan:

* Zombie Horde.

* Supply Drop.

* Survivor Distress Signal.

* Resource Discovery.

* Base Attack.

* Special Zombie Encounter.

### 15\. Progression System

Perkembangan pemain tidak hanya melalui level, tetapi juga perlengkapan dan markas.

### Player progression

* Character Level.

* Skill Points.

* Combat Skills.

* Survival Skills.

* Crafting Skills.

* Scavenging Skills.

### Base progression

* Upgrade fasilitas.

* Membuka resep crafting.

* Menambah kapasitas penyimpanan.

* Menambah jumlah survivor.

* Memperkuat pertahanan.

### 16\. UI/UX Design

Desain UI menggunakan gaya Minimalist Survival HUD dengan visual stylized.

Menu utama:

* New Game.

* Continue.

* Load Game.

* Settings.

* Exit.

HUD gameplay:

* Health Bar.

* Stamina Bar.

* Hunger Indicator.

* Thirst Indicator.

* Quick Inventory.

* Weapon Information.

* Minimap (opsional).

* Interaction Prompt.

Menu tambahan:

* Inventory.

* Character.

* Crafting.

* Building.

* Survivor Management.

* Map.

* Settings.

Bahasa default seluruh UI adalah Bahasa Indonesia.

### 17\. Save System

Game sepenuhnya offline.

Data yang perlu disimpan:

* Posisi dan kondisi pemain.

* Inventory.

* Base location.

* Bangunan dan posisi grid.

* Resource.

* Survivor dan pekerjaannya.

* Progression.

* Map exploration.

* World events.

Rekomendasi:

* Autosave ketika kembali ke markas.

* Autosave setelah aktivitas penting.

* Manual Save.

* Multiple Save Slots.

Format penyimpanan menggunakan JSON dengan sistem versioning agar perubahan struktur data tidak merusak save lama.

### 18\. Technical Architecture — Godot

Struktur project yang direkomendasikan:

```text

ZombieSurvival/
├── assets/
│   ├── characters/
│   ├── zombies/
│   ├── weapons/
│   ├── environments/
│   ├── buildings/
│   ├── animations/
│   ├── audio/
│   └── ui/
│
├── scenes/
│   ├── main/
│   ├── player/
│   ├── zombies/
│   ├── npc/
│   ├── maps/
│   ├── base/
│   ├── buildings/
│   ├── items/
│   └── ui/
│
├── scripts/
│   ├── player/
│   ├── combat/
│   ├── zombie_ai/
│   ├── survival/
│   ├── inventory/
│   ├── crafting/
│   ├── building/
│   ├── npc/
│   ├── world/
│   └── managers/
│
├── resources/
│   ├── items/
│   ├── weapons/
│   ├── zombies/
│   ├── buildings/
│   └── recipes/
│
├── data/
│   ├── saves/
│   └── configs/
│
└── addons/
```

### Autoload Managers

| Manager          | Tanggung jawab   |
| ---------------- | ---------------- |
| GameManager      | Status permainan |
| SaveManager      | Penyimpanan      |
| InventoryManager | Inventory        |
| ItemDatabase     | Database item    |
| AudioManager     | Audio            |
| WorldManager     | Waktu dan event  |
| SceneManager     | Pergantian map   |
| EventManager     | Event global     |

Gunakan sistem modular dan Resource Godot untuk mendefinisikan item, senjata, zombie, bangunan, serta resep crafting.

### 19\. Development Roadmap

Roadmap berikut merupakan urutan implementasi yang disarankan, bukan estimasi durasi.

| Versi  | Fokus                  | Prioritas |
| ------ | ---------------------- | --------- |
| 0.1.0  | Character & Camera     | P0        |
| 0.2.0  | Movement & Animation   | P0        |
| 0.3.0  | Zombie AI              | P0        |
| 0.4.0  | Combat System          | P0        |
| 0.5.0  | Inventory & Loot       | P1        |
| 0.6.0  | Survival System        | P1        |
| 0.7.0  | Base Building          | P1        |
| 0.8.0  | Crafting & Resources   | P1        |
| 0.9.0  | NPC Survivor           | P2        |
| 0.10.0 | Multiple Maps          | P2        |
| 0.11.0 | Day/Night & Horde      | P2        |
| 0.12.0 | Save System            | P0        |
| 1.0.0  | Optimization & Release | P0        |

### 20\. Scope MVP (Minimum Viable Product)

Sebelum mengembangkan seluruh fitur, kita harus memiliki versi permainan yang benar-benar bisa dimainkan.

Target MVP:

* 1 karakter pemain.

* 1 map eksplorasi.

* 1 lokasi markas.

* 3 jenis zombie.

* 3 senjata.

* Movement dan combat manual.

* Inventory sederhana.

* Looting.

* Health dan stamina.

* 3 jenis bangunan.

* Sistem save/load.

* Android APK.

MVP belum membutuhkan NPC, banyak map, atau sistem crafting kompleks.

### 21\. Hal yang belum dikunci

Beberapa angka dan aturan gameplay masih perlu ditentukan melalui pengujian:

* Durasi satu hari dalam game.

* Kapasitas inventory.

* Jumlah zombie maksimal per map.

* Kecepatan respawn loot.

* Jumlah survivor maksimal.

* Besarnya penalti kematian.

* Tingkat kelangkaan resource.

* Jarak deteksi zombie.

Angka tersebut sebaiknya tidak ditetapkan sembarangan sebelum prototype tersedia.

### 22\. Langkah pengembangan berikutnya

Saya menyarankan urutan berikut:

* Character Design: Desain karakter utama, animasi, dan atribut.

* Camera & Movement: Implementasi kontrol 3D side-scrolling.

* Environment Design: Membuat map prototype.

* Zombie Design: Model, animasi, dan AI.

* Combat Prototype: Pertarungan melawan zombie.

* Mobile UI: Joystick dan tombol kontrol Android.

Target pertama: Prototype v0.1.0 — Character & Camera.

Fokusnya membuat satu karakter 3D yang bisa bergerak dengan nyaman di Android, memiliki kamera side-scrolling yang tepat, dan animasi dasar.

Catatan desain: GDD ini adalah spesifikasi awal, bukan berarti seluruh fitur sudah harus dibuat sekaligus. Setiap versi harus diuji di perangkat Android sebelum melanjutkan ke sistem yang lebih kompleks.
