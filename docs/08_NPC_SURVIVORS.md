# 08 — NPC SURVIVORS
## Zombie Survival 3D

**Dokumen:** NPC Survivors Design  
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

Dokumen ini mendefinisikan sistem survivor NPC yang dapat ditemukan, direkrut, dikelola, dan ditugaskan untuk membantu pemain bertahan hidup.

Survivor merupakan bagian penting dari pengembangan markas. Mereka dapat membantu mengumpulkan resource, membuat barang, menjaga markas, merawat karakter, dan mempertahankan markas dari serangan zombie.

Cakupan:
- Survivor concept.
- NPC attributes.
- Survivor recruitment.
- Survivor management.
- Job assignment.
- NPC behavior.
- Relationship and morale.
- Needs and survival.
- Combat and defense.
- NPC progression.
- Death and injury.
- Technical architecture.

---

# 2. Survivor Overview

## 2.1 Survivor Concept

Survivor merupakan manusia yang berhasil bertahan hidup setelah terjadinya zombie apocalypse.

Pemain dapat menemukan survivor selama eksplorasi dan mengajak mereka bergabung dengan kelompoknya.

Setiap survivor memiliki kemampuan, karakteristik, dan kebutuhan berbeda.

Survivor bukan sekadar dekorasi markas. Mereka harus memiliki fungsi nyata dalam gameplay.

## 2.2 Survivor Characteristics

| Element | Description |
|---|---|
| NPC Type | Human Survivor |
| Recruitment | Available |
| Maximum Population | Configurable |
| Main Location | Main Base |
| Job Assignment | Available |
| Combat | Available |
| Inventory | Individual Inventory |
| Needs | Hunger, Thirst, Fatigue |
| Progression | Skill Development |
| Death | Possible |
| Multiplayer | Not Available |

## 2.3 Design Principles

1. Setiap survivor harus memiliki fungsi yang jelas.
2. Survivor memiliki kemampuan dan kelemahan berbeda.
3. Pemain harus mengelola kebutuhan survivor.
4. Jumlah survivor harus dibatasi berdasarkan kapasitas markas.
5. Survivor harus dapat bekerja secara otomatis.
6. Survivor tidak boleh membutuhkan terlalu banyak micro-management.
7. Sistem NPC harus ringan untuk perangkat Android.

---

# 3. Survivor Attributes

Setiap survivor memiliki atribut yang menentukan kemampuan mereka.

## 3.1 Basic Attributes

| Attribute | Description |
|---|---|
| Health | Kondisi kesehatan |
| Stamina | Kemampuan aktivitas fisik |
| Hunger | Tingkat kelaparan |
| Thirst | Tingkat kehausan |
| Fatigue | Tingkat kelelahan |
| Morale | Kondisi semangat |
| Infection | Tingkat infeksi |

## 3.2 Skill Attributes

| Skill | Function |
|---|---|
| Combat | Kemampuan bertarung |
| Shooting | Kemampuan menggunakan senjata api |
| Melee | Kemampuan menggunakan senjata melee |
| Crafting | Kemampuan membuat barang |
| Farming | Kemampuan bertani |
| Medical | Kemampuan medis |
| Scavenging | Kemampuan mencari resource |
| Repair | Kemampuan memperbaiki struktur |
| Guarding | Kemampuan menjaga markas |

## 3.3 Attribute Range

Untuk mempermudah balancing, skill dapat menggunakan skala 1–100.

| Range | Classification |
|---|---|
| 1–20 | Very Low |
| 21–40 | Low |
| 41–60 | Average |
| 61–80 | High |
| 81–100 | Expert |

Nilai awal setiap survivor dapat berbeda.

## 3.4 Survivor Traits

Survivor dapat memiliki trait khusus.

Contoh:

| Trait | Effect |
|---|---|
| Strong | Bonus kemampuan fisik |
| Fast Learner | XP skill meningkat |
| Doctor | Bonus Medical |
| Engineer | Bonus Repair dan Crafting |
| Farmer | Bonus Farming |
| Scavenger | Bonus pencarian resource |
| Brave | Tidak mudah panik |
| Coward | Efektivitas bertarung menurun saat terancam |
| Night Owl | Lebih efektif bekerja malam hari |
| Lazy | Produktivitas kerja lebih rendah |

Trait harus memberikan kelebihan dan kekurangan yang seimbang.

---

# 4. Survivor Recruitment

## 4.1 Recruitment Concept

Pemain dapat menemukan survivor di berbagai lokasi eksplorasi.

Survivor dapat direkrut untuk bergabung dengan kelompok pemain.

## 4.2 Recruitment Sources

Survivor dapat ditemukan melalui:

- Abandoned Houses.
- Hospitals.
- Police Stations.
- Supermarkets.
- Survivor Camps.
- Military Outposts.
- Distress Signals.
- Random World Events.

## 4.3 Recruitment Methods

| Method | Description |
|---|---|
| Rescue | Menyelamatkan survivor |
| Random Encounter | Bertemu survivor saat eksplorasi |
| Distress Signal | Menemukan survivor melalui sinyal darurat |
| Special Event | Bergabung setelah menyelesaikan event |
| Recruitment Mission | Menyelesaikan misi khusus |

## 4.4 Recruitment Flow

```text
Explore Location
      |
      v
Find Survivor
      |
      v
Interact
      |
      v
Recruitment Dialogue
      |
      v
Check Base Capacity
      |
      v
Recruitment Decision
      |
      v
Survivor Joins Group
      |
      v
Assign To Main Base