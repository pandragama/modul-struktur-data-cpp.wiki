# Circular Singly Linked List (CSLL) in C++

## Pendahuluan
Pada Circular Linked List, tidak ada node yang menunjuk ke `NULL` dan traversal dapat dimulai dari mana saja di dalam list. Modul ini akan mengimplementasikan Single Linked List yang "Circular". Circular Singly Linked List (CSLL) adalah variasi dari linked list di mana node terakhir menunjuk kembali ke node pertama, sehingga membentuk siklus. Pada CSLL, kita bisa melakukan operasi dasar seperti menambah dan menghapus elemen baik di awal maupun di akhir list, serta menampilkan data dengan traversal yang bersifat melingkar.

Secara spesifik, kita akan membahas implementasi CSLL untuk mengelola playlist lagu, dilengkapi dengan penjelasan tiap bagian kode.

---

## Header File: `CSLL.h`
```cpp
#ifndef CSLL_H_INCLUDED
#define CSLL_H_INCLUDED

#include <iostream>
using namespace std;

#define first(L) ((L).first)
#define next(P) P->next
#define info(P) P->info

// Struktur untuk menyimpan informasi lagu
struct lagu {
    string artis;  // Nama artis
    string judul;  // Judul lagu
    string genre;  // Genre musik
    int playtime;  // Durasi lagu (dalam detik)
};

typedef struct lagu infotype;
typedef struct elmList *address;

// Node pada Circular Linked List
struct elmList {
    address next;   // Pointer ke node berikutnya
    infotype info;  // Informasi lagu
};

// Struktur List untuk mengelola node pertama
struct List {
    address first;  // Pointer ke node pertama
};

// Fungsi untuk operasi dasar CSLL
void createList(List &L);
void createElement(infotype x, address &P);
void insertFirst(List &L, address P);
void insertLast(List &L, address P);
void deleteFirst(List &L, address P);
void deleteLast(List &L, address P);
void showSemuaLagu(List L);
void tambahLagu(List &L, address P, string posisi);

// Fungsi tambahan untuk latihan sesuai dengan NIM
// address cariLagu(List L, string artis, string judul);
// void showMostPlay(List L); // NIM GANJIL
// void resetPlaylist(List &L); // NIM GANJIL
// int countGenre(List L, string genre); // NIM GENAP
// void play(List L, string artisStart, string judulStart, string artisEnd, string judulEnd); // NIM GENAP

#endif // CSLL_H_INCLUDED
```

### Penjelasan:
- **`lagu`**: Struktur data untuk menyimpan informasi mengenai lagu.
- **`elmList`**: Node dalam CSLL yang menyimpan lagu dan pointer ke node berikutnya.
- **`List`**: Struktur list yang menyimpan pointer ke node pertama.
- **Macro**: Menggunakan `#define` untuk memudahkan akses ke elemen-elemen dalam struktur list dan node.

---

## Implementasi: `CSLL.cpp`

### 1. Inisialisasi List
```cpp
void createList(List &L) {
    first(L) = NULL;  // Set awal list kosong
}
```
- **Penjelasan**: Fungsi ini menginisialisasi list dengan mengatur `first` menjadi `NULL`, yang menandakan bahwa list kosong.

### 2. Membuat Elemen Baru
```cpp
void createElement(infotype x, address &P) {
    P = new elmList;  // Alokasi memori untuk elemen baru
    next(P) = NULL;   // Pointer next diinisialisasi ke NULL
    info(P) = x;      // Isi informasi lagu
}
```
- **Penjelasan**: Fungsi ini membuat node baru dengan informasi lagu yang diberikan (`x`), dan pointer `next` diinisialisasi ke `NULL`.

### 3. Menambah Elemen di Awal List
```cpp
void insertFirst(List &L, address P) {
    address Q = first(L);  // Variabel Q untuk traversing
    if (first(L) == NULL) {
        first(L) = P;
        next(first(L)) = first(L);  // List baru, node pertama menunjuk ke dirinya sendiri
    } else {
        while (next(Q) != first(L)) {
            Q = next(Q);  // Mencari node terakhir
        }
        next(P) = first(L);  // Hubungkan elemen baru ke elemen pertama
        next(Q) = P;         // Node terakhir menunjuk ke elemen baru
        first(L) = P;        // Update elemen pertama menjadi elemen baru
    }
}
```
- **Penjelasan**: Fungsi ini menambahkan elemen baru di awal list. Jika list kosong, node pertama menunjuk ke dirinya sendiri. Jika tidak kosong, node baru disisipkan sebelum node pertama.

### 4. Menambah Elemen di Akhir List
```cpp
void insertLast(List &L, address P) {
    address Q = first(L);
    if (first(L) == NULL) {
        first(L) = P;
        next(first(L)) = first(L);  // List baru, node pertama menunjuk ke dirinya sendiri
    } else {
        while (next(Q) != first(L)) {
            Q = next(Q);  // Mencari node terakhir
        }
        next(P) = next(Q);  // Hubungkan elemen baru ke elemen pertama
        next(Q) = P;        // Node terakhir menunjuk ke elemen baru
    }
}
```
- **Penjelasan**: Fungsi ini menambahkan elemen baru di akhir list. Jika list kosong, node pertama menunjuk ke dirinya sendiri. Jika tidak kosong, node baru disisipkan setelah node terakhir.

### 5. Menghapus Elemen Pertama
```cpp
void deleteFirst(List &L, address P) {
    P = first(L);
    if (next(first(L)) == first(L)) {
        first(L) = NULL;  // Jika hanya ada satu elemen
    } else {
        address Q = first(L);
        while (next(Q) != first(L)) {
            Q = next(Q);  // Mencari node terakhir
        }
        next(Q) = next(first(L));  // Node terakhir menunjuk ke node kedua
        next(first(L)) = NULL;
        first(L) = next(Q);  // Update elemen pertama
    }
}
```
- **Penjelasan**: Menghapus elemen pertama dari list. Jika hanya ada satu elemen, list menjadi kosong. Jika tidak, elemen pertama dihapus dan elemen berikutnya menjadi yang pertama.

### 6. Menampilkan Semua Lagu
```cpp
void showSemuaLagu(List L) {
    address Q = first(L);
    if (first(L) != NULL) {
        do {
            cout << info(Q).artis << endl;
            cout << info(Q).judul << endl;
            cout << info(Q).genre << endl;
            cout << info(Q).playtime << endl;
            cout << "------------------------" << endl;
            Q = next(Q);  // Traversing ke elemen berikutnya
        } while (Q != first(L));  // Hingga kembali ke elemen pertama
    } else {
        cout << "List Kosong" << endl;
    }
}
```
- **Penjelasan**: Fungsi ini menampilkan seluruh lagu dalam list dengan melakukan traversal dari node pertama hingga kembali lagi ke node pertama.

### 7. Menambahkan Lagu
```cpp
void tambahLagu(List &L, address P, string posisi){
    if (posisi == "awal"){
        insertFirst(L, P);
    } else{
        insertLast(L,P);
    }
}
```
- **Penjelasan**: Fungsi ini menambahkan lagu ke dalam list di posisi tertentu, berdasarkan nilai string posisi. Lagu dapat ditambahkan di awal maupun akhir list.

### 8. Latihan Berdasarkan NIM

#### 1. Fungsi `showMostPlay(List L)` - (NIM GANJIL)
> Fungsi ini menampilkan lagu yang paling sering diputar, yaitu lagu dengan nilai `playtime` terbesar.
> - **Output**: Menampilkan artis dan judul lagu yang paling sering diputar.

#### 2. Fungsi `resetPlaylist(List &L)` - (NIM GANJIL)
> Fungsi ini menghapus semua elemen lagu dari playlist dan mengatur kembali list menjadi kosong.
> - **Output**: Menampilkan pesan bahwa playlist telah di-reset.

#### 3. Fungsi `cariLagu(List L, string artis, string judul)`
> Fungsi pembantu untuk mencari lagu dalam list berdasarkan nama artis dan judul lagunya, dan mengembalikan alamat elemen lagu tersebut.
> - **Output**: Mengembalikan alamat lagu jika ditemukan, atau `NULL` jika tidak ada yang cocok.

#### 4. Fungsi `countGenre(List L, string genre)` - (NIM GENAP)
> Fungsi ini menghitung dan mengembalikan jumlah lagu dengan genre tertentu.
> - **Output**: Mengembalikan jumlah lagu yang memiliki genre yang sesuai.

#### 5. Fungsi `play(List L, string artisStart, string judulStart, string artisEnd, string judulEnd)` - (NIM GENAP)
> Fungsi ini memainkan lagu mulai dari lagu tertentu (`artisStart`, `judulStart`) hingga lagu tertentu (`artisEnd`, `judulEnd`).
> - **Output**: Menampilkan daftar lagu yang dimainkan.

---

## File Utama: `main.cpp`
```cpp
#include "CSLL.h"

int main() {
    List L;
    createList(L);

    infotype x;
    address P;

    x.artis = "Raisa";
    x.genre = "Pop";
    x.judul = "Apalah Arti Menunggu";
    x.playtime = 120;
    createElement(x, P);
    tambahLagu(L, P, "awal");

    x.artis = "Michael Buble";
    x.genre = "Jazz";
    x.judul = "You Don't Know Me";
    x.playtime = 100;
    createElement(x, P);
    tambahLagu(L, P, "awal");

    x.artis = "Say My Name";
    x.genre = "RnB";
    x.judul = "Destiny Child";
    x.playtime = 115;
    createElement(x, P);
    tambahLagu(L, P, "akhir");

    showSemuaLagu(L);

    // NIM GANJIL
    // showMostPlay(L);
    // resetPlaylist(L);
    // showSemuaLagu(L);

    // NIM GENAP
    // cout << "Genre Pop: " << countGenre(L, "Pop") << endl;
    // play(L, "Reality Club", "Anything You Want", "Michael Buble", "You Don't Know Me");

    return 0;
}
```
- **Penjelasan**: Program utama ini mendemonstrasikan cara menambahkan beberapa lagu ke dalam playlist dan menampilkannya menggunakan CSLL.

---

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp CSLL.cpp -o main && ./main
```
