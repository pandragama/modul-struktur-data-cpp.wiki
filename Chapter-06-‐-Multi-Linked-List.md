# Implementasi Multi Linked List dalam C++

## Pengantar

Multi Linked List adalah struktur data yang memperluas konsep Linked List dengan memungkinkan elemen-elemen di satu daftar terhubung ke elemen-elemen di daftar lain. Hubungan ini sering digunakan dalam representasi data kompleks, seperti pada kasus penumpang pesawat yang terkait dengan jadwal penerbangan.

**Struktur Multi Linked List**:
- **List Penumpang**: Berisi data penumpang.
- **List Jadwal**: Berisi data jadwal penerbangan.
- Hubungan antara penumpang dan jadwal dibuat melalui pointer dari penumpang ke jadwal yang dipilih.

**Ilustrasi:**
![enter image description here](https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-multi-linked-list-one-to-many.png?raw=true)

---

## Studi Kasus: Sistem Jadwal Penerbangan dan Penumpang**

### **Penjelasan Kasus**

1. **Data Jadwal Penerbangan**:
   - Setiap jadwal memiliki informasi seperti kode penerbangan, jenis pesawat, tanggal, asal, tujuan, dan kapasitas.

2. **Data Penumpang**:
   - Setiap penumpang memiliki informasi seperti nama, NIK, jenis kelamin, usia, dan jadwal penerbangan yang dipilih.

3. **Relasi**:
   - Setiap penumpang memilih salah satu jadwal penerbangan. Hubungan ini direpresentasikan menggunakan pointer dari elemen penumpang ke elemen jadwal.

---

## **Header File: `flight.h`**

File header ini mendeklarasikan struktur data, fungsi, dan prosedur yang digunakan untuk mengelola multi linked list.

#### **Struktur Data**

```cpp
struct penumpang {
    string nama, nik, jk;
    int usia;
};

struct jadwalPenerbangan {
    string kode, jenis, tanggal, waktu, asal, tujuan;
    int kapasitas;
};
```

- **`penumpang`**: Menyimpan informasi dasar penumpang.
- **`jadwalPenerbangan`**: Menyimpan informasi jadwal penerbangan.

#### **Elemen dan List**

```cpp
struct elemenJadwal {
    jadwalPenerbangan info;
    adr_jadwalP next;
};

struct elemenPenumpang {
    penumpang info;
    adr_jadwalP jadwalP;
    adr_penumpangP next;
};
```

- **`elemenJadwal`**: Node untuk list jadwal.
- **`elemenPenumpang`**: Node untuk list penumpang, memiliki pointer ke jadwal penerbangan.

```cpp
struct listPenumpang {
    adr_penumpangP first;
};

struct listJadwal {
    adr_jadwalP first;
};
```

- **`listPenumpang`** dan **`listJadwal`**: Mewakili daftar penumpang dan jadwal.

#### **Selengkapnya**

```cpp
#ifndef FLIGHT_H_INCLUDED
#define FLIGHT_H_INCLUDED

#include <iostream>
#include <string>

#define info(P) (P)->info
#define next(P) (P)->next
#define jadwalP(P) (P)->jadwalP
#define first(L) ((L).first)

using namespace std;

typedef struct elemenJadwal *adr_jadwalP;
typedef struct elemenPenumpang *adr_penumpangP;

struct penumpang {
    string nama, nik, jk;
    int usia;
};

struct jadwalPenerbangan {
    string kode, jenis, tanggal, waktu, asal, tujuan;
    int kapasitas;
};

struct elemenJadwal {
    jadwalPenerbangan info;
    adr_jadwalP next;
};

struct elemenPenumpang {
    penumpang info;
    adr_jadwalP jadwalP;
    adr_penumpangP next;
};

struct listPenumpang {
    adr_penumpangP first;
};

struct listJadwal {
    adr_jadwalP first;
};

// Fungsi dan Prosedur Jadwal
void createListJadwal(listJadwal &LJ);
adr_jadwalP createElemenJadwal(jadwalPenerbangan x);
void insertLastJ(listJadwal &LJ, adr_jadwalP p);
void showJadwal(const listJadwal &LJ);
void deleteFirstJ(listJadwal &LJ, adr_jadwalP &p);
adr_jadwalP searchJ(const listJadwal &LJ, string dari, string ke, string tanggal);

// Fungsi dan Prosedur Penumpang
void createListPenumpang(listPenumpang &LP);
adr_penumpangP createElemenPenumpang(penumpang x);
void insertLastP(listPenumpang &LP, adr_penumpangP p);
void booking(listPenumpang &LP, penumpang x, const listJadwal &LJ, string dari, string ke, string tanggal);
void showPenumpang(const listPenumpang &LP);
void reschedule(listPenumpang &LP, const listJadwal &LJ, string NIK, string newDari, string newKe, string newTanggal);
void showAllListPenumpang(const listJadwal &LJ, const listPenumpang &LP, string kode);

#endif // FLIGHT_H_INCLUDED

```

---

## **Impelementasi Header File: `flight.cpp`**

#### **1. List Jadwal**

- **Inisialisasi**:
```cpp
void createListJadwal(listJadwal &LJ) {
    first(LJ) = nullptr;
}
```
Fungsi untuk menginisialisasi list jadwal dengan `nullptr`.

- **Membuat Node Baru**:
```cpp
adr_jadwalP createElemenJadwal(jadwalPenerbangan x) {
    adr_jadwalP p = new elemenJadwal;
    info(p) = x;
    next(p) = nullptr;
    return p;
}
```
Fungsi untuk membuat elemen baru berisi informasi jadwal.

- **Menambahkan Node di Akhir**:
```cpp
void insertLastJ(listJadwal &LJ, adr_jadwalP p) {
    if (first(LJ) == nullptr) {
        first(LJ) = p;
    } else {
        adr_jadwalP temp = first(LJ);
        while (next(temp) != nullptr) {
            temp = next(temp);
        }
        next(temp) = p;
    }
}
```
Menambahkan node baru di akhir list.

- **Menampilkan Jadwal**:
```cpp
void showJadwal(const listJadwal &LJ) {
    adr_jadwalP p = first(LJ);
    cout << "================= JADWAL PENERBANGAN =================" << endl;
    while (p != nullptr) {
        cout << "Kode      : " << info(p).kode << endl;
        cout << "Jenis     : " << info(p).jenis << endl;
        cout << "Tanggal   : " << info(p).tanggal << endl;
        cout << "Waktu     : " << info(p).waktu << endl;
        cout << "Asal      : " << info(p).asal << endl;
        cout << "Tujuan    : " << info(p).tujuan << endl;
        cout << "Kapasitas : " << info(p).kapasitas << endl;
        cout << "----------------------------------------------------" << endl;
        p = next(p);
    }
}
```
Menampilkan seluruh jadwal penerbangan.

- **Mencari Jadwal**:
```cpp
adr_jadwalP searchJ(const listJadwal &LJ, string dari, string ke, string tanggal) {
    adr_jadwalP p = first(LJ);
    while (p != nullptr) {
        if (info(p).asal == dari && info(p).tujuan == ke && info(p).tanggal == tanggal) {
            return p;
        }
        p = next(p);
    }
    return nullptr;
}
```
Mencari jadwal penerbangan berdasarkan asal, tujuan, dan tanggal.

#### **2. List Penumpang**

- **Inisialisasi**:
```cpp
void createListPenumpang(listPenumpang &LP) {
    first(LP) = nullptr;
}
```
Fungsi untuk menginisialisasi list penumpang dengan `nullptr`.

- **Membuat Node Baru**:
```cpp
adr_penumpangP createElemenPenumpang(penumpang x) {
    adr_penumpangP p = new elemenPenumpang;
    info(p) = x;
    jadwalP(p) = nullptr;
    next(p) = nullptr;
    return p;
}
```
Fungsi untuk membuat elemen baru berisi informasi penumpang.

- **Menambahkan Node di Akhir**:
```cpp
void insertLastP(listPenumpang &LP, adr_penumpangP p) {
    if (first(LP) == nullptr) {
        first(LP) = p;
    } else {
        adr_penumpangP temp = first(LP);
        while (next(temp) != nullptr) {
            temp = next(temp);
        }
        next(temp) = p;
    }
}
```
Menambahkan node baru di akhir list.

- **Booking Penumpang**:
```cpp
void booking(listPenumpang &LP, penumpang x, const listJadwal &LJ, string dari, string ke, string tanggal) {
    adr_penumpangP p = createElemenPenumpang(x);
    adr_jadwalP jadwal = searchJ(LJ, dari, ke, tanggal);
    if (jadwal != nullptr) {
        jadwalP(p) = jadwal;
    }
    insertLastP(LP, p);
}
```
Menghubungkan penumpang dengan jadwal penerbangan.

- **Menampilkan Penumpang**:
```cpp
void showPenumpang(const listPenumpang &LP) {
    adr_penumpangP p = first(LP);
    cout << "================= DATA PENUMPANG =================" << endl;
    while (p != nullptr) {
        cout << "Nama       : " << info(p).nama << endl;
        cout << "NIK        : " << info(p).nik << endl;
        cout << "Jenis Kelamin : " << info(p).jk << endl;
        cout << "Usia       : " << info(p).usia << endl;
        if (jadwalP(p) != nullptr) {
            cout << "Kode Penerbangan : " << info(jadwalP(p)).kode << endl;
        } else {
            cout << "Jadwal Penerbangan : Tidak Ditemukan" << endl;
        }
        cout << "-----------------------------------------------" << endl;
        p = next(p);
    }
}
```
Menampilkan daftar seluruh penumpang beserta jadwalnya.

- **Reschedule Penumpang**:
```cpp
void reschedule(listPenumpang &LP, const listJadwal &LJ, string NIK, string newDari, string newKe, string newTanggal) {
    adr_penumpangP p = first(LP);
    while (p != nullptr && info(p).nik != NIK) {
        p = next(p);
    }
    adr_jadwalP newJadwal = searchJ(LJ, newDari, newKe, newTanggal);
    if (p != nullptr && newJadwal != nullptr) {
        jadwalP(p) = newJadwal;
    }
}
```
Mengubah jadwal penerbangan penumpang.

- **Menampilkan Penumpang Tertentu**:
```cpp
void showAllListPenumpang(const listJadwal &LJ, const listPenumpang &LP, string kode) {
    adr_jadwalP jadwal = first(LJ);
    while (jadwal != nullptr && info(jadwal).kode != kode) {
        jadwal = next(jadwal);
    }

    if (jadwal != nullptr) {
        adr_penumpangP p = first(LP);
        int total = 0;
        cout << "================= PENUMPANG PENERBANGAN " << kode << " =================" << endl;
        while (p != nullptr) {
            if (jadwalP(p) == jadwal) {
                total++;
                cout << "Nama: " << info(p).nama << endl;
                cout << "NIK: " << info(p).nik << endl;
                cout << "-----------------------------------------------" << endl;
            }
            p = next(p);
        }
        cout << "Total Penumpang: " << total << endl;
        cout << "==================================================" << endl;
    }
}
```
Menampilkan daftar seluruh penumpang dari suatu jadwal penerbangan dengan kode berdasarkan kodenya.

---

## **Implementasi Utama: `main.cpp`**

#### **Alur Program**

1. **Inisialisasi**:
    - Buat list jadwal dan list penumpang.

2. **Input Jadwal Penerbangan**:
    - Masukkan beberapa jadwal penerbangan ke dalam list.

3. **Booking Penumpang**:
    - Tambahkan penumpang dan hubungkan dengan jadwal penerbangan.

4. **Menampilkan Data**:
    - Tampilkan seluruh jadwal, data penumpang, dan daftar penumpang berdasarkan kode penerbangan.

5. **Reschedule Penumpang**:
    - Pindahkan penumpang ke jadwal penerbangan baru.

6. **Validasi**:
    - Tampilkan ulang data untuk memeriksa perubahan.

#### **Kode Utama**

```cpp
#include "flight.h"

int main() {
    listJadwal LJ;
    createListJadwal(LJ);

    // Input Jadwal Penerbangan
    for (int i = 1; i <= 4; i++) {
        jadwalPenerbangan jadwal;
        cout << "Input Data Jadwal Penerbangan ke-" << i << endl;
        cout << "Kode Penerbangan : ";
        cin >> jadwal.kode;
        cout << "Jenis Pesawat    : ";
        cin >> jadwal.jenis;
        cout << "Tanggal          : ";
        cin >> jadwal.tanggal;
        cout << "Waktu            : ";
        cin >> jadwal.waktu;
        cout << "Asal Penerbangan : ";
        cin >> jadwal.asal;
        cout << "Tujuan           : ";
        cin >> jadwal.tujuan;
        cout << "Kapasitas        : ";
        cin >> jadwal.kapasitas;
        insertLastJ(LJ, createElemenJadwal(jadwal));
        cout << endl;
    }

    listPenumpang LP;
    createListPenumpang(LP);

    // Booking Penumpang
    cout << "\nBooking Penumpang" << endl;
    for (int i = 0; i < 6; i++) {
        penumpang pen;
        string asal, tujuan, tanggal;

        cout << "Data Penumpang ke-" << i + 1 << endl;
        cout << "Nama: ";
        cin >> pen.nama;
        cout << "NIK: ";
        cin >> pen.nik;
        cout << "Jenis Kelamin: ";
        cin >> pen.jk;
        cout << "Usia: ";
        cin >> pen.usia;

        cout << "Asal Penerbangan: ";
        cin >> asal;
        cout << "Tujuan Penerbangan: ";
        cin >> tujuan;
        cout << "Tanggal Penerbangan: ";
        cin >> tanggal;
        cout << endl;

        booking(LP, pen, LJ, asal, tujuan, tanggal);
    }

    // Tampilkan Data Jadwal
    showJadwal(LJ);
    cout << endl;

    // Tampilkan Penumpang
    showPenumpang(LP);

    // Tampilkan data jadwal dan list penumpangnya dengan memanggil procedure showAllListPenumpang
    string kode;
    cout << "Tampilkan Penumpang Berdasarkan Kode Penerbangan" << endl;
    cout << "Kode: ";
    cin >> kode;
    cout << endl;
    showAllListPenumpang(LJ, LP, kode);
    cout << endl;

    // Pindahkan 1 penumpang ke tanggal penerbangan lain (asal dan tujuan sama)
    string nik, dari2, ke2, tanggal2;
    cout << "Reschedule" << endl;
    cout << "NIK: ";
    cin >> nik;
    cout << "Asal: ";
    cin >> dari2;
    cout << "Tujuan: ";
    cin >> ke2;
    cout << "Tanggal: ";
    cin >> tanggal2;
    cout << endl;
    reschedule(LP, LJ, nik, dari2, ke2, tanggal2);
    cout << endl;

    // Tampilkan data jadwal dan list penumpangnya dengan memanggil procedure showAllListPenumpang. Cek apakah data yang Anda reschedule sudah berubah
    cout << "Tampilkan Penumpang Berdasarkan Kode Penerbangan" << endl;
    cout << "Kode: ";
    cin >> kode;
    cout << endl;
    showAllListPenumpang(LJ, LP, kode);
    cout << endl;

    return 0;
}
```

---

## **Ekspektasi Hasil**

```
Input Data Jadwal Penerbangan ke-1
Kode Penerbangan : QG680
Jenis Pesawat    : Airbus-A320
Tanggal          : 8-Desember-2022
Waktu            : 04:55
Asal Penerbangan : Jakarta(CKG)
Tujuan           : Denpasar(DPS)
Kapasitas        : 180

Input Data Jadwal Penerbangan ke-2
Kode Penerbangan : QG250
Jenis Pesawat    : ATR-72600
Tanggal          : 9-Desember-2022
Waktu            : 12:55
Asal Penerbangan : Surabaya(SUB)
Tujuan           : Malang(MLG)
Kapasitas        : 25

Input Data Jadwal Penerbangan ke-3
Kode Penerbangan : QG540
Jenis Pesawat    : ATR-2700
Tanggal          : 9-Desember-2022
Waktu            : 19:55
Asal Penerbangan : Malang(MLG)
Tujuan           : Surabaya(SUB)
Kapasitas        : 25

Input Data Jadwal Penerbangan ke-4
Kode Penerbangan : QG790
Jenis Pesawat    : GTR-370
Tanggal          : 10-Desember-2022
Waktu            : 13:30
Asal Penerbangan : Jakarta(CKG)
Tujuan           : Denpasar(DPS)
Kapasitas        : 45


Booking Penumpang
Data Penumpang ke-1
Nama: Nama-Anda
NIK: 12345890
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Jakarta(CKG)
Tujuan Penerbangan: Denpasar(DPS)
Tanggal Penerbangan: 8-Desember-2022

Data Penumpang ke-2
Nama: Nama-Panggilan-Dosen-Wali-Anda
NIK: 6475829107
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Surabaya(SUB)
Tujuan Penerbangan: Malang(MLG)
Tanggal Penerbangan: 9-Desember-2022

Data Penumpang ke-3
Nama: Nama/kode-asprak-Anda-hari-ini
NIK: 5638291605
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Jakarta(CKG)
Tujuan Penerbangan: Denpasar(DPS)
Tanggal Penerbangan: 10-Desember-2022

Data Penumpang ke-4
Nama: Nama-panggilan-teman-Anda-yang-duduk-di-sebelah-kiri/kanan-Anda
NIK: 547593420
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Jakarta(CKG)
Tujuan Penerbangan: Denpasar(DPS)
Tanggal Penerbangan: 8-Desember-2022

Data Penumpang ke-5
Nama: Nama-penyanyi-yang-Anda-sukai
NIK: 6475870367
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Malang(MLG)
Tujuan Penerbangan: Surabaya(SUB)
Tanggal Penerbangan: 9-Desember-2022

Data Penumpang ke-6
Nama: Salah-satu-nama-dosen-MK-Anda-semester-ini
NIK: 3658693067
Jenis Kelamin: Pria
Usia: 20
Asal Penerbangan: Jakarta(CKG)
Tujuan Penerbangan: Denpasar(DPS)
Tanggal Penerbangan: 10-Desember-2022

================= JADWAL PENERBANGAN =================
Kode      : QG680
Jenis     : Airbus-A320
Tanggal   : 8-Desember-2022
Waktu     : 04:55
Asal      : Jakarta(CKG)
Tujuan    : Denpasar(DPS)
Kapasitas : 180
----------------------------------------------------
Kode      : QG250
Jenis     : ATR-72600
Tanggal   : 9-Desember-2022
Waktu     : 12:55
Asal      : Surabaya(SUB)
Tujuan    : Malang(MLG)
Kapasitas : 25
----------------------------------------------------
Kode      : QG540
Jenis     : ATR-2700
Tanggal   : 9-Desember-2022
Waktu     : 19:55
Asal      : Malang(MLG)
Tujuan    : Surabaya(SUB)
Kapasitas : 25
----------------------------------------------------
Kode      : QG790
Jenis     : GTR-370
Tanggal   : 10-Desember-2022
Waktu     : 13:30
Asal      : Jakarta(CKG)
Tujuan    : Denpasar(DPS)
Kapasitas : 45
----------------------------------------------------

================= DATA PENUMPANG =================
Nama       : Nama-Anda
NIK        : 12345890
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG680
-----------------------------------------------
Nama       : Nama-Panggilan-Dosen-Wali-Anda
NIK        : 6475829107
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG250
-----------------------------------------------
Nama       : Nama/kode-asprak-Anda-hari-ini
NIK        : 5638291605
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG790
-----------------------------------------------
Nama       : Nama-panggilan-teman-Anda-yang-duduk-di-sebelah-kiri/kanan-Anda
NIK        : 547593420
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG680
-----------------------------------------------
Nama       : Nama-penyanyi-yang-Anda-sukai
NIK        : 6475870367
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG540
-----------------------------------------------
Nama       : Salah-satu-nama-dosen-MK-Anda-semester-ini
NIK        : 3658693067
Jenis Kelamin : Pria
Usia       : 20
Kode Penerbangan : QG790
-----------------------------------------------
Tampilkan Penumpang Berdasarkan Kode Penerbangan
Kode: QG790

================= PENUMPANG PENERBANGAN QG790 =================
Nama: Nama/kode-asprak-Anda-hari-ini
NIK: 5638291605
-----------------------------------------------
Nama: Salah-satu-nama-dosen-MK-Anda-semester-ini
NIK: 3658693067
-----------------------------------------------
Total Penumpang: 2
==================================================

Reschedule
NIK: 12345890
Asal: Jakarta(CKG)
Tujuan: Denpasar(DPS)
Tanggal: 10-Desember-2022


Tampilkan Penumpang Berdasarkan Kode Penerbangan
Kode: QG790

================= PENUMPANG PENERBANGAN QG790 =================
Nama: Nama-Anda
NIK: 12345890
-----------------------------------------------
Nama: Nama/kode-asprak-Anda-hari-ini
NIK: 5638291605
-----------------------------------------------
Nama: Salah-satu-nama-dosen-MK-Anda-semester-ini
NIK: 3658693067
-----------------------------------------------
Total Penumpang: 3
==================================================
```

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp flight.cpp -o main && ./main
```

---

## **Latihan**
1. Tambahkan fitur untuk menghapus data jadwal menggunakan prosedur `deleteFirstJ` yang sudah dideklarasikan sebelumnya, namun belum diimplementasikan. Prosedur ini digunakan untuk menghapus jadwal penerbangan pertama dalam list. Setelah itu, tampilkan seluruh isi list `jadwal penerbangan` dan `data penumpang` untuk mengetahui dampaknya.
```cpp
void deleteFirstJ(listJadwal &LJ, adr_jadwalP &p) {
    // ...
}
```