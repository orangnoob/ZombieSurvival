
# Zombie Survival 3D — Gameplay Systems

| Informasi | Detail |
|---|---|
| Document | Gameplay Systems |
| Document Version | 1.0 |
| Project | Zombie Survival 3D |
| Engine | Godot 4.x |
| Language | GDScript |
| Platform | Android |
| Status | Design Specification |

---

# 1. OVERVIEW

Dokumen ini mendefinisikan seluruh sistem gameplay Zombie Survival 3D.

Setiap sistem harus memiliki fungsi yang jelas, saling terintegrasi, dan mengikuti konsep utama game.

## Core Gameplay Pillars

1. Survival — Memenuhi kebutuhan hidup.
2. Exploration — Menjelajahi berbagai lokasi.
3. Combat — Melawan zombie secara manual.
4. Looting — Mengumpulkan resource.
5. Crafting — Membuat perlengkapan.
6. Building — Mengembangkan markas.
7. Management — Mengelola survivor.
8. Defense — Mempertahankan markas.
9. Progression — Mengembangkan kemampuan pemain.

---

# 2. GAMEPLAY LOOP

## 2.1 Main Gameplay Loop

```text
START GAME
    |
    v
SELECT BASE LOCATION
    |
    v
START SURVIVAL
    |
    v
BASE PREPARATION
    |
    v
SELECT EXPLORATION LOCATION
    |
    v
TRAVEL TO LOCATION
    |
    v
EXPLORE AND LOOT
    |
    v
FIGHT OR AVOID ZOMBIES
    |
    v
COLLECT RESOURCES
    |
    v
RETURN TO BASE
    |
    v
STORE RESOURCES
    |
    v
CRAFT AND BUILD
    |
    v
MANAGE SURVIVORS
    |
    v
DEFEND BASE
    |
    v
REPEAT
```

## 2.2 Gameplay Session

Satu sesi permainan terdiri dari:

- Persiapan.
- Eksplorasi.
- Pengumpulan resource.
- Combat.
- Kembali ke markas.
- Pengembangan markas.
- Pertahanan.

Pemain bebas menentukan berapa lama ingin melakukan eksplorasi sebelum kembali.

---

# 3. CHARACTER SYSTEM

## 3.1 Character Attributes

| Attribute | Description |
|---|---|
| Health | Kondisi kesehatan |
| Stamina | Energi aktivitas fisik |
| Hunger | Kebutuhan makanan |
| Thirst | Kebutuhan air |
| Fatigue | Tingkat kelelahan |
| Infection | Kondisi infeksi |

## 3.2 Character Actions

- Idle
- Walk
- Run
- Jump
- Crouch
- Dodge
- Attack
- Aim
- Shoot
- Reload
- Interact
- Climb (optional)

## 3.3 Character Status

Karakter dapat mengalami kondisi:

- Healthy
- Hungry
- Thirsty
- Exhausted
- Injured
- Bleeding
- Infected

Setiap kondisi memiliki efek berbeda terhadap gameplay.

## 3.4 Stamina Consumption

Stamina digunakan ketika:

- Running.
- Jumping.
- Dodging.
- Heavy Attacking.
- Blocking.
- Melakukan aktivitas fisik tertentu.

Stamina akan pulih ketika karakter beristirahat dan tidak melakukan aktivitas berat.

---

# 4. MOVEMENT SYSTEM

## 4.1 Movement Direction

Karakter bergerak pada jalur side-scrolling.

Sumbu gerakan utama:

- Horizontal: kiri dan kanan.
- Vertical: gerakan kedalaman lingkungan yang dibatasi sesuai desain map.
- Upward: jump dan climbing jika tersedia.

Kamera tetap mengikuti karakter dari perspektif samping.

## 4.2 Movement Modes

| Mode | Description |
|---|---|
| Idle | Tidak bergerak |
| Walking | Bergerak normal |
| Running | Bergerak cepat |
| Jumping | Melompat |
| Crouching | Bergerak rendah |
| Dodging | Menghindari serangan |

## 4.3 Movement Rules

- Running menggunakan stamina.
- Jumping menggunakan stamina.
- Gerakan harus memiliki acceleration dan deceleration.
- Karakter tidak boleh menembus collision.
- Animasi harus mengikuti kecepatan gerakan.
- Arah karakter menyesuaikan arah gerakan.

---

# 5. CAMERA SYSTEM

## 5.1 Camera Behavior

- Follow Player.
- Side View.
- Slight Rotation.
- Smooth Follow.
- Camera Boundary.
- Camera Transition.

## 5.2 Camera Rules

- Kamera tidak berputar bebas.
- Karakter harus tetap terlihat dengan jelas.
- Kamera tidak boleh bergerak terlalu cepat.
- Kamera harus mempertahankan komposisi visual.
- Area eksplorasi harus terlihat cukup luas.

---

# 6. COMBAT SYSTEM

## 6.1 Combat Philosophy

Combat menggunakan real-time manual control.

Pemain harus menentukan:

- Kapan menyerang.
- Kapan menghindar.
- Kapan melakukan reload.
- Kapan menggunakan melee.
- Kapan menggunakan firearm.
- Kapan harus melarikan diri.

Auto combat tidak menjadi mekanik utama.

## 6.2 Melee Combat

Fitur:

- Light Attack.
- Heavy Attack.
- Combo Attack.
- Block.
- Dodge.
- Knockback.
- Critical Hit.
- Weapon Durability.

### Melee Rules

- Setiap senjata memiliki damage berbeda.
- Serangan menggunakan hitbox.
- Heavy Attack membutuhkan stamina lebih banyak.
- Serangan tertentu dapat membuat zombie stagger.
- Senjata bisa mengalami kerusakan.

## 6.3 Ranged Combat

Fitur:

- Manual Aiming.
- Shooting.
- Reloading.
- Recoil.
- Ammunition.
- Weapon Durability.

### Ranged Rules

- Peluru harus tersedia.
- Menembak mengurangi amunisi.
- Reload membutuhkan waktu.
- Suara tembakan dapat menarik zombie.
- Senjata tertentu memiliki jangkauan berbeda.

## 6.4 Damage Calculation

Damage dipengaruhi oleh:

- Base Weapon Damage.
- Target Resistance.
- Armor.
- Critical Hit.
- Damage Multiplier.

Rumus dasar:

```text
Final Damage =
Base Damage × Damage Multiplier × Resistance Modifier
```

Nilai final harus dibatasi agar tidak menghasilkan damage negatif.

## 6.5 Combat Feedback

Setiap serangan harus memberikan feedback:

- Hit Animation.
- Damage Indicator (optional).
- Hit Sound.
- Knockback.
- Stagger.
- Screen Feedback.

---

# 7. ZOMBIE AI SYSTEM

## 7.1 Zombie Types

| Type | Behavior |
|---|---|
| Walker | Lambat dan menyerang jarak dekat |
| Runner | Cepat mengejar pemain |
| Crawler | Bergerak rendah |
| Tank | Kuat dan lambat |
| Screamer | Memanggil zombie lain |
| Spitter | Menyerang dari jarak jauh |
| Armored | Memiliki pertahanan tinggi |
| Mutant | Kemampuan khusus |

## 7.2 Zombie States

```text
IDLE
  |
  v
PATROL
  |
  v
DETECT
  |
  v
CHASE
  |
  v
ATTACK
  |
  v
RECOVER
  |
  v
CHASE / SEARCH
```

Additional states:

- Stunned.
- Knockback.
- Dead.

## 7.3 Detection System

Zombie dapat mendeteksi pemain melalui:

### Vision
- Jarak pandang.
- Field of View.
- Line of Sight.
- Obstacle Detection.

### Hearing
- Gunshot.
- Running.
- Breaking Objects.
- Environmental Noise.

## 7.4 Zombie Horde

Zombie dapat berkumpul dan menyerang dalam kelompok.

Horde behavior:

- Investigate Noise.
- Follow Target.
- Group Movement.
- Attack Base.
- Break Barricade.

Jumlah zombie harus disesuaikan dengan performa Android.

---

# 8. SURVIVAL SYSTEM

## 8.1 Hunger

Hunger berkurang seiring waktu.

Efek ketika terlalu rendah:

- Stamina Recovery berkurang.
- Maximum Stamina dapat menurun.
- Kondisi karakter memburuk jika dibiarkan.

## 8.2 Thirst

Thirst berkurang seiring waktu.

Efek:

- Stamina Recovery berkurang.
- Running Efficiency menurun.
- Kondisi kesehatan dapat memburuk.

## 8.3 Fatigue

Fatigue meningkat karena aktivitas.

Cara mengurangi:

- Tidur.
- Beristirahat.
- Menggunakan fasilitas markas.

## 8.4 Infection

Infeksi dapat diperoleh melalui kejadian tertentu seperti serangan zombie.

Efek dan pengobatan harus dikembangkan sebagai sistem terpisah.

## 8.5 Survival Design Rules

- Kebutuhan tidak boleh turun terlalu cepat.
- Pemain harus memiliki waktu mencari resource.
- Kesulitan meningkat secara bertahap.
- Setiap kondisi harus memiliki indikator UI.
- Efek status harus dapat dipahami pemain.

---

# 9. INVENTORY SYSTEM

## 9.1 Inventory Structure

Inventory menggunakan slot.

Setiap item memiliki:

- Item ID.
- Item Name.
- Description.
- Category.
- Icon.
- Weight.
- Stack Limit.
- Rarity.
- Item Type.

## 9.2 Inventory Features

- Add Item.
- Remove Item.
- Move Item.
- Split Stack.
- Merge Stack.
- Drop Item.
- Equip Item.
- Unequip Item.
- Sort Inventory.

## 9.3 Equipment Slots

- Head.
- Body.
- Backpack.
- Primary Weapon.
- Secondary Weapon.
- Melee Weapon.
- Consumable.

## 9.4 Weight System

Inventory dapat memiliki batas kapasitas berat.

Ketika kapasitas terlampaui:

- Movement dapat melambat.
- Stamina Consumption meningkat.
- Pemain tidak dapat mengambil item tambahan jika melewati batas.

---

# 10. LOOTING SYSTEM

## 10.1 Loot Sources

- Containers.
- Cabinets.
- Drawers.
- Vehicles.
- Corpses.
- Supply Boxes.
- Ground Items.

## 10.2 Loot Categories

- Food.
- Drink.
- Medical.
- Materials.
- Weapons.
- Ammunition.
- Tools.
- Equipment.
- Components.

## 10.3 Loot Rarity

- Common.
- Uncommon.
- Rare.
- Epic.
- Legendary.

## 10.4 Loot Rules

- Setiap lokasi memiliki loot table.
- Loot disesuaikan dengan karakteristik lokasi.
- Loot tidak selalu sama.
- Loot tertentu hanya muncul di lokasi khusus.
- Loot respawn mengikuti aturan dunia.

---

# 11. WEAPON SYSTEM

## 11.1 Weapon Categories

### Melee
- Knife.
- Machete.
- Axe.
- Crowbar.
- Baseball Bat.
- Spear.

### Firearms
- Pistol.
- Revolver.
- Shotgun.
- Rifle.
- Sniper Rifle.

## 11.2 Weapon Attributes

- Damage.
- Attack Speed.
- Range.
- Durability.
- Weight.
- Noise.
- Magazine Capacity.
- Reload Time.

Setiap senjata harus memiliki karakteristik dan kegunaan berbeda.

---

# 12. CRAFTING SYSTEM

## 12.1 Crafting Requirements

Setiap resep memiliki:

- Recipe ID.
- Item Result.
- Required Materials.
- Required Quantity.
- Crafting Duration.
- Required Facility.
- Unlock Requirement.

## 12.2 Crafting Locations

| Facility | Function |
|---|---|
| Basic Workbench | Peralatan dasar |
| Advanced Workshop | Senjata dan komponen |
| Medical Station | Perlengkapan medis |
| Furnace | Material olahan |
| Campfire | Makanan |

## 12.3 Crafting Rules

- Material harus tersedia.
- Fasilitas harus tersedia jika dibutuhkan.
- Resep harus terbuka.
- Crafting dapat memiliki durasi.
- Hasil crafting masuk ke inventory atau storage.

---

# 13. BASE BUILDING SYSTEM

## 13.1 Building Mode

Pemain dapat masuk ke Build Mode melalui UI.

Workflow:

1. Open Build Mode.
2. Select Structure.
3. Show Placement Preview.
4. Snap to Grid.
5. Validate Placement.
6. Check Materials.
7. Confirm.
8. Place Structure.

## 13.2 Building Categories

### Defense
- Wooden Wall.
- Metal Wall.
- Door.
- Gate.
- Watchtower.
- Spike Trap.
- Electric Trap.

### Production
- Farm.
- Workshop.
- Furnace.
- Water Collector.

### Storage
- Storage Box.
- Large Storage.

### Living
- Bed.
- Shelter.
- Sleeping Area.

### Utility
- Generator.
- Medical Station.
- Radio Station.

## 13.3 Building Mechanics

- Grid Snapping.
- Rotation.
- Placement Validation.
- Collision Detection.
- Resource Consumption.
- Building Health.
- Repair.
- Upgrade.
- Destruction.

## 13.4 Building Rules

- Bangunan tidak boleh saling menembus.
- Bangunan harus berada di area yang diperbolehkan.
- Material harus mencukupi.
- Struktur tertentu membutuhkan fondasi.
- Bangunan dapat rusak akibat serangan zombie.

---

# 14. BASE MANAGEMENT SYSTEM

## 14.1 Base Resources

- Food.
- Water.
- Wood.
- Stone.
- Metal.
- Fuel.
- Components.

## 14.2 Base Facilities

- Storage.
- Workshop.
- Farm.
- Water Collector.
- Generator.
- Medical Station.
- Watchtower.

## 14.3 Base Management

Pemain dapat:

- Melihat resource.
- Mengelola fasilitas.
- Mengatur produksi.
- Mengatur survivor.
- Memperbaiki bangunan.
- Mengembangkan pertahanan.

---

# 15. NPC SURVIVOR SYSTEM

## 15.1 Recruitment

Survivor dapat ditemukan melalui:

- Exploration.
- Rescue Missions.
- Random Encounters.
- Radio Signals.

## 15.2 Survivor Attributes

- Health.
- Hunger.
- Thirst.
- Combat.
- Crafting.
- Farming.
- Medical.
- Scavenging.

## 15.3 Survivor Jobs

- Guard.
- Farmer.
- Crafter.
- Medic.
- Scavenger.
- Repairman.

## 15.4 Survivor Management

- Recruitment.
- Job Assignment.
- Housing.
- Food Consumption.
- Water Consumption.
- Skill Development.
- Health Management.

---

# 16. BASE DEFENSE SYSTEM

## 16.1 Defense Mechanics

Zombie dapat menyerang markas.

Pemain dapat menggunakan:

- Walls.
- Doors.
- Gates.
- Traps.
- Watchtowers.
- Armed Survivors.

## 16.2 Zombie Attack

Serangan dapat terjadi melalui:

- Random Horde.
- Night Events.
- Noise Attraction.
- Scripted Events.

## 16.3 Defense Rules

- Bangunan memiliki Health.
- Zombie dapat menyerang struktur.
- Survivor Guard dapat membantu pertahanan.
- Trap menggunakan durability atau resource.
- Pemain dapat memperbaiki struktur.

---

# 17. TIME SYSTEM

## 17.1 Time Cycle

- Morning.
- Day.
- Evening.
- Night.

## 17.2 Time Mechanics

Waktu memengaruhi:

- Lighting.
- Visibility.
- Zombie Activity.
- Exploration Risk.
- Base Defense Events.

Durasi waktu dan tingkat bahaya akan ditentukan melalui balancing.

---

# 18. WORLD EVENT SYSTEM

Planned events:

| Event | Description |
|---|---|
| Zombie Horde | Serangan kelompok zombie |
| Supply Drop | Kemunculan persediaan |
| Distress Signal | Sinyal survivor |
| Resource Discovery | Lokasi resource khusus |
| Base Attack | Serangan markas |
| Special Encounter | Pertemuan zombie khusus |

Event harus memiliki kondisi pemicu dan cooldown.

---

# 19. DEATH & RESPAWN SYSTEM

## 19.1 Death

Ketika Health mencapai nol:

1. Trigger Death State.
2. Play Death Animation.
3. Save Death Location.
4. Apply Item Loss.
5. Respawn at Base.

## 19.2 Item Loss

- Sebagian item dibawa hilang.
- Sebagian item tertinggal di lokasi kematian.
- Equipment dapat ikut hilang berdasarkan aturan.
- Markas dan bangunan tetap tersimpan.

## 19.3 Respawn

Pemain kembali ke markas.

Respawn harus memberikan konsekuensi tanpa menghapus seluruh progres permainan.

---

# 20. PROGRESSION SYSTEM

## 20.1 Player Progression

- Character Level.
- Experience.
- Skill Points.
- Combat Skills.
- Survival Skills.
- Crafting Skills.
- Scavenging Skills.

## 20.2 Base Progression

- Facility Upgrades.
- New Recipes.
- Storage Expansion.
- Survivor Capacity.
- Defense Upgrades.

Progression harus membuka pilihan gameplay baru, bukan hanya meningkatkan angka statistik.

---

# 21. SAVE & LOAD SYSTEM

Data yang harus disimpan:

- Player Attributes.
- Player Inventory.
- Player Equipment.
- Player Position.
- Base Location.
- Building Data.
- Base Resources.
- Survivor Data.
- Crafting Progress.
- World Events.
- Map Exploration.
- Game Time.
- Progression.

Fitur:

- Autosave.
- Manual Save.
- Multiple Save Slots.
- Save Versioning.
- Load Game.
- Save Validation.

---

# 22. MOBILE CONTROL SYSTEM

## Left Side

- Virtual Joystick.
- Movement.

## Right Side

- Attack.
- Aim.
- Jump.
- Dodge.
- Reload.
- Interact.

## Mobile UX Requirements

- Tombol mudah dijangkau.
- Ukuran tombol dapat disesuaikan.
- Mendukung berbagai resolusi.
- UI tidak menutupi karakter.
- Input responsif.
- Mendukung pengaturan sensitivitas.

---

# 23. AUDIO SYSTEM

Audio harus memberikan feedback gameplay.

## Categories

- Background Music.
- Ambient Sound.
- Zombie Sounds.
- Combat Sounds.
- Weapon Sounds.
- Footsteps.
- Interaction Sounds.
- Building Sounds.
- UI Sounds.

## Audio Gameplay

Suara tertentu dapat memengaruhi AI zombie.

Contoh:

- Gunshot.
- Running.
- Breaking Objects.
- Explosions.

---

# 24. GAMEPLAY BALANCING

Parameter berikut harus configurable:

- Player Movement Speed.
- Player Health.
- Stamina Consumption.
- Hunger Drain.
- Thirst Drain.
- Zombie Health.
- Zombie Damage.
- Zombie Detection Range.
- Zombie Movement Speed.
- Weapon Damage.
- Weapon Durability.
- Loot Probability.
- Resource Respawn.
- Building Health.
- Crafting Duration.

Hindari menanam angka balancing langsung di banyak script.

Gunakan Resource Godot atau konfigurasi terpusat.

---

# 25. IMPLEMENTATION PRIORITY

| Priority | Systems |
|---|---|
| P0 | Character, Camera, Movement, basic Combat, basic Zombie AI, basic Inventory/Loot, basic Save/Load |
| P1 | Survival, expanded Inventory/Loot, Weapon variety, Crafting, Building MVP, Base Defense basics |
| P2 | NPC, Multiple Maps, Horde, Events, Advanced Progression |

Urutan implementasi harus mempertimbangkan dependensi antar sistem.

---

# 26. TESTING REQUIREMENTS

Setiap sistem harus diuji untuk:

- Functional Correctness.
- Performance.
- Android Compatibility.
- Input Responsiveness.
- Save/Load Reliability.
- UI Usability.
- Integration with Existing Systems.

## General Checklist

- [ ] No Critical Bugs.
- [ ] No Game-breaking Bugs.
- [ ] No Save Corruption.
- [ ] No Broken Existing Features.
- [ ] No Unintended Resource Duplication.
- [ ] No Invalid Building Placement.
- [ ] No Zombie AI Softlock.
- [ ] No Critical Mobile Input Issues.

---

# 27. DEVELOPMENT RULES

1. Semua sistem harus modular.
2. Hindari duplikasi kode.
3. Gunakan reusable scenes dan components.
4. Gunakan Resource untuk data yang dapat dikonfigurasi.
5. Gunakan signals untuk komunikasi antar sistem jika sesuai.
6. Jangan mencampur UI dengan gameplay logic.
7. Pisahkan data dan behavior.
8. Semua fitur harus memiliki testing.
9. Dokumentasi harus diperbarui.
10. Fitur lama harus tetap berfungsi setelah update.

---

# 28. DOCUMENTATION MAINTENANCE

Setiap perubahan gameplay harus memperbarui dokumen terkait.

| Change | Required Documentation |
|---|---|
| Character Changes | 03_CHARACTER_DESIGN.md |
| Zombie Changes | 04_ZOMBIE_DESIGN.md |
| Map Changes | 05_WORLD_AND_MAPS.md |
| Building Changes | 06_BASE_BUILDING.md |
| Item Changes | 07_ITEMS_AND_CRAFTING.md |
| NPC Changes | 08_NPC_SURVIVORS.md |
| UI Changes | 09_UI_UX_DESIGN.md |
| Architecture Changes | 10_TECHNICAL_ARCHITECTURE.md |
| Roadmap Changes | 11_DEVELOPMENT_ROADMAP.md |
| Every Release | 13_CHANGELOG.md |
| Design Decisions | 14_DECISION_LOG.md |

---

# 29. CURRENT STATUS

Status: Planning / Pre-Development.

## Confirmed

- [x] 3D Side Scrolling.
- [x] Survival Sandbox.
- [x] Stylized 3D.
- [x] Godot 4.x.
- [x] GDScript.
- [x] Android.
- [x] Single Player Offline.
- [x] Manual Real-time Combat.
- [x] Grid Building.
- [x] Static Base.
- [x] Base Location Selection.
- [x] Separate Exploration Maps.
- [x] Recruitable Survivors.
- [x] Respawn with Partial Item Loss.

## Pending

- [ ] Detailed Character Design.
- [ ] Detailed Zombie AI.
- [ ] Weapon Balancing.
- [ ] Inventory Capacity.
- [ ] Loot Probability.
- [ ] Survival Balancing.
- [ ] Grid Dimensions.
- [ ] Base Resource Economy.
- [ ] Survivor Capacity.
- [ ] Day/Night Duration.

## Next Development Target

Prototype v0.1.0:

- Character Controller.
- Camera Follow.
- Basic Movement.
- Jump.
- Basic Animation.
- Android Touch Controls.

---

# 30. FINAL DESIGN PRINCIPLE

Gameplay systems must work together as one coherent survival experience.

No system should be implemented only because it adds complexity.

Every mechanic must contribute to at least one of these goals:

- Survival.
- Exploration.
- Combat.
- Resource Management.
- Base Development.
- Player Progression.

**Development Goal: Create a cohesive, challenging, optimized, and fully playable offline zombie survival experience on Android.**
