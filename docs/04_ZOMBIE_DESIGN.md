# 04 — ZOMBIE DESIGN
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.1 |
| Status | Design specification — belum diimplementasikan |
| Engine | Godot 4.x |
| Platform | Android |
| Perspektif | Full 3D side-scrolling |

## 1. Tujuan dan batasan

Dokumen ini menetapkan perilaku, variasi, atribut, AI, combat, dan optimasi zombie. Semua statistik numerik tetap berupa placeholder sampai diuji melalui prototype. Jangan membuat delapan tipe zombie sekaligus: MVP hanya membutuhkan Walker, Runner, dan satu tipe ketiga yang paling sesuai dengan kebutuhan level.

## 2. Prinsip desain

- Ancaman harus terbaca melalui animasi, suara, wind-up, dan jarak.
- Setiap varian memiliki peran dan counterplay yang jelas.
- AI dipisahkan dari data statistik dan presentasi visual.
- Zombie tidak boleh menyerang melalui dinding atau berpindah menembus collision.
- Jumlah AI aktif dibatasi dan diuji pada perangkat Android sasaran.

## 3. Tipe zombie

| Tipe | Peran | Ciri | Counterplay | Prioritas |
|---|---|---|---|---|
| Walker | Musuh dasar | Lambat, serangan melee | Jaga jarak atau serang saat recovery | MVP |
| Runner | Pengejar cepat | Cepat, relatif rapuh | Dodge, kontrol jarak, serangan tepat waktu | MVP |
| Crawler | Ancaman posisi rendah | Siluet rendah, serangan dekat | Perhatikan lantai dan gunakan serangan sesuai hitbox | Kandidat MVP |
| Tank | Heavy enemy | Health dan stagger resistance tinggi | Hindari wind-up, serang saat recovery | Pasca-MVP |
| Screamer | Pemanggil horde | Lemah dalam duel, memanggil bantuan | Prioritaskan sebelum scream selesai | Pasca-MVP |
| Spitter | Ranged area denial | Proyektil dan area berbahaya | Bergerak lateral dan manfaatkan cover | Pasca-MVP |
| Armored | Defensive enemy | Armor pada bagian tubuh tertentu | Serang titik lemah atau gunakan senjata sesuai | Pasca-MVP |
| Mutant | Special encounter | Mekanik khusus | Ditentukan per encounter | Pasca-MVP |

## 4. Data dan atribut

Setiap varian menggunakan Resource konfigurasi, bukan angka yang tersebar di script.

Atribut yang didukung:
- `max_health`, `damage`, `move_speed`
- `attack_range`, `attack_cooldown`, `attack_windup`, `recovery_time`
- `vision_range`, `vision_angle`, `hearing_range`
- `stagger_resistance`, `knockback_resistance`
- `noise_profile`, `special_ability_id`

Nilai awal harus diberi label placeholder dan diuji. Armor tidak boleh mengurangi damage hingga negatif; hitbox bagian tubuh hanya digunakan bila sistem tersebut benar-benar diterapkan.

## 5. AI state machine

State minimum:
- `Idle`: tidak memiliki target.
- `Patrol`: bergerak pada rute sederhana.
- `Investigate`: menuju posisi sumber suara.
- `Detect`: validasi target, line of sight, dan jarak.
- `Chase`: mengejar target yang masih terdeteksi.
- `Attack`: menjalankan wind-up, hit check, dan recovery.
- `Search`: mencari target yang hilang di sekitar posisi terakhir.
- `Stagger`: reaksi terkena serangan.
- `Dead`: menghentikan AI dan mengaktifkan aturan drop/despawn.

Alur umum:

```text
Idle/Patrol -> Investigate/Detect -> Chase -> Attack
                                  ^         |
                                  |         v
                               Search <- Recover
Any living state -> Stagger -> previous valid state
Any state -> Dead
```

Transisi harus divalidasi agar zombie tidak berpindah state setiap frame secara tidak stabil. `Dead` bersifat terminal.

## 6. Deteksi pemain

**Vision**
- Periksa jarak, sudut pandang, dan line of sight.
- Obstacle dapat menghalangi penglihatan.
- Jangan melakukan raycast mahal pada setiap zombie setiap frame; gunakan interval dan staggered update.

**Hearing**
- Sumber suara mengirim event berisi posisi, radius/intensitas, dan kategori.
- Contoh sumber: tembakan, berlari, objek pecah, ledakan, alarm.
- Intensitas suara menentukan kemungkinan investigasi, bukan otomatis mengetahui posisi pemain terkini.

**Targeting**
- Target MVP adalah pemain.
- Survivor dan struktur menjadi target setelah sistem tersebut masuk milestone terkait.
- Jika target hilang, zombie mencari posisi terakhir sebelum kembali ke patrol/idle.

## 7. Combat dan damage

- Serangan melee menggunakan hitbox aktif hanya pada jendela animasi yang ditentukan.
- Wind-up memberi kesempatan pemain bereaksi.
- Satu serangan tidak boleh memberikan damage berkali-kali kecuali memang dirancang.
- Damage diproses melalui satu jalur terpusat agar armor, invulnerability window, stagger, dan death konsisten.
- Knockback dan stagger harus dibatasi agar tidak membuat physics tidak stabil.
- Serangan terhadap struktur menggunakan interface damage yang sama, dengan aturan material terpisah.

## 8. Horde dan interaksi lingkungan

Horde adalah fitur pasca-MVP. Sistem awal cukup mengirim event suara dan mengelola sejumlah zombie terbatas. Sistem horde lanjutan dapat menambahkan grup, tekanan pada pintu/barikade, dan serangan markas. Hindari membuat setiap zombie menghitung pathfinding secara independen pada frekuensi tinggi.

## 9. Implementasi Godot

Struktur konseptual:

```text
Zombie (CharacterBody3D)
├── CollisionShape3D
├── VisualRoot
│   └── AnimationTree
├── DetectionArea
├── AttackArea
├── NavigationAgent3D (jika diperlukan)
└── Audio
```

- `ZombieData.gd`: Resource konfigurasi varian.
- `ZombieBrain.gd`: state dan keputusan AI.
- `ZombieHealth.gd`: health, damage, death.
- `ZombieAttack.gd`: wind-up, hit window, cooldown.
- `NoiseEvent`: data event suara.
- Gunakan signals untuk memberi tahu kematian, suara, dan perubahan target.
- Jangan membuat satu Autoload untuk setiap zombie.

Nama node dan penggunaan NavigationAgent3D adalah rancangan awal; validasi terhadap layout side-scrolling dan kebutuhan navigasi sebelum implementasi.

## 10. Optimasi dan pengujian

- Gunakan update interval bertingkat untuk AI jauh dari pemain.
- Nonaktifkan proses/animasi yang tidak terlihat bila aman.
- Gunakan pooling hanya setelah profiling menunjukkan manfaat.
- Batasi jumlah zombie aktif, raycast, dan efek partikel.
- Uji: deteksi melalui dinding, suara dari luar jangkauan, target hilang, serangan berulang, kematian, despawn, dan performa pada perangkat kelas bawah.

## 11. Kriteria selesai

- [ ] Walker dapat patrol, mendeteksi, mengejar, menyerang, menerima damage, dan mati.
- [ ] Runner memiliki kecepatan dan pola serangan berbeda.
- [ ] Serangan memiliki wind-up dan hit window yang konsisten.
- [ ] Zombie tidak menyerang melalui obstacle.
- [ ] Event suara dapat mengundang investigasi.
- [ ] AI tidak softlock pada state.
- [ ] Performa diuji pada perangkat Android nyata.

**Status:** desain. Jangan menandai fitur selesai sebelum checklist diuji.
