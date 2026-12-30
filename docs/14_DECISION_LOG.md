# 14 — DECISION LOG
## Zombie Survival 3D

Decision Log mencatat keputusan desain/teknis yang memengaruhi banyak dokumen. Keputusan yang masih berupa opsi tidak boleh dianggap final.

Status:
- **Accepted:** diputuskan dan menjadi acuan.
- **Proposed:** rekomendasi, belum dikunci.
- **Open:** perlu keputusan atau pengujian.
- **Superseded:** digantikan keputusan yang lebih baru.

## Accepted decisions

| ID | Keputusan | Alasan / dampak |
|---|---|---|
| DEC-001 | Platform utama Android | Menentukan kontrol, performa, dan export |
| DEC-002 | Engine Godot 4.x dan GDScript | Baseline implementasi |
| DEC-003 | Single-player offline | Tidak membutuhkan backend/multiplayer |
| DEC-004 | Full 3D side-scrolling | Menentukan kamera, movement, level design |
| DEC-005 | Stylized 3D | Arah visual |
| DEC-006 | Landscape orientation | Layout kontrol dan UI |
| DEC-007 | Manual real-time combat | Combat dikendalikan pemain |
| DEC-008 | Satu karakter utama tetap | Tidak ada character selection pada desain awal |
| DEC-009 | Satu markas utama statis dipilih saat New Game | Menentukan base persistence |
| DEC-010 | Grid-based building | Placement dan validasi berbasis grid |
| DEC-011 | Exploration menggunakan map terpisah | Scene map dimuat sesuai perjalanan |
| DEC-012 | Respawn di markas dengan kehilangan sebagian item | Penalti kematian tanpa reset total |
| DEC-013 | Bahasa Indonesia sebagai default UI | Konsistensi konten |
| DEC-014 | Survivor dapat direkrut dan dikelola | Fitur lanjutan pengembangan markas |

## Proposed technical decisions

| ID | Proposal | Status |
|---|---|---|
| PROP-001 | Gunakan Mobile renderer sebagai baseline | Perlu diuji pada perangkat target |
| PROP-002 | Gunakan Resource untuk definisi item/zombie/building/recipe | Rekomendasi arsitektur |
| PROP-003 | Gunakan Autoload seminimal mungkin | Rekomendasi maintainability |
| PROP-004 | Save lokal dengan version field dan validasi | Wajib dirancang sebelum implementasi save |
| PROP-005 | Target 60 FPS pada perangkat mampu dan 30 FPS pada perangkat kelas bawah | Target awal, perlu profiling |

## Open decisions

| ID | Pertanyaan | Kapan diputuskan |
|---|---|---|
| OPEN-001 | Batas gerak kedalaman pada side-scrolling | Saat prototype movement/map |
| OPEN-002 | Seberapa jauh kamera boleh berotasi | Saat camera prototype |
| OPEN-003 | Tipe zombie ketiga untuk MVP | Setelah uji Walker/Runner |
| OPEN-004 | Daftar tiga senjata MVP | Saat combat balancing |
| OPEN-005 | Biaya dan dimensi grid bangunan | Saat building prototype |
| OPEN-006 | Kapasitas inventory dan backpack | Saat inventory testing |
| OPEN-007 | Durasi hari dan penalti malam | Saat day/night milestone |
| OPEN-008 | Jumlah survivor maksimum | Saat NPC milestone |
| OPEN-009 | Loot respawn dan perjalanan antar-map | Saat world progression |
| OPEN-010 | Minimum Android device/specification | Setelah profiling build awal |

## Rules

1. Jangan mengubah keputusan Accepted diam-diam.
2. Keputusan baru harus memiliki ID, tanggal, alasan, dan dampak dokumen.
3. Jika keputusan diganti, tandai keputusan lama Superseded.
4. Perbarui dokumen terkait dan roadmap.
5. Catat hasil pengujian yang menjadi dasar keputusan.
