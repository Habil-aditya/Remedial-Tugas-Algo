---
date: 2026-12-27
title: "DART IF...ELSE & DART SWITCH"
group: "DART"
sorts: 10
terms: "programing, DART, DART If..Else, DART Switch"
owner: Habil Aditya Darmawan
description: "dokumentasi penjelasan If...Else dan Switch dalam DART"
---

## General

### DART IF...ELSE
Sebuah program sering kali harus membuat pilihan. Pernyataan if memungkinkan Dart untuk menjalankan blok kode hanya ketika suatu kondisi bernilai benar (true). Kondisi adalah ekspresi yang menghasilkan nilai bool, yaitu true atau false. Anda sering kali menyusun kondisi menggunakan operator perbandingan, seperti <, >, ==, dan !=. Dart memiliki pernyataan kondisional berikut:

if menjalankan blok kode ketika suatu kondisi bernilai benar (true)
else menjalankan blok kode ketika kondisi yang sama bernilai salah (false)
else if menguji kondisi baru ketika kondisi pertama bernilai salah (false)
switch memilih satu dari beberapa blok kode yang tersedia

### DART SWITCH
Alih-alih menulis banyak pernyataan if...else, kita dapat menggunakan pernyataan switch. Pernyataan switch memilih satu dari sekian banyak blok kode untuk dijalankan:

```
switch (value) {
  case a:
    // code block
  case b:
    // code block
  default:
    // code block
}
```

Beginilah cara kerjanya: Dart membaca nilai switch satu kali. Dart membandingkan nilai tersebut dengan setiap case, dari atas ke bawah. Jika ditemukan kecocokan, Dart akan menjalankan kode dalam case tersebut, lalu keluar dari switch. Jika tidak ada case yang cocok, Dart akan menjalankan kode default (jika ada).

## Attribute
DART If...Else berfungsi untuk menjalankan blok kode berdasarkan kondisibernilai `bool`, sedangkan DART Switch berfungsi untuk memilih satu blok kode berdasarkan kecocokan suatu nilai dengan `case`. kata kunci yang digunakan meliputi, `if`, `else`, `else if`, `switch`, `case`, dan `default`. serta operator `?:`, `&&` dan `||`.

## Example

### code snippet 1
 
Menguji apakah 20 lebih besar daripada 18:
 
```
void main() {
  if (20 > 18) {
    print('20 is greater than 18');
  }
}
```
 
Hasil:
 
```
20 is greater than 18
```
 
### code snippet 2
 
Kondisi `if` juga dapat menguji nilai variabel:
 
```
void main() {
  final x = 20;
  final y = 18;
  if (x > y) {
    print('x lebih daripada y');
  }
}
```
 
Hasil:
 
```
x lebih daripada y
```
 
### code snippet 3
 
Kondisi harus bernilai `bool`. Angka tidak dianggap *true* atau *false*, sehingga kode berikut menghasilkan kesalahan:
 
```
void main() {
  final count = 1; 
  if (count) {
    print('count tidak bernilai nol'); 
  }
}
```
 
Hasil:
 
```
main.dart:3:7: Error: A value of type 'int' can't be assigned to a variable of type 'bool'.
  if (count) {
      ^
```
 
### code snippet 4
 
Blok `else` dijalankan ketika kondisi bernilai *false*. Nilai `time` adalah 20, sehingga `time < 18` bernilai *false* dan Dart melewati blok pertama.
 
```
void main() {
  final time = 20;
  if (time < 18) {
    print('Good day.');
  } else {
    print('Good evening.');
  }
}
```
 
Hasil:
 
```
Good evening.
```
 
### code snippet 5
 
Gunakan `else if` untuk menguji kondisi baru. Dart memeriksa kondisi dari atas ke bawah dan hanya menjalankan blok pertama yang bernilai *true*.
 
```
void main() {
  final time = 16;
  if (time < 10) {
    print('Good morning.');
  } else if (time < 18) {
    print('Good day.');
  } else {
    print('Good evening.');
  }
}
```
 
Hasil:
 
```
Good day.
```
 
### code snippet 6
 
Bagian `else if` dapat digunakan sebanyak yang diperlukan:
 
```
void main() {
  final score = 72;
  if (score >= 90) {
    print('Grade A');
  } else if (score >= 80) {
    print('Grade B');
  } else if (score >= 70) {
    print('Grade C');
  } else {
    print('Grade F');
  }
}
```
 
Hasil:
 
```
Grade C
```
 
### code snippet 7
 
*Nested if* atau `if` bersarang adalah pernyataan `if` yang ditempatkan di dalam pernyataan `if` lain:
 
```
void main() {
  final age = 25;
  final hasTicket = true;
  if (age >= 18) {
    print('You are an adult.');
    if (hasTicket) {
      print('You can enter the concert.');
    } else {
      print('You need a ticket.');
    }
  }
}
```
 
Hasil:
 
```
You are an adult.
You can enter the concert.
```
 
### code snippet 8
 
Dua pemeriksaan dapat digabungkan dengan operator logika `&&`:
 
```
void main() {
  final age = 25;
  final hasTicket = true;
  if (age >= 18 && hasTicket) {
    print('You can enter the concert.');
  }
}
```
 
Hasil:
 
```
You can enter the concert.
```
 
### code snippet 9
 
Memilih nilai variabel `greeting` menggunakan `if...else`:
 
```
void main() {
  final time = 20;
  String greeting;
  if (time < 18) {
    greeting = 'Good day.';
  } else {
    greeting = 'Good evening.';
  }
  print(greeting);
}
```
 
Hasil:
 
```
Good evening.
```
 
### code snippet 10
 
Penulisan yang sama dalam bentuk lebih singkat menggunakan operator ternary:
 
```
void main() {
  final time = 20;
  final greeting = time < 18 ? 'Good day.' : 'Good evening.';
  print(greeting);
}
```
 
Hasil:
 
```
Good evening.
```
 
### code snippet 11
 
Menggunakan nomor hari untuk mencetak nama hari. Hanya *case* yang cocok yang dijalankan, sehingga `break` tidak diperlukan.
 
```
void main() {
  final day = 4;
  switch (day) {
    case 1:
      print('Monday');
    case 2:
      print('Tuesday');
    case 3:
      print('Wednesday');
    case 4:
      print('Thursday');
    case 5:
      print('Friday');
    case 6:
      print('Saturday');
    case 7:
      print('Sunday');
  }
}
```
 
Hasil:
 
```
Thursday
```
 
### code snippet 12
 
Kata kunci `default` dijalankan jika tidak ada *case* yang cocok, dan harus diletakkan paling akhir:
 
```
void main() {
  final day = 9;
  switch (day) {
    case 6:
      print('Today is Saturday');
    case 7:
      print('Today is Sunday');
    default:
      print('Looking forward to the weekend');
  }
}
 
```
 
Hasil:
 
```
Looking forward to the weekend
```
 
### code snippet 13
 
*Case* kosong akan menggunakan kode dari *case* berikutnya, sehingga beberapa nilai dapat berbagi kode yang sama:
 
```
void main() {
  final day = 'Sunday';
  switch (day) {
    case 'Saturday':
    case 'Sunday':
      print('Weekend');
    default:
      print('Weekday');
  }
}
```
 
Hasil:
 
```
Weekend
```
 
### code snippet 14
 
Beberapa nilai dapat ditempatkan dalam satu `case` menggunakan `||`, yang berarti "atau":
 
```
void main() {
  final fruit = 'lemon';
  switch (fruit) {
    case 'apple' || 'cherry' || 'strawberry':
      print('$fruit is red');
    case 'banana' || 'lemon':
      print('$fruit is yellow');
    default:
      print('I do not know the color of $fruit');
  }
}
```
 
Hasil:
 
```
lemon is yellow
```
 
### code snippet 15
 
Nilai `switch` dapat berupa *string*, dan setiap `case` dapat menjalankan lebih dari satu pernyataan:
 
```
void main() {
  final command = 'start';
  switch (command) {
    case 'start':
      print('Starting the engine...');
      print('The car is running.');
    case 'stop':
      print('Stopping the engine...');
      print('The car is parked.');
    default:
      print('Unknown command: $command');
  }
}
```
 
Hasil:
 
```
Starting the engine...
The car is running.
```

## Security and Privacy
Dokumentasi sumber tidak menjelaskan dampak khusus penggunaan DART If...Else dan DART Switch terhadap keamanan maupun privasi data. Oleh karena itu, tidak ada ketentuan keamanan atau privasi khusus yang dapat dicantumkan berdasarkan sumber tersebut.

## Technical Summary
Pernyataan `if`, `else if`, dan `else` digunakan untuk mengambil keputusan berdasarkan kondisi bernilai `bool`. Operator ternary menyingkat pemilihan di antara dua nilai. Pernyataan `switch` membandingkan satu nilai dengan beberapa `case` dan hanya menjalankan blok yang cocok, tanpa memerlukan break.

## Spesifications
Tidak ada spesifikasi khusus yang di berikan oleh sumber

## Compability
- `if`, `else if`, `else`, dan operator ternary didukung oleh Dart secara umum.
- `switch` tanpa break, dan pola `||` di dalam case memerlukan Dart versi 3.0 atau lebih baru.

## Reference

- W3Schools. (n.d.). DART If...Else.
  https://www.w3schools.com/dart/dart_if_else.php
- W3Schools. (n.d.). DART Switch.
  https://www.w3schools.com/dart/dart_switch.php
