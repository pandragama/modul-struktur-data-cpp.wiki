# Implementasi Graph dalam C++ 

## Pendahuluan: Apa Itu Graph?
Graph adalah salah satu struktur data yang terdiri dari sekumpulan simpul (**vertex**) dan himpunan sisi (**edge**) yang menghubungkan simpul-simpul tersebut. Graph digunakan untuk merepresentasikan berbagai permasalahan, seperti jaringan transportasi, jalur komunikasi, atau hubungan antar entitas dalam suatu sistem.  

### **Tipe-Tipe Graph**  
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-4-tipe.png?raw=true" width="300">

1. **Graph Berarah (Directed Graph):**  
   Pada graph berarah, setiap sisi memiliki arah tertentu. Jika simpul A memiliki sisi menuju simpul B, maka sisi tersebut tidak berlaku sebaliknya, kecuali ditentukan.  

2. **Graph Tak Berarah (Undirected Graph):**  
   Pada graph tak berarah, setiap sisi menghubungkan dua simpul tanpa arah tertentu. Jika simpul A terhubung dengan simpul B, maka simpul B juga terhubung dengan simpul A.  

3. **Graph Berbobot (Weighted Graph):**  
   Graph berbobot memiliki nilai tertentu pada setiap sisi (disebut **bobot**) yang merepresentasikan informasi seperti jarak, biaya, atau lain sebagainya.  

4. **Graph Tak Berbobot (Unweighted Graph):**  
   Pada graph tidak berbobot, sisi-sisi tidak memiliki nilai atau bobot. Sisi hanya menunjukkan hubungan antara simpul-simpul, tanpa memperhatikan informasi tambahan seperti jarak, biaya, atau lain sebagainya.  

### **Representasi Graph**  
Graph dapat direpresentasikan menggunakan berbagai cara:  
1. **Matriks Ketetanggaan (Adjacency Matrix):** Sebuah matriks dua dimensi yang menunjukkan hubungan antar simpul.  
2. **List Ketetanggaan (Adjacency List):** Setiap simpul menyimpan daftar sisi yang terhubung dengannya.  
3. **Multi Linked-List:** Representasi ini memperluas list ketetanggaan dengan menggunakan linked-list untuk menyimpan simpul dan sisi, sehingga lebih dinamis dan efisien dalam penggunaan memori.  

### **Implementasi Graph Berarah dan Berbobot Menggunakan Multi Linked-List**

#### **A. Ilustrasi Graph Berarah dan Berbobot (Biasa)**
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-v1-1.png?raw=true" width="300">

#### **B. Ilustrasi Graph Berarah dan Berbobot (Direpresentasikan dalam Multi Linked-List)**
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-v1-2.png?raw=true" width="300">

Penggunaan multi linked-list memberikan fleksibilitas dalam penambahan atau penghapusan simpul dan sisi tanpa memerlukan perubahan besar pada struktur data. Teknik ini cocok untuk merepresentasikan graph berarah dan berbobot, karena setiap simpul dapat menyimpan daftar sisi yang mengarah ke simpul lain beserta bobotnya.  

---

## **Struktur Data dan Implementasi**  
Buatlah ADT (Abstract Data Type) untuk Graph Berarah dan Berbobot pada file `graphver1.h` dan lengkapi primitif dari Graph tersebut pada file `graphver1.cpp`. Kemudian, coba gunakan fungsi/prosedur Graph yang telah didefinisikan di dalam file `main.cpp`.

### 1. Header File (`graphver1.h`)
Struktur data utama yang digunakan meliputi:  
- **Vertex (Simpul):** Menyimpan identitas simpul dan referensi ke simpul berikutnya serta daftar sisi pertama.  
- **Edge (Sisi):** Menyimpan tujuan simpul yang terhubung, bobot sisi, dan referensi ke sisi berikutnya.  
- **Graph:** Menyimpan simpul pertama dalam graph.

```cpp
#ifndef GRAPHVER1_H_INCLUDED
#define GRAPHVER1_H_INCLUDED
#include <iostream>

using namespace std;

#define firstVertex(G) G.firstVertex
#define firstEdge(v) v->firstEdge
#define nextVertex(v) v->nextVertex
#define nextEdge(e) e->nextEdge
#define weight(e) e->weight
#define idVertex(v) v->idVertex
#define destVertexID(e) e->destVertexID
#define nil NULL
typedef struct vertex *adrVertex;
typedef struct edge *adrEdge;

struct vertex {
    char idVertex;          // Identitas simpul
    adrVertex nextVertex;   // Pointer ke simpul berikutnya
    adrEdge firstEdge;      // Pointer ke sisi pertama
};

struct edge {
    char destVertexID;      // Identitas simpul tujuan
    int weight;             // Bobot sisi
    adrEdge nextEdge;       // Pointer ke sisi berikutnya
};

struct graph {
    adrVertex firstVertex;  // Pointer ke simpul pertama
};

void createVertex(char &newVertexID, adrVertex &v);
void initGraph(graph &G);
void addVertex(graph &G, char &newVertexID);
void buildGraph(graph &G);
void printGraph(graph G);
adrVertex searchVertex(graph G, char IDsimpul);
void createEdge(char &IDsimpulTujuan, int &bobot, adrEdge &e);
void addEdge(graph &G, char &IDsimpulAsal, char &IDsimpulTujuan, int bobot);
int outDegree(graph G, char IDsimpul);
int inDegree(graph G, char IDsimpul);
int degree(graph G, char IDsimpul);

#endif // GRAPHVER1_H_INCLUDED
```

---

### 2. Operasi pada Graph (`graphver1.cpp`)
Berikut implementasi untuk seluruh fungsi/prosedur yang dideklarasikan di header file:  

#### 1. Membuat simpul baru (vertex) dengan ID yang diberikan.
```cpp
void createVertex(char &newVertexID, adrVertex &v) {
    v = new vertex;
    idVertex(v) = newVertexID;
    nextVertex(v) = nil;
    firstEdge(v) = nil;
}
```
- **Parameter**:  
  - `newVertexID`: ID simpul yang ingin dibuat.
  - `v`: Pointer ke simpul yang akan dibuat.
- **Proses**:  
  1. Alokasi memori untuk simpul baru.
  2. Menginisialisasi ID simpul dengan `newVertexID`.
  3. Mengatur pointer `nextVertex` dan `firstEdge` menjadi `nil`.

##

#### 2. Menginisialisasi graph agar siap digunakan.
```cpp
void initGraph(graph &G) {
    firstVertex(G) = nil;
}
```
- **Parameter**:  
  - `G`: Graph yang akan diinisialisasi.
- **Proses**: Mengatur `firstVertex` di dalam graph menjadi `nil` (kosong).

##

#### 3. Menambahkan simpul baru ke dalam graph.
```cpp
void addVertex(graph &G, char &newVertexID) {
    adrVertex P;
    createVertex(newVertexID, P);
    if (firstVertex(G) == nil) {
        firstVertex(G) = P;
    } else {
        adrVertex Q = firstVertex(G);
        while (nextVertex(Q) != nil) {
            Q = nextVertex(Q);
        }
        nextVertex(Q) = P;
    }
}
```
- **Parameter**:  
  - `G`: Graph tempat simpul akan ditambahkan.
  - `newVertexID`: ID simpul baru yang akan ditambahkan.
- **Proses**:  
  1. Membuat simpul baru menggunakan `createVertex`.
  2. Jika graph kosong, simpul baru menjadi simpul pertama.
  3. Jika graph tidak kosong, simpul baru ditambahkan di akhir daftar simpul.

##

#### 4. Membaca input dari pengguna untuk membuat graph dengan beberapa simpul.
```cpp
void buildGraph(graph &G) {
    initGraph(G);
    char newVertexID;
    cin >> newVertexID;
    while ((newVertexID >= 'A' && newVertexID <= 'Z') || (newVertexID >= 'a' && newVertexID <= 'z')) {
        adrVertex P = searchVertex(G, newVertexID);
        if (P == nil) {
            addVertex(G, newVertexID);
        }
        cin >> newVertexID;
    }
}
```
- **Parameter**:  
  - `G`: Graph yang akan dibangun.
- **Proses**:  
  1. Meminta input ID simpul dari pengguna.
  2. Selama ID valid (huruf), periksa apakah simpul sudah ada.
  3. Jika belum ada, tambahkan simpul ke graph.
  4. Berhenti ketika input bukan huruf.

##

#### 5. Mencetak isi graph, termasuk simpul dan sisi-sisinya.
```cpp
void printGraph(graph G) {
    adrVertex v = firstVertex(G);
    while (v != nil) {
        cout << idVertex(v) << ": ";
        adrEdge e = firstEdge(v);
        while (e != nil) {
            cout << "(" << destVertexID(e) << ", " << weight(e) << ") ";
            e = nextEdge(e);
        }
        cout << endl;
        v = nextVertex(v);
    }
}
```
- **Parameter**:  
  - `G`: Graph yang akan dicetak.
- **Proses**:  
  1. Iterasi melalui semua simpul.
  2. Untuk setiap simpul, iterasi melalui semua sisi dan cetak tujuan serta bobotnya.

##

#### 6. Mencari simpul dengan ID tertentu dalam graph.
```cpp
adrVertex searchVertex(graph G, char IDsimpul) {
    adrVertex P = firstVertex(G);
    while (P != nil) {
        if (idVertex(P) == IDsimpul) {
            return P;
        }
        P = nextVertex(P);
    }
    return nil;
}
```
- **Parameter**:  
  - `G`: Graph tempat pencarian dilakukan.
  - `IDsimpul`: ID simpul yang dicari.
- **Proses**:  
  1. Iterasi melalui semua simpul.
  2. Jika ditemukan simpul dengan ID yang sesuai, kembalikan pointer simpul.
  3. Jika tidak ditemukan, kembalikan `nil`.

##

#### 7. Membuat sisi baru (edge) dengan tujuan dan bobot tertentu.
```cpp
void createEdge(char &IDsimpulTujuan, int &bobot, adrEdge &e) {
    e = new edge;
    destVertexID(e) = IDsimpulTujuan;
    weight(e) = bobot;
    nextEdge(e) = nil;
}
```
- **Parameter**:  
  - `IDsimpulTujuan`: ID simpul tujuan dari sisi.
  - `bobot`: Bobot dari sisi.
  - `e`: Pointer ke sisi yang akan dibuat.
- **Proses**:  
  1. Alokasi memori untuk sisi baru.
  2. Menginisialisasi ID tujuan dan bobot dengan parameter yang diberikan.
  3. Mengatur `nextEdge` menjadi `nil`.

##

#### 8. Menambahkan sisi baru dari simpul asal ke simpul tujuan dengan bobot tertentu.
```cpp
void addEdge(graph &G, char &IDsimpulAsal, char &IDsimpulTujuan, int bobot) {
    adrVertex v = searchVertex(G, IDsimpulAsal);
    if (v == nil) {
        cout << "Vertex " << IDsimpulAsal << " tidak ditemukan" << endl;
        return;
    }

    adrEdge e;
    createEdge(IDsimpulTujuan, bobot, e);
    if (firstEdge(v) == nil) {
        firstEdge(v) = e;
    } else {
        adrEdge Q = firstEdge(v);
        while (nextEdge(Q) != nil) {
            Q = nextEdge(Q);
        }
        nextEdge(Q) = e;
    }
}
```
- **Parameter**:  
  - `G`: Graph tempat sisi akan ditambahkan.
  - `IDsimpulAsal`: ID simpul asal.
  - `IDsimpulTujuan`: ID simpul tujuan.
  - `bobot`: Bobot dari sisi.
- **Proses**:  
  1. Cari simpul asal menggunakan `searchVertex`.
  2. Jika simpul asal tidak ditemukan, tampilkan pesan kesalahan.
  3. Jika ditemukan, buat sisi baru menggunakan `createEdge`.
  4. Tambahkan sisi ke daftar sisi simpul asal.

##

#### 9. Menghitung derajat keluar (**out-degree**) dari simpul tertentu.
```cpp
int outDegree(graph G, char IDsimpul) {
    adrVertex v = searchVertex(G, IDsimpul);
    int i = 0;
    for (adrEdge e = firstEdge(v); e != nil; e = nextEdge(e)) {
        i++;
    }
    return i;
}
```
- **Parameter**:  
  - `G`: Graph tempat pencarian dilakukan.
  - `IDsimpul`: ID simpul yang dihitung.
- **Proses**:  
  1. Cari simpul dengan ID tertentu.
  2. Hitung jumlah sisi keluar dari simpul tersebut.

##

#### 10. Menghitung derajat masuk (**in-degree**) dari simpul tertentu.
```cpp
int inDegree(graph G, char IDsimpul) {
    int i = 0;
    for (adrVertex v = firstVertex(G); v != nil; v = nextVertex(v)) {
        for (adrEdge e = firstEdge(v); e != nil; e = nextEdge(e)) {
            if (destVertexID(e) == IDsimpul) {
                i++;
            }
        }
    }
    return i;
}
```
- **Parameter**:  
  - `G`: Graph tempat pencarian dilakukan.
  - `IDsimpul`: ID simpul yang dihitung.
- **Proses**:  
  1. Iterasi melalui semua simpul.
  2. Untuk setiap simpul, iterasi melalui semua sisi.
  3. Hitung sisi yang menuju ke simpul yang diinginkan.

##

#### 11. Menghitung total derajat (**degree**) dari simpul tertentu (out-degree + in-degree).
```cpp
int degree(graph G, char IDsimpul) {
    return outDegree(G, IDsimpul) + inDegree(G, IDsimpul);
}
```
- **Parameter**:  
  - `G`: Graph tempat pencarian dilakukan.
  - `IDsimpul`: ID simpul yang dihitung.
- **Proses**:  
  1. Panggil fungsi `outDegree` untuk menghitung derajat keluar.
  2. Panggil fungsi `inDegree` untuk menghitung derajat masuk.
  3. Kembalikan hasil penjumlahan keduanya.

---

### 3. Contoh Implementasi (`main.cpp`)
```cpp
#include "graphver1.h"

int main() {
    // Mendeklarasikan Graph
    graph G;
    
    // Membangun graph
    cout << "Masukkan simpul (akhiri dengan karakter selain huruf): ";
    buildGraph(G);

    // Mencetak graph
    cout << "Graph setelah ditambahkan simpul:" << endl;
    printGraph(G);

    // Menambahkan edge
    char a = 'A', b = 'C';
    addEdge(G, a, b, 12);
    a = 'A', b = 'D';
    addEdge(G, a, b, 60);
    a = 'B', b = 'A';
    addEdge(G, a, b, 10);
    a = 'C', b = 'B';
    addEdge(G, a, b, 20);
    a = 'C', b = 'D';
    addEdge(G, a, b, 32);
    a = 'E', b = 'A';
    addEdge(G, a, b, 7);

    // Mencetak graph setelah menambahkan edge
    cout << "Graph setelah ditambahkan edge:" << endl;
    printGraph(G);

    // Mencetak ukuran jumlah sisi (edges) yang terhubung ke suatu simpul (vertex)
    cout << "Degree (jumlah sisi) dari simpul " << b << ":" << endl;
    cout << "Derajat Masuk: " << inDegree(G, b) << endl;
    cout << "Derajat Keluar: " << outDegree(G, b) << endl;
    cout << "Total Derajat: " << degree(G, b) << endl;

    return 0;
}
```

---

### Ekspektasi Hasil
```
Masukkan simpul (akhiri dengan karakter selain huruf): A B C D E 0
Graph setelah ditambahkan simpul:
A:
B:
C:
D:
E:
Graph setelah ditambahkan edge:
A: (C, 12) (D, 60)
B: (A, 10)
C: (B, 20) (D, 32)
D:
E: (A, 7)
Degree (jumlah sisi) dari simpul A:
Derajat Masuk: 2
Derajat Keluar: 2
Total Derajat: 4
```