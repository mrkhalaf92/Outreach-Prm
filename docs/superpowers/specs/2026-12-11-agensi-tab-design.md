# Tab Agensi v1.5: profil agensi ala rujukan

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Tujuan
Bila buka satu agensi, nampak terus tarikh dan peringkat setiap aktiviti, nilai yang dibincangkan, dan tugasan sudah sampai mana; serta isi maklumat dan simpan dokumen di satu tempat. Rujukan rupa: gambar profil kenalan CRM yang pengguna beri (kepala profil + butang bulat, tab, garis masa, kad biru, kad limau, tab Details).

## Istilah (pengguna)
"Organisasi" ditukar **"Agensi"** di seluruh UI (menu, tajuk, butang, label, carian). Jadual DB `orgs` kekal.

## Bukan matlamat
Senarai semak syarat, perbandingan pesaing, chat WhatsApp sebenar, muat naik fail ke Supabase, push ke laman.

## Pendekatan
Satu cara munasabah: ganti halaman agensi sedia ada (`vOrg`) dengan susun atur rujukan, guna data sedia ada + 1 medan baharu. Alternatif (muat naik fail ke Supabase Storage) ditolak pengguna; kekal pautan Google Drive.

## Reka bentuk
**Senarai Agensi:** kategori kekal; lajur & penapis Hubungan dibuang (pengguna). Medan `relationship` dibiarkan dalam DB, tidak dipapar.

**Kepala (pengguna setuju):** nama agensi, PIC utama, telefon, e-mel, alamat; butang bulat: Telefon (`tel:`), WhatsApp (`wa.me/<nombor 60…>`), E-mel (`mailto:`), Meeting baharu, Conteng. Kanan: lencana keutamaan **Segera / Sederhana / Hold**.
- *Cadangan saya:* keutamaan ikut projek yang dipilih; klik lencana untuk tukar.

**Pilih projek** *(cadangan saya)*: baris cip projek + "+ Projek"; projek aktif terbaru dipilih dahulu; ketiga-tiga tab ikut projek dipilih (Details turut ada kad Agensi & PIC).

**Tab (pengguna):**
1. **Ringkasan**: kiri garis masa (meeting, log, status, dokumen) dengan tarikh dan lencana peringkat 4 nama dashboard; kanan kad biru (stepper 4 peringkat, nilai RM, tarikh program/follow-up) dan kad limau (tugasan belum selesai teratas + status proposal terkini; tanda selesai terus).
   - *Cadangan saya:* tengah = kotak "Log perbualan" (saluran: WhatsApp/Call/E-mel; taip ringkasan → simpan sebagai interaction, terus muncul di garis masa).
2. **Details**: 3 kad borang (PIC, Agensi, Projek) + Batal / Simpan. Agensi: nama, kategori, **alamat (medan baharu)**, nota. PIC: nama, jawatan, telefon, e-mel (pilih PIC jika ramai, + PIC). Projek: tajuk, program, status, keutamaan, nilai RM, tarikh program, follow-up, tindakan seterusnya.
3. **Files**: senarai dokumen projek (jenis, tajuk, status, tarikh hantar, butang "Buka" ke pautan Drive) + tambah dokumen dengan medan pautan Google Drive.

## Perubahan pangkalan data (perlu kebenaran pengguna sebelum dijalankan)
- `projects.priority`: check → `('Segera','Sederhana','Hold')`, lalai `'Sederhana'`; data: Urgent→Segera, Hold→Hold, None/Done→Sederhana.
- `orgs.address text` (baharu).
- Kemas kini `supabase/schema.sql` sama.

## Diserahkan kepada pembina
Warna (biru/limau ikut token kad dashboard), ikon, jarak, susunan telefon (kad bertindan), format nombor WhatsApp (buang 0 depan → 60).

## Ujian
run.js kekal lulus (kemas kini pemilih yang berubah); tambah: tukar keutamaan, simpan Details, tambah log dari Ringkasan, tambah dokumen dengan pautan, pautan WhatsApp betul untuk "012-345 6789" → `wa.me/60123456789`.
