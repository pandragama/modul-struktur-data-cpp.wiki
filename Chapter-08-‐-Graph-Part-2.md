# Implementasi Graph dalam C++ 

## Pendahuluan: Kembali Mengingat Tipe-Tipe Graph

<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-4-tipe.png?raw=true" width="300">

1. **Graph Berarah (Directed Graph):**  
   Pada graph berarah, setiap sisi memiliki arah tertentu. Jika simpul A memiliki sisi menuju simpul B, maka sisi tersebut tidak berlaku sebaliknya, kecuali ditentukan.  

2. **Graph Tak Berarah (Undirected Graph):**  
   Pada graph tak berarah, setiap sisi menghubungkan dua simpul tanpa arah tertentu. Jika simpul A terhubung dengan simpul B, maka simpul B juga terhubung dengan simpul A.  

3. **Graph Berbobot (Weighted Graph):**  
   Graph berbobot memiliki nilai tertentu pada setiap sisi (disebut **bobot**) yang merepresentasikan informasi seperti jarak, biaya, atau lain sebagainya.  

4. **Graph Tak Berbobot (Unweighted Graph):**  
   Pada graph tidak berbobot, sisi-sisi tidak memiliki nilai atau bobot. Sisi hanya menunjukkan hubungan antara simpul-simpul, tanpa memperhatikan informasi tambahan seperti jarak, biaya, atau lain sebagainya.  

### **Implementasi Graph Tak Berarah dan Tak Berbobot Menggunakan Multi Linked-List**

#### **A. Ilustrasi Graph Tak Berarah dan Tak Berbobot (Biasa)**
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-v2-1.png?raw=true" width="300">

#### **B. Ilustrasi Graph Tak Berarah dan Tak Berbobot (Direpresentasikan dalam Multi Linked-List)**
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-graph-v2-2.png?raw=true" width="600">

- Diagram tersebut merupakan representasi dari graph tidak berarah dan tidak berbobot.
- Dalam daftar simpul, setiap node mewakili suatu simpul.
- Dalam daftar ketetanggan, setiap node menyimpan informasi garis yang menghubungkan dua simpul (mewakili suatu sisi/edge).
- Karena graph tidak berarah, maka arah sisi tidak perlu didefinisikan (arah panah hanya untuk menunjukkan aliran traversal).
- Karena graph tidak berbobot, maka tidak ada nilai yang dikaitkan dengan setiap sisi.
- Diagram tersebut menunjukkan bahwa graph tidak berarah dan tidak berbobot memiliki banyak kemungkinan traversal.
- Traversal dapat dilakukan dengan mengikuti sisi yang berbeda-beda.
---

## **Struktur Data dan Implementasi**  
Buatlah ADT (Abstract Data Type) untuk Graph Tak Berarah dan Tak Berbobot pada file `graphver2.h` dan lengkapi primitif dari Graph tersebut pada file `graphver2.cpp`. Kemudian, coba gunakan fungsi/prosedur Graph yang telah didefinisikan di dalam file `main.cpp`.

### 1. Header File (`graphver2.h`)
Struktur data utama yang digunakan meliputi:  
- **Vertex (Simpul):** Menyimpan identitas simpul dan referensi ke simpul berikutnya.
- **Edge (Sisi):** Menyimpan simpul satu dengan simpul lainnya dan referensi ke sisi berikutnya.
- **Graph:** Menyimpan simpul pertama dan sisi pertama dalam graph

```cpp
#ifndef GRAPHVER2_H_INCLUDED
#define GRAPHVER2_H_INCLUDED

#include <iostream>
using namespace std;

#define nextVertex(A) A->nextVertex
#define id(A) A->id
#define firstVertex(A) A.firstVertex
#define firstEdge(A) A.firstEdge
#define vertex_1(A) A->vertex_1
#define vertex_2(A) A->vertex_2
#define nextEdge(A) A->nextEdge

typedef struct vertex *adrVertex;
typedef struct edge *adrEdge;

struct vertex{
    char id;                // Identitas simpul
    adrVertex nextVertex;   // Pointer ke simpul berikutnya
};

struct edge{
    adrVertex vertex_1;     // Pointer ke simpul 1
    adrVertex vertex_2;     // Pointer ke simpul 2
    adrEdge nextEdge;       // Pointer ke sisi berikutnya
};

struct graph{
    adrVertex firstVertex;  // Pointer ke simpul pertama
    adrEdge firstEdge;      // Pointer ke sisi pertama
};

void createVertex(char newVertexID, adrVertex &v);
void initGraph(graph &G);
void addVertex(graph &G, char newVertexID);
void buildGraph(graph &G);
void printVertex(graph G);
adrVertex searchVertex(graph G, char IDsimpul);
void createEdge(char IDsimpulAsal, char IDsimpulTujuan, adrEdge &e);
void addEdge(graph &G, char IDsimpulAsal, char IDsimpulTujuan);
int degree(graph G, char IDsimpul);
bool simpleGraph(graph G);
bool completeSimpleGraph(graph G);
void printEdge(graph G);

#endif // GRAPHVER2_H_INCLUDED
```

---

### 2. Operasi pada Graph (`graphver2.cpp`)
Berikut implementasi untuk seluruh fungsi/prosedur yang dideklarasikan di header file:

#### **1. `createVertex`**
```cpp
void createVertex(char newVertexID, adrVertex &v){
    v = new vertex;
    id(v) = newVertexID;
    nextVertex(v) = NULL;
}
```
- **Deskripsi**: Membuat vertex baru dengan ID tertentu.

- **Parameter**:
  - `newVertexID` (char): ID dari vertex baru.
  - `v` (adrVertex &): Pointer ke vertex yang akan dibuat.

- **Langkah-langkah**:
  1. Alokasikan memori untuk vertex baru.
  2. Set ID vertex dengan `newVertexID`.
  3. Inisialisasi pointer `nextVertex` ke `NULL`.

##

#### **2. `initGraph`**
```cpp
void initGraph(graph &G){
    firstVertex(G) = NULL;
    firstEdge(G) = NULL;
}
```
- **Deskripsi**: Menginisialisasi graph baru.

- **Parameter**:
  - `G` (graph &): Graph yang akan diinisialisasi.

- **Langkah-langkah**:
  1. Set pointer `firstVertex` ke `NULL`.
  2. Set pointer `firstEdge` ke `NULL`.

##

#### **3. `addVertex`**
```cpp
void addVertex(graph &G, char newVertexID){
    adrVertex V, q;
    q = firstVertex(G);
    if(firstVertex(G) == NULL){
        createVertex(newVertexID, V);
        firstVertex(G) = V;
    }else{
        createVertex(newVertexID, V);
        while(nextVertex(q) != NULL){
            q = nextVertex(q);
        }
        nextVertex(q) = V;
    }
}
```
- **Deskripsi**: Menambahkan vertex baru ke dalam graph.

- **Parameter**:
  - `G` (graph &): Graph tempat vertex akan ditambahkan.
  - `newVertexID` (char): ID dari vertex baru.

- **Langkah-langkah**:
  1. Buat vertex baru menggunakan `createVertex`.
  2. Jika `firstVertex` kosong, set vertex baru sebagai `firstVertex`.
  3. Jika tidak, tambahkan vertex baru di akhir daftar vertex.

##

#### **4. `buildGraph`**
```cpp
void buildGraph(graph &G){
    string P;
    bool t = false;
    cout << "Masukkan inputan: ";
    cin >> P;

    do{
        if(P.length() != 1){
            cout << "Input Salah";
            cout << endl;
            t=true;
        }else{
            char p = P[0];
            if (p >= 'A' && p <= 'Z'){ //bisa juga (p >= 65 && p <= 90)
                adrVertex Q = firstVertex(G);
                while(Q != NULL && !t){
                    if (p == id(Q)){
                        t = true;
                    }else{
                        Q = nextVertex(Q);
                    }
                }
                if(!t){
                    addVertex(G, p);
                    cout << "Masukkan inputan: ";
                    cin >> P;
                }else{
                    cout << "Vertex sudah tersedia";
                    cout << endl;
                    t = true;
                }
            }else{
                cout << "Input Salah";
                cout << endl;
                t = true;
            }

        }
    }while(!t);
}
```
- **Deskripsi**: Menambahkan beberapa vertex berdasarkan input pengguna.

- **Parameter**:
  - `G` (graph &): Graph tempat vertex akan ditambahkan.

- **Langkah-langkah**:
  1. Minta input pengguna.
  2. Validasi input (harus satu karakter dan huruf besar).
  3. Jika vertex dengan ID yang sama belum ada, tambahkan ke graph.
  4. Jika sudah ada, tampilkan pesan bahwa vertex tersebut sudah tersedia.

##

#### **5. `printVertex`**
```cpp
void printVertex(graph G){
    adrVertex p = firstVertex(G);
    while (p != NULL){
        cout << id(p) << " ";
        p = nextVertex(p);
    }
    cout << endl;
}
```
- **Deskripsi**: Menampilkan semua vertex dalam graph.

- **Parameter**:
  - `G` (graph): Graph yang vertex-nya akan ditampilkan.

- **Langkah-langkah**:
  1. Iterasi melalui daftar vertex.
  2. Cetak ID setiap vertex.

##

#### **6. `searchVertex`**
```cpp
adrVertex searchVertex(graph G, char IDsimpul){
    adrVertex v = firstVertex(G);
    bool t = false;
    while(v != NULL && !t){
        if(id(v) == IDsimpul){
            t = true;
        }else{
            v = nextVertex(v);
        }
    }
    if(t){
        return v;
    }else{
        return NULL;
    }
}
```
- **Deskripsi**: Mencari vertex dengan ID tertentu.

- **Parameter**:
  - `G` (graph): Graph tempat pencarian dilakukan.
  - `IDsimpul` (char): ID dari vertex yang dicari.

- **Langkah-langkah**:
  1. Iterasi melalui daftar vertex.
  2. Bandingkan setiap ID vertex dengan `IDsimpul`.
  3. Jika ditemukan, kembalikan pointer ke vertex tersebut.
  4. Jika tidak, kembalikan `NULL`.

##

#### **7. `createEdge`**
```cpp
void createEdge(char IDsimpulAsal, char IDsimpulTujuan, adrEdge &e){
    e = new edge;
    vertex_1(e) = NULL;
    vertex_2(e) = NULL;
    nextEdge(e) = NULL;
}
```
- **Deskripsi**: Membuat edge baru.

- **Parameter**:
  - `IDsimpulAsal` (char): ID vertex asal.
  - `IDsimpulTujuan` (char): ID vertex tujuan.
  - `e` (adrEdge &): Pointer ke edge yang akan dibuat.

- **Langkah-langkah**:
  1. Alokasikan memori untuk edge baru.
  2. Inisialisasi pointer `vertex_1`, `vertex_2`, dan `nextEdge` ke `NULL`.

##

#### **8. `addEdge`**
```cpp
void addEdge(graph &G, char IDsimpulAsal, char IDsimpulTujuan){
    adrEdge e, f;
    adrVertex a, b;
    createEdge(IDsimpulAsal, IDsimpulTujuan, e);
    a = searchVertex(G, IDsimpulAsal);
    b = searchVertex(G, IDsimpulTujuan);
    if (firstEdge(G) == NULL){
        if(a != NULL){
            vertex_1(e) = a;
        }else{
            cout << "IDsimpulAsal " << IDsimpulAsal << " tidak tersedia dalam Vertex" << endl;
            cout << endl;
        }

        if(b != NULL){
            vertex_2(e) = b;
        }else{
            cout << "IDsimpulTujuan " << IDsimpulTujuan << " tidak tersedia dalam Vertex" << endl;
        }
        if(a != NULL && b != NULL){
            firstEdge(G) = e;
        }else{
            cout << "Gagal memasukan Edge" << endl;
        }
    }else{
        f = firstEdge(G);
        while(nextEdge(f) != NULL){
            f = nextEdge(f);
        }
        if(a != NULL){
            vertex_1(e) = a;
        }else{
            cout << "IDsimpulAsal " << IDsimpulAsal << " tidak tersedia dalam Vertex" << endl;
        }

        if(b != NULL){
            vertex_2(e) = b;
        }else{
            cout << "IDsimpulTujuan " << IDsimpulTujuan << " tidak tersedia dalam Vertex" << endl;
        }

        if(a != NULL && b != NULL){
            nextEdge(f) = e;
        }else{
            cout << "Gagal memasukan Edge" << endl;
        }
    }
}
```
- **Deskripsi**: Menambahkan edge antara dua vertex dalam graph.

- **Parameter**:
  - `G` (graph &): Graph tempat edge akan ditambahkan.
  - `IDsimpulAsal` (char): ID vertex asal.
  - `IDsimpulTujuan` (char): ID vertex tujuan.

- **Langkah-langkah**:
  1. Buat edge baru menggunakan `createEdge`.
  2. Cari vertex asal dan tujuan.
  3. Jika keduanya ditemukan, tambahkan edge ke daftar edge.

##

#### **9. `degree`**
```cpp
int degree(graph G, char IDsimpul){
    adrEdge e = firstEdge(G);
    int jum = 0;
    while(e != NULL){
        if(id(vertex_1(e)) == IDsimpul || id(vertex_2(e)) == IDsimpul){
            jum++;
        }
        e = nextEdge(e);
    }
    return jum;
}
```
- **Deskripsi**: Menghitung derajat (degree) dari vertex tertentu.

- **Parameter**:
  - `G` (graph): Graph yang digunakan.
  - `IDsimpul` (char): ID vertex yang derajatnya akan dihitung.

- **Langkah-langkah**:
  1. Iterasi melalui daftar edge.
  2. Hitung jumlah edge yang terhubung ke vertex tersebut.
  3. Kembalikan jumlah tersebut.

##

#### **10. `simpleGraph`**
```cpp
bool simpleGraph(graph G){
    adrEdge e,f;
    adrVertex a,b,c,d;
    bool t = false, u = false;
    e = firstEdge(G);
    f = nextEdge(e);
    while(e != NULL && !t){
        a = vertex_1(e);
        b = vertex_2(e);
        if(a == b){
            t = true;
        }else{
            while (f != NULL && !u){
                c = vertex_1(f);
                d = vertex_2(f);
                if((a == c && b == d) || (a == d && b == c)){
                    u = true;
                    t = true;
                }else{
                    f = nextEdge(f);
                }
            }
            e = nextEdge(e);
        }
    }
    return !t;
}
```
- **Deskripsi**: Memeriksa apakah graph merupakan graph sederhana (tidak ada loop dan edge ganda).

- **Parameter**:
  - `G` (graph): Graph yang akan diperiksa.

- **Langkah-langkah**:
  1. Iterasi melalui semua edge.
  2. Periksa apakah ada loop (vertex asal dan tujuan sama).
  3. Periksa apakah ada edge ganda (dua edge dengan vertex asal dan tujuan yang sama).
  4. Kembalikan `true` jika tidak ada loop atau edge ganda.

##

#### **11. `completeSimpleGraph`**
```cpp
bool completeSimpleGraph(graph G){
    adrVertex p = firstVertex(G);
    adrEdge q = firstEdge(G);
    int jumEdge = 0, jumVertex = 0, sum;
    bool t;

    while(q != NULL){
        //Menghitung jumlah sisi
        jumEdge++;
        q = nextEdge(q);
    }

    while (p != NULL){
        //Menghitung jumlah simpul
        jumVertex++;
        p = nextVertex(p);
    }

    //Menghitung jumlah sisi dalam graph lengkap
    sum = jumVertex * (jumVertex - 1) / 2;

    // Jika jumlah sisi sama dengan jumlah sisi dalam graph lengkap, maka benar (true atau 1), begitupula sebaliknya (false atau 0)
    t = (jumEdge == sum);
    
    return t;
}
```
- **Deskripsi**: Memeriksa apakah graph sederhana sudah lengkap.

- **Parameter**:
  - `G` (graph): Graph yang akan diperiksa.

- **Langkah-langkah**:
  1. Hitung jumlah edge.
  2. Hitung jumlah vertex.
  3. Bandingkan jumlah edge dengan rumus graph lengkap \( n(n-1)/2 \).
  4. Kembalikan `true` jika graph merupakan graph lengkap.

##

#### **12. `printEdge`**
```cpp
void printEdge(graph G){
    adrEdge p = firstEdge(G);
    while (p != NULL){
        cout << "(" << id(vertex_1(p)) << "," << id(vertex_2(p)) << ") ";
        p = nextEdge(p);
    }
    cout << endl;
}
```
- **Deskripsi**: Menampilkan semua edge dalam graph.

- **Parameter**:
  - `G` (graph): Graph yang edge-nya akan ditampilkan.

- **Langkah-langkah**:
  1. Iterasi melalui daftar edge.
  2. Cetak pasangan vertex dari setiap edge.

---

### 3. Contoh Implementasi (`main.cpp`)
```cpp
#include "graphver2.h"
using namespace std;

int main()
{
    graph G;
    int X;
    initGraph(G);

    //Silahkan input vertex, berhenti saat character input bukan huruf A...Z
    buildGraph(G);
    cout << endl;
    printVertex(G);
    cout << endl;

    //Menginput edge sesuai perintah soal kedalam prosedur addEdge
    addEdge(G, 'A', 'B');
    addEdge(G, 'B', 'C');
    addEdge(G, 'A', 'C');
    addEdge(G, 'C', 'D');
    addEdge(G, 'A', 'D');
    addEdge(G, 'A', 'E');
    printEdge(G);
    cout << endl;

    //Mencoba prosedur degrree pada simpul A
    X = degree(G, 'A');
    cout << "Jumlah Degree (A): " << X << endl;

    //Mencoba prosedur simpleGraph (0 = ditemukan, 1 = tidak ditemukan)
    cout << "Simple Graph? " << simpleGraph(G);
    cout << endl;

    //Mencoba prosedur completeSimpleGraph (0 = bukan complete simple graph, 1 = complete simple graph)
    cout << "Complete Simple Graph? " << completeSimpleGraph(G) << endl;

    return 0;
}
```

---

### Ekspektasi Hasil
```
Masukkan inputan: A
Masukkan inputan: B
Masukkan inputan: C
Masukkan inputan: D
Masukkan inputan: E
Masukkan inputan: 0
Input Salah

A B C D E 

(A,B) (B,C) (A,C) (C,D) (A,D) (A,E) 

Jumlah Degree (A): 4
Simple Graph? 1
Complete Simple Graph? 0
```