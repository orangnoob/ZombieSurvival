# 03 — CHARACTER DESIGN
## Zombie Survival 3D

**Dokumen:** Character Design  
**Versi:** 1.0.0  
**Status:** Draft  
**Engine:** Godot 4.x  
**Platform:** Android  
**Genre:** Action / Survival / Sandbox  
**Perspektif:** Full 3D Side Scrolling  
**Visual Style:** Stylized 3D  

---

# 1. Tujuan

Dokumen ini mendefinisikan desain karakter pemain, meliputi:

- Identitas dan penampilan karakter.
- Atribut dan status karakter.
- Movement dan animasi.
- Combat dan interaksi.
- Equipment dan perlengkapan.
- Skill dan progression.
- Sistem damage, injury, dan death.
- Kontrol karakter pada perangkat Android.

Karakter pemain menggunakan satu karakter utama yang sama sepanjang permainan.

---

# 2. Character Overview

## 2.1 Konsep Karakter

Pemain berperan sebagai survivor yang harus bertahan hidup di dunia yang dipenuhi zombie.

Karakter tidak memiliki kemampuan supernatural. Semua kemampuan berasal dari atribut, pengalaman, perlengkapan, dan skill yang dikembangkan selama permainan.

## 2.2 Identitas Karakter

| Properti | Deskripsi |
|---|---|
| Character Type | Human Survivor |
| Playable Character | 1 karakter utama |
| Gender | Belum ditentukan |
| Customization | Appearance dan Equipment |
| Perspective | 3D Side Scrolling |
| Control | Manual |
| Progression | Level dan Skill |
| Respawn | Main Base |
| Multiplayer | Tidak tersedia |

## 2.3 Desain Visual

Gaya visual menggunakan Stylized 3D dengan proporsi realistis yang disederhanakan.

Karakter harus:
- Mudah dikenali dari samping.
- Memiliki siluet yang jelas.
- Memiliki animasi yang mudah dibaca.
- Tidak terlalu detail agar ringan untuk Android.
- Mendukung pergantian pakaian dan equipment.

---

# 3. Character Attributes

Karakter memiliki atribut utama yang menentukan kemampuan bertahan hidup.

## 3.1 Primary Attributes

| Attribute | Fungsi |
|---|---|
| Health | Menentukan jumlah damage yang dapat diterima |
| Stamina | Digunakan untuk aktivitas fisik |
| Hunger | Menunjukkan tingkat kelaparan |
| Thirst | Menunjukkan tingkat kehausan |
| Fatigue | Menunjukkan tingkat kelelahan |
| Infection | Menunjukkan tingkat infeksi zombie |

## 3.2 Health

Health menentukan kondisi fisik karakter.

Ketentuan:
- Health berkurang ketika menerima damage.
- Health dapat dipulihkan menggunakan medical items.
- Health tidak otomatis pulih sepenuhnya.
- Health mencapai 0 akan menyebabkan karakter mati.

Contoh medical items:
- Bandage
- First Aid Kit
- Medicine
- Medical Supplies

## 3.3 Stamina

Stamina digunakan untuk aktivitas yang membutuhkan tenaga.

Aktivitas yang menggunakan stamina:
- Berlari.
- Melompat.
- Dodge.
- Heavy Attack.
- Aktivitas fisik tertentu.

Stamina akan pulih ketika karakter beristirahat atau melakukan aktivitas ringan.

## 3.4 Hunger

Hunger menunjukkan kebutuhan makanan.

Efek:
- Hunger meningkat seiring waktu.
- Makanan dapat mengurangi Hunger.
- Hunger tinggi dapat memberikan penalti stamina.
- Hunger ekstrem dapat menyebabkan penurunan Health.

## 3.5 Thirst

Thirst menunjukkan kebutuhan air.

Efek:
- Thirst meningkat seiring waktu.
- Minuman dan air bersih dapat mengurangi Thirst.
- Thirst tinggi mengurangi efektivitas stamina.
- Dehidrasi ekstrem dapat menyebabkan penurunan Health.

## 3.6 Fatigue

Fatigue menunjukkan tingkat kelelahan karakter.

Efek:
- Meningkat ketika karakter beraktivitas.
- Berlari dan bertarung dapat mempercepat kelelahan.
- Tidur atau beristirahat mengurangi Fatigue.
- Fatigue tinggi mengurangi efektivitas aktivitas fisik.

## 3.7 Infection

Infection menunjukkan tingkat infeksi akibat serangan zombie.

Efek:
- Beberapa serangan zombie berpotensi menyebabkan infeksi.
- Infection dapat meningkat secara bertahap.
- Medical items tertentu dapat membantu menangani infeksi.
- Infeksi berat dapat menyebabkan kondisi kritis.

Detail peluang infeksi, durasi, dan pengobatan akan ditentukan melalui balancing.

---

# 4. Character Movement

## 4.1 Movement States

| State | Deskripsi |
|---|---|
| Idle | Karakter diam |
| Walk | Berjalan |
| Run | Berlari |
| Jump | Melompat |
| Fall | Jatuh |
| Crouch | Bergerak dengan posisi merunduk |
| Dodge | Menghindari serangan |
| Climb | Memanjat objek tertentu |
| Interact | Melakukan interaksi |

Climb bersifat opsional dan hanya diterapkan jika desain level membutuhkannya.

## 4.2 Movement Rules

- Gerakan utama berlangsung secara horizontal.
- Karakter dapat bergerak ke kiri dan kanan.
- Jump digunakan untuk melewati rintangan.
- Crouch digunakan untuk bergerak lebih rendah.
- Dodge digunakan untuk menghindari serangan.
- Gerakan harus responsif terhadap kontrol touchscreen.
- Karakter harus memiliki batas area pergerakan sesuai desain map.

## 4.3 Movement Parameters

Parameter awal untuk pengembangan dan pengujian:

| Parameter | Nilai Awal |
|---|---:|
| Walk Speed | 3.0 m/s |
| Run Speed | 5.0 m/s |
| Crouch Speed | 1.5 m/s |
| Jump Velocity | 5.0 m/s |
| Dodge Duration | 0.4 detik |
| Dodge Cooldown | 1.0 detik |

**Catatan:** Nilai di atas merupakan placeholder untuk prototyping, bukan nilai final. Semua parameter harus dapat diubah melalui konfigurasi.

---

# 5. Character Combat

Combat menggunakan sistem real-time dengan kontrol manual.

## 5.1 Combat Actions

| Action | Deskripsi |
|---|---|
| Light Attack | Serangan cepat |
| Heavy Attack | Serangan kuat |
| Combo Attack | Kombinasi beberapa serangan |
| Block | Menahan serangan |
| Dodge | Menghindari serangan |
| Aim | Mengarahkan senjata jarak jauh |
| Shoot | Menembakkan senjata |
| Reload | Mengisi ulang amunisi |

Block dapat digunakan jika karakter menggunakan senjata atau perlengkapan yang mendukung pertahanan.

## 5.2 Melee Combat

Senjata melee digunakan untuk pertarungan jarak dekat.

Kategori:
- Fists
- Knife
- Bat
- Axe
- Crowbar
- Hammer
- Spear

Karakter dapat melakukan:
- Light Attack.
- Heavy Attack.
- Combo.
- Block jika senjata mendukung.
- Dodge.

Setiap senjata memiliki karakteristik berbeda.

## 5.3 Ranged Combat

Senjata ranged digunakan untuk menyerang zombie dari jarak jauh.

Kategori:
- Pistol
- Revolver
- Shotgun
- Rifle
- SMG
- Bow (opsional)

Mekanisme:
- Manual aiming.
- Shooting.
- Reloading.
- Ammunition management.
- Recoil.
- Weapon noise.

Tembakan dapat menarik perhatian zombie di sekitar karakter.

## 5.4 Combat Feedback

Setiap serangan harus memberikan feedback yang jelas.

Feedback meliputi:
- Hit animation.
- Damage indicator.
- Impact effect.
- Sound effect.
- Knockback.
- Stagger.
- Critical hit indicator.

---

# 6. Character Equipment

Karakter dapat menggunakan perlengkapan untuk meningkatkan kemampuan bertahan hidup.

## 6.1 Equipment Slots

| Slot | Fungsi |
|---|---|
| Head | Helm atau pelindung kepala |
| Body | Pakaian atau armor |
| Hands | Sarung tangan |
| Legs | Celana atau pelindung kaki |
| Feet | Sepatu atau boots |
| Main Hand | Senjata utama |
| Off Hand | Perlengkapan tangan kedua |
| Backpack | Tas penyimpanan |

Jumlah slot dan aturan equipment dapat disesuaikan selama pengembangan.

## 6.2 Equipment Properties

Setiap equipment dapat memiliki atribut:

- Defense
- Weight
- Durability
- Movement Modifier
- Stamina Modifier
- Special Effect

Contoh:

| Equipment | Effect |
|---|---|
| Helmet | Mengurangi damage kepala |
| Body Armor | Mengurangi damage tubuh |
| Gloves | Memberikan perlindungan tangan |
| Boots | Memberikan perlindungan kaki |
| Backpack | Menambah kapasitas inventory |

Equipment berat dapat mengurangi kecepatan atau meningkatkan konsumsi stamina.

---

# 7. Character Inventory

Inventory merupakan tempat penyimpanan item milik karakter.

## 7.1 Inventory Categories

| Category | Contoh |
|---|---|
| Weapons | Axe, Knife, Pistol |
| Ammunition | Bullets, Shells |
| Food | Canned Food, Meat |
| Drinks | Water, Juice |
| Medical | Bandage, Medicine |
| Materials | Wood, Metal, Stone |
| Tools | Hammer, Wrench |
| Equipment | Helmet, Armor |
| Miscellaneous | Key, Documents |

## 7.2 Inventory Rules

- Inventory menggunakan sistem slot.
- Item tertentu dapat ditumpuk.
- Setiap item memiliki berat.
- Kapasitas inventory dibatasi.
- Backpack dapat meningkatkan kapasitas.
- Item dapat dipindahkan, digunakan, dibuang, atau disimpan.
- Item yang digunakan harus mengurangi jumlah inventory sesuai kebutuhan.

Detail sistem inventory dijelaskan pada `02_GAMEPLAY_SYSTEMS.md`.

---

# 8. Character Skills

Karakter dapat meningkatkan kemampuan melalui sistem progression.

## 8.1 Skill Categories

| Category | Skill | Effect |
|---|---|---|
| Combat | Melee Damage | Meningkatkan damage melee |
| Combat | Ranged Accuracy | Meningkatkan akurasi |
| Combat | Reload Speed | Mempercepat reload |
| Combat | Defense | Meningkatkan pertahanan |
| Survival | Endurance | Meningkatkan efektivitas stamina |
| Survival | Vitality | Meningkatkan kemampuan bertahan |
| Survival | Nutrition | Mengurangi kebutuhan makanan |
| Survival | Hydration | Mengurangi kebutuhan air |
| Crafting | Crafting Efficiency | Meningkatkan efisiensi crafting |
| Crafting | Repair | Meningkatkan kemampuan memperbaiki |
| Scavenging | Looting | Meningkatkan efisiensi pencarian |
| Scavenging | Resource Gathering | Meningkatkan hasil pengumpulan |

## 8.2 Skill Progression

Sistem progression:
1. Karakter mendapatkan XP.
2. XP meningkatkan level.
3. Level tertentu memberikan Skill Points.
4. Skill Points digunakan untuk meningkatkan kemampuan.
5. Skill yang ditingkatkan memberikan bonus sesuai kategorinya.

## 8.3 Skill Balance

- Skill tidak boleh membuat karakter terlalu kuat.
- Peningkatan harus terasa secara bertahap.
- Pemain harus menentukan prioritas perkembangan karakter.
- Skill tidak boleh menghilangkan kebutuhan survival.

---

# 9. Character Damage & Injury

Karakter dapat menerima damage dari berbagai sumber.

## 9.1 Damage Sources

| Source | Deskripsi |
|---|---|
| Zombie Attack | Serangan zombie |
| Fall Damage | Jatuh dari ketinggian |
| Environmental Damage | Bahaya lingkungan |
| Explosion | Ledakan |
| Special Attack | Serangan khusus zombie |

## 9.2 Body Damage

Sistem damage berdasarkan bagian tubuh dapat dikembangkan secara bertahap.

Bagian tubuh:
- Head
- Torso
- Arms
- Legs

Efek yang memungkinkan:
- Head damage memberikan damage lebih besar.
- Arm injury mengurangi efektivitas serangan.
- Leg injury mengurangi kecepatan gerakan.
- Torso damage memengaruhi Health utama.

Sistem injury tidak harus tersedia pada MVP.

## 9.3 Status Effects

| Effect | Description |
|---|---|
| Bleeding | Health berkurang secara bertahap |
| Infection | Kondisi infeksi |
| Exhausted | Stamina sulit dipulihkan |
| Dehydrated | Penalti akibat kekurangan air |
| Starving | Penalti akibat kekurangan makanan |
| Injured | Penalti akibat cedera |

Status effects harus memiliki indikator visual dan informasi yang jelas pada UI.

---

# 10. Character Death & Respawn

## 10.1 Death Condition

Karakter mati ketika Health mencapai 0 atau kondisi kematian lain yang ditentukan oleh gameplay.

## 10.2 Respawn Rules

Setelah mati:
1. Permainan menampilkan Death Screen.
2. Pemain dapat melakukan respawn.
3. Karakter muncul kembali di Main Base.
4. Sebagian item inventory hilang.
5. Item tertentu dapat tertinggal di lokasi kematian.
6. Kondisi dunia dan markas tetap tersimpan.

## 10.3 Death Penalty

| Element | Result |
|---|---|
| Character | Respawn di markas |
| Inventory | Sebagian item hilang |
| Dropped Items | Berpotensi tertinggal di lokasi kematian |
| Base | Tidak mengalami reset |
| Survivor NPC | Tetap beraktivitas |
| World Progress | Tetap tersimpan |

Detail persentase kehilangan item dan mekanisme pengambilan kembali akan ditentukan melalui balancing.

---

# 11. Character Animation

Animasi harus mendukung semua aktivitas utama karakter.

## 11.1 Basic Animations

| Animation | Priority |
|---|---|
| Idle | P0 |
| Walk | P0 |
| Run | P0 |
| Jump | P0 |
| Fall | P0 |
| Melee Attack | P0 |
| Hit Reaction | P0 |
| Death | P0 |
| Dodge | P1 |
| Crouch | P1 |
| Block | P1 |
| Reload | P1 |
| Aim | P1 |
| Shoot | P1 |
| Interact | P1 |
| Climb | P2 |

Priority:
- P0: Wajib untuk MVP.
- P1: Penting untuk gameplay lanjutan.
- P2: Opsional.

## 11.2 Animation Rules

- Animasi harus mengikuti state karakter.
- Gerakan tidak boleh menghasilkan animasi yang saling bertabrakan.
- Transisi antaranimasi harus halus.
- Combat animation harus memiliki timing hit yang konsisten.
- Animasi harus tetap terbaca dari perspektif side-scrolling.

---

# 12. Mobile Character Controls

Kontrol dirancang untuk perangkat Android dengan orientasi landscape.

## 12.1 Control Layout

| Control | Position | Function |
|---|---|---|
| Virtual Joystick | Left | Bergerak |
| Attack | Right | Serangan |
| Aim | Right | Mengarahkan senjata |
| Jump | Right | Melompat |
| Dodge | Right | Menghindar |
| Reload | Right | Reload senjata |
| Interact | Contextual | Interaksi |
| Crouch | Right | Merunduk |

## 12.2 Control Requirements

- Tombol mudah dijangkau.
- Ukuran tombol sesuai layar touchscreen.
- Tidak menghalangi area pandang utama.
- Mendukung beberapa input secara bersamaan.
- Tombol Interact muncul ketika ada objek yang dapat digunakan.
- Layout dapat disesuaikan jika diperlukan.

## 12.3 Input Priority

Ketika beberapa tombol ditekan bersamaan, sistem harus menentukan prioritas aksi.

Contoh:
- Attack tidak boleh aktif ketika karakter sedang mati.
- Reload tidak dapat dilakukan ketika senjata tidak memiliki mekanisme reload.
- Dodge membutuhkan stamina yang cukup.
- Interact tidak boleh mengganggu aksi combat yang sedang berlangsung.

---

# 13. Camera & Character Presentation

## 13.1 Camera Behavior

Kamera menggunakan Follow Camera dengan sedikit rotasi.

Ketentuan:
- Karakter tetap terlihat jelas.
- Kamera mengikuti pergerakan karakter.
- Pergerakan kamera halus.
- Kamera tidak boleh terlalu sering berubah arah.
- Area penting di sekitar karakter harus tetap terlihat.

## 13.2 Character Facing

Karakter harus menghadap arah pergerakan atau arah serangan.

Aturan:
- Bergerak ke kiri: menghadap kiri.
- Bergerak ke kanan: menghadap kanan.
- Aim dapat menentukan arah senjata.
- Animasi serangan harus mengikuti arah target.

---

# 14. Character Technical Architecture

Implementasi karakter menggunakan Godot 4.x dan GDScript.

## 14.1 Suggested Scene Structure

```text
Player/
├── Player.tscn
├── Player.gd
├── Components/
│   ├── HealthComponent.gd
│   ├── StaminaComponent.gd
│   ├── SurvivalComponent.gd
│   ├── CombatComponent.gd
│   ├── InventoryComponent.gd
│   ├── EquipmentComponent.gd
│   └── ExperienceComponent.gd
├── Visual/
│   ├── CharacterModel
│   ├── AnimationPlayer
│   └── AnimationTree
├── Collision/
│   └── CollisionShape3D
└── Audio/
    └── AudioStreamPlayer3D