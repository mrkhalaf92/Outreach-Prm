# Laporan v1.5: KPI bulanan, suku, tahunan

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Tujuan (pengguna)
Semak prestasi bulan ke bulan dan senang lapor KPI bulanan, suku tahun, tahunan. Rujukan: tab Laporan CRM lama (Kadar Confirm, Program Dikunci, Nilai Dikunci, Senyap > 30 hari, Taburan Status, Sebab Ditolak, Prestasi ikut Kategori, Cetak/PDF).

## Keputusan pengguna
- Tab baharu **Laporan** di hujung menu.
- Paling penting untuk bos: **RM dikunci, bilangan program confirm, kadar confirm**, dan **prestasi 3 bulan ke depan / 3 bulan ke belakang**.

## Bukan matlamat
Laporan pasukan, eksport Excel, hantar e-mel automatik, push ke laman.

## Reka bentuk
Tajuk "Laporan", pemilih tempoh **Bulan | Suku | Tahun** + ‹ › (lalai bulan semasa), butang **Cetak / PDF** (`window.print()` dengan gaya cetak: satu muka A4, tiada menu).

**1. Tiga kad utama (tempoh dipilih):**
- RM dikunci = jumlah `value_rm` projek Confirm/Selesai dengan `lockDate()` dalam tempoh; % daripada sasaran (RM50K × bilangan bulan).
- Program confirm = bilangan projek yang sama.
- Kadar confirm = dikunci ÷ (dikunci + Reject dalam tempoh); tarikh Reject dari log "Status → Reject", jika tiada guna `updated_at`.
- Setiap kad: perbandingan dengan tempoh sebelumnya (▲/▼).

**2. Carta 3 bulan lepas | bulan ini | 3 bulan depan** *(cadangan saya)*: 7 bar bulanan. Lepas & bulan ini = RM dikunci vs garis sasaran RM50K. Depan = RM program Confirm yang dijadualkan berlangsung (ikut `program_date`), warna lebih lembut; bawah carta: senarai program 3 bulan depan (tarikh, agensi, program, RM). Carta ini sentiasa berpusat pada bulan semasa, tidak ikut pemilih tempoh.

**3. Bahagian bawah:** Sebab Ditolak (tempoh); Prestasi ikut Kategori (tempoh: agensi, confirm, reject, kadar confirm, RM); **Semasa**: Taburan Status (6 status) dan Senyap > 30 hari (agensi dengan projek terbuka tanpa aktiviti > 30 hari, klik untuk senarai).

*Cadangan saya:* kad Program Dikunci lama "Confirm + Done" kini ikut tempoh; status lama dipeta ke 6 status baharu.

## Ujian
Tukar Bulan → Suku → Tahun mengubah angka & sasaran (50K/150K/600K); projek dikunci November tidak masuk Disember; Reject dalam tempoh mempengaruhi kadar; carta 7 bar dengan bulan depan dari tarikh program; pratonton cetak satu muka.
