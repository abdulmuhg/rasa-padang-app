# Rasa Padang

A simple cashier app for a Padang restaurant, built for Android in Java with a local SQLite database. Staff sign in, keep the menu, ring up orders and see the day's profit.

*Rasa Padang* means "taste of Padang", the West Sumatran cuisine.

![Java](https://img.shields.io/badge/Java-Android-ED8B00?logo=openjdk&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-not%20maintained-lightgrey)

## Features

- **Sign up and sign in** for staff, stored in SQLite
- **Menu management:** add products and view their details
- **Cashier flow:** pick items, review the order (*transaksi*) and take payment (*pembayaran*)
- **Profit report** (*laba*) totalling completed sales

## How it's built

| File | Role |
| --- | --- |
| `LoginActivity`, `RegisterActivity` | Staff accounts |
| `ListProdukActivity`, `AddProdukActivity`, `DetailProdukActivity` | Menu |
| `MainActivity`, `TransaksiActivity`, `PembayaranActivity` | Taking an order |
| `LabaActivity` | Profit report |
| `SqliteHelper`, `DBHelper` | SQLite schema and queries |

Java · Android SDK · SQLite · Material Components

## Running it

Open in Android Studio and run on API 24 or newer. No backend or keys are needed.

## Status

One of my first Android apps, built over four days in October and November 2019. The last commit notes the code was never tidied up, and it's kept as a record. Not maintained.
