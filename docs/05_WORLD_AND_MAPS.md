# 05 — WORLD AND MAPS
## Zombie Survival 3D

**Dokumen:** World and Maps Design  
**Versi:** 1.0.0  
**Status:** Draft  
**Engine:** Godot 4.x  
**Platform:** Android  
**Genre:** Action / Survival / Sandbox  
**Perspective:** Full 3D Side Scrolling  
**Visual Style:** Stylized 3D  
**Game Mode:** Single Player Offline  

---

# 1. Tujuan

Dokumen ini mendefinisikan desain dunia permainan, struktur map, lokasi eksplorasi, sistem lingkungan, dan distribusi sumber daya.

Dunia permainan harus memberikan pengalaman eksplorasi dan survival yang beragam.

Cakupan:
- Konsep dunia.
- Struktur dunia dan map.
- Lokasi markas.
- Lokasi eksplorasi.
- Biome dan lingkungan.
- Sistem perjalanan.
- Distribusi zombie.
- Distribusi resource.
- Day and night cycle.
- Weather system.
- World events.
- Map progression.
- Technical architecture.

---

# 2. World Overview

## 2.1 World Concept

Permainan berlangsung di dunia pasca-apokaliptik setelah wabah zombie menghancurkan sebagian besar peradaban manusia.

Sebagian besar wilayah telah ditinggalkan. Bangunan rusak, kendaraan terbengkalai, jalan tidak terawat, dan sumber daya semakin sulit ditemukan.

Pemain harus menjelajahi berbagai lokasi untuk mengumpulkan kebutuhan hidup dan membangun tempat perlindungan.

## 2.2 World Characteristics

| Element | Description |
|---|---|
| World Setting | Zombie Apocalypse |
| Environment | Post-Apocalyptic |
| World Structure | Multiple Independent Maps |
| Exploration | Semi-Open World |
| Perspective | 3D Side Scrolling |
| Time System | Day and Night |
| Weather | Planned |
| World Events | Planned |
| Multiplayer | Tidak tersedia |
| Internet | Tidak diperlukan |

## 2.3 World Design Principles

1. Setiap lokasi harus memiliki identitas visual.
2. Setiap lokasi memiliki resource dan ancaman berbeda.
3. Eksplorasi harus memiliki risiko dan keuntungan.
4. Pemain harus memiliki alasan untuk mengunjungi lokasi berbeda.
5. Map tidak boleh terlalu luas untuk kemampuan perangkat Android.
6. Setiap map harus memiliki jalur eksplorasi yang jelas.
7. Lingkungan harus mendukung gameplay combat dan survival.

---

# 3. World Structure

## 3.1 Multiple Map System

Dunia permainan menggunakan sistem beberapa map terpisah.

Setiap lokasi merupakan scene tersendiri yang dapat dimuat ketika pemain melakukan perjalanan.

Contoh:

```text
Game World
│
├── Main Base
│
├── Exploration Maps
│   ├── Residential Area
│   ├── Town
│   ├── Supermarket
│   ├── Hospital
│   ├── Forest
│   ├── Farm
│   ├── Gas Station
│   ├── Warehouse
│   ├── Industrial Area
│   └── Military Base
│
└── Special Locations
    ├── Survivor Camp
    ├── Police Station
    ├── Research Facility
    └── Abandoned Shelter