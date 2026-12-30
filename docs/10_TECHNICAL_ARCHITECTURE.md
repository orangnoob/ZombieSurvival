# 10 — TECHNICAL ARCHITECTURE
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.0 |
| Engine | Godot 4.x |
| Bahasa | GDScript |
| Platform | Android |
| Status | Rekomendasi arsitektur awal |

## 1. Tujuan

Menetapkan struktur teknis yang mudah diuji, dirawat, dan dikembangkan. Arsitektur ini adalah baseline, bukan kewajiban membuat seluruh sistem sejak awal. Implementasikan hanya komponen yang dibutuhkan milestone aktif.

## 2. Prinsip arsitektur

- Pisahkan data, gameplay logic, presentasi, dan persistence.
- Gunakan scene/component untuk perilaku yang dapat dipakai ulang.
- Gunakan Resource untuk konfigurasi statis.
- Gunakan signals untuk event antarkomponen bila sesuai.
- Hindari Autoload yang menjadi tempat semua logic.
- Hindari dependensi melingkar.
- Semua data save menggunakan ID stabil, bukan referensi node.
- UI tidak boleh mengubah state gameplay secara langsung.
- Profiling menentukan optimasi; jangan melakukan premature optimization.

## 3. Struktur folder yang disarankan

```text
ZombieSurvival/
├── addons/
├── assets/
│   ├── animations/
│   ├── audio/
│   ├── characters/
│   ├── environments/
│   ├── materials/
│   ├── ui/
│   └── vfx/
├── data/
│   ├── configs/
│   └── localization/
├── docs/
├── resources/
│   ├── buildings/
│   ├── items/
│   ├── recipes/
│   ├── weapons/
│   └── zombies/
├── scenes/
│   ├── main/
│   ├── player/
│   ├── zombies/
│   ├── maps/
│   ├── base/
│   ├── buildings/
│   ├── items/
│   └── ui/
├── scripts/
│   ├── core/
│   ├── player/
│   ├── combat/
│   ├── zombie_ai/
│   ├── inventory/
│   ├── survival/
│   ├── building/
│   ├── world/
│   └── ui/
└── project.godot
```

Buat folder NPC/crafting ketika milestone terkait dimulai; struktur boleh berkembang tanpa membuat folder kosong untuk semua fitur.

## 4. Scene architecture

Scene utama konseptual:

```text
Main
├── WorldRoot
│   ├── CurrentMap
│   └── PersistentEntities
├── Player
├── CameraRig
├── HUD
└── ScreenLayer
```

- Map scene memuat environment, spawn points, dan objek lokal.
- Player scene memiliki controller, collision, visual, dan komponen status.
- UI dipisahkan ke CanvasLayer/Control scene.
- Scene transition harus melepas map lama dengan aman dan menyimpan state yang diperlukan.

## 5. Component boundaries

| Komponen | Tanggung jawab |
|---|---|
| PlayerController | Input dan gerak karakter |
| HealthComponent | Health, damage, death |
| StaminaComponent | Konsumsi/pemulihan stamina |
| CombatComponent | Serangan dan validasi hit |
| InventoryComponent | Item stack dan kapasitas |
| EquipmentComponent | Slot equipment |
| ZombieBrain | AI state dan target |
| LootContainer | Isi dan status container |
| BuildManager | Placement dan perubahan bangunan |
| SaveService | Serialisasi dan validasi save |

Komponen tidak boleh saling mengambil alih tanggung jawab. Gunakan interface/signal untuk komunikasi.

## 6. Autoload / global services

Gunakan sesedikit mungkin Autoload. Kandidat awal:
- GameSession: state sesi aktif dan transisi game state.
- SaveService: save/load dan version migration.
- SceneTransition: perpindahan scene jika dibutuhkan.
- AudioService: pengaturan audio global.

Inventory, zombie, building, NPC, dan UI manager sebaiknya scoped pada scene/sistem terkait kecuali kebutuhan global benar-benar terbukti.

## 7. Data-driven design

Gunakan custom Resource untuk:
- ItemDefinition
- WeaponDefinition
- ZombieDefinition
- BuildingDefinition
- RecipeDefinition
- MapDefinition

Resource menyimpan konfigurasi statis. State runtime seperti quantity, current health, opened container, dan posisi bangunan disimpan dalam data runtime terpisah.

## 8. Input dan kontrol Android

- Gunakan InputMap untuk action seperti move_left, move_right, jump, attack, dodge, interact.
- Virtual joystick dan tombol UI mengirim input ke lapisan input yang sama.
- Hindari gameplay logic langsung di callback tombol UI.
- Uji multi-touch (joystick + attack), safe area, orientasi landscape, dan variasi resolusi.
- Input harus dapat diblokir ketika menu/modal terbuka.

## 9. Save architecture

- Simpan ke user:// dengan format terstruktur.
- Sertakan save_version, slot_id, timestamp, dan data sesi.
- Validasi data saat load; gunakan default aman untuk field baru.
- Gunakan penulisan sementara lalu replace/rename bila memungkinkan untuk mengurangi risiko file parsial.
- Tangani kegagalan disk penuh, file rusak, dan versi tidak kompatibel.
- Jangan menyimpan Object/Node reference secara langsung.
- Jangan menimpa save valid jika proses serialisasi gagal.
- Buat backup/rotasi sesuai kebutuhan setelah format save stabil.

## 10. Error handling dan logging

- Gunakan error code/hasil operasi yang jelas.
- Validasi resource ID dan referensi scene.
- Log error penting dengan konteks, tetapi hindari spam log per frame.
- Jangan mengabaikan error save/load.
- Sediakan debug overlay hanya pada build development.

## 11. Performance Android

- Pilih renderer yang sesuai perangkat sasaran; Mobile renderer adalah baseline yang perlu diuji.
- Batasi dynamic lights, shadow casters, transparent overdraw, dan partikel.
- Gunakan texture compression dan ukuran asset yang sesuai.
- Batasi AI update dan physics queries berdasarkan profiling.
- Terapkan LOD/visibility culling bila memberi manfaat terukur.
- Target 60 FPS pada perangkat yang mampu dan target fallback 30 FPS pada perangkat kelas bawah; validasi melalui pengujian nyata, bukan asumsi.
- Uji waktu loading, RAM, ukuran APK, panas, dan konsumsi baterai.

## 12. Testing strategy

- Unit-like tests untuk fungsi data/aturan (inventory, damage, placement).
- Integration tests untuk combat-loot-save.
- Regression checklist setiap perubahan.
- Uji manual di Android nyata untuk input, performa, dan lifecycle aplikasi.
- Simpan bug dengan langkah reproduksi, expected/actual result, perangkat, dan severity.

## 13. Definition of Done teknis

- [ ] Tidak ada error kritis di Output saat skenario utama.
- [ ] Tidak ada referensi node yang invalid setelah scene transition.
- [ ] Save/load tidak merusak data valid.
- [ ] Input multi-touch berfungsi.
- [ ] Fitur diuji di editor dan Android.
- [ ] Dokumentasi dan changelog diperbarui.
- [ ] Perubahan tidak merusak fitur lama.

**Catatan:** versi Godot minor, renderer final, dan batas spesifikasi perangkat minimum ditetapkan setelah project prototype dibuat dan diuji.
