# Tindakan v1.5: tab Hari ini / Akan datang / Selesai

Tarikh: 11 Disember 2026 · Status: menunggu kelulusan

## Keputusan pengguna
- Tiru gambar "Tasks": tab **Hari ini · Akan datang · Selesai**.
- Penapis "Ahli" dibuang; ganti butang bulat **Saya / Boss** (dua sahaja buat masa ini).
- Butang keutamaan untuk tapis.
- **Setiap tindakan ada keutamaan sendiri** (pendekatan B; A = ikut keutamaan projek, ditolak). Boleh diubah kemudian.

## Bukan matlamat
"Kind" (jenis tindakan dengan ikon), pasukan lebih daripada 2 orang, push ke laman.

## Perubahan pangkalan data (perlu kebenaran pengguna sebelum dijalankan)
- `tasks.priority text not null default 'Sederhana' check (priority in ('Segera','Sederhana','Hold'))`; data sedia ada → Sederhana.
- `tasks.due_time time` (pilihan).

## Reka bentuk
Tajuk "Tindakan", baris kecil "N belum selesai · N lewat", butang **+ Tindakan**.
- Tab dengan kiraan: **Hari ini** (kad "Lewat" + kad "Hari ini"), **Akan datang** (dikumpul ikut tarikh: Esok, minggu ini, kemudian; "Tiada tarikh" di hujung), **Selesai** (terbaru dahulu).
- Baris butang: **Saya | Boss** (pilih satu; lalai Saya) · **Semua | Segera | Sederhana | Hold**.
- Baris tindakan: kotak tanda, penerangan, "Projek · Agensi", avatar huruf (S/B), tarikh + masa ("Hari ini, 11:00" / "Lewat · Rab 2 Dis" merah), lencana keutamaan, menu ⋯ (Edit, Padam).
- Borang tindakan: Siapa = pilih Saya/Boss; Keutamaan (3 butang, lalai Sederhana); Masa (pilihan).

*Cadangan saya:*
- Panel kanan: bulatan kemajuan "X/Y Hari ini" (selesai hari ini / jumlah hari ini termasuk lewat) dan borang ringkas "Tambah tindakan" (tindakan, projek, tarikh, masa, keutamaan). Telefon: panel turun ke bawah.
- Tanda selesai → mesej "Selesai · Batal" 5 saat.
- Penapis Saya/Boss: "Boss" = assignee "Boss"; "Saya" = selain itu (data lama tidak diubah).
- Susunan: lewat dahulu, kemudian tarikh, masa (tiada masa di hujung hari), keutamaan (Segera dahulu).
- Tindakan dari meeting / Susun dengan AI: keutamaan lalai Sederhana; fungsi AI boleh cadang keutamaan (enum ditambah, deploy semula).
- Dashboard "Hari ini" guna `due_time` untuk susun ikut jam.

## Ujian
run.js: langkah "Tindakan: tanda selesai" kekal; tambah: tapis Boss, tapis Segera, tab Akan datang tidak tunjuk lewat, Batal kembalikan status Belum, masa disusun betul.
