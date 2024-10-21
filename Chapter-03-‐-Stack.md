# **Implementasi Stack dalam C++**

## **Pengantar**

**Stack** adalah salah satu struktur data yang bekerja dengan prinsip **Last In, First Out (LIFO)**. Artinya, elemen terakhir yang dimasukkan akan menjadi elemen pertama yang dikeluarkan. Beberapa operasi dasar pada stack meliputi:
- **Push**: Menambahkan elemen ke dalam stack.
- **Pop**: Mengeluarkan elemen dari stack.
- **Peek/Top**: Melihat elemen teratas dari stack tanpa mengeluarkannya.
- **isEmpty**: Memeriksa apakah stack kosong.
- **isFull**: Memeriksa apakah stack penuh.

Stack sering digunakan untuk operasi yang melibatkan urutan, seperti rekursi, pengolahan ekspresi aritmatika, dan validasi tanda kurung.

---

## **Header File: `stack_char.h`**

```cpp
#ifndef STACK_CHAR_H_INCLUDED
#define STACK_CHAR_H_INCLUDED

#include <iostream>
#define Top(S) S.top  // Macro untuk memudahkan akses elemen 'top' dari stack
#define info(S) S.info // Macro untuk memudahkan akses array info dari stack
using namespace std;

const int MAXSTACK = 10;  // Kapasitas maksimum stack
typedef char infotype;  // Tipe data yang disimpan di stack (char)

struct stack {
    infotype info[MAXSTACK];  // Array untuk menyimpan elemen stack
    int top;  // Indeks elemen teratas dari stack
};

// Deklarasi fungsi operasi dasar stack
void createStack(stack &S);
bool isEmpty(stack S);
bool isFull(stack S);
void push(stack &S, infotype xpush);
void pop(stack &S, infotype &xpop);
void printInfo(stack S);
void stringToStack(stack &S, const string &str);
void ascending(stack &S);
void descending(stack &S);
bool isPalindrome(const string &str, stack &S);

#endif // STACK_CHAR_H_INCLUDED
```

### **Penjelasan:**
1. **`#define`**: Macro `Top(S)` dan `info(S)` didefinisikan untuk memudahkan akses ke `top` dan array `info` pada struct stack.
2. **`MAXSTACK`**: Menentukan ukuran maksimum stack.
3. **`struct stack`**: Mendefinisikan stack dengan array `info` dan variabel `top`.
4. Fungsi-fungsi seperti **push, pop, isEmpty, isFull** adalah operasi dasar stack yang akan diimplementasikan dalam file `stack_char.cpp`.

---

## **Implementasi: `stack_char.cpp`**

### **Membuat Stack**

```cpp
void createStack(stack &S){
    Top(S) = 0;  // Inisialisasi stack kosong dengan top bernilai 0
}
```

### **Memeriksa Apakah Stack Kosong**

```cpp
bool isEmpty(stack S){
    return(Top(S) == 0);  // Stack kosong jika nilai top adalah 0
}
```

### **Memeriksa Apakah Stack Penuh**

```cpp
bool isFull(stack S){
    return(Top(S) == MAXSTACK);  // Stack penuh jika top mencapai kapasitas maksimum
}
```

### **Push (Menambahkan Elemen ke Stack)**

```cpp
void push(stack &S, infotype xpush){
    if(isFull(S) == false){  // Hanya push jika stack tidak penuh
        Top(S)++;  // Increment nilai top
        info(S)[Top(S)] = xpush;  // Menyimpan elemen pada posisi top
    } else {
        cout << "Stack penuh" << endl;  // Jika penuh, tampilkan pesan
    }
}
```

### **Pop (Menghapus Elemen dari Stack)**

```cpp
void pop(stack &S, infotype &xpop){
    if(isEmpty(S) == false){  // Hanya pop jika stack tidak kosong
        xpop = info(S)[Top(S)];  // Ambil elemen teratas dari stack
        Top(S)--;  // Decrement nilai top
    } else {
        cout << "Stack kosong" << endl;  // Jika kosong, tampilkan pesan
    }
}
```

### **Mencetak Elemen Stack**

```cpp
void printInfo(stack S){
    if(isEmpty(S) == false){  // Cek jika stack tidak kosong
        for(int i = Top(S); i >= 1; i--){  // Iterasi dari elemen teratas ke terbawah
            cout << info(S)[i] << "  ";  // Cetak elemen stack
        }
        cout << endl;
    } else {
        cout << "Stack kosong" << endl;  // Tampilkan pesan jika kosong
    }
}
```

### **Konversi String ke Stack**

```cpp
void stringToStack(stack &S, const string &str) {
    for (int i = 0; i < str.length(); ++i) {
        if (isFull(S)) {  // Hentikan jika stack penuh
            break;
        }
        push(S, str[i]);  // Masukkan setiap karakter string ke stack
    }
}
```

### **Mengurutkan Secara Ascending**

```cpp
void ascending(stack &S) {
    stack tempS;
    infotype xpop, ypop;

    createStack(tempS);  // Inisialisasi stack sementara

    while (!isEmpty(S)) {
        pop(S, xpop);
        if (isEmpty(tempS) || info(tempS)[Top(tempS)] >= xpop) {
            push(tempS, xpop);  // Masukkan elemen jika lebih besar
        } else {
            while (!isEmpty(tempS) && info(tempS)[Top(tempS)] < xpop) {
                pop(tempS, ypop);
                push(S, ypop);  // Swap elemen jika tidak terurut
            }
            push(tempS, xpop);  // Push elemen yang sudah terurut
        }
    }

    while (!isEmpty(tempS)) {
        pop(tempS, xpop);
        push(S, xpop);  // Kembalikan elemen ke stack utama
    }
}
```

### **Mengurutkan Secara Descending**

```cpp
void descending(stack &S) {
    stack tempS;
    infotype xpop, ypop;

    createStack(tempS);

    while (!isEmpty(S)) {
        pop(S, xpop);
        if (isEmpty(tempS) || info(tempS)[Top(tempS)] <= xpop) {
            push(tempS, xpop);  // Masukkan elemen jika lebih kecil
        } else {
            while (!isEmpty(tempS) && info(tempS)[Top(tempS)] > xpop) {
                pop(tempS, ypop);
                push(S, ypop);  // Swap elemen jika tidak terurut
            }
            push(tempS, xpop);  // Push elemen yang sudah terurut
        }
    }

    while (!isEmpty(tempS)) {
        pop(tempS, xpop);
        push(S, xpop);
    }
}
```

### **Memeriksa Palindrom**

```cpp
bool isPalindrome(const string &str, stack &S) {
    createStack(S);
    int n = str.length();
    int half = n / 2;

    // Masukkan setengah pertama string ke stack
    for (int i = 0; i < half; ++i) {
        push(S, str[i]);
    }

    int start = (n % 2 == 0) ? half : half + 1;  // Lewati tengah jika ganjil

    for (int i = start; i < n; ++i) {
        infotype ch;
        pop(S, ch);  // Pop dan bandingkan dengan setengah kedua
        if (ch != str[i]) {
            return false;  // Bukan palindrom jika berbeda
        }
    }

    return true;  // Palindrom jika semua cocok
}
```

---

## **File Utama: `main.cpp`**

```cpp
#include "stack_char.h"

int main() {
    stack S1, S2, S3;
    infotype a;

    // Inisialisasi dan operasi pada stack S1
    createStack(S1);
    a = 'U';
    push(S1, a);
    a = 'L';
    push(S1, a);
    a = 'E';
    push(S1, a);
    a = 'T';
    push(S1, a);
    printInfo(S1);

    // Sorting
    cout << "Ascending: " << endl;
    ascending(S1);
    printInfo(S1);

    cout << "Descending: " << endl;
    descending(S1);
    printInfo(S1);

    // Konversi string ke stack
    string kalimat = "Hai kamu!!!";
    createStack(S2);
    stringToStack(S2, kalimat);
    printInfo(S2);

    // Cek Palindrom
    string input;
    cout << "Masukkan string: ";
    getline(cin, input);
    createStack(S3);
    if (isPalindrome(input, S3)) {
        cout << "\"" << input << "\" adalah palindrom." << endl;
    } else {
        cout << "\"" << input << "\" bukan palindrom." << endl;
    }

    return 0;
}
```

---

## **Ekpektasi Hasil**

```
        Implementasi STACK
        ==================

Stack kosong
U
L  U
E  L  U
T  E  L  U

Data diurutkan ascending:
U  T  L  E


Data diurutkan descending:
E  L  T  U


'Hai kamu!!!' di dalam stack:
!  !  u  m  a  k     i  a  H

Data diurutkan ascending:
u  m  k  i  a  a  H  !  !

Data diurutkan descending:
Data diurutkan descending:
   !  !  H  a  a  i  k  m  u

Periksan palindrom
Masukkan string: katak
"katak" adalah palindrom.
Stack kosong

```

**[REMINDER]** Perintah untuk mengompilasi dan menjalankan kode program:
```
g++ main.cpp stack_char.cpp -o main && ./main
```