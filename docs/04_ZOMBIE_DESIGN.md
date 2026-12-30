# 04 — ZOMBIE DESIGN
## Zombie Survival 3D

**Dokumen:** Zombie Design  
**Versi:** 1.0.0  
**Status:** Draft  
**Engine:** Godot 4.x  
**Platform:** Android  
**Genre:** Action / Survival / Sandbox  
**Perspective:** Full 3D Side Scrolling  
**Visual Style:** Stylized 3D  

---

# 1. Tujuan

Dokumen ini mendefinisikan desain zombie sebagai musuh utama dalam game.

Cakupan:
- Jenis dan karakteristik zombie.
- Atribut dan statistik.
- Perilaku dan AI.
- Sistem deteksi pemain.
- Sistem serangan.
- Sistem damage dan kematian.
- Pergerakan dan navigasi.
- Interaksi dengan lingkungan.
- Zombie Horde.
- Optimasi untuk Android.

Zombie harus memberikan ancaman yang konsisten, tetapi tetap memiliki perilaku yang dapat dipahami dan dilawan pemain.

---

# 2. Zombie Overview

## 2.1 Konsep

Zombie merupakan manusia terinfeksi yang menyerang survivor dan sumber kehidupan di sekitarnya.

Karakteristik utama:
- Tidak memiliki kecerdasan seperti manusia normal.
- Bereaksi terhadap suara dan penglihatan.
- Mengejar target yang terdeteksi.
- Menyerang pemain dan survivor.
- Dapat merusak struktur markas.
- Memiliki variasi kecepatan, kekuatan, dan ketahanan.
- Dapat berkumpul membentuk kelompok atau horde.

## 2.2 Zombie Categories

| Type | Role | Difficulty |
|---|---|---|
| Walker | Zombie standar | Easy |
| Runner | Zombie cepat | Medium |
| Crawler | Zombie bergerak rendah | Medium |
| Tank | Zombie kuat dan tahan damage | Hard |
| Screamer | Zombie pemanggil horde | Hard |
| Spitter | Zombie serangan jarak jauh | Hard |
| Armored | Zombie dengan perlindungan tambahan | Hard |
| Mutant | Zombie dengan kemampuan khusus | Very Hard |

Kategori tersebut merupakan rancangan awal. Jumlah dan variasinya dapat dikembangkan setelah MVP stabil.

---

# 3. Zombie Attributes

Setiap zombie memiliki atribut yang menentukan kemampuan dan perilakunya.

## 3.1 Primary Attributes

| Attribute | Description |
|---|---|
| Health | Jumlah damage yang dapat diterima |
| Damage | Besarnya damage serangan |
| Movement Speed | Kecepatan bergerak |
| Attack Range | Jarak serangan |
| Detection Range | Jarak deteksi target |
| Hearing Range | Jarak mendengar suara |
| Attack Cooldown | Waktu jeda serangan |
| Defense | Pengurangan damage |
| Stagger Resistance | Ketahanan terhadap stagger |
| Noise Level | Suara yang dihasilkan zombie |

## 3.2 Additional Attributes

| Attribute | Description |
|---|---|
| Vision Angle | Sudut penglihatan |
| Attack Windup | Waktu persiapan sebelum menyerang |
| Recovery Time | Waktu pemulihan setelah serangan |
| Knockback Resistance | Ketahanan terhadap knockback |
| Special Ability | Kemampuan khusus |

## 3.3 Attribute Rules

- Setiap jenis zombie memiliki konfigurasi atribut tersendiri.
- Statistik tidak boleh ditanam langsung pada AI logic.
- Gunakan Resource atau konfigurasi data untuk menyimpan statistik.
- Atribut harus dapat disesuaikan tanpa mengubah sistem AI.
- Semua nilai awal merupakan placeholder untuk balancing.

---

# 4. Zombie Types

## 4.1 Walker

**Role:** Basic Enemy

Walker merupakan zombie standar yang menjadi musuh paling umum.

Karakteristik:
- Bergerak lambat.
- Health rendah hingga menengah.
- Damage rendah.
- Mudah dikalahkan jika menghadapi satu zombie.
- Berbahaya jika muncul dalam jumlah besar.

Kemampuan:
- Berjalan menuju target.
- Mendeteksi suara.
- Mengejar target.
- Melakukan serangan jarak dekat.
- Menyerang struktur.

Peran gameplay:
- Memperkenalkan mekanisme combat.
- Memberikan tekanan saat eksplorasi.
- Membentuk kelompok zombie dasar.

## 4.2 Runner

**Role:** Fast Enemy

Runner merupakan zombie yang mampu mengejar pemain dengan cepat.

Karakteristik:
- Movement speed tinggi.
- Health rendah.
- Damage menengah.
- Lebih sulit dihindari daripada Walker.

Kemampuan:
- Berlari mengejar target.
- Melakukan serangan cepat.
- Mengejar target dalam jarak tertentu.

Kelemahan:
- Lebih mudah dikalahkan dibandingkan zombie berat.
- Memiliki ketahanan rendah.

Peran gameplay:
- Menghukum pemain yang tidak memperhatikan lingkungan.
- Memaksa pemain menggunakan dodge dan positioning.

## 4.3 Crawler

**Role:** Ambush Enemy

Crawler merupakan zombie yang bergerak menggunakan tangan dan kaki dengan posisi tubuh rendah.

Karakteristik:
- Ukuran visual lebih rendah.
- Sulit terlihat dari kejauhan.
- Movement speed rendah hingga menengah.
- Dapat menyerang kaki karakter.

Kemampuan:
- Bergerak di bawah sebagian objek.
- Menyerang dari posisi rendah.
- Mengejar target dalam jarak dekat.

Peran gameplay:
- Memberikan variasi ancaman.
- Mengganggu pemain yang terlalu fokus pada zombie berdiri.

## 4.4 Tank

**Role:** Heavy Enemy

Tank merupakan zombie berukuran besar dengan ketahanan tinggi.

Karakteristik:
- Health sangat tinggi.
- Damage tinggi.
- Movement speed lambat.
- Sulit dijatuhkan.
- Memiliki serangan kuat.

Kemampuan:
- Heavy Attack.
- Knockback.
- Menghancurkan struktur tertentu.
- Menahan sebagian efek stagger.

Kelemahan:
- Lambat.
- Serangannya mudah dikenali.
- Membutuhkan waktu untuk mempersiapkan serangan.

Peran gameplay:
- Menjadi ancaman utama saat pemain menghadapi kelompok zombie.
- Menguji kualitas senjata dan pertahanan markas.

## 4.5 Screamer

**Role:** Horde Support

Screamer merupakan zombie yang dapat menghasilkan suara keras untuk menarik zombie lain.

Karakteristik:
- Health rendah hingga menengah.
- Damage rendah.
- Tidak terlalu berbahaya dalam pertarungan langsung.
- Memiliki kemampuan memanggil zombie.

Kemampuan:
- Mengeluarkan suara khusus.
- Menarik perhatian zombie di sekitar.
- Memicu peningkatan tekanan horde.

Kelemahan:
- Rentan terhadap serangan.
- Kemampuannya dapat dihentikan jika dikalahkan sebelum selesai digunakan.

Peran gameplay:
- Memaksa pemain menentukan prioritas target.
- Membuat pertarungan lebih berbahaya jika dibiarkan.

## 4.6 Spitter

**Role:** Ranged Enemy

Spitter merupakan zombie yang dapat menyerang dari jarak jauh menggunakan cairan berbahaya.

Karakteristik:
- Health menengah.
- Damage menengah.
- Movement speed rendah.
- Menyerang dari jarak tertentu.

Kemampuan:
- Menembakkan proyektil.
- Memberikan damage area.
- Memaksa pemain berpindah posisi.

Kelemahan:
- Lemah dalam pertarungan jarak dekat.
- Memiliki jeda sebelum serangan.

Peran gameplay:
- Mengganggu posisi aman pemain.
- Memaksa pemain menggunakan pergerakan dan perlindungan lingkungan.

## 4.7 Armored

**Role:** Defensive Enemy

Armored merupakan zombie yang memiliki perlindungan tambahan pada tubuhnya.

Karakteristik:
- Defense tinggi.
- Health menengah hingga tinggi.
- Movement speed rendah hingga menengah.
- Lebih sulit dikalahkan dengan serangan biasa.

Kemampuan:
- Mengurangi damage dari bagian tubuh yang terlindungi.
- Tetap dapat menyerang seperti zombie standar.

Kelemahan:
- Bagian tubuh tertentu tidak terlindungi.
- Gerakan relatif lambat.

Peran gameplay:
- Mendorong pemain menggunakan senjata yang sesuai.
- Memberikan variasi strategi combat.

## 4.8 Mutant

**Role:** Special Enemy

Mutant merupakan zombie langka dengan karakteristik khusus.

Karakteristik:
- Memiliki atribut di atas zombie normal.
- Memiliki kemampuan khusus.
- Memiliki pola serangan berbeda.
- Muncul pada area atau event tertentu.

Kemampuan dapat mencakup:
- Serangan khusus.
- Ketahanan tambahan.
- Pergerakan tidak biasa.
- Efek status tertentu.

Detail kemampuan harus ditentukan ketika desain setiap varian Mutant dibuat.

Peran gameplay:
- Memberikan tantangan tingkat tinggi.
- Menjadi ancaman khusus pada area tertentu.
- Memberikan variasi encounter.

---

# 5. Zombie AI System

## 5.1 AI Overview

AI zombie menggunakan sistem State Machine.

Setiap zombie hanya menjalankan perilaku yang sesuai dengan state aktifnya.

## 5.2 AI States

| State | Description |
|---|---|
| Idle | Tidak melakukan aktivitas |
| Patrol | Bergerak di area tertentu |
| Investigate | Memeriksa sumber suara |
| Detect | Mendeteksi target |
| Chase | Mengejar target |
| Attack | Menyerang target |
| Search | Mencari target yang hilang |
| Stagger | Terkena gangguan serangan |
| Recover | Memulihkan diri |
| Dead | Zombie telah mati |

## 5.3 State Flow

```text
Idle
  |
  v
Patrol
  |
  v
Investigate
  |
  v
Detect
  |
  v
Chase
  |
  v
Attack
  |
  v
Recover
  |
  v
Chase / Search