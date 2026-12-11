# Tetapan v1.5: Profil, Rupa, Data

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Keputusan pengguna
- Profil saya (ketua). Rupa yang boleh ditukar dari semasa ke semasa. Import data kekal.
- **Pasukan dibuang** (tidak penting). Butang Tindakan kekal "Saya / Boss".

## Bukan matlamat
Pasukan/peranan/had capaian, notifikasi, push ke laman.

## Reka bentuk
Tajuk "Tetapan", tab: **Profil | Rupa | Data**.

*Cadangan saya (pengguna tidak membantah):*
- **Profil**: avatar huruf, nama penuh, jawatan, telefon (disimpan dalam `user_metadata` akaun Supabase melalui `auth.updateUser`; tiada jadual baharu); e-mel log masuk dipapar sahaja; butang Simpan profil; log keluar. Nama dipakai untuk ucapan dashboard.
- **Rupa** (disimpan `localStorage`, ikut peranti; berkuat kuasa serta-merta; butang Set semula): Tema Cerah / Gelap / Ikut sistem; Palet 5 pilihan (Zamrud lalai, Limau, Biru Laut, Terakota, Ungu) yang menukar warna aksen; Saiz teks S / M / L; Kepadatan Selesa / Padat. Pratonton kecil di kanan (desktop).
- **Data**: Sasaran bulanan RM (lalai 50,000; spec dashboard); Import dari Google Sheets (sedia ada); kad Susun dengan AI (sedia ada); bilangan rekod.

## Ujian
Simpan profil → ucapan dashboard guna nama; tukar palet/tema/saiz → kekal selepas muat semula; Set semula; import & sasaran kekal berfungsi.
