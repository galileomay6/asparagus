# Panduan Deploy ASPARAGUS + Pelacakan Penggunaan di Cloudflare Pages (24 Jam)

Paket ini menambahkan pelacakan otomatis pada aplikasi **ASPARAGUS** tanpa mengubah data tersimpan maupun gambar halaman depan:

- **Aplikasi Dibuka (`app_open`)**: dihitung setiap kali halaman aplikasi dibuka.
- **Aplikasi Digunakan (`app_use`)**: dihitung saat pengguna masuk ke workspace (`enter_app`, 1× per sesi) dan menjalankan aksi utama (tambah mapel, generate ATP, generate modul ajar, generate batch modul, ekspor JSON).
- **Dokumen Dicetak (`doc_print`)**: dihitung per jenis dokumen (`Cover`, `CP`, `ATP`, `Prota`, `Prosem`, `Modul Ajar`, `Paket Lengkap`) tanpa dobel hitung saat dialog cetak dibuka otomatis.
- **HTML Siap Cetak Diunduh (`doc_download`)**: dihitung saat tombol *Unduh HTML Siap Cetak* digunakan.

---

## Struktur Folder

```text
├── index.html
├── wrangler.toml
├── PANDUAN_CLOUDFLARE.md
└── functions/
    └── api/
        ├── track.js   # Menerima POST /api/track & menyimpan ke Cloudflare KV
        └── stats.js   # Mengirim GET /api/stats untuk modal Statistik
```

> **Penting:** Metode *drag-and-drop* Direct Upload di dashboard Cloudflare Pages **hanya** mengunggah file statis (`index.html`) dan **tidak mengaktifkan folder `functions/`**. Agar endpoint `/api/track` dan `/api/stats` aktif 24 jam, deploy menggunakan **GitHub** atau **Wrangler CLI**.

---

## Langkah 1: Buat Cloudflare KV Namespace

1. Masuk ke [Cloudflare Dashboard](https://dash.cloudflare.com).
2. Buka menu **Storage & Databases** → **KV**.
3. Klik **Create namespace**, beri nama misalnya `asparagus-analytics`.

---

## Langkah 2: Deploy Aplikasi ke Cloudflare Pages

### Opsi A — Via GitHub (Paling Mudah)
1. Buat repository baru di GitHub, lalu unggah seluruh isi folder paket ini (`index.html`, `functions/`, `wrangler.toml`).
2. Di Cloudflare Dashboard, buka **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pilih repository tersebut.
4. Pada pengaturan build:
   - **Framework preset**: `None`
   - **Build command**: *(kosongkan)*
   - **Build output directory**: `/` (atau `.`)
5. Klik **Save and Deploy**.

### Opsi B — Via Wrangler CLI
Jalankan di dalam folder yang berisi `index.html` dan `functions/`:

```bash
npx wrangler pages deploy . --project-name=asparagus-perangkat-ajar
```

---

## Langkah 3: Hubungkan (Binding) KV ke Project Pages

1. Buka project Pages Anda di Cloudflare Dashboard.
2. Masuk ke **Settings** → **Bindings** (atau **Functions** → **KV namespace bindings**).
3. Klik **Add binding**:
   - **Variable name**: `ANALYTICS_KV` *(wajib persis huruf besar)*
   - **KV namespace**: pilih `asparagus-analytics` yang dibuat di Langkah 1.
4. Simpan, lalu lakukan **Retry deployment** (atau deploy ulang) agar binding aktif.

---

## Langkah 4 (Opsional): Kunci Statistik dengan `ADMIN_KEY`

Jika hanya Anda yang boleh melihat data global di modal **Statistik**:
1. Di project Pages → **Settings** → **Environment variables**.
2. Tambahkan variabel:
   - **Name**: `ADMIN_KEY`
   - **Value**: kata sandi rahasia pilihan Anda (centang *Encrypt*).
3. Deploy ulang. Setelah itu, saat membuka **Statistik**, aplikasi akan meminta *Admin Key* tersebut.

*(Jika `ADMIN_KEY` tidak diatur, siapa pun yang membuka tombol **Statistik** atau menambahkan `#stats` di akhir URL dapat melihat statistik global.)*

---

## Cara Melihat Statistik

- Klik tombol **Statistik** di bagian bawah (footer) workspace aplikasi, **atau**
- Buka langsung URL aplikasi dengan tambahan `#stats`, contoh: `https://asparagus-perangkat-ajar.pages.dev/#stats`.

Jika dibuka langsung dari komputer (`file://`) atau sebelum KV dihubungkan, modal tetap berfungsi dalam **Mode Lokal (Browser Ini)** menggunakan `localStorage`.
