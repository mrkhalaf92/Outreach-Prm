# Dokumen v1.5: tab ikut jenis, hantar serentak, Templat

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Keputusan pengguna
- Dua tab sahaja: **Dokumen | Templat** (ikut gambar kedua pengguna). Dalam tab Dokumen, jenis (**Proposal, Surat, Deck, Quotation, Lain-lain**) dipilih dengan butang bulat, bukan tab.
- Status: **Draf, Semakan, Lulus, Dihantar** (dengan tarikh hantar).
- **No. rujukan kekal, tetapi hanya untuk Surat.** Proposal (dan jenis lain) tiada no. rujukan.
- Rekod kes "proposal sahaja" dan "proposal + surat serentak", ada atau tiada meeting: diterima cadangan di bawah.
- Fail kekal sebagai pautan Google Drive.

## Bukan matlamat
Muat naik fail, versi/saiz fail, status "Viewed/Signed", push ke laman.

## Perubahan pangkalan data (perlu kebenaran pengguna sebelum dijalankan)
- `documents.doc_type` check → `('Proposal','Surat','Deck','Quotation','Lain-lain')`; data: Paper → Proposal.
- `documents.status` check → `('Draf','Semakan','Lulus','Dihantar')`; data: Diluluskan → Lulus, Telah Dihantar & Diterima/Selesai → Dihantar.
- Jadual baharu `templates` (id, owner_id, title, doc_type, file_url, notes, created_at, updated_at) dengan RLS `owner_all` sama seperti jadual lain.
- `reference_no` dibiarkan; data lama pada bukan-Surat tidak dipadam (dipapar jika ada).

## Reka bentuk
Tajuk "Dokumen", baris kecil "N dokumen · RMX", butang **+ Dokumen**. Tab **Dokumen | Templat**.

**Tab Dokumen:** baris butang jenis (Semua, Proposal, Surat, Deck, Quotation, Lain-lain) dengan kiraan; baris cip status (Semua, Draf, Semakan, Lulus, Dihantar) dengan kiraan; carian (tajuk / agensi / no. rujukan); jadual: Dokumen (ikon, tajuk, "Agensi · Projek", no. rujukan untuk Surat), Status + titik kemajuan 4 langkah, Nilai RM, Dihantar (tarikh · cara), Kemas kini; butang "Buka" ke pautan Drive; klik baris untuk edit.

**Borang + Dokumen:**
- Agensi & projek (wajib agensi; projek pilihan). Tiada kaitan meeting diperlukan.
- Jenis = kotak tanda berbilang (Proposal, Surat, Deck, Quotation, Lain-lain). Satu rekod dicipta bagi setiap jenis ditanda, berkongsi agensi, projek, status, tarikh hantar, cara hantar.
- Bagi setiap jenis: tajuk (diisi auto "Proposal – <projek>" boleh diubah), pautan Drive, nilai RM (Proposal/Quotation). **Medan no. rujukan hanya untuk Surat.**
- Status Dihantar → tarikh hantar (lalai hari ini) & cara hantar wajib.
- Edit dokumen sedia ada = borang satu jenis.

**Templat:** senarai kad/jadual: tajuk, jenis, nota, butang **Guna** (buka pautan Drive dalam tab baharu), Edit, Padam; + Templat.

*Cadangan saya:*
- Garis masa agensi: dokumen dihantar pada tarikh & projek yang sama digabung satu baris "Proposal & Surat dihantar · 11 Dis".
- Butang jenis lalai = Semua; pilihan terakhir diingat.
- Kad limau tab Agensi & "Files" guna status baharu.

## Ujian
run.js: kemas kini status/jenis lama; tambah: tanda Proposal + Surat → 2 rekod, hanya Surat ada no. rujukan; Dihantar tanpa tarikh ditolak; Templat tambah/buka/padam; cip status tapis betul.
