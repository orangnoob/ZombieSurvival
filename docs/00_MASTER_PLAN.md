
# Zombie Survival 3D — Master Plan

> Dokumen induk proyek untuk perencanaan, implementasi, pengujian, dan pengembangan game.

| Informasi | Detail |
|---|---|
| Project Name | Zombie Survival 3D |
| Document | Master Plan |
| Document Version | 1.0 |
| Project Version | 0.0.1 (Planning) |
| Platform | Android |
| Game Engine | Godot 4.x |
| Programming Language | GDScript |
| Genre | Action, Survival, Sandbox |
| Perspective | Full 3D Side Scrolling |
| Visual Style | Stylized 3D |
| Game Mode | Single Player Offline |
| Orientation | Landscape |
| Status | Planning |

---

# 1. PROJECT VISION

## 1.1 Game Concept

Zombie Survival 3D adalah game Android bergenre 3D Side-Scrolling Zombie Survival dengan gameplay sandbox.

Pemain harus bertahan hidup di dunia yang mengalami zombie apocalypse dengan cara:

- Mengumpulkan makanan, air, obat-obatan, dan material.
- Menjelajahi berbagai lokasi.
- Melawan dan menghindari zombie.
- Membuat senjata dan perlengkapan.
- Membangun serta memperkuat markas.
- Merekrut survivor.
- Mengelola kebutuhan kelompok.
- Bertahan dari serangan zombie.

Pemain memiliki satu markas utama yang dipilih sebelum memulai permainan.

## 1.2 Core Experience

Pengalaman utama yang ingin diberikan:

1. Survival: Bertahan hidup dengan resource terbatas.
2. Exploration: Menjelajahi dunia dan menemukan barang.
3. Combat: Melawan zombie menggunakan kontrol manual.
4. Building: Membangun markas menggunakan sistem grid.
5. Management: Mengelola survivor dan fasilitas.
6. Progression: Mengembangkan karakter dan markas.
7. Defense: Melindungi markas dari serangan zombie.

## 1.3 Design Philosophy

Prinsip pengembangan:

- Gameplay lebih penting daripada jumlah fitur.
- Semua mekanik harus memiliki fungsi yang jelas.
- Resource harus memiliki nilai dan kegunaan.
- Setiap lokasi memiliki karakteristik berbeda.
- Zombie harus memberikan ancaman nyata.
- Progression harus terasa bertahap.
- UI harus sederhana dan mudah digunakan.
- Performa Android menjadi prioritas.
- Seluruh gameplay utama bisa dimainkan offline.

---

# 2. CORE GAME SPECIFICATIONS

| Category | Specification |
|---|---|
| Platform | Android |
| Engine | Godot 4.x |
| Language | GDScript |
| Renderer | Mobile Renderer |
| Camera | 3D Side Scrolling |
| Movement | 3D Character Movement |
| Combat | Real-time Manual Combat |
| Exploration | Separate Maps |
| World | Survival Sandbox |
| Base | Static Base |
| Base Selection | Available at New Game |
| Building | Grid-based |
| NPC | Recruitable Survivors |
| Difficulty | Survival |
| Death System | Respawn with Item Loss |
| Multiplayer | Not Supported |
| Internet | Not Required |
| Save System | Local Save |
| Default Language | Indonesian |
| Screen Orientation | Landscape |

---

# 3. GAMEPLAY SYSTEMS

Seluruh sistem berikut termasuk dalam rencana pengembangan.

| ID | System | Description | Priority |
|---|---|---|---|
| SYS-001 | Character | Karakter utama | P0 |
| SYS-002 | Camera | Kamera side-scrolling | P0 |
| SYS-003 | Movement | Gerakan karakter | P0 |
| SYS-004 | Animation | Animasi karakter | P0 |
| SYS-005 | Zombie AI | Kecerdasan zombie | P0 |
| SYS-006 | Combat | Sistem pertarungan | P0 |
| SYS-007 | Health | Sistem kesehatan | P0 |
| SYS-008 | Inventory | Penyimpanan item | P0 (basic MVP) |
| SYS-009 | Looting | Pengumpulan barang | P0 (basic MVP) |
| SYS-010 | Survival | Hunger, thirst, stamina | P1 |
| SYS-011 | Weapon | Senjata dan amunisi | P1 |
| SYS-012 | Crafting | Pembuatan item | P1 |
| SYS-013 | Building | Pembangunan markas | P1 |
| SYS-014 | Storage | Penyimpanan resource | P1 |
| SYS-015 | Base Defense | Pertahanan markas | P1 |
| SYS-016 | NPC | Survivor recruitment | P2 |
| SYS-017 | NPC Management | Pengelolaan survivor | P2 |
| SYS-018 | Exploration | Sistem eksplorasi | P2 |
| SYS-019 | Multiple Maps | Berbagai lokasi | P2 |
| SYS-020 | Day/Night | Siklus siang dan malam | P2 |
| SYS-021 | Zombie Horde | Serangan kelompok zombie | P2 |
| SYS-022 | Events | Random world events | P2 |
| SYS-023 | Progression | Level dan skill | P2 |
| SYS-024 | Save/Load | Penyimpanan permainan | P0 (basic MVP) |
| SYS-025 | Audio | Musik dan efek suara | P1 |
| SYS-026 | Settings | Pengaturan permainan | P1 |

Priority:
- P0: Fondasi dan sistem wajib.
- P1: Sistem gameplay utama.
- P2: Pengembangan lanjutan.

---

# 4. PLAYER SYSTEM

## 4.1 Character

- Satu karakter utama.
- Karakter memiliki identitas dan desain tetap.
- Mendukung berbagai senjata dan equipment.
- Memiliki sistem atribut dan progression.

## 4.2 Character Attributes

- Health
- Stamina
- Hunger
- Thirst
- Fatigue
- Infection

## 4.3 Movement

- Idle
- Walk
- Run
- Jump
- Crouch
- Dodge
- Interact

---

# 5. COMBAT SYSTEM

Combat menggunakan kontrol manual.

## Melee Combat

- Light Attack
- Heavy Attack
- Combo Attack
- Block
- Dodge
- Knockback
- Weapon Durability

## Ranged Combat

- Manual Aiming
- Shooting
- Reloading
- Recoil
- Ammunition
- Weapon Durability

## Combat Mechanics

- Hit Detection
- Damage Calculation
- Critical Hit
- Stagger
- Knockback
- Death Animation

---

# 6. ZOMBIE SYSTEM

## 6.1 Zombie Types

| Zombie | Characteristics |
|---|---|
| Walker | Zombie standar |
| Runner | Zombie cepat |
| Crawler | Zombie merangkak |
| Tank | Zombie dengan HP tinggi |
| Screamer | Memanggil zombie lain |
| Spitter | Serangan jarak jauh |
| Armored | Memiliki perlindungan |
| Mutant | Kemampuan khusus |

## 6.2 Zombie AI

State:

- Idle
- Patrol
- Detect
- Chase
- Attack
- Recover
- Search
- Dead

Zombie dapat:

- Mendeteksi pemain.
- Mendeteksi suara.
- Mengejar pemain.
- Menyerang pemain.
- Menyerang struktur.
- Membentuk kelompok.

---

# 7. WORLD & EXPLORATION

Setiap lokasi menggunakan map tersendiri.

## 7.1 Planned Locations

| Location | Primary Resources |
|---|---|
| Town | General Supplies |
| Supermarket | Food |
| Hospital | Medical Supplies |
| Forest | Wood and Plants |
| Farm | Food and Seeds |
| Gas Station | Fuel |
| Warehouse | Construction Materials |
| Military Base | Military Equipment |
| Residential Area | Household Items |
| Industrial Area | Industrial Materials |

## 7.2 Exploration Features

- Lootable Containers
- Searchable Buildings
- Hidden Areas
- Zombie Spawn Points
- Random Encounters
- Survivor Encounters
- Environmental Hazards

---

# 8. BASE SYSTEM

Pemain memilih satu lokasi markas ketika memulai permainan.

## 8.1 Initial Base Options

1. Suburban House
2. Forest Cabin
3. Farmhouse
4. Gas Station
5. Warehouse
6. Military Outpost

Setiap lokasi harus memiliki:

- Keunggulan.
- Kekurangan.
- Resource Availability.
- Defensive Capability.
- Building Space.
- Environmental Characteristics.

## 8.2 Base Facilities

### Living
- Bed
- Sleeping Area
- Shelter

### Production
- Workshop
- Farm
- Furnace
- Water Collector

### Defense
- Wooden Wall
- Metal Wall
- Gate
- Watchtower
- Spike Trap
- Electric Trap

### Utility
- Generator
- Medical Station
- Radio Station
- Storage

---

# 9. GRID BUILDING SYSTEM

Sistem pembangunan menggunakan grid 3D.

## Building Workflow

1. Open Build Mode.
2. Select Building.
3. Display Placement Preview.
4. Snap to Grid.
5. Validate Placement.
6. Check Required Materials.
7. Confirm Placement.
8. Save Building Data.

## Building Features

- Grid Snapping
- Placement Preview
- Collision Validation
- Resource Validation
- Building Rotation
- Building Upgrade
- Building Repair
- Building Destruction

## Building Tiers

- Tier 1: Wood
- Tier 2: Reinforced Wood/Stone
- Tier 3: Metal
- Tier 4: Advanced Materials

---

# 10. INVENTORY & ITEM SYSTEM

## Item Categories

- Food
- Drink
- Medical
- Material
- Weapon
- Ammunition
- Tool
- Equipment
- Miscellaneous

## Item Rarity

- Common
- Uncommon
- Rare
- Epic
- Legendary

## Inventory Features

- Slot-based Inventory
- Item Stacking
- Item Splitting
- Item Dropping
- Equipment Slots
- Storage Transfer
- Item Sorting
- Quick Slots

---

# 11. CRAFTING SYSTEM

Crafting membutuhkan material tertentu.

Contoh:

| Item | Required Materials |
|---|---|
| Wooden Wall | Wood |
| Wooden Door | Wood, Metal |
| Bandage | Cloth |
| Wooden Spear | Wood, Stone |
| Storage Box | Wood |
| Campfire | Wood, Stone |
| Water Collector | Wood, Components |
| Basic Trap | Wood, Metal |

Crafting tingkat lanjut membutuhkan fasilitas khusus.

---

# 12. NPC SURVIVOR SYSTEM

Survivor dapat ditemukan dan direkrut.

## Survivor Attributes

- Health
- Hunger
- Thirst
- Combat
- Crafting
- Farming
- Medical
- Scavenging

## Survivor Jobs

- Guard
- Farmer
- Crafter
- Medic
- Scavenger
- Repairman

## Management Features

- Recruitment
- Job Assignment
- Resource Management
- Survivor Needs
- Housing Capacity
- Survivor Skills

---

# 13. SURVIVAL & DEATH SYSTEM

## Survival Attributes

- Health
- Hunger
- Thirst
- Stamina
- Fatigue
- Infection

Kebutuhan yang tidak terpenuhi dapat mengurangi performa pemain.

## Death System

Ketika karakter mati:

1. Respawn di markas.
2. Sebagian inventory hilang.
3. Sebagian item dapat tertinggal di lokasi kematian.
4. Markas tetap tersimpan.
5. Survivor tetap menjalankan aktivitasnya.

---

# 14. TIME & EVENT SYSTEM

## Day/Night Cycle

- Morning
- Day
- Evening
- Night

Malam meningkatkan tingkat bahaya zombie.

## Planned Events

- Zombie Horde
- Supply Drop
- Distress Signal
- Resource Discovery
- Base Attack
- Special Zombie Encounter

---

# 15. PROGRESSION SYSTEM

## Player Progression

- Character Level
- Skill Points
- Combat Skills
- Survival Skills
- Crafting Skills
- Scavenging Skills

## Base Progression

- Facility Upgrades
- Storage Expansion
- New Crafting Recipes
- Survivor Capacity
- Defensive Upgrades

---

# 16. UI/UX SYSTEM

Default language: Indonesian.

## Main Menu

- Permainan Baru
- Lanjutkan
- Muat Permainan
- Pengaturan
- Keluar

## Gameplay HUD

- Health Bar
- Stamina Bar
- Hunger Indicator
- Thirst Indicator
- Quick Inventory
- Weapon Information
- Interaction Prompt
- Optional Minimap

## Main Menus

- Inventory
- Character
- Crafting
- Building
- Survivor Management
- Map
- Settings

Visual direction: Minimalist Stylized Survival UI.

---

# 17. SAVE SYSTEM

Game menggunakan local save.

## Data to Save

- Player State
- Player Position
- Inventory
- Equipment
- Base Location
- Building Placement
- Resource
- Survivor Data
- Progression
- Map Exploration
- World Events

## Save Features

- Autosave
- Manual Save
- Multiple Save Slots
- Save Versioning
- Load Game
- Save Validation

---

# 18. TECHNICAL ARCHITECTURE

## Engine

Godot 4.x.

## Programming

GDScript.

## Renderer

Mobile Renderer.

## Recommended Architecture

- Modular Scenes
- Reusable Components
- Autoload Managers
- Resource-based Data
- Signal-based Communication
- Data-driven Systems

## Autoload Managers

| Manager | Responsibility |
|---|---|
| GameManager | Game State |
| SaveManager | Save and Load |
| InventoryManager | Inventory |
| ItemDatabase | Item Definitions |
| AudioManager | Audio |
| WorldManager | World Time and Events |
| SceneManager | Map Transitions |
| EventManager | Global Events |

---

# 19. PROJECT STRUCTURE

```text
ZombieSurvival/
├── docs/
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
├── addons/
└── project.godot
```

---

# 20. DEVELOPMENT ROADMAP

| Version | Development Focus |
|---|---|
| 0.1.0 | Character and Camera |
| 0.2.0 | Movement and Animation |
| 0.3.0 | Zombie AI |
| 0.4.0 | Combat System |
| 0.5.0 | Inventory and Loot |
| 0.6.0 | Survival System |
| 0.7.0 | Base Building |
| 0.5.0 | Inventory and Loot |
| 0.5.1 | Basic Save/Load |
| 0.6.0 | Survival System |
| 0.7.0 | Base Building |
| 0.8.0 | Crafting and Resources |
| 0.9.0 | MVP Integration |
| 0.10.0 | Multiple Maps |
| 0.11.0 | NPC Survivor |
| 0.12.0 | Day/Night and Horde |
| 1.0.0 | Optimization and Release |

Roadmap dapat berubah melalui keputusan yang tercatat di Decision Log.

---

# 21. MVP SCOPE

MVP merupakan versi pertama yang benar-benar dapat dimainkan. Cakupannya dibatasi pada satu vertical slice; fitur NPC, banyak map, cuaca, dan horde kompleks tidak wajib.

## Required Features

- [ ] 3D Player Character
- [ ] Side-Scrolling Camera
- [ ] Movement
- [ ] Jump
- [ ] Basic Animation
- [ ] Mobile Touch Controls
- [ ] One Playable Map
- [ ] One Base Location
- [ ] Three Zombie Types
- [ ] Three Weapons
- [ ] Basic Combat
- [ ] Health System
- [ ] Basic Inventory
- [ ] Looting
- [ ] Three Building Types
- [ ] Save/Load
- [ ] Android APK

Fitur pasca-MVP tidak boleh menghambat penyelesaian gameplay dasar. Save/load dasar harus diuji bersama inventory dan state markas sejak MVP.

---

# 22. PERFORMANCE TARGET

Target awal:

- 60 FPS pada perangkat yang mendukung.
- 30 FPS minimum target pada perangkat kelas bawah.
- Penggunaan Mobile Renderer.
- Optimasi draw calls.
- Optimasi shadow dan lighting.
- Zombie AI menggunakan sistem update yang efisien.
- Object pooling untuk objek yang sering dibuat dan dihapus.
- Penggunaan LOD jika diperlukan.
- Texture compression.
- Pengujian pada perangkat Android nyata.

Angka target harus divalidasi melalui profiling dan pengujian perangkat.

---

# 23. DEVELOPMENT RULES

Aturan wajib pengembangan:

1. GDD merupakan acuan desain utama.
2. Jangan menghapus fitur yang telah disepakati tanpa dokumentasi.
3. Fitur baru harus memiliki spesifikasi.
4. Setiap fitur harus diuji sebelum dinyatakan selesai.
5. Update roadmap setelah implementasi.
6. Catat perubahan pada CHANGELOG.
7. Catat keputusan desain pada DECISION_LOG.
8. Jangan meninggalkan bug kritis sebelum melanjutkan milestone.
9. Hindari duplikasi script dan sistem.
10. Prioritaskan modularitas dan maintainability.
11. Pastikan kompatibilitas Android.
12. Pertahankan fungsi fitur lama ketika menambahkan fitur baru.
13. Jangan mengubah struktur save tanpa mekanisme migrasi.
14. Semua UI menggunakan Bahasa Indonesia secara default.
15. Jangan mengklaim fitur selesai tanpa bukti pengujian.

---

# 24. FEATURE IMPLEMENTATION WORKFLOW

Setiap implementasi wajib mengikuti alur:

1. Read Documentation.
2. Review Existing Project.
3. Define Feature Requirements.
4. Plan Implementation.
5. Implement Code and Scenes.
6. Run Tests.
7. Fix Bugs.
8. Update Documentation.
9. Update Changelog.
10. Commit Changes.

Untuk perubahan besar:

- Buat branch terpisah.
- Gunakan Pull Request.
- Jalankan build dan testing.
- Merge setelah validasi berhasil.

---

# 25. DOCUMENTATION STRUCTURE

Dokumentasi proyek berada di folder `docs/`.

| File | Purpose |
|---|---|
| 00_MASTER_PLAN.md | Dokumen induk |
| 01_GAME_DESIGN_DOCUMENT.md | Detail desain game |
| 02_GAMEPLAY_SYSTEMS.md | Mekanik gameplay |
| 03_CHARACTER_DESIGN.md | Karakter dan animasi |
| 04_ZOMBIE_DESIGN.md | Zombie dan AI |
| 05_WORLD_AND_MAPS.md | Dunia dan lokasi |
| 06_BASE_BUILDING.md | Sistem markas |
| 07_ITEMS_AND_CRAFTING.md | Item dan crafting |
| 08_NPC_SURVIVORS.md | Survivor |
| 09_UI_UX_DESIGN.md | UI/UX |
| 10_TECHNICAL_ARCHITECTURE.md | Arsitektur teknis |
| 11_DEVELOPMENT_ROADMAP.md | Roadmap |
| 12_TESTING_CHECKLIST.md | Testing |
| 13_CHANGELOG.md | Riwayat versi |
| 14_DECISION_LOG.md | Riwayat keputusan |

---

# 26. CURRENT PROJECT STATUS

## Project Status

Planning / Pre-Development.

## Confirmed Decisions

- [x] Android Platform
- [x] Godot 4.x
- [x] GDScript
- [x] Full 3D Side Scrolling
- [x] Survival Sandbox
- [x] Static Base
- [x] Base Location Selection
- [x] Survival Difficulty
- [x] Stylized 3D
- [x] Single Player Offline
- [x] Fixed Main Character
- [x] Follow Camera with Slight Rotation
- [x] Separate Exploration Maps
- [x] Respawn with Partial Item Loss
- [x] Recruitable Survivors
- [x] Manual Real-time Combat
- [x] Grid-based Building
- [x] Indonesian Default Language

## Current Milestone

Documentation and Project Planning.

## Next Milestone

Prototype v0.1.0 — Character and Camera.

## Next Tasks

- [ ] Finalize documentation.
- [ ] Create Godot project.
- [ ] Configure Android export.
- [ ] Create initial project structure.
- [ ] Create 3D player scene.
- [ ] Implement side-scrolling camera.
- [ ] Test movement on Android.

---

# 27. IMPORTANT DEVELOPMENT PRINCIPLE

Dokumen ini merupakan sumber referensi utama untuk pengembangan Zombie Survival 3D.

Setiap pengembangan baru harus:

- Mengikuti keputusan yang sudah dikonfirmasi.
- Mempertahankan konsistensi antar sistem.
- Memperbarui dokumentasi terkait.
- Memperbarui status roadmap.
- Memastikan fitur lama tidak rusak.
- Menjaga performa dan kompatibilitas Android.

Jika terdapat konflik antara implementasi kode dan dokumentasi, periksa keputusan terakhir yang disetujui dan perbarui dokumentasi secara eksplisit.

**Project Goal: Build a complete, optimized, offline 3D zombie survival game for Android.**
