# Implementasi Double Linked List dalam C++

## Pengantar

**Double Linked List (DLL)** merupakan struktur data yang setiap elemennya (node) berisi tiga bagian: 
1. **Data** yang disimpan di setiap node.
2. **Pointer ke node sebelumnya (prev)**.
3. **Pointer ke node berikutnya (next)**.

Berbeda dengan **Single Linked List**, di mana setiap node hanya mengetahui elemen berikutnya, dalam **Double Linked List**, setiap node memiliki dua referensi: satu untuk node sebelumnya dan satu untuk node berikutnya. Hal ini memudahkan manipulasi data, baik saat traversal maju maupun mundur, serta mempermudah operasi penambahan atau penghapusan elemen di posisi mana pun dalam list.

## **Header File: `DLL.h`**

```cpp
#ifndef DLL_H_INCLUDED
#define DLL_H_INCLUDED

#include <iostream>

using namespace std;

#define first(L) L.first
#define last(L) L.last
#define next(P) P->next
#define prev(P) P->prev
#define info(P) P->info
#define NIL NULL
```
- `#define` digunakan untuk mempermudah akses terhadap elemen-elemen dari list, sehingga dapat digunakan dengan cara yang lebih ringkas di dalam program.
- **NIL** sebagai alias dari `NULL` untuk menunjukkan node yang tidak memiliki pointer.

### Struktur `dataMobil`
```cpp
struct dataMobil {
    string kode;
    string merk;
    string tipe;
    int jumlah;
};
```
- **dataMobil** adalah tipe data yang digunakan untuk menyimpan informasi tentang mobil, seperti kode, merk, tipe, dan jumlah.

### Tipe Data untuk Node
```cpp
typedef struct dataMobil infotype;
typedef struct elmList *address;

struct elmList {
    infotype info;
    address next;
    address prev;
};
```
- **elmList** adalah struktur yang menyimpan data mobil dan dua pointer: satu untuk elemen berikutnya (**next**) dan satu lagi untuk elemen sebelumnya (**prev**).

### Definisi List
```cpp
struct List {
    address first;
    address last;
};
```
- Struktur **List** menyimpan dua pointer: **first** yang menunjuk ke elemen pertama dan **last** yang menunjuk ke elemen terakhir dalam linked list.

### Deklarasi Fungsi dan Prosedur
```cpp
void createList(List &L);
address createElemen(infotype dataBaru);
infotype createMobil();
void insertFirst(List &L, address P);
void insertLast(List &L, address P);
void insertAfter(address prec, address P);
void insertAscending(List &L, infotype dataBaru);
void deleteFirst(List &L, address P);
void deleteLast(List &L, address P);
void deleteAfter(address prec, address P);
bool findElemen(List L, string x);
int jumlahMobil(List L);
void printList(List L);

#endif // DLL_H_INCLUDED
```
- Setelah definisi dan deklarasi, tutup header file dengan `#endif`.

## **Implementasi: `DLL.cpp`**

### 1. Fungsi `createList`
```cpp
void createList(List &L) {
    first(L) = NIL;
    last(L) = NIL;
}
```
- Fungsi ini digunakan untuk menginisialisasi list kosong dengan **first** dan **last** bernilai **NIL** (alias NULL).

### 2. Fungsi `createElemen`
```cpp
address createElemen(infotype dataBaru) {
    address P;
    P = new elmList;
    info(P) = dataBaru;
    next(P) = NIL;
    prev(P) = NIL;

    return P;
}
```
- Fungsi ini membuat node baru dengan data yang diberikan, mengalokasikan memori untuk elemen baru, dan menginisialisasi pointer **next** dan **prev** sebagai **NIL**.

### 3. Fungsi `insertFirst`
```cpp
void insertFirst(List &L, address P) {
    if (first(L) == NIL) {
        first(L) = P;
        last(L) = P;
    } else {
        next(P) = first(L);
        prev(first(L)) = P;
        first(L) = P;
    }
}
```
- Fungsi ini menambahkan elemen di depan list. Jika list kosong, **first** dan **last** akan menunjuk ke node baru. Jika tidak kosong, elemen baru akan menjadi elemen pertama dan pointer **prev** dari elemen sebelumnya akan diatur.

### 4. Fungsi `insertLast`
```cpp
void insertLast(List &L, address P) {
    if (first(L) == NIL) {
        first(L) = P;
        last(L) = P;
    } else {
        next(last(L)) = P;
        prev(P) = last(L);
        last(L) = P;
    }
}
```
- Fungsi ini menambahkan elemen di akhir list. Jika list kosong, elemen pertama dan terakhir adalah node yang sama. Jika tidak, node baru ditambahkan di akhir list.

### 5. Fungsi `insertAfter`
```cpp
void insertAfter(address prec, address P) {
    next(P) = next(prec);
    prev(next(prec)) = P;
    next(prec) = P;
    prev(P) = prec;
}
```
- Fungsi ini menambahkan elemen setelah node tertentu (**prec**). Pointer **next** dari node baru diatur untuk menunjuk ke elemen setelah **prec**, dan pointer **prev** diatur ke **prec**.

### 6. Fungsi `insertAscending`
```cpp
void insertAscending(List &L, infotype dataBaru) {
    address P = createElemen(dataBaru);
    if (first(L) == NIL) {
        insertFirst(L, P);
    } else if(first(L) == last(L)) {
        if (info(first(L)).jumlah > info(P).jumlah) {
            insertFirst(L,P);
        } else {
            insertLast(L,P);
        }
    } else {
        if (info(P).jumlah < info(first(L)).jumlah) {
            insertFirst(L,P);
        } else if (info(P).jumlah > info(last(L)).jumlah) {
            insertLast(L, P);
        } else {
            address Q = first(L);
            while (info(Q).jumlah < info(P).jumlah) {
                Q = next(Q);
            }
            address prec = prev(Q);
            insertAfter(prec,P);
        }
    }
}
```
- Fungsi ini menambahkan elemen secara terurut berdasarkan **jumlah**.

### 7. Fungsi `deleteFirst`
```cpp
void deleteFirst(List &L, address P) {
    P = first(L);
    if (next(first(L)) == NIL) {
        first(L) = NIL;
        last(L) = NIL;
    } else {
        first(L) = next(first(L));
        prev(first(L)) = NIL;
        next(P) = NIL;
    }
}
```
- Menghapus elemen pertama dalam list dan mengatur pointer agar list tetap valid.

### 8. Fungsi `deleteLast`
```cpp
void deleteLast(List &L, address P) {
    P = last(L);
    if(prev(last(L))==NIL) {
        first(L) = NIL;
        last(L) = NIL;
    } else {
        last(L) = prev(last(L));
        next(last(L)) = NIL;
        prev(P) = NIL;
    }
}
```
- Menghapus elemen terakhir dalam list.

### 9. Fungsi `deleteAfter`
```cpp
void deleteAfter(address prec, address P) {
    P = next(prec);
    next(prec) = next(P);
    prev(next(P)) = prec;
    next(P) = NIL;
    prev(P) = NIL;
}
```
- Menghapus elemen setelah node tertentu.

### 10. Fungsi `findElemen`
```cpp
bool findElemen(List L, string x) {
    bool flag = false;
    address P = first(L);
    while (P != NIL && !flag) {
        if (info(P).kode == x) {
            flag = true;
        }
        P = next(P);
    }
    return flag;
}
```
- Mencari elemen dengan kode tertentu dalam list.

### 11. Fungsi `jumlahMobil`
```cpp
int jumlahMobil(List L) {
    int jml = 0;
    address P = first(L);
    while(P != NIL) {
        jml += info(P).jumlah;
        P = next(P);
    }
    return jml;
}
```
- Menghitung total jumlah mobil dalam list.

### 12. Fungsi `printList`
```cpp
void printList(List L) {
    address P = first(L);
    if (first(L) == NIL) {
        cout << "List Kosong"<<endl;
    } else {
        while (P != NIL) {
            cout << info(P).jumlah<<endl;
            P = next(P);
        }
    }
}
```
- Mencetak isi list mobil.

---
## **File Utama: `main.cpp`**

```cpp
#include "DLL.h"
int main()
{
    List L;
    infotype x;
    createList(L);
    address P;
    printList(L);

    x = createMobil();
    insertAscending(L,x);
    printList(L);

    x = createMobil();
    insertAscending(L,x);
    printList(L);

    x = createMobil();
    insertAscending(L,x);
    printList(L);

    //Bagian 1
    // deleteFirst(L,P);
    // printList(L);
    // deleteLast(L,P);
    // printList(L);
    // deleteLast(L,P);
    // printList(L);

    //Bagian 2
    // cout <<findElemen(L,"HYN123")<<endl;
    // cout << jumlahMobil(L) << endl;

    return 0;
}
```

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp stack_char.cpp -o main && ./main
```