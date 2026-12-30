# 12 — TESTING CHECKLIST
## Zombie Survival 3D

| Informasi | Detail |
|---|---|
| Versi dokumen | 1.0 |
| Status | Template QA |
| Platform | Android |
| Engine | Godot 4.x |

## 1. Aturan pengujian

Setiap fitur diuji pada editor dan Android bila relevan. Checklist tidak boleh ditandai selesai tanpa menjalankan skenario. Catat versi build, perangkat, langkah reproduksi, hasil yang diharapkan, hasil aktual, dan bukti bila tersedia.

Severity:
- **Blocker:** game tidak dapat dijalankan/progres hilang.
- **Critical:** core loop atau save rusak.
- **Major:** fitur penting gagal dengan workaround terbatas.
- **Minor:** masalah visual/UX non-blocking.

## 2. Project dan startup

- [ ] Project terbuka tanpa error import.
- [ ] Main scene dapat dijalankan.
- [ ] Tidak ada missing resource/script.
- [ ] Landscape orientation benar.
- [ ] Main menu dan navigasi berfungsi.
- [ ] Pause/resume tidak menggandakan input.

## 3. Player, camera, dan input

- [ ] Player spawn di posisi benar.
- [ ] Movement kiri/kanan konsisten.
- [ ] Jump tidak menembus collision.
- [ ] Karakter menghadap arah yang benar.
- [ ] Kamera mengikuti tanpa jitter.
- [ ] Camera boundary berfungsi.
- [ ] Joystick dan tombol dapat ditekan bersamaan.
- [ ] UI tidak menutupi safe area.
- [ ] Input diblokir ketika modal/menu aktif.

## 4. Combat dan zombie

- [ ] Hitbox aktif hanya pada jendela serangan.
- [ ] Satu serangan tidak memberi damage ganda.
- [ ] Cooldown dan stamina benar.
- [ ] Zombie menerima damage dan mati.
- [ ] Zombie tidak menyerang melalui dinding.
- [ ] Vision line-of-sight dan hearing diuji.
- [ ] Target hilang memicu Search/return state.
- [ ] Zombie tidak softlock.
- [ ] Jumlah zombie tidak menyebabkan frame drop berlebihan.

## 5. Inventory dan loot

- [ ] Add/remove item menjaga quantity.
- [ ] Stack tidak melebihi max_stack.
- [ ] Split/merge menjaga total item.
- [ ] Inventory penuh tidak menghapus loot.
- [ ] Transfer container bersifat atomik.
- [ ] Item ID tidak invalid.
- [ ] Storage tetap konsisten setelah map reload.

## 6. Building

- [ ] Preview snap ke grid.
- [ ] Placement di luar area ditolak.
- [ ] Placement overlap ditolak.
- [ ] Cancel tidak mengurangi material.
- [ ] Placement gagal tidak mengurangi material.
- [ ] Rotasi dan footprint konsisten.
- [ ] Repair tidak melebihi max health.
- [ ] Destruction dan drop tidak menduplikasi resource.

## 7. Save/load

- [ ] Save baru dapat dibuat.
- [ ] Load mengembalikan state pemain.
- [ ] Inventory/equipment tetap benar.
- [ ] Posisi dan lokasi markas benar.
- [ ] Building state benar.
- [ ] Container loot state benar.
- [ ] File rusak ditangani tanpa crash.
- [ ] Versi save yang tidak dikenal ditolak/ditangani aman.
- [ ] Save gagal tidak menimpa file valid.
- [ ] Force close dan relaunch diuji.

## 8. UI/UX

- [ ] Seluruh teks default Bahasa Indonesia.
- [ ] Tombol memiliki feedback.
- [ ] Teks tidak terpotong pada resolusi berbeda.
- [ ] Ukuran tombol memadai untuk touchscreen.
- [ ] HUD tidak menghalangi gameplay.
- [ ] Konfirmasi tersedia untuk tindakan destruktif.

## 9. Android performance dan lifecycle

- [ ] APK berhasil di-install.
- [ ] Game dapat dijalankan setelah install bersih.
- [ ] FPS dan frame pacing diuji.
- [ ] RAM dan waktu loading dicatat.
- [ ] Thermal/battery behavior diperiksa pada sesi panjang.
- [ ] App pause/resume diuji.
- [ ] Orientasi dan rasio layar berbeda diuji.
- [ ] Tidak ada crash ketika kembali dari background.

## 10. Regression checklist sebelum commit/release

- [ ] Fitur lama tetap berfungsi.
- [ ] Tidak ada error baru di Output.
- [ ] Tidak ada duplikasi item/resource.
- [ ] Tidak ada save corruption.
- [ ] Build Android berhasil.
- [ ] Dokumen dan changelog diperbarui.

## 11. Test report template

```text
Build/version:
Commit:
Device/model:
Android version:
Test date:
Feature:
Steps:
Expected result:
Actual result:
Severity:
Status: PASS / FAIL / BLOCKED
Evidence:
```
