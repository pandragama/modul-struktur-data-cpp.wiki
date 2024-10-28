# Implementasiu Queue dalam C++

## Pengantar
**Queue** adalah struktur data yang menerapkan prinsip *First In, First Out* (FIFO). Ini berarti elemen yang pertama kali dimasukkan ke dalam queue adalah yang pertama kali diakses atau dikeluarkan. Queue digunakan dalam berbagai aplikasi, misalnya dalam sistem antrian pelanggan, pengelolaan proses dalam sistem operasi, dan sebagainya.

**Operasi Utama**:
   - **Enqueue**: Menambah elemen di akhir antrian.
   - **Dequeue**: Menghapus elemen dari awal antrian.

Struktur utama dari implementasi queue dalam program ini menggunakan tiga file (seperti pada chapter sebelumnya):
1. **queue.h**: Berisi deklarasi struktur data dan fungsi.
2. **queue.cpp**: Berisi implementasi fungsi yang dideklarasikan.
3. **main.cpp**: Berisi fungsi utama untuk pengujian.

## 1. Header File: `queue.h`

```cpp
#ifndef QUEUE_H_INCLUDED
#define QUEUE_H_INCLUDED

#include <iostream>
#define head(Q) ((Q).head)
#define tail(Q) ((Q).tail)
#define next(P) P->next
#define info(P) P->info
#define Nil NULL

using namespace std;

const int harga = 1000;

struct data {
    int pieces;   // Jumlah barang yang dibeli
    int qTimes;   // Jumlah antrean ulang
};

typedef struct data infotype;
typedef struct ElemQ *address;

struct ElemQ {
    infotype info;
    address next;
};

struct Queue {
    address head, tail;
};

// Deklarasi fungsi
void createQueue(Queue &Q);
bool isEmpty(Queue Q);
address createElemQ(int v);
void enqueue(Queue &Q, address P);
void dequeue(Queue &Q, address &P);
address _front(Queue Q);
address _back(Queue Q);
int _size(Queue Q);
void printInfo(Queue Q);
int transaksi(Queue &Q);

#endif // QUEUE_H_INCLUDED
```

**Penjelasan**:
- Struktur `data` digunakan untuk menyimpan informasi *pieces* (jumlah item yang dibeli) dan *qTimes* (jumlah kali mengantri ulang).
- Struktur `ElemQ` adalah elemen dari queue yang menyimpan data barang dan penunjuk ke elemen berikutnya.
- Struktur `Queue` memiliki *head* dan *tail* untuk mengelola antrian.

## 2. Implementasi: `queue.cpp`

Berikut adalah implementasi dari fungsi-fungsi di dalam queue.

```cpp
#include "queue.h"

void createQueue(Queue &Q) {
    head(Q) = Nil;
    tail(Q) = Nil;
}

bool isEmpty(Queue Q) {
    return (head(Q) == Nil && tail(Q) == Nil);
}
```

- `createQueue`: Menginisialisasi queue baru yang kosong.
- `isEmpty`: Mengecek apakah queue kosong.

```cpp
address createElemQ(int v) {
    address P = new ElemQ;
    info(P).pieces = v;
    info(P).qTimes = 0;
    next(P) = Nil;
    return P;
}
```

- `createElemQ`: Membuat elemen baru dengan *pieces* yang ditentukan oleh parameter `v`, dan menginisialisasi *qTimes* menjadi 0.

```cpp
void enqueue(Queue &Q, address P) {
    if (isEmpty(Q)) {
        head(Q) = P;
        tail(Q) = P;
    } else {
        next(tail(Q)) = P;
        tail(Q) = P;
    }
}
```

- `enqueue`: Menambahkan elemen di bagian akhir queue. Jika queue kosong, elemen pertama akan menjadi head dan tail.

```cpp
void dequeue(Queue &Q, address &P) {
    if (isEmpty(Q)) {
        cout << "List Kosong" << endl;
    } else if (head(Q) == tail(Q)) {
        P = head(Q);
        head(Q) = Nil;
        tail(Q) = Nil;
        next(P) = Nil;
    } else {
        P = head(Q);
        head(Q) = next(P);
        next(P) = Nil;
    }
}
```

- `dequeue`: Menghapus elemen dari bagian depan queue. Jika queue hanya memiliki satu elemen, maka head dan tail diatur menjadi `Nil`.

```cpp
address _front(Queue Q) {
    return head(Q);
}

address _back(Queue Q) {
    return tail(Q);
}

int _size(Queue Q) {
    address P = head(Q);
    int x = 0;
    while (P != Nil) {
        x++;
        P = next(P);
    }
    return x;
}
```

- `_front`: Mengambil elemen paling depan.
- `_back`: Mengambil elemen paling belakang.
- `_size`: Menghitung jumlah elemen dalam queue.

```cpp
void printInfo(Queue Q) {
    address P = head(Q);

    while (P != Nil) {
        cout << "pieces: " << info(P).pieces << endl;
        cout << "qTimes: " << info(P).qTimes << endl;
        P = next(P);
    }
}
```

- `printInfo`: Menampilkan data dari setiap elemen dalam queue, termasuk jumlah barang dan jumlah antrean ulang.

```cpp
int transaksi(Queue &Q) {
    address pembeli = _front(Q);
    int _harga = 0;
    if (pembeli != Nil) {
        if (info(pembeli).pieces <= 5) {
            _harga = info(pembeli).pieces * harga;
            cout << "Total yang harus dibayar Rp " << _harga << ",-, terima kasih dan ditunggu kedatangannya kembali" << endl;
            dequeue(Q, pembeli);
        } else {
            info(pembeli).pieces -= 5;
            _harga = 5 * harga;
            cout << "Total yang harus dibayar Rp " << _harga << ",-, silakan ambil posisi paling belakang dan antre kembali." << endl;
            info(pembeli).qTimes++;
            dequeue(Q, pembeli);
            enqueue(Q, pembeli);
        }
    } else {
        cout << "Tidak ada pembeli" << endl;
    }
    return _harga;
}
```

- `transaksi`: Fungsi ini digunakan untuk memproses pembelian barang. Jika jumlah barang lebih dari 5, pelanggan akan diminta mengantri kembali setelah mengambil sebagian barangnya.

## 3. File Utama: `main.cpp`

```cpp
#include "queue.h"
int main() {
    Queue Q;

    createQueue(Q);

    enqueue(Q, createElemQ(7));
    enqueue(Q, createElemQ(2));
    enqueue(Q, createElemQ(12));

    transaksi(Q);
    transaksi(Q);
    transaksi(Q);
    transaksi(Q);
    transaksi(Q);
    transaksi(Q);
    transaksi(Q);

    return 0;
}
```

**Penjelasan**:
- Dalam fungsi `main`, queue dibuat dan ditambahkan beberapa elemen pembeli ke dalamnya.
- Fungsi `transaksi` dijalankan beberapa kali untuk mensimulasikan pembelian dari antrian.

## Ekpsektasi Hasil
```
Total yang harus dibayar Rp 5000,-, silakan ambil posisi paling belakang dan antre kembali.
Total yang harus dibayar Rp 2000,-, terima kasih dan ditunggu kedatangannya kembali
Total yang harus dibayar Rp 5000,-, silakan ambil posisi paling belakang dan antre kembali.
Total yang harus dibayar Rp 2000,-, terima kasih dan ditunggu kedatangannya kembali
Total yang harus dibayar Rp 5000,-, silakan ambil posisi paling belakang dan antre kembali.
Total yang harus dibayar Rp 2000,-, terima kasih dan ditunggu kedatangannya kembali
Tidak ada pembeli
```

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp queue.cpp -o main && ./main
```