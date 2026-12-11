# Pendataan Produksi Sekolah

Aplikasi dashboard untuk mendata produksi meja dan kursi sekolah. Admin login menggunakan Supabase Auth, sedangkan pengunjung dapat melihat data tanpa login. Perubahan data disinkronkan melalui Supabase Realtime.

## Database yang digunakan

Proyek ini sudah disiapkan untuk Supabase:
- Project URL: `https://cizfuxacddecxynjzaai.supabase.co`
- Tabel: `public.school_production`
- Daftar admin: `public.admin_users`
- Akses baca: publik
- Akses tambah/edit/hapus: hanya user terautentikasi yang tercatat di `admin_users`

Frontend menggunakan publishable key. Jangan pernah menaruh `service_role` key di frontend.

## Menjalankan di komputer

1. Install Node.js versi LTS.
2. Salin `.env.example` menjadi `.env.local`.
3. Jalankan:

   ```bash
   npm install
   npm run dev
   ```

4. Buka alamat lokal yang ditampilkan Vite.

## Deploy ke Vercel

1. Ekstrak ZIP ini dan masukkan folder proyek ke repository GitHub.
2. Di Vercel pilih **Add New → Project**, lalu import repository tersebut.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Tambahkan Environment Variables berikut:
   - `VITE_SUPABASE_URL` = `https://cizfuxacddecxynjzaai.supabase.co`
   - `VITE_SUPABASE_ANON_KEY` = publishable key dari `.env.example`
5. Klik Deploy.
6. Setelah deploy, buka URL Vercel dan uji login admin serta pembaruan real-time.

## Akun admin

Login menggunakan email/password Supabase Auth yang sudah terdaftar dan memiliki baris di `public.admin_users`. Proyek database yang terhubung saat ini sudah memiliki satu user admin terdaftar. Tidak ada password admin yang disimpan di source code.

Jika perlu menambahkan admin lain, buat user melalui Supabase Dashboard → Authentication → Users, lalu tambahkan UUID user tersebut ke `public.admin_users` melalui SQL Editor:

```sql
insert into public.admin_users (user_id)
values ('UUID_USER_DARI_AUTH_USERS');
```

## Catatan

- User publik hanya dapat membaca data.
- Admin yang login tetapi tidak tercantum di `admin_users` tetap tidak dapat mengubah data.
- Data angka divalidasi agar tidak negatif.
- Tombol Export CSV mengunduh data hasil pencarian saat ini.
