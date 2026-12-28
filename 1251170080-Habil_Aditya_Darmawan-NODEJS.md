---
date: 2026-12-28
title: "CRYPTO, TIMERS, & DNS MODULE"
group: "NODE.JS"
sorts: 10
terms: "programing, NODE.JS"
owner: Habil Aditya Darmawan
description: "Dokumentasi mengenai NODE.JS crypto module, timers module, DNS module"
---

## General
Node.js memiliki modul bawaan yang dapat langsung digunakan tanpa instalasi tambahan. Dokumentasi ini membahas tiga di antaranya, yaitu Crypto untuk keamanan data, Timers untuk penjadwalan eksekusi kode, dan DNS untuk menerjemahkan nama domain.
 
### Crypto Module
 
Modul `crypto` menyediakan fungsi kriptografi dan dibangun di atas library OpenSSL. Pemakaiannya diawali dengan `require('crypto')`.
 
- **Hash** mengubah data menjadi rangkaian karakter dengan panjang tetap dan bersifat satu arah. Algoritma yang disarankan antara lain SHA-256 dan SHA-512. MD5 dan SHA-1 sudah dianggap lemah.
- **Password hashing** memakai fungsi yang sengaja dibuat lambat, seperti `scrypt`, ditambah salt, yaitu nilai acak yang berbeda untuk setiap pengguna.
- **HMAC** menggabungkan hash dengan kunci rahasia untuk memastikan pesan tidak diubah dan berasal dari pihak yang memegang kunci. HMAC tidak mengenkripsi pesan.
- **Enkripsi simetris**, contohnya AES, memakai satu kunci yang sama untuk enkripsi dan dekripsi.
- **Enkripsi asimetris**, contohnya RSA, memakai pasangan kunci. Public key digunakan untuk mengenkripsi dan private key untuk mendekripsi.
- **Digital signature** dibuat dengan private key dan diperiksa dengan public key untuk membuktikan keaslian data.
- **Data acak yang aman** dapat dibuat dengan `randomBytes()`, misalnya untuk salt, kunci, dan initialization vector (IV).
 
### Timers Module
 
Modul `timers` digunakan untuk menjadwalkan eksekusi kode. Fungsinya tersedia secara global sehingga tidak wajib dipanggil dengan `require`.
 
- `setTimeout()` menjalankan fungsi satu kali setelah jeda tertentu dalam milidetik.
- `setInterval()` menjalankan fungsi berulang kali dengan jarak waktu tertentu.
- `setImmediate()` menjalankan fungsi pada tahap pemeriksaan (check) di event loop, setelah proses I/O.
- `clearTimeout()`, `clearInterval()`, dan `clearImmediate()` membatalkan jadwal yang sudah dibuat.
 
Ada juga `process.nextTick()` yang bukan bagian dari modul Timers. Callback miliknya dijalankan setelah operasi yang sedang berjalan selesai dan sebelum event loop melanjutkan ke tahap berikutnya. Versi Promise dari timer tersedia melalui `timers/promises` sehingga dapat digunakan dengan `async/await`.
 
### DNS Module
 
DNS (Domain Name System) menerjemahkan nama domain menjadi alamat IP. Modul `dns` menyediakan API berbasis callback dan Promise (`dns.promises`).
 
- `dns.lookup()` memakai fasilitas sistem operasi, termasuk konfigurasi lokal seperti file hosts.
- `dns.resolve*()` mengirim query langsung ke server DNS.
- `dns.reverse()` mencari nama host berdasarkan alamat IP.
 
Karena cara kerjanya berbeda, hasil `dns.lookup()` dan `dns.resolve*()` tidak selalu sama. Server DNS tertentu juga dapat dipilih dengan membuat objek `Resolver`.

## Attribute
Tabel berikut berisi informasi pelengkap mengenai method yang sering digunakan.
 
| Modul | Method | Fungsi |
|----|----|----|
| Crypto | `createHash()` | Membuat hash. |
| Crypto | `createHmac()` | Membuat HMAC. |
| Crypto | `scryptSync()` | Menurunkan kunci atau hash dari password. |
| Crypto | `createCipheriv()` | Mengenkripsi data dengan kunci simetris. |
| Crypto | `timingSafeEqual()` | Membandingkan dua nilai rahasia dengan waktu yang konstan. |
| Timers | `setTimeout()` | Menunda eksekusi. |
| Timers | `setInterval()` | Mengulang eksekusi. |
| Timers | `setImmediate()` | Menjalankan kode setelah tahap I/O. |
| DNS | `lookup()` | Mencari alamat IP melalui sistem operasi. |
| DNS | `resolve4()` / `resolve6()` | Mengambil record A (IPv4) atau AAAA (IPv6). |
| DNS | `resolveMx()` | Mengambil record server email. |
| DNS | `resolveTxt()` | Mengambil record teks. |
| DNS | `reverse()` | Mencari nama host dari alamat IP. |
 
Kode error DNS yang umum adalah `ENOTFOUND` (domain tidak ditemukan), `ENODATA` (tidak ada data untuk jenis record yang diminta), `ETIMEDOUT` (waktu habis), dan `ESERVFAIL` (server DNS gagal memproses).

## Example

###  code snipet 1
 
Menyimpan dan memeriksa password dengan `scrypt`:
 
```js
const crypto = require('crypto');
 
function hashPassword(password) {
  const salt = crypto.randomBytes(16);
  const hash = crypto.scryptSync(password, salt, 64);
  return { salt, hash };
}
 
function verifyPassword(password, salt, hash) {
  const attempt = crypto.scryptSync(password, salt, 64);
  return crypto.timingSafeEqual(attempt, hash);
}
 
const { salt, hash } = hashPassword('rahasia123');
console.log(verifyPassword('rahasia123', salt, hash)); // true
console.log(verifyPassword('salah', salt, hash));      // false
```
 
###  code snipet 2
 
Enkripsi dan dekripsi dengan AES-256-GCM:
 
```js
const crypto = require('crypto');
 
const key = crypto.randomBytes(32);
const iv = crypto.randomBytes(12);
 
const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
const encrypted = Buffer.concat([cipher.update('Pesan rahasia', 'utf8'), cipher.final()]);
const tag = cipher.getAuthTag();
 
const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
decipher.setAuthTag(tag);
const decrypted = Buffer.concat([decipher.update(encrypted), decipher.final()]);
 
console.log(decrypted.toString('utf8')); // Pesan rahasia
```
 
###  code snipet 3
 
Timer berbasis Promise:
 
```js
const { setTimeout } = require('timers/promises');
 
async function main() {
  console.log('Mulai');
  await setTimeout(2000);
  console.log('Selesai setelah 2 detik');
}
 
main();
```
 
###  code snipet 4
 
Urutan eksekusi timer:
 
```js
console.log('Awal');
 
setTimeout(() => console.log('setTimeout'), 0);
setImmediate(() => console.log('setImmediate'));
process.nextTick(() => console.log('nextTick'));
 
console.log('Akhir');
// Urutan: Awal, Akhir, nextTick, lalu setTimeout dan setImmediate
// (urutan dua yang terakhir dapat berbeda)
```
 
###  code snipet 5
 
Mencari alamat IP dan server email sebuah domain:
 
```js
const dns = require('dns').promises;
 
async function cekDomain(domain) {
  try {
    const { address, family } = await dns.lookup(domain);
    console.log(`IP: ${address} (IPv${family})`);
 
    const mx = await dns.resolveMx(domain);
    console.log(mx);
  } catch (err) {
    console.error('Gagal:', err.code);
  }
}
 
cekDomain('google.com');
```

## Security and Privacy
Ketiga modul ini memiliki dampak keamanan yang berbeda.
 
Pada Crypto, password tidak boleh disimpan sebagai teks biasa atau hanya di-hash dengan MD5 atau SHA-1. Kunci rahasia tidak boleh ditulis langsung di kode, dan IV tidak boleh dipakai ulang dengan kunci yang sama. Mode terautentikasi seperti GCM lebih disarankan karena dapat mendeteksi perubahan data. Perbandingan nilai rahasia sebaiknya memakai `timingSafeEqual()` untuk mencegah timing attack.
Pada Timers, interval yang tidak dihentikan dapat menimbulkan memory leak. Data besar atau sensitif yang dirujuk callback juga tetap tersimpan di memori sampai timer selesai atau dibatalkan.
Pada DNS, nama domain yang dicari dapat terlihat oleh penyedia server DNS, termasuk server publik yang dipilih lewat `Resolver`. Hasil DNS juga tidak sebaiknya dijadikan satu-satunya dasar kepercayaan karena dapat dipalsukan.

## Technical Summary
Gunakan Crypto dengan algoritma modern dan data acak yang dibuat oleh `randomBytes()`. Versi sinkron seperti `scryptSync()` menahan event loop, sehingga pada server lebih baik memakai versi asinkron `scrypt()`. Waktu pada timer tidak selalu tepat karena dipengaruhi beban sistem dan operasi lain. Untuk DNS, gunakan `lookup()` jika hasilnya perlu mengikuti konfigurasi sistem, dan `resolve*()` jika membutuhkan record tertentu. Hasil pencarian dapat disimpan dalam cache, tetapi perlu diberi masa berlaku.

## Spesifications
Ketiga modul merupakan modul bawaan Node.js. API Promise pada DNS tersedia sejak Node.js 10, sedangkan `timers/promises` tersedia sejak Node.js 15.

## Compability

| Teknologi | Kompatibilitas | Keterangan |
|----|----|----|
| CommonJS | Didukung | Modul dipanggil dengan `require()`. |
| ES Modules | Didukung | Modul dipanggil dengan `import`. |
| TypeScript | Didukung | Memerlukan tipe dari paket `@types/node`. |
| Express.js | Didukung | Dapat digunakan di dalam route maupun middleware. |
| Peramban | Terbatas | Modul `dns` tidak tersedia. Kriptografi di peramban memakai Web Crypto API, dan `setImmediate()` tidak menjadi standar. |

## Reference

- W3Schools. (n.d.). *Node.js crypto module*. https://www.w3schools.com/nodejs/nodejs_crypto.asp
- W3Schools. (n.d.). *Node.js DNS module*. https://www.w3schools.com/nodejs/nodejs_dns.asp
- W3Schools. (n.d.). *Node.js timers module*. https://www.w3schools.com/nodejs/nodejs_timers.asp


