# 11 — DEVELOPMENT ROADMAP
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.0 |
| Status proyek | Planning / Pre-Development |
| Engine | Godot 4.x |
| Platform | Android |

## 1. Aturan roadmap

Roadmap adalah urutan milestone, bukan janji tanggal rilis. Nomor versi adalah target milestone internal dan hanya boleh dianggap selesai setelah acceptance criteria dan pengujian terpenuhi.

Prioritas:
- **P0 — Fondasi:** diperlukan agar prototype playable dan aman dikembangkan.
- **P1 — MVP:** fitur minimum untuk loop survival awal.
- **P2 — Pasca-MVP:** konten dan sistem lanjutan.

Save/load dasar adalah P0 karena data pemain dan inventory harus dapat diuji sejak awal. Fitur save lanjutan seperti banyak slot, backup, dan migrasi kompleks dapat berkembang bertahap.

## 2. Milestone

| Milestone | Fokus | Prioritas | Acceptance criteria utama |
|---|---|---|---|
| 0.1.0 | Character & Camera | P0 | Player 3D tampil dan kamera side-view stabil |
| 0.2.0 | Movement & Animation | P0 | Walk/run/jump dan input touch berfungsi |
| 0.3.0 | Zombie AI | P0 | Walker dapat detect, chase, attack, die |
| 0.4.0 | Combat | P0 | Serangan manual, damage, death, feedback |
| 0.5.0 | Inventory & Loot | P0/P1 | Item stack, loot, transfer tanpa duplikasi |
| 0.5.1 | Basic Save/Load | P0 | Player state dan inventory tersimpan/terbaca |
| 0.6.0 | Survival | P1 | Health, hunger, thirst, stamina terhubung |
| 0.7.0 | Base Building | P1 | Grid placement, 3 struktur MVP, persistence |
| 0.8.0 | Crafting & Resources | P1 | Recipe dasar dan resource consumption |
| 0.9.0 | MVP Integration | P1 | Satu map, satu base, loop loot-return-playable |
| 0.10.0 | Multiple Maps | P2 | Map travel dan state lokasi |
| 0.11.0 | NPC Survivors | P2 | Recruitment dan job dasar |
| 0.12.0 | Day/Night & Horde | P2 | Siklus waktu dan event horde terkontrol |
| 1.0.0 | Release Candidate | P0 release gate | Stabilitas, optimasi, QA, Android release |

Milestone 0.5.1 merupakan submilestone teknis, bukan kewajiban menaikkan versi produk publik dengan pola patch tertentu.

## 3. MVP scope

MVP yang dapat dimainkan:
- Satu karakter pemain.
- Satu map eksplorasi kecil.
- Satu lokasi markas.
- Walker dan Runner; tipe ketiga dipilih setelah uji combat.
- Tiga senjata dengan peran berbeda.
- Combat manual dasar.
- Health dan stamina; hunger/thirst dapat menjadi iterasi berikutnya jika diperlukan.
- Inventory sederhana dan looting.
- Tiga struktur: Wooden Wall, Door/Gate, Storage Box.
- Save/load dasar.
- Kontrol Android landscape.
- APK untuk pengujian.

NPC, banyak map, horde kompleks, cuaca, dan crafting kompleks tidak menjadi syarat MVP.

## 4. Vertical slice

Sebelum memperluas konten, selesaikan satu loop end-to-end:
1. Start game dan pilih base.
2. Masuk ke satu map.
3. Temukan container.
4. Ambil item.
5. Hadapi zombie.
6. Kembali ke base.
7. Simpan item/building state.
8. Tutup dan buka game; data tetap benar.

Vertical slice lebih penting daripada banyak fitur yang belum terintegrasi.

## 5. Release gate 1.0.0

- [ ] Core loop selesai.
- [ ] Tidak ada bug blocker/critical.
- [ ] Save data valid dan dapat dipulihkan.
- [ ] Performa stabil pada perangkat sasaran.
- [ ] Kontrol multi-touch dapat digunakan.
- [ ] UI Bahasa Indonesia konsisten.
- [ ] Android export diuji di perangkat nyata.
- [ ] Changelog, versi, dan dokumentasi diperbarui.

## 6. Aturan perubahan scope

Perubahan roadmap harus dicatat pada Decision Log. Fitur baru tidak boleh otomatis masuk MVP; evaluasi nilai gameplay, biaya implementasi, risiko teknis, dan dampaknya terhadap target Android.
