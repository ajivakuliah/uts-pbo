# 📘 LAPORAN PROJECT PBO - SISTEM MANAJEMEN MAHASISWA MBTI

## 📌 Nama Project
UTS_PBO - Sistem Manajemen Data Mahasiswa MBTI

## 📂 Struktur Project
```
UTS_PBO
│
├── Main.java
├── Mahasiswa.java
├── MahasiswaMBTI.java
├── MahasiswaAktif.java
├── InfoMahasiswa.java
```

## 🎯 Deskripsi Program
Program ini adalah sistem sederhana berbasis Java untuk mengelola data mahasiswa dengan konsep Object Oriented Programming (OOP). Program ini membagi mahasiswa menjadi dua jenis:
- Mahasiswa MBTI
- Mahasiswa Aktif

Fitur:
- Menambah data mahasiswa
- Menampilkan data mahasiswa

## 🧠 Konsep OOP yang Digunakan

### 1. Inheritance
Mahasiswa → parent class  
MahasiswaMBTI & MahasiswaAktif → child class

### 2. Polymorphism
Method override `tampilData()` dan penggunaan ArrayList Mahasiswa

### 3. Encapsulation
Menggunakan atribut private + getter & setter

### 4. Abstraction
Class Mahasiswa adalah abstract class

### 5. Interface
InfoMahasiswa digunakan untuk method tambahan

## 🔁 Perulangan
- do-while (menu)
- for-each (menampilkan data)

## 🔀 Percabangan
- IF-ELSE (jenis mahasiswa)
- SWITCH CASE (menu utama)

## ▶️ Cara Menjalankan
1. Buka IntelliJ IDEA
2. Set src sebagai Sources Root
3. Run Main.java

## 👨‍💻 Kesimpulan
Program ini telah menerapkan konsep dasar OOP secara lengkap (inheritance, polymorphism, encapsulation, abstraction, interface).
