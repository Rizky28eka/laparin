<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Laparin: aplikasi pesan makanan dengan informasi gizi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Laparin menampilkan menu makanan dalam carousel dan membuka tiap hidangan dengan informasi gizinya, seperti kalori, lemak, lemak jenuh, dan kolesterol, di samping alamat restoran.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan hidangan contoh.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |
|---|---|
| <img src="https://i.postimg.cc/1tdGgXxv/Screenshot-2023-06-26-at-08-42-55.png" alt="Laparin 1" width="200" /> | <img src="https://i.postimg.cc/kD3WcHg8/Screenshot-2023-06-26-at-08-42-57.png" alt="Laparin 2" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/Ctwf9mNBdWn/)

## Latar belakang

Aplikasi makanan jarang menampilkan kandungan makanannya. Proyek ini menaruh tabel gizi di layar hidangan dan menyimpan state carousel di controller GetX.

## Fitur

**Menu**
- Beranda dengan carousel hidangan.
- Informasi gizi tiap hidangan.
- Alamat restoran di halaman.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Manajemen state | GetX |
| Antarmuka | carousel_slider |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/laparin.git
cd laparin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
