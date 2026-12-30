# 05 — WORLD AND MAPS
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.1 |
| Status | Design specification — belum diimplementasikan |
| Engine | Godot 4.x |
| Platform | Android |
| Struktur dunia | Beberapa map/scene terpisah |

## 1. Konsep dunia

Dunia pasca-apokaliptik terdiri dari lokasi terpisah yang dipilih melalui peta perjalanan. Setiap lokasi memiliki identitas visual, sumber daya, ancaman, dan tujuan eksplorasi. Desain 3D side-scrolling tetap menjadi aturan kamera dan gameplay; kedalaman lingkungan digunakan secara terbatas dan konsisten.

## 2. Prinsip desain map

1. Setiap map memiliki tujuan eksplorasi yang jelas.
2. Risiko, loot, dan jarak perjalanan harus seimbang.
3. Pemain harus dapat membaca jalur, cover, platform, dan ancaman.
4. Map dibatasi berdasarkan performa Android, bukan ukuran dunia terbuka tanpa batas.
5. Markas utama adalah lokasi persisten yang dipilih saat New Game.
6. Progress map (container yang sudah looted, pintu terbuka, event) harus konsisten setelah keluar dan kembali.

## 3. Struktur dunia

```text
World
├── Main Base (persistent state)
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
└── Special Locations (future)
    ├── Survivor Camp
    ├── Police Station
    └── Research Facility
```

Setiap map adalah scene mandiri. Perpindahan map dilakukan melalui sistem perjalanan/loading, bukan memuat seluruh dunia sekaligus.

## 4. Lokasi dan loot utama

| Lokasi | Loot utama | Ancaman/karakteristik | Prioritas |
|---|---|---|---|
| Residential Area | Makanan, pakaian, perkakas | Banyak interior dan jalur sempit | MVP map |
| Town | Campuran kebutuhan umum | Banyak jalur dan bangunan | Lanjutan |
| Supermarket | Food, drinks | Loot menarik, ruang terbuka dan lorong | Lanjutan |
| Hospital | Medical supplies | Loot medis bernilai tinggi | Lanjutan |
| Forest | Wood, plants | Navigasi alam, visibilitas berubah | Lanjutan |
| Farm | Food, seeds, tools | Area terbuka, potensi pertanian | Lanjutan |
| Gas Station | Fuel, tools | Sumber daya khusus | Lanjutan |
| Warehouse | Material, components | Ruang besar dan cover | Lanjutan |
| Industrial Area | Metal, components | Hazard lingkungan | Lanjutan |
| Military Base | Equipment khusus | Ancaman tinggi | End-game |

MVP hanya membutuhkan satu map eksplorasi kecil dengan variasi container yang cukup untuk menguji loop loot-return.

## 5. Lokasi markas

Pilihan markas:
- Suburban House
- Forest Cabin
- Farmhouse
- Gas Station
- Warehouse
- Military Outpost

Setiap opsi perlu data awal: kondisi bangunan, area grid, akses masuk, fasilitas awal, resource sekitar, dan tingkat ancaman. Semua lokasi harus layak dimainkan; jangan membuat satu opsi unggul mutlak. Aturan markas statis: pilihan awal tidak dapat diganti pada save tersebut kecuali fitur migrasi/perpindahan markas dirancang di kemudian hari.

## 6. Layout map side-scrolling

- Tentukan jalur utama kiri-kanan dan batas kedalaman yang diperbolehkan.
- Gunakan collision yang konsisten dengan jalur visual.
- Tempatkan cover, pintu, tangga, platform, dan container agar terbaca dari kamera.
- Kamera boleh memiliki sedikit rotasi, tetapi gameplay tidak boleh bergantung pada sudut kamera yang membingungkan.
- Tentukan batas map dan titik spawn/exit yang jelas.
- Hindari jalur buntu tanpa loot, tujuan, atau alasan desain.

## 7. Resource dan spawn

Setiap map menggunakan resource/loot table berbasis data. Spawn harus memiliki titik, kategori, jumlah maksimum, cooldown, dan aturan persistensi. Loot container yang telah dibuka tidak boleh terisi ulang secara tidak sengaja ketika scene dimuat ulang. Respawn loot adalah keputusan desain terpisah dan belum dikunci.

## 8. Waktu, cuaca, dan event

**Day/night** dan **weather** adalah fitur lanjutan, bukan syarat prototype awal. Waktu dapat memengaruhi visibilitas, ambient, dan ancaman. Cuaca hanya diterapkan bila memiliki dampak gameplay dan biaya performa yang dapat diterima.

Event yang direncanakan:
- Zombie Horde
- Supply Drop
- Distress Signal
- Resource Discovery
- Base Attack
- Special Encounter

Setiap event harus memiliki trigger, cooldown, kondisi gagal/selesai, dan aturan save.

## 9. Perjalanan antar-map

Alur:
1. Pemain berinteraksi dengan titik perjalanan/peta.
2. Pilih lokasi yang telah ditemukan/tersedia.
3. Validasi kondisi perjalanan dan biaya bila ada.
4. Simpan state map asal.
5. Muat scene tujuan.
6. Spawn pemain di titik masuk.
7. Pulihkan state lokasi tujuan.

Waktu perjalanan, biaya, dan fast travel belum ditentukan. Jangan mengimplementasikan biaya sebelum keputusan desain dicatat.

## 10. Struktur teknis Godot

```text
scenes/maps/
├── base/
├── residential/
├── town/
└── locations/

resources/world/
├── map_definition.gd
├── loot_table.gd
└── spawn_profile.gd
```

Gunakan Resource untuk definisi map dan data persistensi terpisah dari scene. Simpan ID map dan state objek yang berubah; jangan menyimpan seluruh node tree sebagai save data.

## 11. Kriteria selesai untuk map MVP

- [ ] Satu map dapat dimuat dan ditinggalkan dengan aman.
- [ ] Pemain spawn di titik yang benar.
- [ ] Collision dan batas map berfungsi.
- [ ] Container dan loot state tetap konsisten setelah reload.
- [ ] Map memiliki jalur eksplorasi dan titik keluar.
- [ ] Performa dan waktu loading diuji di Android.

**Belum dikunci:** ukuran map, durasi hari, cuaca, respawn loot, biaya perjalanan, dan jumlah zombie maksimal.
