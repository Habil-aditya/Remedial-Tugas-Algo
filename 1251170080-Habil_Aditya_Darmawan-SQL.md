---
date: 2026-12-27
title: "SQL LIKE & SQL WILDCARD"
group: "SQL"
sorts: 10
terms: "programing, SQL, SQL LIKE, SQL WILDCARDS"
owner: Habil Aditya Darmawan
description: "Dokumentasi mengenai penjelasan LIKE dan WILDCARDS dalam SQL"
---

## General

### SQL LIKE
Operator `LIKE` digunakan dalam klausa `WHERE` untuk mencari suatu pola tertentu pada sebuah kolom data. Operator ini sering digunakan bersama karakter wildcard yang di tujukan untuk mencosokkan isi dari sebagian teks, seperti misalnya mencari nama dari pelanggan yang diawali oleh huruf tertentu atau kota yang menggunakan susunan huruf tertentu.
karakter wildcard yang sering digunakan bersama operator `LIKE` adalah persen `%` dan garis bawah `_`. 
- Persen `%` adalah tanda yang mewakili nol, satu atau berbagai karakter.
- Garis bawah `_` adalah tanda yang mewakili karakter tunggal.

bentuk umun syntax dari `LIKE`:
```
SELECT kolom1, kolom2,...
FROM nama_tabel
WHERE kolomN LIKE pola;
```

### SQL WILDCARDS
SQL wildcards merupakan karakter yang digunakan sebagai pengganti satu atau berbagai karakter dalam sebuah string. penggunaan nya biasanya di lakukan bersama dengan operator `LIKE`.
karakter wildcard:
- `%`	Mewakili nol atau lebih karakter
- `_`	Mewakili karakter tunggal
- `[]`	Mewakili karakter tunggal apa pun dalam tanda kurung
- `^`	Mewakili karakter apa pun yang tidak ada dalam tanda kurung
- `-`	Mewakili karakter tunggal apa pun dalam rentang yang ditentukan
- `{}`	Mewakili karakter apa pun yang lolos

## Attribute
SQL LIKE memiliki fungsi untuk mencari data berdasarkan pola karakter pada kolom tabel, sedangkan SQL WILDCARDS adalah karakter yang biasanya digunakan bersamaan dengan SQL LIKE dengan menggunakan karakter `%`,`_`,`[]`,`^`,`-`,dan `{}` sebagai pengganti satu atau berbagai karakter.

Data contoh: tabel Pelanggan, dengan kolom seperti ID Pelanggan, Nama Pelanggan, Nama Kontak, Alamat, Kota, Kode Pos, dan Negara.

berikut ini adalah sebagian daftar pelanggan yang digunkan untuk contoh:
| ID Pelanggan | Nama Pelanggan | Nama Kontak | Alamat | Kota | KOde Pos | Negara |
|----|------|-----|-----|------|-----|-----|
| 1 | Alfreds Futterkiste | Maria Anders	| Obere Str. 57 | Berlin | 12209 | Jerman |
| 2 |	Ana Trujillo Emparedados y helados | Ana Trujillo	| Avda. de la Constitución 2222 |	Meksiko DF | 05021 | Meksiko |
| 3 |	Antonio Moreno Taquería |	Antonio Moreno | Mataderos 2312 |	Meksiko DF | 05023	| Meksiko |
| 4 | Around The Horn | Thomas Hardy | 120 Hanover Sq. | London |	WA1 1DP |	UK |
| 5 |	Berglunds snabbköp | Christina Berglund | Berguvsvägen 8 | Luleå | S-958 22 | Swedia |

## Example

###  code snipet 1

contoh SQL yang memilih semua nama pelanggan yang dimulai dengan huruf "a":

```
SELECT * FROM Pelanggan`
`WHERE Nama Pelanggan LIKE 'a%';
```

###  code snipet 2

Kembalikan semua pelanggan dari Kota yang berisi karakter urutan 'on':

```
SELECT * FROM Pelanggan
WHERE city LIKE '%on%';
```

###  code snipet 3

Kembalikan semua pelanggan dari Kota yang dimulai dengan 'l' diikuti oleh satu karakter wildcard, lalu 'nd' dan kemudian dua karakter wildcard:

```
SELECT * FROM Pelanggan
WHERE city LIKE 'l_nd__';
```

###  code snipet 4

Kembalikan semua pelanggan yang dimulai dengan 'La':

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE 'La%';
```

dapat juga menggabungkan sejumlah kondisi menggunakan operator `AND` atau `OR`.

Contoh:
Kembalikan semua pelanggan yang dimulai dengan ‘a’ atau dimulai dengan ‘b’:

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE 'a%' ATAU Nama Pelanggan LIKE 'b%';
```

###  code snipet 5

Kembalikan semua pelanggan yang berakhir dengan ‘a’:

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE '%a';
```

dapat juga menggabungkan "mulai dengan" dan "akhir dengan":

Contoh: 
Kembalikan semua pelanggan yang dimulai dengan "b" dan diakhiri dengan "s":

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE 'b%s';
```

###  code snipet 6

Kembalikan semua pelanggan yang mengandung frasa ‘atau’

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE '%or%';
```

### code snipet 7

Wildcard apa pun, misalnya `%` dan `_`, dapat digunakan dalam kombinasi dengan wildcard yang lain.

Contoh: 
Kembalikan semua pelanggan yang dimulai dengan "a" dan setidaknya memiliki panjang 3 karakter:

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE 'a__%';
```

Contoh: 
Kembalikan semua pelanggan yang memiliki "r" di posisi kedua:

```
SELECT * FROM Pelanggan
WHERE Nama Pelanggan LIKE '_r%';
```

### code snipet 8

Jika tidak ada wildcard yang ditentukan, frasa tersebut harus memiliki kecocokan yang tepat untuk mengembalikan hasil.

Contoh: 
Kembalikan semua pelanggan dari Spanyol:

```
SELECT * FROM Pelanggan
WHERE Country LIKE ' Spanyol ';
```

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus penggunaan operator `LIKE` dan wildcard terhadap keamanan maupun privasi data. Oleh karena itu, tidak ada ketentuan keamanan atau privasi khusus yang dapat dicantumkan berdasarkan sumber tersebut.

## Technical Summary
Operator LIKE digunakan di dalam klausa WHERE untuk mencocokkan data dengan pola. Karakter % dapat mewakili nol atau lebih karakter, sedangkan _ mewakili satu karakter. Wildcard dapat digabungkan untuk membentuk pola pencarian yang lebih spesifik.

## Spesifications
Tidak ada spesifikasi khusus yang di berikan oleh sumber

## Compability

- `%`	Mewakili nol atau lebih karakter
- `_`	Mewakili karakter tunggal
- `[]`	Mewakili karakter tunggal apa pun dalam tanda kurung *
- `^`	Mewakili karakter apa pun yang tidak ada dalam tanda kurung *
- `-`	Mewakili karakter tunggal apa pun dalam rentang yang ditentukan *
- `{}`	Mewakili karakter apa pun yang lolos **

(*) = Tidak didukung di dalam PostgreSQL dan MySQL database.

(**) = hanya didukung didalam Oracle database.

## Reference

list of reference for documentation compilation, Use APA Style of citation

- W3Schools. (n.d.). SQL LIKE operator.
  https://www.w3schools.com/sql/sql_like.asp
- W3Schools. (n.d.). SQL wildcards.
  https://www.w3schools.com/sql/sql_wildcards.asp


