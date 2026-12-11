# Saiz teks & lebar kandungan (v1.5.2)

**Masalah:** Tetapan → Rupa → Saiz teks guna `zoom` pada `body`. Saiz S menjadikan halaman hanya ~90% lebar skrin (jalur kosong di kanan, nampak "kecut"); L melimpah keluar skrin. Kandungan juga dihadkan 1440px dan rapat ke kiri.

**Pendekatan dipertimbang:**
- A. Saiz teks sebenar: semua `font-size` dalam rem, saiz akar berubah ikut S/M/L. Susun atur tidak terjejas. **Dipilih.**
- B. Buang pilihan saiz teks, guna Ctrl +/− pelayar. Tidak dipilih: tetapan tidak diingat PRM.
- Lebar (i) penuhkan skrin, had longgar 1680px di tengah. **Dipilih.** (ii) kekal 1440px di tengah: tidak dipilih.

**Reka bentuk:**
- Buang semua peraturan `zoom` untuk saiz teks.
- Tukar setiap `font-size:Npx` (CSS dan gaya sebaris dalam JS) kepada `N/16 rem`.
- Saiz akar: S = 14.4px (0.9×), M = 16px, L = 18px (1.125×).
- `.main`: `max-width:1680px; margin-inline:auto`.
- Jarak, lebar kad dan ikon kekal dalam px (hanya huruf berubah).

**Kejayaan:** pada S, M dan L tiada jalur kosong di kanan dan tiada limpahan mendatar (desktop & 375px).
