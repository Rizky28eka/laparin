<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Laparin: food ordering app with nutrition facts

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Laparin shows a food menu in a carousel and opens each dish with its nutrition facts, such as calories, fat, saturated fat and cholesterol, next to the restaurant's address.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample dishes.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |
|---|---|
| <img src="https://i.postimg.cc/1tdGgXxv/Screenshot-2023-06-26-at-08-42-55.png" alt="Laparin 1" width="200" /> | <img src="https://i.postimg.cc/kD3WcHg8/Screenshot-2023-06-26-at-08-42-57.png" alt="Laparin 2" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/Ctwf9mNBdWn/)

## Background

Food apps rarely show what is in the food. This project puts a nutrition table on the dish screen and keeps the carousel state in a GetX controller.

## Features

**Menu**
- Home page with a dish carousel.
- Nutrition facts for each dish.
- Restaurant address on the page.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| State management | GetX |
| Interface | carousel_slider |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/laparin.git
cd laparin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
