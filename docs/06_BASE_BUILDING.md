# 06 — BASE BUILDING
## Zombie Survival 3D

**Dokumen:** Base Building Design  
**Versi:** 1.0.0  
**Status:** Draft  
**Engine:** Godot 4.x  
**Platform:** Android  
**Genre:** Action / Survival / Sandbox  
**Perspective:** Full 3D Side Scrolling  
**Visual Style:** Stylized 3D  

---

# 1. Tujuan

Dokumen ini mendefinisikan sistem pembangunan, pengembangan, pengelolaan, dan pertahanan markas pemain.

Markas merupakan pusat aktivitas survival. Pemain menggunakan markas untuk beristirahat, menyimpan resource, membuat perlengkapan, mengelola survivor, dan bertahan dari serangan zombie.

Cakupan:
- Sistem pemilihan lokasi markas.
- Building placement.
- Grid-based building.
- Struktur bangunan.
- Fasilitas markas.
- Material konstruksi.
- Upgrade dan repair.
- Building durability.
- Base defense.
- Survivor integration.
- Zombie attacks.
- Technical architecture.

---

# 2. Base Overview

## 2.1 Base Concept

Pemain memiliki satu markas utama yang menjadi tempat perlindungan permanen.

Markas tidak dapat dipindahkan setelah New Game dimulai.

Pemain dapat:
- Membangun struktur baru.
- Memperluas area markas.
- Memperkuat pertahanan.
- Memperbaiki bangunan.
- Meningkatkan fasilitas.
- Menempatkan survivor.
- Mengelola resource.
- Menghadapi serangan zombie.

## 2.2 Base Characteristics

| Element | Description |
|---|---|
| Main Base | Satu markas utama |
| Base Location | Dipilih saat New Game |
| Base Movement | Tidak dapat dipindahkan |
| Building System | Grid-Based |
| Placement | Manual |
| Rotation | Supported |
| Upgrade | Supported |
| Repair | Supported |
| Destruction | Supported |
| NPC Integration | Supported |
| Base Attack | Supported |

---

# 3. Base Location Selection

Pemain memilih lokasi markas ketika memulai permainan baru.

## 3.1 Available Locations

| Location | Advantage | Disadvantage |
|---|---|---|
| Suburban House | Bangunan awal tersedia | Area terbatas |
| Forest Cabin | Dekat resource alam | Resource industri terbatas |
| Farmhouse | Area luas dan cocok untuk pertanian | Pertahanan awal lemah |
| Gas Station | Potensi fuel | Lokasi terbuka |
| Warehouse | Ruang luas | Membutuhkan renovasi |
| Military Outpost | Pertahanan awal kuat | Membutuhkan resource untuk pengembangan |

## 3.2 Location Properties

Setiap lokasi memiliki:
- Starting Structure.
- Buildable Area.
- Resource Availability.
- Entry Points.
- Defensive Advantages.
- Zombie Threat Level.
- Available Facilities.

## 3.3 Selection Rules

- Pemain hanya dapat memilih satu lokasi utama.
- Lokasi yang dipilih menentukan kondisi awal markas.
- Setiap lokasi memiliki tingkat kesulitan berbeda.
- Lokasi tidak boleh memberikan keuntungan mutlak.
- Pemain dapat mengembangkan seluruh fasilitas yang tersedia sesuai batas lokasi.

---

# 4. Building System

## 4.1 Building Concept

Sistem pembangunan menggunakan Grid-Based Placement.

Pemain menempatkan bangunan pada area yang telah ditentukan.

Sistem ini dipilih karena:
- Mudah digunakan pada touchscreen.
- Penempatan lebih presisi.
- Memudahkan validasi collision.
- Mempermudah penyimpanan posisi bangunan.
- Lebih mudah dioptimalkan untuk Android.

## 4.2 Building Categories

| Category | Purpose |
|---|---|
| Foundation | Dasar pembangunan |
| Walls | Perlindungan |
| Doors | Akses masuk |
| Gates | Gerbang utama |
| Floors | Permukaan bangunan |
| Roofs | Penutup bangunan |
| Defensive | Pertahanan zombie |
| Storage | Penyimpanan |
| Production | Produksi resource |
| Utility | Kebutuhan fasilitas |
| Furniture | Perlengkapan interior |

## 4.3 Building Placement Flow

```text
Open Building Menu
       |
       v
Select Structure
       |
       v
Check Required Materials
       |
       v
Show Placement Preview
       |
       v
Move Building Preview
       |
       v
Rotate Structure
       |
       v
Validate Placement
       |
       v
Confirm Placement
       |
       v
Consume Materials
       |
       v
Build Structure