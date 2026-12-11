# Dashboard v1.5 (Worklist & kad berwarna) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ganti dashboard v1.4 dengan panel Worklist gelap 4 peringkat, 4 kad berwarna, carta sasaran bulanan, pipeline 4 peringkat, "Hari ini" dan donut program.

**Architecture:** Vanilla JS SPA. Logik dashboard dipindah dari `app.js` ke fail baharu `dash.js` (dimuat selepas `app.js`, menimpa `vDash`). Fungsi data tulen (tiada DOM) supaya boleh diuji dalam harness mock.

**Tech Stack:** HTML/CSS/JS biasa, supabase-js (mock dalam ujian), SVG tangan.

**Spec:** `docs/superpowers/specs/2026-12-11-dashboard-worklist-design.md`

## Global Constraints
- 4 peringkat: Kenalan baru = Baru, Need to Call · Berminat = Meeting, Waiting Proposal · Tunggu lulus = Follow Up · Confirm = Confirm. Reject/Done tiada dalam worklist.
- Sasaran lalai RM50,000 sebulan; boleh diubah di Tetapan; disimpan `localStorage['prm-target']`.
- Peluang ramalan: 0.1 / 0.3 / 0.6 / 0.9 ikut peringkat di atas.
- Dikunci ikut bulan guna `lockDate(p)` sedia ada (v1.4.1).
- Semua teks dari data melalui `h()`. Mod cerah & gelap. VERSION dan `?v=` → `1.5`.
- Tiada push; commit tempatan sahaja.

## Review Focus
- Tiada projek langsung (akaun baharu): semua kad papar 0/RM0, worklist "Tiada projek dalam peringkat ini", carta & donut tidak ralat (bahagi sifar). → ujian `T-empty` Task 1.
- Projek tanpa `next_followup` / tanpa `value_rm`: duduk di bawah senarai; donut jatuh ke kiraan bila jumlah RM = 0. → `T-sort`, `T-donut` Task 1.
- Organisasi tanpa PIC: item worklist tunjuk nama organisasi sahaja, tiada "undefined". → `T-nopic` Task 1.
- Sasaran tidak sah di Tetapan (kosong/negatif/teks): kekal 50000. → `T-target` Task 1.
- Telefon 375px: tiada skrol mendatar. → semakan Task 3.

---

### Task 1: Fungsi data dashboard

**Files:** Create `dash.js` · Modify `index.html` (muat `dash.js?v=1.5` selepas `app.js`) · Test `scratchpad/prmtest/dash-test.js`

**Interfaces — Produces (global):**
- `STAGES`: `[{key:'baru',label:'Kenalan baru',st:['Baru','Need to Call'],odds:.1}, {key:'minat',label:'Berminat',st:['Meeting','Waiting Proposal'],odds:.3}, {key:'lulus',label:'Tunggu lulus',st:['Follow Up'],odds:.6}, {key:'confirm',label:'Confirm',st:['Confirm'],odds:.9}]`
- `stageOf(p) -> key|null`
- `getTarget() -> number`, `setTarget(v) -> number` (tolak bukan nombor/≤0)
- `worklist(key) -> [{p, org, pic, action, badge:{text,cls}}]` disusun: (bukan confirm) follow-up lewat dahulu, kemudian tarikh menaik, tiada tarikh terakhir; (confirm) `program_date` menaik.
- `monthlyLocked(n) -> [{key,label,v,cur}]`
- `todayItems() -> [{time|null, kind:'meet'|'task'|'fu', title, sub, late, id}]` (lewat dahulu, kemudian ikut jam, tiada jam = "Sepanjang hari")
- `programMix() -> {byValue:bool, rows:[{prog,v}]}`
- `kpis() -> {orgs, orgsNewM, forecast, lockedM, lockedPct, rate, closed}`

- [ ] **Step 1: Tulis `dash-test.js`** (dijalankan seperti run.js; set `window.__DASH`)
  - `T-stage`: `stageOf({status:'Waiting Proposal'})==='minat'`, `stageOf({status:'Follow Up'})==='lulus'`, `stageOf({status:'Done'})===null`
  - `T-sort`: projek lulus dengan follow-up semalam mendahului esok; tiada tarikh terakhir
  - `T-target`: `setTarget('abc')===50000`, `setTarget(-5)===50000`, `setTarget(60000)===60000` lalu reset
  - `T-pct`: dikunci bulan ini RM15000 → `kpis().lockedPct===30`
  - `T-donut`: semua `value_rm` null → `programMix().byValue===false`
  - `T-nopic`: org tanpa kenalan → `worklist(..)[i].pic===''`
  - `T-empty`: kosongkan D.* → `kpis()` semua 0, `worklist('lulus').length===0`, `vDash()` tidak throw
- [ ] **Step 2: Jalankan** (javascript_tool: eval dash-test.js) → GAGAL (`stageOf is not defined`)
- [ ] **Step 3: Laksana fungsi di `dash.js`**; buang `ODDS`, `areaChart`, `monthlyActivity`, `sideExtra` dari `app.js` dan panggilannya dalam `render()`
- [ ] **Step 4: Jalankan** → semua `✓`
- [ ] **Step 5: Commit** `v1.5: fungsi data dashboard`

### Task 2: Paparan dashboard & Tetapan

**Files:** Modify `dash.js` (`vDash()`), `styles.css` (tambah di hujung), `app.js` (handler + kad Tetapan), `index.html` (buang `#side-extra`)

**Interfaces — Consumes:** semua dari Task 1. **Produces:** atribut `data-wl="<key>"` (pilih kotak, ingat dalam `localStorage['prm-wl']`, lalai `lulus`), `data-crange`, `data-task-done` sedia ada, `[name=target]` di Tetapan.

- [ ] **Step 1: Tambah ujian dalam `dash-test.js`**: `T-ui` klik `[data-wl="baru"]` → senarai tunjuk projek Baru; `.kcard` ada 4; `.bar.cur` ada 1; simpan Tetapan sasaran 60000 → kad biru tunjuk "RM60K"
- [ ] **Step 2: Jalankan** → GAGAL
- [ ] **Step 3: Bina `vDash()`**: tajuk "Selamat pagi, …" + Salin ringkasan; grid `worklist gelap | kandungan`; kad hitam/limau/biru/putih; carta bar SVG dengan garis sasaran putus-putus; pipeline 4 bar; Hari ini; donut SVG. Buang hero, `.is-dash` topbar pudina.
- [ ] **Step 4: Jalankan dash-test + run.js** → dash-test semua `✓`; run.js 38/40 (2 dijangka: copy-all, sesi tamat; kemas kini langkah "Dashboard KPI klik" ke pemilih baharu jika perlu)
- [ ] **Step 5: Commit** `v1.5: paparan dashboard worklist`

### Task 3: Semakan visual & versi

- [ ] Naikkan VERSION/`?v=` ke `1.5`
- [ ] Tangkapan skrin 1440px cerah & gelap, 375px cerah; `scrollWidth<=innerWidth`
- [ ] Commit `v1.5: dashboard worklist`
