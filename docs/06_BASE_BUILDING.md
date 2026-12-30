# 06 — BASE BUILDING
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.1 |
| Status | Design specification — belum diimplementasikan |
| Engine | Godot 4.x |
| Platform | Android |
| Sistem | Static base, grid-based placement |

## 1. Tujuan

Markas adalah pusat penyimpanan, persiapan, produksi, dan pertahanan. Pemain memilih satu lokasi saat New Game. Markas tetap berada di lokasi tersebut dan menyimpan perubahan antar sesi.

## 2. Aturan inti

- Satu markas utama per save.
- Lokasi dipilih saat New Game dan tidak dapat dipindah pada versi awal.
- Building placement menggunakan grid.
- Penempatan harus divalidasi sebelum material dikonsumsi.
- Data bangunan disimpan sebagai ID, tipe, koordinat grid, rotasi, tier, health, dan status.
- Scene markas tidak boleh menjadi satu-satunya sumber data persisten.

## 3. Pilihan lokasi

| Lokasi | Keunggulan | Kekurangan/risiko |
|---|---|---|
| Suburban House | Bangunan awal dan fasilitas rumah | Area terbatas |
| Forest Cabin | Dekat resource alam | Akses material industri terbatas |
| Farmhouse | Area luas, cocok untuk farm | Pertahanan awal lemah |
| Gas Station | Potensi fuel dan bangunan komersial | Area terbuka |
| Warehouse | Ruang luas dan penyimpanan | Perlu renovasi |
| Military Outpost | Pertahanan awal kuat | Resource awal/akses dapat lebih sulit |

Nilai dan kondisi awal tiap lokasi harus dibalancing; tabel ini bukan jaminan angka final.

## 4. Grid dan placement

Alur:
1. Buka Build Mode.
2. Pilih blueprint bangunan.
3. Tampilkan ghost preview.
4. Pindahkan preview pada grid.
5. Putar orientasi jika didukung.
6. Validasi area, collision, fondasi, dan batas markas.
7. Periksa material.
8. Konfirmasi.
9. Konsumsi material dan simpan data bangunan.
10. Instansiasi scene bangunan.

Validasi wajib:
- Seluruh footprint berada di area buildable.
- Tidak overlap dengan struktur/obstacle terlarang.
- Memenuhi kebutuhan fondasi/adjacency bila ada.
- Rotasi menggunakan langkah yang ditentukan.
- Material cukup.
- Preview menunjukkan status valid/tidak valid dengan kontras jelas.

**Penting:** material baru dikurangi setelah placement berhasil. Membatalkan preview tidak boleh mengubah inventory.

## 5. Kategori bangunan

| Kategori | Contoh | Fungsi |
|---|---|---|
| Foundation/Floor | Foundation, Floor | Dasar dan permukaan |
| Defense | Wall, Door, Gate, Barricade | Menghambat zombie |
| Storage | Wooden Box, Cabinet | Menyimpan item |
| Production | Workbench, Farm, Furnace | Produksi/crafting |
| Utility | Generator, Water Collector | Menyediakan layanan |
| Living | Bed, Shelter | Istirahat/kapasitas survivor |
| Furniture | Table, Chair | Dekorasi atau fungsi tambahan |

MVP dibatasi pada tiga struktur: Wooden Wall, Door/Gate sederhana, dan Storage Box. Fitur fondasi modular, listrik, jebakan, dan furniture kompleks menyusul.

## 6. Durability, repair, upgrade, destruction

- Struktur yang dapat diserang memiliki max_health dan current_health.
- Damage struktur diproses melalui interface damage.
- Repair membutuhkan material dan tidak boleh melampaui max_health.
- Upgrade mengganti tier/data/visual dengan biaya eksplisit.
- Saat hancur, struktur mengubah state menjadi destroyed dan menerapkan aturan drop yang konsisten.
- Struktur penting tidak boleh hilang karena reload scene atau save/load.

Tier konseptual: Wood → Reinforced → Metal → Advanced. Tier lanjutan belum masuk MVP.

## 7. Base defense

Pertahanan awal: dinding, pintu, dan penempatan yang memanfaatkan choke point. Watchtower, trap, survivor guard, dan serangan horde adalah fitur lanjutan. Jangan menjadwalkan base attack sebelum sistem damage struktur dan save state stabil.

## 8. Resource konstruksi

Resource yang direncanakan:
- Wood
- Stone
- Metal
- Components
- Fuel (untuk fasilitas tertentu)

Jumlah biaya setiap blueprint disimpan dalam Resource data, bukan hard-coded di UI. Nilai biaya belum final.

## 9. Integrasi survivor

Setelah NPC milestone, survivor dapat ditugaskan ke fasilitas/pertahanan. Job assignment tidak boleh mengubah data bangunan secara langsung; gunakan interface atau service yang terdefinisi.

## 10. Implementasi Godot

```text
Base
├── BuildGrid
├── BuildableArea
├── Buildings
├── SpawnPoints
└── BaseInteraction

Building (Node3D)
├── Visual
├── Collision
├── HealthComponent (optional)
└── InteractionArea
```

Komponen konseptual:
- `BuildingData` Resource: ID, scene, footprint, cost, category, max health.
- `BuildGrid`: konversi world/grid coordinate dan snap.
- `PlacementValidator`: area, overlap, foundation, resource.
- `BuildingManager`: create/remove/upgrade/repair dan persistensi.
- UI hanya mengirim permintaan dan menampilkan hasil validasi; tidak mengelola biaya secara mandiri.

## 11. Save data

Simpan:
- base_location_id
- grid_definition_version
- building_id
- building_type_id
- grid_position
- rotation
- tier
- current_health
- state

Gunakan ID stabil. Perubahan ukuran grid memerlukan migrasi save atau aturan kompatibilitas.

## 12. Kriteria selesai

- [ ] Ghost preview snap ke grid.
- [ ] Placement invalid tidak dapat dikonfirmasi.
- [ ] Tidak ada resource yang hilang saat cancel/placement gagal.
- [ ] Struktur tidak overlap.
- [ ] Struktur tetap ada setelah save/load.
- [ ] Repair dan destruction tidak menghasilkan duplikasi material.
- [ ] Kontrol Build Mode dapat digunakan di layar sentuh.

**Status:** desain; angka grid, biaya, dan durability masih perlu balancing.
