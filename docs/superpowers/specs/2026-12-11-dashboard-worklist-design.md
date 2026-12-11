# Dashboard v1.5: Worklist & kad berwarna

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Tujuan
Bila buka PRM setiap pagi, dashboard terus tunjuk siapa perlu dihubungi ikut peringkat kerja, peringatan hari ini, dan prestasi bulanan berbanding sasaran. Rujukan rupa: gambar dashboard CRM yang pengguna beri (panel worklist gelap, kad KPI berwarna, carta sasaran, pipeline, "Today", donut).

## Bukan matlamat
- Hottest deals, Leaderboard, aktiviti pasukan (pengguna pangkah).
- Ubah tab lain. Tab lain dibuat satu persatu selepas ini.
- Push ke laman. Kumpul dulu, push bila pengguna kata.

## 4 peringkat kerja (diputuskan pengguna)
| Peringkat | Status PRM | Maksud |
|---|---|---|
| Kenalan baru | Baru, Need to Call | first WhatsApp / first call |
| Berminat | Meeting, Waiting Proposal | setuju, proposal belum dihantar / perlu bincang lagi |
| Tunggu lulus | Follow Up | proposal dihantar, tunggu kelulusan; paling penting |
| Confirm | Confirm | program confirm, tunggu tarikh program |

Reject dan Done tidak masuk worklist. Nama 4 peringkat ini juga dipakai di kad Pipeline.

## Pendekatan
- A. Ikut rujukan penuh: menu jadi ikon, panel worklist di semua halaman. Ditolak: menu tanpa nama, halaman lain sempit.
- **B. Panel worklist gelap dalam dashboard sahaja, menu bernama kekal. Dipilih pengguna.**
- C. Worklist sebagai kad biasa. Ditolak: hilang rupa yang pengguna tunjuk.

## Reka bentuk
Susun atur desktop: `Menu | Worklist gelap (~300px) | kandungan`. Telefon: worklist turun di bawah kad KPI.

1. **Worklist** (pengguna): 4 kotak kiraan ikut peringkat; klik kotak tunjuk senarai. Setiap item: PIC, organisasi, tindakan seterusnya, lencana tarikh.
   - *Cadangan saya:* "Tunggu lulus" terbuka dahulu; pilihan terakhir diingat. Susunan: follow-up paling lewat di atas, kemudian tarikh terdekat, tiada tarikh di bawah. Bagi Confirm: ikut tarikh program terdekat ("12 hari lagi"). Klik item buka projek.
2. **Kad berwarna** (pengguna): Hitam "Jumlah Agensi", limau "Ramalan", biru "Dikunci", putih "Kadar Berjaya".
   - *Cadangan saya:* Agensi = jumlah organisasi, +N baharu bulan ini. Ramalan = nilai projek terbuka × peluang (Kenalan baru 10%, Berminat 30%, Tunggu lulus 60%, Confirm 90%). Dikunci = bulan semasa (logik v1.4.1) + "% daripada sasaran RM50K" dengan bar. Kadar Berjaya = Confirm/Done ÷ projek ditutup.
3. **Carta sasaran** (pengguna): RM dikunci setiap bulan, sasaran RM50,000/bulan.
   - *Cadangan saya:* bar menegak 6 bulan (togol 6B/12B), garis sasaran, bulan semasa ditonjolkan, label nilai bila hover. Sasaran boleh diubah di Tetapan (disimpan dalam pelayar, lalai 50,000). Ganti carta "Aktiviti outreach".
4. **Pipeline**: bar mendatar 4 peringkat, bilangan projek + RM.
5. **Hari ini** (pengguna: peringatan harian): meeting hari ini ikut jam; tindakan & follow-up jatuh tempoh hari ini; yang lewat di atas berlabel "Lewat". Tindakan tiada jam → kumpulan "Sepanjang hari". Tanda selesai terus dari sini.
6. **Donut program**: nilai pipeline terbuka ikut Usolli, Suloh, BPBAQ, FBA, Lain-Lain (jika tiada nilai RM, ikut bilangan).

*Cadangan saya, dibuang dari dashboard:* jalur hijau hero (diganti tajuk biasa "Selamat pagi, …" + Eksport, Conteng), kad "Tindakan perlu dibuat" (diganti Hari ini + Worklist), "Akan datang" (diganti Worklist Confirm), "Aktiviti terkini", senarai projek/PIC dalam menu. Butang "Salin ringkasan" WhatsApp kekal di tajuk.

## Diserahkan kepada pembina
Warna tepat (ikut token sedia ada, mod gelap disokong), ikon, jarak, animasi.

## Ujian
run.js (40 langkah) mesti kekal lulus selain 2 yang dijangka; tambah semakan: pemetaan peringkat, susunan worklist, % sasaran, Hari ini. Tangkapan skrin cerah, gelap, telefon.
