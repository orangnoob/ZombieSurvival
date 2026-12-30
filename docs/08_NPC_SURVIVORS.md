# 08 — NPC SURVIVORS
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.1 |
| Status | Planned — pasca-MVP |
| Engine | Godot 4.x |
| Platform | Android |

## 1. Tujuan

Survivor adalah NPC manusia yang dapat ditemukan, direkrut, ditempatkan di markas, dan diberi pekerjaan. Sistem ini direncanakan setelah core gameplay dan save/load stabil. NPC tidak termasuk persyaratan MVP.

## 2. Prinsip desain

- Survivor harus memberikan fungsi gameplay yang nyata.
- Jumlah NPC dibatasi berdasarkan performa dan kapasitas markas.
- Otomasi mengurangi micro-management.
- Kebutuhan survivor harus mudah dipahami.
- Aktivitas NPC tidak boleh menghasilkan resource tanpa aturan waktu, biaya, dan batas produksi.
- NPC dan assignment harus tersimpan konsisten.

## 3. Atribut survivor

**Kondisi**
- Health
- Hunger
- Thirst
- Fatigue
- Infection (jika sistem infeksi aktif)
- Morale (opsional, belum dikunci)

**Skill**
- Combat
- Shooting
- Melee
- Crafting
- Farming
- Medical
- Scavenging
- Repair
- Guarding

Skill dapat menggunakan rentang 1–100 untuk kemudahan balancing. Rentang ini adalah skala desain, bukan nilai yang harus langsung dipakai di UI.

## 4. Traits

Contoh trait:
- Strong: bonus pekerjaan fisik.
- Fast Learner: peningkatan skill lebih cepat.
- Doctor: bonus pekerjaan medis.
- Engineer: bonus repair/crafting.
- Farmer: bonus farming.
- Scavenger: bonus pencarian resource.
- Brave: lebih stabil saat ancaman.
- Coward: performa turun ketika terancam.
- Night Owl: bonus pada jadwal malam.

Trait harus memiliki efek terukur dan tidak boleh hanya menjadi label kosmetik. Trait negatif harus dijelaskan kepada pemain.

## 5. Recruitment

Sumber pertemuan:
- Residential buildings
- Hospital
- Police station
- Survivor camp
- Distress signal
- Random encounter
- Mission/event khusus

Alur:
1. Temukan survivor.
2. Interaksi dan tampilkan kondisi/permintaan.
3. Jalankan rescue atau syarat recruitment bila ada.
4. Periksa kapasitas markas.
5. Minta konfirmasi pemain.
6. Tambahkan survivor ke roster.
7. Spawn/transport ke markas sesuai aturan perjalanan.

Recruitment gagal jika kapasitas penuh; survivor tidak boleh menghilang tanpa penjelasan.

## 6. Job assignment

| Job | Fungsi | Kebutuhan |
|---|---|---|
| Guard | Membantu pertahanan | Pos/area guard, equipment jika diperlukan |
| Farmer | Menghasilkan makanan | Farm, seed, waktu |
| Crafter | Membantu produksi | Fasilitas dan material |
| Medic | Mendukung pemulihan | Medical station dan supplies |
| Scavenger | Menghasilkan loot/resource | Misi, waktu, risiko |
| Repairman | Memperbaiki struktur | Material dan akses struktur |

Produksi harus menghitung skill, durasi, kebutuhan fasilitas, dan konsumsi resource. Scavenging tidak boleh menghasilkan item langka secara gratis tanpa risiko atau batas.

## 7. Needs dan morale

Hunger, thirst, dan fatigue dapat memengaruhi efisiensi kerja. Jika kebutuhan tidak terpenuhi, survivor dapat berhenti bekerja atau mengalami penalti. Morale merupakan fitur opsional; implementasikan hanya jika memiliki konsekuensi gameplay yang jelas.

## 8. Combat dan keselamatan

Survivor dapat membantu pertahanan setelah sistem combat NPC tersedia. Aturan:
- NPC harus memiliki target dan jangkauan yang jelas.
- Ammunition dan durability dikelola secara konsisten.
- NPC tidak boleh menembak melalui obstacle.
- State injured/dead harus ditangani secara eksplisit.
- Jangan membuat NPC ikut combat pada map yang tidak sedang dimuat tanpa simulasi abstrak yang terdefinisi.

## 9. Population dan housing

Kapasitas survivor dipengaruhi fasilitas living dan batas performa. Nilai maksimum belum ditentukan. Roster harus memiliki ID stabil dan tidak bergantung pada urutan node dalam scene.

## 10. Progression

Skill dapat berkembang dari pekerjaan yang dilakukan. Batas kenaikan, XP, dan trait baru belum dikunci. Hindari progression otomatis yang membuat survivor menjadi ahli semua bidang.

## 11. Implementasi Godot

Struktur konseptual:
- `SurvivorDefinition`: data awal/trait.
- `SurvivorState`: kondisi runtime dan skill.
- `SurvivorBrain`: state dan keputusan.
- `JobDefinition`: kebutuhan dan output pekerjaan.
- `SurvivorRoster`: daftar survivor yang direkrut.
- `BaseJobManager`: assignment dan simulasi produksi.

Gunakan Resource untuk definisi statis dan data serializable untuk state. UI mengirim assignment command; tidak mengubah skill atau resource secara langsung.

## 12. Save/load

Simpan survivor ID, definition ID, health, needs, skill, trait IDs, job assignment, inventory/equipment bila digunakan, dan status. Pastikan perubahan versi data memiliki migrasi/default value.

## 13. Kriteria penerimaan milestone NPC

- [ ] Survivor dapat ditemukan dan direkrut.
- [ ] Batas kapasitas diterapkan.
- [ ] Job assignment dapat dibuat/diubah/dihapus.
- [ ] Produksi mengonsumsi kebutuhan/material yang benar.
- [ ] NPC tidak menghasilkan resource ganda saat reload.
- [ ] Status survivor bertahan setelah save/load.
- [ ] AI tidak softlock dan tidak mengganggu performa Android.

**Status:** planned. Detail dialog, morale, combat NPC, death, dan angka kapasitas belum dikunci.
