# Outreach PRM: Panduan Pemasangan

Website (GitHub Pages) + pangkalan data (Supabase) + Claude untuk menyusun conteng.
Sistem Apps Script lama tidak disentuh; ia boleh terus digunakan sehingga yang baharu sedia.

```
prm/
├─ index.html, app.js, import.js, styles.css   ← website
├─ config.js                                     ← tampal URL & anon key Supabase
├─ supabase/schema.sql                           ← jalankan sekali dalam Supabase
├─ SUSUN-CONTENG.md                              ← arahan untuk Claude
└─ PANDUAN.md                                    ← fail ini
```

---

## 1. Supabase (±10 minit)

1. Daftar / log masuk di **supabase.com** → **New project**.
   - Nama: `outreach-prm` · Region: **Southeast Asia (Singapore)** · simpan kata laluan pangkalan data di tempat selamat.
2. Tunggu projek siap. Buka **SQL Editor → New query**, tampal seluruh isi `supabase/schema.sql`, tekan **Run**.
   Patut keluar "Success. No rows returned".
3. **Cipta akaun anda:** **Authentication → Users → Add user → Create new user**.
   Isi e-mel dan kata laluan anda, tandakan **Auto Confirm User**.
4. **Tutup pendaftaran awam (penting):** **Authentication → Sign In / Providers** (atau *Settings*) →
   matikan **Allow new users to sign up**. Hanya akaun yang anda cipta sendiri boleh log masuk.
5. **Salin kunci:** **Project Settings → API Keys**:
   - **Project URL**, tanpa `/rest/v1/` di hujung (cth `https://abcdefghijkl.supabase.co`)
   - **Publishable key** (bermula `sb_publishable_...`, kotak *atas*).
     Jika log masuk gagal dengan ralat kunci, guna **anon public** key di tab **Legacy API Keys** (bermula `eyJ...`).

   Tampal kedua-duanya ke dalam `config.js`. **Jangan sesekali** guna **Secret key** (`sb_secret_...`) atau `service_role` di situ.

> Kunci *anon* memang selamat diletak dalam website: data dilindungi oleh kawalan akses (RLS) yang dipasang oleh
> `schema.sql`. Tanpa log masuk, kunci itu tidak boleh membaca apa-apa.

## 2. GitHub Pages (±5 minit)

1. github.com → **+ → New repository** → nama `outreach-prm` → **Public** → **Create repository**.
2. **Add file → Upload files** → seret **semua fail dalam folder `prm`** (termasuk folder `supabase`) → **Commit changes**.
3. **Settings → Pages** → *Source*: **Deploy from a branch** → **main** / **/(root)** → **Save**.
4. Tunggu 1–2 minit. Website anda: `https://NAMA-GITHUB.github.io/outreach-prm/`
5. Buka, log masuk dengan e-mel dan kata laluan dari langkah 1.3.

Mengemas kini kemudian: muat naik fail yang berubah sahaja (Add file → Upload files) → Commit. Website
dikemas kini sendiri dalam 1–2 minit.

## 3. Pindahkan data dari sistem lama

1. Dalam Google Sheet lama, buka tab **DB_Agensi** → **File → Download → Comma Separated Values (.csv)**.
   Ulang untuk **DB_Log** dan **DB_Proposal**.
2. Dalam website baharu: **Tetapan → Import dari Google Sheets** → pilih ketiga-tiga fail → **Import**.

Cara import berfungsi:
- Setiap agensi lama jadi satu **projek**. Agensi dengan nama sama (cth FELDA dari dua tab) digabung di bawah
  satu **organisasi** dengan beberapa projek.
- PIC dan no. telefon jadi **kenalan** organisasi.
- Log lama jadi **sejarah** projek; proposal jadi **dokumen**.
- Import **sekali sahaja**. Import kedua akan menambah data berganda (sistem akan bertanya dahulu).

Selepas import, semak beberapa organisasi besar dan namakan semula projek mereka
(cth "Outreach – List ORH" → "Bengkel Usolli Nov 2026").

## 4. Pilihan: Claude melalui Supabase MCP

Tidak perlu lagi untuk menyusun conteng (lihat langkah 5). Berguna jika anda mahu bertanya kepada Claude tentang
data outreach, cth "apa follow-up saya minggu ni?". Sambungkan connector **Supabase** dalam Claude
(Settings → Connectors) dan tampal `SUSUN-CONTENG.md` ke Project instructions.

> **Keselamatan:** sambungan Supabase MCP memberi Claude akses penuh kepada projek Supabase itu (melepasi RLS).
> Semak setiap permintaan kebenaran sebelum menekan "Allow". Jangan sambungkan projek Supabase lain.

## 5. Hidupkan "Susun dengan AI" (±5 minit, sekali sahaja)

Butang **Susun dengan AI** di Peti Conteng memanggil Supabase Edge Function `susun-conteng` (sudah dideploy).
Function itu memerlukan satu kunci API Claude.

1. Buka **platform.claude.com** (Claude Console — akaun berasingan daripada langganan claude.ai) → daftar / log masuk.
2. **Billing** → tambah kredit (bayar ikut guna).
3. **API Keys → Create Key** → namakan `outreach-prm` → salin kunci (bermula `sk-ant-`). Kunci hanya dipaparkan sekali.
4. Di Supabase: **Edge Functions → Secrets** (atau Project Settings → Edge Functions) → **Add new secret**:
   - Name: `ANTHROPIC_API_KEY`
   - Value: tampal kunci tadi → **Save**.
5. Uji: Peti Conteng → taip conteng → **Simpan & susun**. Borang **Semak susunan** patut muncul dalam beberapa saat.

Jangan sesekali letak kunci ini dalam `config.js` atau mana-mana fail website. Ia hanya disimpan sebagai rahsia
Supabase dan dibaca oleh function di pelayan.

**Cara ia berfungsi:** conteng, tarikh, dan senarai nama organisasi/projek/PIC anda dihantar kepada Claude
(model Claude Opus 5.5) untuk dicadangkan susunannya. Function **tidak menulis** apa-apa; anda semak dan betulkan
dalam borang, dan hanya selepas tekan **Simpan** rekod dicipta oleh website (tertakluk kepada RLS).

**Kos (anggaran):** lebih kurang USD 0.02–0.05 setiap conteng, bergantung pada panjang conteng dan bilangan
organisasi. Pantau penggunaan di Claude Console → Usage. Jika terlalu mahal, model boleh ditukar kepada yang lebih
murah dalam `supabase/functions/susun-conteng/index.ts`.
---

## Skrin

| Skrin | Fungsi |
|---|---|
| Dashboard | Meeting hari ini & minggu ini, tindakan lewat, follow-up 7 hari, dokumen perlu tindakan, aktiviti terkini |
| Peti Conteng | Conteng pantas; **Susun dengan AI** (PRM padankan organisasi, projek, PIC, tindakan untuk disemak); "Susun sendiri" |
| Organisasi | Direktori; profil dengan PIC (WhatsApp/Call/E-mel), projek, sejarah interaksi |
| Projek | Pipeline 8 status; halaman projek dengan tindakan, dokumen, sejarah, tukar status |
| Meeting | Akan datang & lepas; nota berstruktur (peserta, ringkasan, keputusan, tindakan, conteng asal) |
| Tindakan | Lewat / 7 hari / kemudian / tiada tarikh; tapis ikut ahli |
| Dokumen | Status Draf → Semakan → Diluluskan → Telah Dihantar → Diterima/Selesai; no. rujukan, pautan, kaedah hantar |
| Kalendar | Meeting, program, follow-up, tindakan, tarikh akhir dokumen |
| Carian | Kotak di atas: organisasi, PIC, nota meeting, log, no. rujukan, conteng |

Di telefon, bar bawah memberi akses satu tekan kepada **Conteng**, **Nota meeting** dan **Log perbualan**.

## Peraturan status projek

- Baru / Need to Call / Waiting Proposal / Follow Up → wajib tarikh follow-up.
- Meeting → wajib tarikh & masa; meeting dijadualkan secara automatik.
- Confirm → wajib program & tarikh program.
- Done → program selesai; priority jadi Done.
- Reject → wajib sebab; pilihan "cuba semula selepas 6 bulan".

## Data peribadi (PDPA)

- Data PIC (nama, telefon, e-mel) disimpan dalam Supabase (projek anda berada di rantau Tokyo, ap-northeast-1), hanya boleh dibaca selepas log masuk.
- Pendaftaran awam ditutup (langkah 1.4); setiap jadual dikunci dengan RLS.
- Kod website di GitHub boleh dibaca umum, tetapi tidak mengandungi data atau kunci rahsia.
- "Susun dengan AI" menghantar kandungan conteng dan nama organisasi/projek/PIC kepada Anthropic (Claude) untuk diproses. Jangan masukkan maklumat sensitif yang tidak perlu (cth no. IC) dalam conteng.
