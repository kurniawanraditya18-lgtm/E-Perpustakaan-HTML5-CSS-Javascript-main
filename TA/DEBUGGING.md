# Panduan Debug - Login Siswa Tidak Bekerja

## Jika Login Tidak Bisa Masuk ke Dashboard

Ikuti langkah-langkah berikut untuk mengidentifikasi masalahnya:

### **Step 1: Buka Browser Console (F12)**
1. Tekan tombol **F12** pada keyboard
2. Pilih tab **Console**
3. Bersihkan console dengan mengetik: `localStorage.clear()`
4. Refresh halaman dengan **Ctrl+R** atau **F5**

### **Step 2: Cek localStorage Data**
Di console, ketik perintah berikut satu per satu:

```javascript
// Cek apakah data siswa ada
localStorage.getItem('daftarSiswa')

// Cek apakah siswa login tersimpan
localStorage.getItem('siswaLogin')

// Lihat semua data di localStorage
console.table(JSON.parse(localStorage.getItem('daftarSiswa')))
```

Jika keluaran kosong, artinya data belum diinisialisasi.

### **Step 3: Coba Test Login**
1. Buka halaman: `testLogin.html`
2. Klik tombol **"Show Storage Data"** untuk lihat data yang tersimpan
3. Klik tombol **"Test Login Ahmad"** untuk simulasi login
4. Ini akan redirect ke dashboard jika berhasil

### **Step 4: Jika Test Login Berhasil tapi Login Biasa Gagal**
Masalah kemungkinan adalah:
- Email/NIS yang dimasukkan tidak sesuai dengan data
- Password salah (case-sensitive)
- Form tidak ter-submit dengan benar

**Coba langkah ini:**
1. Buka halaman login: `loginSiswa.html`
2. Tekan **F12** > **Console**
3. Login dengan data:
   - **Email**: `ahmad@sekolah.ac.id`
   - **Password**: `ahmad123`
4. Lihat pesan di console (akan ada log: "Login berhasil untuk: Ahmad Pratama")

### **Step 5: Jika Masih Tidak Berhasil**

Periksa browser console untuk error message seperti:
- "Email atau password salah!"
- "Data siswa tidak ditemukan!"
- "Terjadi kesalahan saat login!"

Jika ada error, screenshot dan bagikan untuk diagnosis lebih lanjut.

### **Data Siswa untuk Testing**
Gunakan salah satu dari data berikut:

| Nama | Email | NIS | Password |
|---|---|---|---|
| Ahmad Pratama | ahmad@sekolah.ac.id | 20230001 | ahmad123 |
| Sari Indah | sari.indah@sekolah.ac.id | 20230002 | sari123 |
| Reza Ramdhani | reza@sekolah.ac.id | 20230003 | reza123 |
| Rina Permata | rina@sekolah.ac.id | 20230004 | rina123 |
| Budi Santoso | budi@sekolah.ac.id | 20220015 | budi123 |

### **Solusi Cepat Jika Stuck**
1. Buka `testLogin.html`
2. Klik **"Clear localStorage"**
3. Refresh dan coba login lagi
4. Jika masih tidak bisa, buka dev console dan ikuti Step 2-4 di atas

### **Catatan Penting**
- Password adalah **case-sensitive** (bedakan huruf besar/kecil)
- Gunakan **Email ATAU NIS**, bukan keduanya
- Pastikan browser JavaScript **diaktifkan**
- Coba di browser lain atau tab incognito jika masih gagal
