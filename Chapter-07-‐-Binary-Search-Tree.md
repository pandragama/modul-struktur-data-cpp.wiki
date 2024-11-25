# Implementasi Binary Search Tree dalam C++

## Pendahuluan: Konsep Dasar Tree

Tree adalah salah satu struktur data non-linear yang terdiri dari elemen-elemen yang disebut *node*. Tree memiliki hubungan hierarki, di mana satu node bisa memiliki anak (*child*), dan setiap node (kecuali *root*) memiliki satu induk (*parent*). Node paling atas disebut sebagai *root*, dan node tanpa anak disebut *leaf*.

### Terminologi Penting dalam Tree:
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-binary-search-tree-0.jpg?raw=true" width="800">

1. **Root**   : Node pertama dalam tree.
2. **Parent** : Node yang memiliki cabang ke node lain.
3. **Child**  : Node yang merupakan keturunan langsung dari parent.
4. **Sibling**: Node-node yang berada pada level/kedalaman yang sama dan memiliki parent yang identik.
5. **Leaf**   : Node tanpa anak.
6. **Edge**   : Hubungan antara dua node.
7. **Subtree**: Bagian tree yang merupakan tree itu sendiri.
8. **Height** : Jumlah edge dari root ke leaf terjauh.
9. **Key**    : Nilai unik yang digunakan untuk mengidentifikasi, membedakan, dan mengatur node dalam pohon data.

## Binary Search Tree (BST)

Binary Tree adalah jenis tree di mana setiap node hanya dapat memiliki maksimal dua anak, yaitu *left child* dan *right child*. Sedangkan, Binary Search Tree adalah jenis binary tree yang memenuhi aturan berikut:
1. Nilai di *left child* selalu lebih kecil dari nilai node induk.
2. Nilai di *right child* selalu lebih besar dari nilai node induk.
3. Tidak ada duplikasi nilai.

### Ilustrasi:
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-binary-search-tree-1.png?raw=true" width="500">

### Keunggulan BST:
- Operasi pencarian, penambahan, dan penghapusan elemen dapat dilakukan dengan efisien (waktu rata-rata: `O(log n)`).
- BST cocok untuk mengimplementasikan struktur data seperti *set* dan *map*.

---

## **Struktur dan Operasi dalam BST**

### **Node dan Struktur Tree**
<img src="https://github.com/pandragama/modul-struktur-data-cpp/blob/main/images/ilustrasi-binary-search-tree-2.png?raw=true" width="500">

Sebuah node pada BST memiliki tiga elemen utama:
1. **Info**: Menyimpan data.
2. **Left**: Pointer ke left child.
3. **Right**: Pointer ke right child.

### **Operasi Dasar dalam BST**
1. **Membuat node baru (newNode)**.
2. **Mencari node dalam tree (findNode)**.
3. **Menambahkan node ke tree (insertNode)**.
4. **Traversals**:
   - **InOrder Traversal**: Left → Root → Right.
   - **PreOrder Traversal**: Root → Left → Right.
   - **PostOrder Traversal**: Left → Right → Root.

5. Operasi Lain:
   - Menghitung jumlah node.
   - Menampilkan subtree tertentu.
   - Mencari ancestor dan descendant.
   - dll...

---

## Implementasi BST
Buatlah ADT (Abstract Data Type) untuk BST (Binary Search Tree) pada file `Tree.h` dan lengkapi primitif dari BST tersebut pada file `Tree.cpp`. Kemudian, coba gunakan fungsi-fungsi BST yang telah didefinisikan ke dalam file `main.cpp`.

### 1. Header File (`Tree.h`)
Membuat ADT berisi deklarasi fungsi-fungsi utama untuk BST seperti pembuatan node baru, pencarian node, penyisipan, traversal, dan operasi lainya.  

```cpp
#ifndef TREE_H_INCLUDED
#define TREE_H_INCLUDED

#include <stdio.h>

typedef int infotype;
typedef struct node *adrNode;

struct node {
    infotype info;
    adrNode  left, right;
};

adrNode newNode(infotype x);
/* mengembalikan alamat dari suatu node hasil alokasi, dengan info adalah x dan left dan right adalah NULL */

adrNode findNode(adrNode root, infotype x);
/* mengembalikan alamat dari node yang memiliki info sama dengan x, atau NULL apabila tidak ditemukan */

void insertNode(adrNode &root, adrNode p);
/* I.S. terdefinisi root dari BST (mungkin NULL), dan pointer p yang berisi alamat node yang mau ditambahkan pada BST
   F.S. elemen yang ditunjuk oleh p ditambahkan sebagai node dari BST */

void printInOrder(adrNode root);
/* I.S. terdefinisi root dari BST (mungkin NULL)
   F.S. menampilkan node dari BST secara InOrder atau dengan urutan left, root dan right */

void printPreOrder(adrNode root);
/* I.S. terdefinisi root dari BST (mungkin NULL)
   F.S. menampilkan node dari BST secara Preorder atau dengan urutan root, left dan right */

void printPostOrder(adrNode root);
/* I.S. terdefinisi root dari BST (mungkin NULL)
   F.S. menampilkan node dari BST secara PostOrder atau dengan urutan left, right dan root*/

void printDescendant(adrNode root, infotype x);
/* I.S. terdefinisi suatu root dari BST (mungkin NULL), dan infotype x
   F.S. menampilkan subtree atau keturunan dari node yang memiliki info x */

void printMostLeftNode(adrNode root);
/* I.S. terdefinisi suatu root dari BST (mungkin NULL)
   F.S. menampilkan node paling kiri dari BST */

void printMostRightNode(adrNode root);
/* I.S. terdefinisi suatu root dari BST (mungkin NULL)
   F.S. menampilkan node paling kanan dari BST */

void printAncestor(adrNode root, infotype x);
/* I.S. terdefinisi suatu root dari BST (mungkin NULL), dan infotype x
   F.S. menampilkan ancestor atau leluhur dari node dengan info x, tampilkan dari node ke atas menuju root */

int sumNode(adrNode root);
/* mengembalikan hasil penjumlahan semua info node yang terdapat pada BST*/

int countNode(adrNode root);
/* mengembalikan banyaknya node yang terdapat pada BST */

int countLeaves(adrNode root);
/* mengembalikan banyaknya daun atau node yang tidak memiliki anak dari BST*/

int countInternalNode(adrNode root);
/* mengembalikan banyaknya node selain root yang minimal memiliki satu anak dari BST*/

int countChild(adrNode root, infotype n);
/* mengembalikan banyaknya anak dari suatu node n*/

int heightTree(adrNode n);
/* mengembalikan banyaknya edge dari suatu node root menuju daun yang terjauh.*/

int depthNode(adrNode root, infotype n);
/* mengembalikan banyaknya edge dari suatu root menuju suatu node n. */

int levelNode(adrNode root, infotype n);
/* mengembalikan 1 + kedalaman dari suatu node n dari root*/

#endif // TREE_H_INCLUDED
```

##

### 2. Implementasi Fungsi (`Tree.cpp`)

Berikut implementasi lengkap untuk seluruh fungsi yang dideklarasikan di `Tree.h`:

#### **a. Membuat Node Baru**
```cpp
adrNode newNode(infotype x) {
    adrNode p = new node;
    p->info = x;
    p->left = NULL;
    p->right = NULL;
    return p;
}
```

#### **b. Mencari Node dalam Tree**
```cpp
adrNode findNode(adrNode root, infotype x) {
    if (root == NULL || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(root->left, x);
    } else {
        return findNode(root->right, x);
    }
}
```

#### **c. Menambahkan Node ke Tree**
```cpp
void insertNode(adrNode &root, adrNode p) {
    if (root == NULL) {
        root = p;
    } else if (p->info < root->info) {
        insertNode(root->left, p);
    } else if (p->info > root->info) {
        insertNode(root->right, p);
    }
}
```

#### **d. Traversals**
1. **InOrder Traversal (Left → Root → Right):**
   ```cpp
   void printInOrder(adrNode root) {
      if (root != NULL) {
         printInOrder(root->left);
         printf("%d ", root->info);
         printInOrder(root->right);
      }
   }
   ```

2. **PreOrder Traversal (Root → Left → Right):**
   ```cpp
   void printPreOrder(adrNode root) {
      if (root != NULL) {
         printf("%d ", root->info);
         printPreOrder(root->left);
         printPreOrder(root->right);
      }
   }
   ```

3. **PostOrder Traversal (Left → Right → Root):**
   ```cpp
   void printPostOrder(adrNode root) {
      if (root != NULL) {
         printPostOrder(root->left);
         printPostOrder(root->right);
         printf("%d ", root->info);
      }
   }
   ```


#### **e. Menampilkan Descendant**
Fungsi untuk menampilkan semua descendant dari sebuah node:
```cpp
void printDescendant(adrNode root, infotype x) {
    adrNode target = findNode(root, x);
    if (target != NULL) {
        printf("Descendants of %d: ", x);
        printInOrder(target);
    } else {
        printf("Node %d not found in the tree.", x);
    }
}
```

#### **f. Menampilkan Node Paling Kiri (Minimum Value)**
```cpp
void printMostLeftNode(adrNode root) {
    if (root == NULL) {
        printf("Tree is empty.");
    } else {
        adrNode current = root;
        while (current->left != NULL) {
            current = current->left;
        }
        printf("Most left node: %d", current->info);
    }
}
```

#### **g. Menampilkan Node Paling Kanan (Maximum Value)**
```cpp
void printMostRightNode(adrNode root) {
    if (root == NULL) {
        printf("Tree is empty.");
    } else {
        adrNode current = root;
        while (current->right != NULL) {
            current = current->right;
        }
        printf("Most right node: %d", current->info);
    }
}
```

#### **h. Menampilkan Ancestor dari Node Tertentu**
```cpp
void printAncestor(adrNode root, infotype x) {
    if (root == NULL) {
        return;
    }
    if (root->left != NULL && (root->left->info == x || findNode(root->left, x) != NULL)) {
        printf("%d ", root->info);
        printAncestor(root->left, x);
    } else if (root->right != NULL && (root->right->info == x || findNode(root->right, x) != NULL)) {
        printf("%d ", root->info);
        printAncestor(root->right, x);
    }
}
```

#### **i. Menghitung Jumlah Semua Node**
```cpp
int sumNode(adrNode root) {
    if (root == NULL) {
        return 0;
    } else {
        return root->info + sumNode(root->left) + sumNode(root->right);
    }
}
```

#### **j. Menghitung Jumlah Node**
```cpp
int countNode(adrNode root) {
    if (root == NULL) {
        return 0;
    } else {
        return 1 + countNode(root->left) + countNode(root->right);
    }
}
```

#### **k. Menghitung Jumlah Leaf Nodes**
```cpp
int countLeaves(adrNode root) {
    if (root == NULL) {
        return 0;
    } else if (root->left == NULL && root->right == NULL) {
        return 1;
    } else {
        return countLeaves(root->left) + countLeaves(root->right);
    }
}
```

#### **l. Menghitung Node Internal**
Node internal adalah node yang memiliki setidaknya satu anak.
```cpp
int countInternalNode(adrNode root) {
    if (root == NULL || (root->left == NULL && root->right == NULL)) {
        return 0;
    } else {
        return 1 + countInternalNode(root->left) + countInternalNode(root->right);
    }
}
```

#### **m. Menghitung Jumlah Anak Node Tertentu**
```cpp
int countChild(adrNode root, infotype x) {
    adrNode target = findNode(root, x);
    if (target == NULL) {
        return 0;
    }
    int count = 0;
    if (target->left != NULL) count++;
    if (target->right != NULL) count++;
    return count;
}
```

#### **n. Menghitung Tinggi Pohon**
```cpp
int heightTree(adrNode root) {
    if (root == NULL) {
        return 0;
    } else {
        int leftHeight = heightTree(root->left);
        int rightHeight = heightTree(root->right);
        return 1 + (leftHeight > rightHeight ? leftHeight : rightHeight);
    }
}
```

#### **o. Menghitung Kedalaman Node**
Kedalaman adalah jarak node dari root.
```cpp
int depthNode(adrNode root, infotype x) {
    if (root == NULL) {
        return -1;
    } else if (root->info == x) {
        return 0;
    } else if (x < root->info) {
        int depth = depthNode(root->left, x);
        return depth == -1 ? -1 : 1 + depth;
    } else {
        int depth = depthNode(root->right, x);
        return depth == -1 ? -1 : 1 + depth;
    }
}
```

#### **p. Menghitung Urutan Level Node**
```cpp
int levelNode(adrNode root, infotype n) {
    return 1 + depthNode(root, n);
}
```

##

### 3. File Utama (`main.cpp`)

File ini menunjukkan cara penggunaan fungsi-fungsi BST yang telah didefinisikan.

#### Contoh Program
```cpp
#include "Tree.h"

int main()
{
    int x[12] = {6, 3, 8, 1, 5, 7, 9, 0, 2, 4, 15, 11};
    adrNode root = NULL;

    for (int i = 0; i < 12; i++){
        printf("%d ", x[i]);
        adrNode p = newNode(x[i]);
        insertNode(root, p);
    }
    printf("\n");
    printf("\nIn Order\t: ");
    printInOrder(root);
    
    printf("\nPre Order\t: ");
    printPreOrder(root);
    
    printf("\nPost Order\t: ");
    printPostOrder(root);

    printf("\n");
    printf("\nMostLeft\t: ");
    printMostLeftNode(root);
    
    printf("\nMostRight\t: ");
    printMostRightNode(root);

    printf("\n");
    printf("\nAnsestor of Node 4\t: ");
    printAncestor(root, 4);
    
    printf("\nDescendent of Node 3\t: ");
    printDescendant(root, 3);

    printf("\n");
    printf("\nSum of BST Info\t\t: %d", sumNode(root));
    printf("\nNumber of Node\t\t: %d",  countNode(root));
    printf("\nNumber of Leaves\t: %d",  countLeaves(root));
    printf("\nNumber of Internal Node\t: %d", countInternalNode(root));
    printf("\nChild of Node 5\t\t: %d", countChild(root,5));
    printf("\nHeight of Tree\t\t: %d",  heightTree(root));
    printf("\nDepth of Node 9\t\t: %d", depthNode(root,9));
    printf("\nDepth of Node 4\t\t: %d", depthNode(root, 4));
    printf("\nLevel of Node 8\t\t: %d", levelNode(root,8));
    return 0;
}
```

---

## Ekspektasi Hasil
```
6 3 8 1 5 7 9 0 2 4 15 11 

In Order        : 0 1 2 3 4 5 6 7 8 9 11 15 
Pre Order       : 6 3 1 0 2 5 4 8 7 9 15 11 
Post Order      : 0 2 1 4 5 3 7 11 15 9 8 6 

MostLeft        : 0 
MostRight       : 15 

Ansestor of Node 4      : 5 3 6 
Descendent of Node 3    : 1 0 2 5 4 

Sum of BST Info         : 71
Number of Node          : 12
Number of Leaves        : 5
Number of Internal Node : 6
Child of Node 5         : 1
Height of Tree          : 4
Depth of Node 9         : 2
Depth of Node 4         : 3
Level of Node 8         : 2
```