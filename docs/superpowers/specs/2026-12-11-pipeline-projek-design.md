# Pipeline Projek v1.5: papan 6 status & senarai penuh

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Tujuan
Satu papan yang ikut peringkat kerja sama seperti dashboard, nampak RM setiap peringkat, dan satu senarai penuh (termasuk Reject) dengan nilai RM. Rujukan: gambar "Deals" Board + All deals yang pengguna beri.

## Keputusan pengguna
- Papan ikut peringkat dashboard.
- Senarai keseluruhan termasuk Reject, dengan RM.
- **Status diringkaskan kepada 6** (pendekatan A; B = kekal 8 status + tanya bila seret, ditolak): **Kenalan baru, Berminat, Tunggu lulus, Confirm, Selesai, Reject.**

## Bukan matlamat
Tab Forecast (dashboard sudah ada carta sasaran), "Everyone/Mine", push ke laman.

## Perubahan pangkalan data (perlu kebenaran pengguna sebelum dijalankan)
`projects.status` check → 6 status di atas, lalai `'Kenalan baru'`. Pindah data:
Baru, Need to Call → Kenalan baru · Meeting, Waiting Proposal → Berminat · Follow Up → Tunggu lulus · Confirm → Confirm · Done → Selesai · Reject → Reject. Log status lama (teks "Status → …") tidak diubah.

## Kesan kepada bahagian lain (wajib dikemas kini sekali)
- Dashboard spec: peringkat kini 1:1 dengan status (`STAGES[].st` satu nilai). Ramalan: 0.1 / 0.3 / 0.6 / 0.9.
- `lockDate()`: kenal "Status → Confirm" dan "Status → Selesai" (serta "Done" lama).
- Modal tukar status: medan tarikh meeting yang dulu muncul untuk "Meeting" kini muncul untuk "Berminat" (pilihan, boleh kosong); sebab reject kekal untuk Reject.
- Fungsi AI `susun-conteng`: enum status & arahan dikemas kini, deploy semula.
- `import.js`: peta status lama → 6 status.
- Warna `DOT[]` untuk 6 status; `M.status`.

## Reka bentuk
Tajuk: "Pipeline Projek", baris kecil "N projek terbuka bernilai RMX", butang Eksport & + Projek. Tab: **Papan | Semua projek**.

**Papan** (pengguna: ikut gambar): 5 lajur Kenalan baru, Berminat, Tunggu lulus, Confirm, Selesai; kepala lajur = titik warna, nama, bilangan, jumlah RM. Kad: nama agensi (avatar huruf), RM, program · tarikh (follow-up; bagi Confirm/Selesai tarikh program), lencana keutamaan Segera/Sederhana/Hold, bar peluang %.
- *Cadangan saya:* seret kad ke lajur lain = tukar status (buka modal status yang sama supaya log & tarikh direkod); menu "⋯" pada kad: Tukar status, Buka, Edit. Reject tidak di papan. Lajur Selesai hanya 90 hari terakhir. Telefon: lajur skrol mendatar. Penapis kategori/program/keutamaan sedia ada dikekalkan di atas papan.
- Peluang %: Kenalan baru 10, Berminat 30, Tunggu lulus 60, Confirm 90, Selesai 100, Reject 0.

**Semua projek** (pengguna: termasuk Reject, dengan RM): cip "Semua" + 6 status dengan bilangan; carian (agensi, PIC, tajuk); jadual: Agensi (PIC · tajuk), Program, Status, Nilai RM, Peluang, Tarikh; klik tajuk lajur untuk susun; jumlah RM baris yang ditapis di atas; klik baris buka projek. Reject tunjuk sebab dalam tooltip.

## Ujian
run.js kekal lulus (kemas kini status lama dalam seed & langkah); tambah: seret Berminat → Tunggu lulus tukar status + log; senarai tapis Reject tunjuk jumlah RM betul; susun ikut Nilai; peta import "Need to Call" → Kenalan baru.
