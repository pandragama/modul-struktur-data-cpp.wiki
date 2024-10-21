# Implementasi Single Linked List (SLL) dalam C++

## Pengantar

**Single Linked List (SLL)** adalah salah satu struktur data dinamis yang sering digunakan dalam pemrograman. Berbeda dengan array yang memiliki ukuran tetap, linked list memungkinkan kita menambahkan dan menghapus elemen secara dinamis tanpa perlu mengalokasikan memori dalam jumlah tetap. Hal ini sangat berguna ketika kita tidak tahu berapa banyak elemen yang akan disimpan dalam struktur data tersebut.

Pada **Single Linked List**, setiap elemen atau **node** menyimpan dua hal:
1. **Data**: Informasi yang ingin disimpan (misalnya, angka, string, atau objek).
2. **Pointer**: Sebuah referensi atau alamat yang menunjuk ke elemen berikutnya dalam list.

Struktur ini memungkinkan elemen-elemen dalam linked list tidak perlu disimpan dalam urutan yang berdekatan di memori. Setiap elemen hanya tahu di mana elemen berikutnya berada, sehingga memungkinkan penyisipan atau penghapusan elemen di berbagai posisi dalam list dengan efisien, tanpa harus menggeser elemen-elemen lainnya seperti yang dilakukan dalam array.

Beberapa operasi dasar yang bisa dilakukan pada Single Linked List antara lain:
- **Menambahkan elemen** di awal, tengah, atau akhir list.
- **Menghapus elemen** dari awal, tengah, atau akhir list.
- **Menelusuri list** untuk mencari elemen tertentu atau melakukan operasi lainnya seperti menghitung jumlah elemen.

Single Linked List memiliki keterbatasan, yaitu akses ke elemen hanya bisa dilakukan secara sekuensial dari awal hingga akhir. Ini berarti untuk menemukan elemen tertentu, kita harus mulai dari elemen pertama dan melanjutkan hingga menemukan elemen yang dicari. Namun, fleksibilitas dalam menambah dan menghapus elemen membuat linked list sangat berguna dalam banyak kasus.

Mari kita implementasikan Single Linked List dengan ketiga file berikut:
- **SLL.h** (Header file)
- **SLL.cpp** (Implementasi fungsi-fungsi untuk SLL)
- **main.cpp** (Program utama yang mengelola daftar masakan)

---

## **Header File: `SLL.h`**

```cpp
#ifndef SLL_H_INCLUDED
#define SLL_H_INCLUDED

#include <iostream>
#define first(L) L.first
#define nil NULL
#define next(P) P->next
#define info(P) P->info

using namespace std;

const int S = 50; // Konstanta jumlah maksimal sisa porsi

// Definisi tipe data masakan
struct masakan {
    int nomor;         // Nomor masakan
    string nama;       // Nama masakan
    int sisaPorsi;     // Jumlah sisa porsi masakan
};

// Alias tipe data masakan sebagai infotype
typedef masakan infotype;

// Alias pointer ke elemen sebagai address
typedef struct ElmtMsk *address;

// Struktur elemen list
struct ElmtMsk{
    infotype info;     // Data yang disimpan (masakan)
    address next;      // Pointer ke elemen berikutnya
};

// Struktur list (penunjuk elemen pertama)
struct List{
    address first;     // Pointer ke elemen pertama
};

// Deklarasi Fungsi
void createNewList(List &L);
void insertLast(List &L, address p);
void deleteFirst(List &L, address &p);
void deleteLast(List &L, address &p);
void deleteAfter(List &L, address prec, address &p);
bool empty(List mList);
infotype newMasakan(int no, string nama);
address newElementList(infotype m);
void addNElementList(List &mList, int N);
void showAllFood(List mList);
void showAvailableFood(List mList);
address findMinRemaining(List mList);
void showBestSeller(List mList);
void deleteAllSoldOut(List &mList);
void transaction(List &L, int noMasakan, int porsi); // Bagian dari latihan

#endif // SLL_H_INCLUDED
```

### Penjelasan:
- **List**: Merupakan struktur yang berisi pointer ke elemen pertama dari linked list.
- **ElmtMsk**: Merupakan struktur dari elemen yang ada dalam list, yang menyimpan data (masakan) dan pointer ke elemen berikutnya.
- **infotype**: Alias dari tipe data `masakan`.
- Fungsi-fungsi yang dideklarasikan akan diimplementasikan di file **SLL.cpp**.

---

## **Implementasi: `SLL.cpp`**

### 1. Membuat List Baru

```cpp
void createNewList(List &L){
    first(L) = nil;
}
```
- Fungsi ini menginisialisasi list baru dengan menjadikan pointer pertama (`first`) bernilai `NULL` atau kosong.

### 2. Menambah Elemen di Akhir List

```cpp
void insertLast(List &L, address p){
    address x;

    if (first(L) == nil){
        first(L) = p; // Jika list kosong, elemen pertama adalah elemen baru
    } else {
        x = first(L); // Mulai dari elemen pertama
        while (next(x) != nil){ // Mencari elemen terakhir
            x = next(x);
        }
        next(x) = p; // Menambahkan elemen baru di akhir
    }
}
```
- Fungsi ini digunakan untuk menambahkan elemen baru pada akhir list. Jika list kosong, elemen baru menjadi elemen pertama.

### 3. Menghapus Elemen Pertama

```cpp
void deleteFirst(List &L, address &p){
    if (first(L) == nil){
        cout << "List masakan kosong" << endl;
    } else {
        p = first(L); // Menyimpan elemen pertama
        first(L) = next(p); // Menggeser pointer ke elemen berikutnya
    }
}
```
- Fungsi ini menghapus elemen pertama dari list dan menyimpannya dalam variabel `p`.

### 4. Menghapus Elemen Terakhir

```cpp
void deleteLast(List &L, address &p){
    if (first(L) == nil){
        cout << "List masakan kosong" << endl;
    } else {
        if (next(first(L)) == nil){
            p = first(L); // Jika hanya ada satu elemen, hapus elemen pertama
            first(L) = nil;
        } else {
            address q;
            p = first(L);
            while (next(p) != nil){
                q = p;
                p = next(p); // Mencari elemen terakhir
            }
            next(q) = nil; // Menghapus elemen terakhir
        }
    }
}
```
- Fungsi ini menghapus elemen terakhir dari list.

### 5. Membuat Elemen Baru

```cpp
infotype newMasakan(int no, string nama){
    infotype e;
    e.nomor = no;
    e.nama = nama;
    e.sisaPorsi = S; // Inisialisasi sisa porsi dengan nilai konstanta
    return e;
}

address newElementList(infotype m){
    address p;
    p = new ElmtMsk; // Alokasi memori untuk elemen baru
    info(p) = m; // Menyimpan informasi masakan
    next(p) = nil; // Elemen baru belum terhubung ke elemen lain
    return p;
}
```
- `newMasakan`: Membuat dan mengembalikan data masakan baru.
- `newElementList`: Membuat node baru yang berisi data masakan dan mengembalikannya.

### 6. Menampilkan Semua Data Masakan

```cpp
void showAllFood(List mList){
    address p;

    if (!empty(mList)){
        p = first(mList);
        while (p != nil){
            cout << "No. " << info(p).nomor << " : "<< info(p).nama << endl;
            p = next(p);
        }
    } else {
        cout << "Tidak ada masakan yang dapat ditampilkan." << endl;
    }
}
```
- Fungsi ini menampilkan semua masakan dalam list.

### 7. Menampilkan Masakan yang Tersedia (Belum Habis)

```cpp
void showAvailableFood(List mList){
    address p;

    if (!empty(mList)){
        p = first(mList);
        while (p != nil){
            if (info(p).sisaPorsi > 0) {
                cout << "No. " << info(p).nomor << " : "<< info(p).nama << endl;
            }
            p = next(p);
        }
    } else {
        cout << "Tidak ada masakan yang dapat ditampilkan." << endl;
    }
}
```
- Menampilkan hanya masakan yang masih memiliki sisa porsi.

### 8. Transaksi: Mengurangi Sisa Porsi (Latihan Mandiri)

**[LATIHAN MANDIRI]** Tambahkan prosedur transasksi: 
- Menampilkan ada tidaknya masakan yang dipesan
- Menguragi sisaPorsi dengan porsi yang dipesan
- Menampilkan hasil transaksi

```cpp
void transaction(List &L, int noMasakan, int porsi){
    // Kerjakan sebagai latihan
}
```
- Fungsi ini digunakan untuk mengurangi jumlah sisa porsi suatu masakan setelah terjadi transaksi pembelian.

---

## **File Utama: `main.cpp`**

```cpp
#include "SLL.h"

int main()
{
    List food;
    createNewList(food);

    bool status = false;
    int choice;
    while (!status){
        cout << "Menu" << endl;
        cout << "1. Tambah data masakan" << endl;
        cout << "2. Tampilkan semua data masakan " << endl;
        cout << "3. Tampilkan semua data masakan yang masih tersedia (belum habis terjual)" << endl;
        cout << "4. Tampilkan semua data masakan yang paling laku terjual (best seller)" << endl;
        cout << "5. Hapus semua data masakan yang sudah laku terjual" << endl;
        cout << "6. Beli masakan" << endl; // Bagian dari latihan
        cout << "0. Selesai" << endl;
        cout << "Silakan pilih angka antara 0 hingga 6 untuk memilih menu di atas : ";
        cin >> choice;
        switch (choice){
            case 1:
                addNElementList(food, 1);
                break;
            case 2:
                showAllFood(food);
                break;
            case 3:
                showAvailableFood(food);
                break;
            case 4:
                showBestSeller(food);
                break;
            case 5:
                deleteAllSoldOut(food);
                break;
            case 6:
                // Kerjakan sebagai latihan
            case 0:
                status = true;
                break;
            default:
                cout << "Angka yang diinput salah, harap inputkan kembali" << endl;
        }
        cout << endl;
    }

}

```

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp SLL.cpp -o main && ./main
```