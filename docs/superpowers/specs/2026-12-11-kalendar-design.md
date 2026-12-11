# Kalendar v1.5: buang tab Meeting, tambah Agenda

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Keputusan pengguna
- **Buang tab Meeting** dari menu (semua info meeting ada di Kalendar). **Kalendar ambil kedudukan Meeting** dalam menu.
- Paparan bulan sedia ada **kekal**, dengan Meeting, Program, Follow-up. **Buang Tindakan dan Dokumen** dari kalendar.
- **Tambah tab Agenda** ikut gambar rujukan.

## Bukan matlamat
Paparan minggu berjam (Week) dalam gambar; push ke laman.

## Reka bentuk
Tajuk "Kalendar", baris kecil "N meeting bulan ini", butang ‹ › bulan & **+ Meeting**. Tab: **Bulan | Agenda**. Petunjuk warna: Meeting, Program, Follow-up.

**Agenda** (pengguna: tiru gambar): grid kad hari; setiap kad: jubin tarikh, "Hari ini / Esok / nama hari", kiraan "2 meeting · 1 program · 3 follow-up"; baris item dengan ikon bulat ikut jenis:
- Meeting: tajuk, jam, agensi, lokasi; avatar huruf PIC.
- Program: agensi · program (projek Confirm/Selesai pada tarikh program).
- Follow-up: agensi · tajuk projek · tindakan seterusnya; lencana keutamaan Segera/Sederhana/Hold.
Klik item buka meeting / projek.

*Cadangan saya:*
- Julat 14 hari ke depan; hari tanpa apa-apa tidak dipapar; tiada item → "Tiada meeting, program atau follow-up 14 hari ke depan".
- Follow-up yang **sudah lewat** masuk kad "Hari ini" di atas, berlabel "Lewat N hari".
- Pautan lama ke `#/meetings` (cth. dashboard) dialih ke `#/calendar`. Halaman butiran meeting (`#/meeting/<id>`) **kekal** (dibuka dari kalendar, agenda, garis masa agensi). Carian atas tetap cari nota meeting.
- Telefon: kad agenda satu lajur.

## Ujian
run.js: langkah yang guna menu Meeting ditukar ke Kalendar/+ Meeting; tambah: Agenda tunjuk meeting hari ini, follow-up lewat dengan label, tiada tindakan/dokumen di kalendar bulan.
