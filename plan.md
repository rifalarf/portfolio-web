# Rencana Setup Portfolio Website `anoelabs.dev`

Rencana ini membagi proses menjadi 3 tahap:
1. **GitHub Pages & Repositori Lokal**: Membuat repositori kosong, setup file dasar `index.html` dan `CNAME`, lalu membuat repositori GitHub serta menyalakan GitHub Pages.
2. **Cloudflare Integration**: Menambahkan domain `anoelabs.dev` ke Cloudflare menggunakan API/CLI/browser atau menginstruksikan name.com untuk mengubah nameserver.
3. **Name.com Domain Nameserver Update**: Mengatur DNS nameserver di Name.com agar mengarah ke Cloudflare.

---

## Prosedur Detail

### 1. Inisialisasi Repositori dan GitHub Pages
1. Buat folder baru secara lokal: `/home/anoe/Projects/portfolio-web`.
2. Inisialisasi git, buat file `index.html` berisi portfolio kosong sederhana.
3. Buat file `CNAME` berisi `anoelabs.dev` di root folder.
4. Buat repositori publik di GitHub menggunakan `gh repo create portfolio-web --public --source=. --push`.
5. Aktifkan fitur GitHub Pages di repositori tersebut melalui GitHub API/CLI.

### 2. Setup Cloudflare
1. Karena user meminta setting gratis SSL pakai Cloudflare, kita perlu mendaftarkan domain `anoelabs.dev` ke Cloudflare.
2. Dapatkan nameserver Cloudflare (misal: `alice.ns.cloudflare.com`, `bob.ns.cloudflare.com`).
3. Setup DNS records di Cloudflare:
   - `CNAME` `@` (root) mengarah ke `rifalarf.github.io` (Proxied).
   - `CNAME` `www` mengarah ke `rifalarf.github.io` (Proxied).
   - Pastikan SSL/TLS diatur ke "Full" atau "Flexible".

### 3. Update Nameservers di Name.com
1. Mengonfigurasi nameserver domain `anoelabs.dev` di Name.com agar mengarah ke nameserver Cloudflare yang diperoleh di langkah sebelumnya.
2. Menghubungkan MCP Name.com ke Hermes Agent untuk memudahkan automasi di Name.com.

---

## Langkah Pertama: Setup Repositori Lokal & GitHub Pages
Mari kita mulai dengan membuat folder repositori lokal terlebih dahulu.
