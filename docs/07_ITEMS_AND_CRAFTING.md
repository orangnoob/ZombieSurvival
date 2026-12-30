# 07 — ITEMS AND CRAFTING
## Zombie Survival 3D

**Dokumen:** Items and Crafting Design  
**Versi:** 1.0.0  
**Status:** Draft  
**Engine:** Godot 4.x  
**Platform:** Android  
**Genre:** Action / Survival / Sandbox  
**Perspective:** Full 3D Side Scrolling  
**Visual Style:** Stylized 3D  

---

# 1. Tujuan

Dokumen ini mendefinisikan sistem item, inventory, resource, equipment, senjata, looting, crafting, dan repair.

Item merupakan bagian penting dari gameplay survival. Pemain harus mencari, mengumpulkan, menggunakan, dan mengelola barang untuk bertahan hidup.

Cakupan:
- Item categories.
- Item attributes.
- Inventory.
- Item stacking.
- Weight and capacity.
- Looting.
- Resource gathering.
- Weapons.
- Ammunition.
- Equipment.
- Consumables.
- Crafting.
- Crafting recipes.
- Crafting facilities.
- Repair system.
- Item rarity.
- Technical architecture.

---

# 2. Item System Overview

## 2.1 Item Concept

Setiap item memiliki fungsi tertentu dalam gameplay.

Item dapat digunakan untuk:
- Bertarung.
- Memulihkan kondisi karakter.
- Memenuhi kebutuhan survival.
- Membangun markas.
- Membuat perlengkapan.
- Memperbaiki equipment.
- Menyimpan resource.
- Mendukung aktivitas survivor.

## 2.2 Item Categories

| Category | Description |
|---|---|
| Weapons | Senjata |
| Ammunition | Amunisi |
| Tools | Peralatan |
| Equipment | Perlengkapan karakter |
| Food | Makanan |
| Drinks | Minuman |
| Medical | Peralatan medis |
| Materials | Material konstruksi |
| Components | Komponen crafting |
| Resources | Sumber daya |
| Quest Items | Item khusus |
| Miscellaneous | Item lainnya |

## 2.3 Item Properties

Setiap item dapat memiliki atribut:

| Property | Description |
|---|---|
| ID | Identitas unik item |
| Name | Nama item |
| Description | Deskripsi |
| Category | Kategori |
| Icon | Ikon UI |
| Model | Model 3D |
| Weight | Berat |
| Max Stack | Maksimum jumlah tumpukan |
| Value | Nilai item jika sistem perdagangan tersedia |
| Rarity | Tingkat kelangkaan |
| Usable | Dapat digunakan atau tidak |
| Droppable | Dapat dijatuhkan atau tidak |

Tidak semua item membutuhkan seluruh atribut tersebut.

---

# 3. Item Rarity

Rarity digunakan untuk membedakan kelangkaan item.

| Rarity | Description |
|---|---|
| Common | Sangat umum |
| Uncommon | Tidak terlalu umum |
| Rare | Sulit ditemukan |
| Epic | Sangat sulit ditemukan |
| Legendary | Sangat langka |

Rarity dapat memengaruhi:
- Peluang item ditemukan.
- Kualitas equipment.
- Nilai item.
- Kemungkinan mendapatkan item khusus.

Rarity tidak harus menentukan kekuatan item secara langsung.

---

# 4. Inventory System

## 4.1 Inventory Concept

Inventory merupakan tempat penyimpanan item milik pemain.

Sistem menggunakan slot-based inventory dengan batas kapasitas berat.

## 4.2 Inventory Properties

| Property | Description |
|---|---|
| Slots | Jumlah slot |
| Current Weight | Berat item saat ini |
| Max Weight | Kapasitas maksimum |
| Stack Size | Jumlah item dalam satu slot |
| Equipment Slots | Slot perlengkapan |

## 4.3 Inventory Rules

- Setiap item menggunakan slot.
- Item tertentu dapat ditumpuk.
- Item dengan kategori berbeda tidak dapat ditumpuk.
- Item yang sama dapat ditumpuk hingga Max Stack.
- Inventory memiliki batas berat.
- Backpack dapat meningkatkan kapasitas.
- Pemain tidak dapat mengambil item jika kapasitas tidak mencukupi.
- Item dapat dipindahkan ke storage.

## 4.4 Inventory Actions

| Action | Description |
|---|---|
| Inspect | Melihat informasi item |
| Use | Menggunakan item |
| Equip | Memasang equipment |
| Unequip | Melepas equipment |
| Drop | Menjatuhkan item |
| Split | Membagi stack |
| Combine | Menggabungkan stack |
| Transfer | Memindahkan item |
| Sort | Mengurutkan inventory |

## 4.5 Inventory Categories UI

UI inventory dapat dibagi menjadi:
- All.
- Weapons.
- Equipment.
- Food.
- Medical.
- Materials.
- Miscellaneous.

## 4.6 Backpack System

Backpack memberikan kapasitas tambahan.

Contoh:

| Backpack | Capacity Bonus |
|---|---:|
| Small Backpack | +10 kg |
| Medium Backpack | +20 kg |
| Large Backpack | +35 kg |
| Military Backpack | +45 kg |

Nilai kapasitas merupakan placeholder untuk balancing.

---

# 5. Storage System

Pemain dapat menyimpan item di fasilitas penyimpanan markas.

## 5.1 Storage Types

| Storage | Function |
|---|---|
| Wooden Box | Penyimpanan sederhana |
| Storage Cabinet | Penyimpanan umum |
| Weapon Locker | Penyimpanan senjata |
| Medical Cabinet | Penyimpanan obat |
| Food Storage | Penyimpanan makanan |
| Warehouse Storage | Penyimpanan kapasitas besar |

## 5.2 Storage Rules

- Storage memiliki kapasitas sendiri.
- Item dapat dipindahkan antara inventory dan storage.
- Storage tidak memiliki batasan berat pemain.
- Item tetap tersimpan setelah pemain meninggalkan markas.
- Storage dapat memiliki kategori khusus.
- Item tidak boleh hilang ketika map diubah atau game dimuat ulang.

---

# 6. Looting System

## 6.1 Looting Concept

Looting merupakan aktivitas mencari barang di lingkungan.

Pemain dapat menemukan item melalui berbagai objek dan lokasi.

## 6.2 Loot Sources

| Source | Possible Items |
|---|---|
| Cabinets | Food, Tools |
| Drawers | Documents, Small Items |
| Lockers | Equipment, Clothing |
| Medical Cabinets | Medical Supplies |
| Vehicles | Tools, Fuel, Components |
| Supermarket Shelves | Food, Drinks |
| Weapon Cabinets | Weapons, Ammunition |
| Corpses | Clothing, Miscellaneous |
| Supply Crates | Mixed Supplies |
| Ground Items | Random Items |

## 6.3 Loot Interaction

Alur looting:

```text
Approach Loot Container
        |
        v
Interact
        |
        v
Open Loot UI
        |
        v
Display Available Items
        |
        v
Select Item
        |
        v
Check Inventory Capacity
        |
        v
Transfer Item
        |
        v
Update Container