# 07 — ITEMS AND CRAFTING
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.1 |
| Status | Design specification — belum diimplementasikan |
| Engine | Godot 4.x |
| Platform | Android |

## 1. Ruang lingkup

Dokumen ini mencakup definisi item, inventory, storage, loot, equipment, senjata, consumable, crafting, dan repair. MVP hanya menggunakan subset item yang diperlukan untuk menguji combat, loot, survival dasar, dan pembangunan sederhana.

## 2. Data item

Setiap item memiliki data sesuai kebutuhan:
- `id` unik dan stabil
- `display_name`, `description`, `category`
- `icon`, `world_scene` (opsional)
- `max_stack`, `weight`
- `rarity` (opsional)
- `usable`, `droppable`, `trade_value` (opsional)
- `use_effect_id` atau definisi efek yang tervalidasi

Tidak semua item membutuhkan seluruh properti. Jangan menyimpan script executable atau path yang tidak tervalidasi dari save file.

## 3. Kategori item

| Kategori | Contoh |
|---|---|
| Weapons | Knife, bat, pistol |
| Ammunition | Ammo sesuai jenis senjata |
| Tools | Axe, wrench |
| Equipment | Helmet, vest, backpack |
| Food/Drinks | Canned food, bottled water |
| Medical | Bandage, medicine |
| Materials | Wood, stone, metal |
| Components | Parts, electronics |
| Quest/Special | Item event atau misi |

Rarity Common–Legendary dapat digunakan untuk loot, tetapi rarity tidak otomatis menentukan damage atau kualitas. Kualitas harus menjadi atribut tersendiri jika dibutuhkan.

## 4. Inventory

Inventory menggunakan slot dan batas berat.

Aturan:
- Item hanya dapat stack jika item ID dan aturan stack kompatibel.
- Jumlah stack tidak boleh melebihi max_stack.
- Transfer harus atomik: item sumber dikurangi hanya jika tujuan menerima item.
- Item tidak boleh hilang ketika inventory penuh.
- Berat dihitung dari quantity × unit weight.
- Backpack dapat memberi bonus kapasitas, tetapi bonus harus dihitung satu kali.
- Split, merge, sort, drop, equip, unequip, use, dan transfer harus menjaga total quantity.
- Item yang sedang digunakan/equipped tidak boleh diduplikasi melalui perpindahan slot.

## 5. Equipment dan senjata

Slot yang direncanakan:
- Head
- Body
- Backpack
- Primary weapon
- Secondary weapon
- Melee weapon
- Quick consumable

Atribut senjata dapat mencakup:
- damage
- attack_speed / fire_rate
- range
- durability
- weight
- noise
- magazine_capacity
- reload_time
- ammo_type
- recoil

Melee dan firearm menggunakan jalur combat masing-masing, tetapi damage masuk melalui sistem damage terpusat. Senjata api mengonsumsi amunisi dan menghasilkan noise event.

## 6. Consumable dan survival item

Item consumable memiliki efek yang ditentukan oleh data, misalnya memulihkan health, hunger, atau thirst. Efek harus memiliki batas maksimum dan tidak boleh diterapkan dua kali akibat double tap/input berulang. Efek status medis dan infection hanya aktif setelah sistem status terkait diimplementasikan.

## 7. Loot system

Sumber loot:
- Cabinets, drawers, lockers
- Shelves dan containers
- Vehicles
- Corpses
- Supply crates
- Ground pickups

Setiap lokasi memiliki loot table berisi:
- item_id
- min/max quantity
- weight/chance
- kondisi lokasi atau rarity tier
- aturan one-time/respawn

Gunakan seeded random bila hasil harus konsisten antar reload. Container yang sudah dibuka harus menyimpan state. Inventory penuh harus menolak transfer tanpa menghapus item dari container.

Alur:
1. Interact dengan container.
2. Buka loot UI.
3. Tampilkan isi.
4. Pilih item/jumlah.
5. Validasi kapasitas dan stack.
6. Transfer secara atomik.
7. Simpan perubahan container dan inventory.

## 8. Storage

Storage markas memiliki kapasitas slot/berat dan state persisten. Storage kategori khusus (weapon locker, medical cabinet, food storage) dapat berupa filter UI; jangan membuat aturan transfer berbeda tanpa alasan desain. Item harus tetap sama ketika dipindahkan antara player inventory dan storage.

## 9. Crafting

Recipe memiliki:
- recipe_id
- output item dan quantity
- required materials dan quantity
- duration
- required facility (opsional)
- unlock requirement (opsional)

Alur:
1. Pilih recipe.
2. Validasi unlock, fasilitas, dan bahan.
3. Tampilkan kebutuhan dan hasil.
4. Konfirmasi.
5. Konsumsi bahan secara atomik.
6. Jalankan proses crafting.
7. Simpan progress.
8. Berikan output tepat satu kali.

Untuk MVP, crafting kompleks tidak diperlukan. Material building dapat digunakan langsung untuk menguji placement. Workbench/queue ditambahkan pada milestone crafting.

## 10. Repair

Repair item/weapon membutuhkan material atau repair kit sesuai recipe. Durability tidak boleh melebihi maksimum. Item yang rusak tetap dapat dipakai atau tidak berdasarkan keputusan desain khusus item.

## 11. Contoh resep awal (placeholder)

| Output | Material |
|---|---|
| Wooden Wall | Wood |
| Storage Box | Wood |
| Basic Bandage | Cloth |
| Wooden Spear | Wood + Stone |
| Simple Door | Wood + Metal parts |

Jumlah material dan durasi belum dikunci.

## 12. Implementasi Godot

Gunakan Resource untuk definisi item dan recipe. Pisahkan:
- `ItemDefinition`: data statis item.
- `ItemStack`: item_id dan quantity.
- `InventoryComponent`: aturan inventory.
- `LootTable`: daftar peluang loot.
- `LootContainer`: state container.
- `RecipeDefinition`: resep.
- `CraftingService`: validasi dan proses crafting.

UI mengirim command dan menerima hasil; UI tidak boleh memodifikasi quantity secara langsung.

## 13. Kriteria selesai MVP

- [ ] Item dapat ditambahkan/dihapus tanpa duplikasi.
- [ ] Stack, split, dan merge menjaga jumlah total.
- [ ] Inventory penuh tidak menghilangkan loot.
- [ ] Loot container menyimpan state.
- [ ] Transfer storage atomik.
- [ ] Senjata memakai data konfigurasi.
- [ ] Item dan container bertahan setelah save/load.
- [ ] Seluruh interaksi utama dapat digunakan dengan touchscreen.

**Status:** desain. Daftar item final, kapasitas, rarity chance, dan harga belum dikunci.
