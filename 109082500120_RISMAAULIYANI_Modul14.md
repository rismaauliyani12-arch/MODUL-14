# LAPORAN PRAKTIKUM STRUKTUR DATA
## MODUL 14 – GRAPH

**Nama** : Risma Auliyani
**NIM** : 109082500120
**Kelas** : S1IF-13-01

Telkom University Purwokerto – 2026

---

## I. TUJUAN

1. Memahami konsep graph, yaitu himpunan node (vertex) dan edge yang menghubungkannya.
2. Mampu mengimplementasikan ADT Graph tidak berarah menggunakan pointer dalam representasi multilist (adjacency list) dengan bahasa C++.
3. Memahami dan mengimplementasikan dua metode penelusuran graph, yaitu Breadth First Search (BFS) dan Depth First Search (DFS).

---

## II. DASAR TEORI

Graph adalah himpunan tidak kosong dari node (vertex) dan garis penghubung (edge). Berdasarkan arah edge-nya, graph dibedakan menjadi dua jenis:

- **Graph berarah (directed graph)** : setiap edge memiliki arah. Jika node A terhubung ke node B, belum tentu node B terhubung ke node A.
- **Graph tidak berarah (undirected graph)** : edge tidak memiliki arah. Jika node A terhubung ke node B, maka secara otomatis B juga terhubung ke A. Dua node disebut bertetangga jika dihubungkan langsung oleh sebuah edge.

Graph dapat direpresentasikan dengan matriks ketetanggaan (array 2 dimensi) atau dengan multi linked list. Pada praktikum ini dipakai multi linked list karena sifat list yang dinamis sehingga jumlah node dan edge tidak dibatasi. Node induk berisi informasi node dan menunjuk ke node induk berikutnya (`Next`) serta ke list edge miliknya (`firstEdge`). Node anak (edge) berisi alamat node tujuan (`Node`) dan alamat edge berikutnya (`Next`). Setiap node juga punya penanda `visited` yang dipakai saat penelusuran.

Metode penelusuran graph yang dipakai:

- **Breadth First Search (BFS)** : node dikunjungi per level, dimulai dari node awal lalu semua tetangganya, dan seterusnya. BFS memakai struktur data **queue** (FIFO).
- **Depth First Search (DFS)** : penelusuran dilakukan sedalam mungkin ke satu cabang sebelum kembali ke cabang lain. DFS dapat dibuat dengan rekursi atau dengan **stack** (LIFO).

---

## III. GUIDED

Pada guided, graph tidak berarah dibuat dengan multilist, lengkap dengan operasi tambah node, hubungkan node, hapus node, serta penelusuran BFS (memakai `queue`) dan DFS (memakai `stack`) dari library STL. Graph yang dibuat terdiri dari node A sampai F dengan 8 edge.

**graph.h**

```cpp
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;    
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```

**graph.cpp**

```cpp
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```

**main.cpp**

```cpp
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```

**Output Guided**

```
=== REPRESENTASI ADJACENCY LIST ===
Node A terhubung ke: D B 
Node B terhubung ke: E C A 
Node C terhubung ke: F E D B 
Node D terhubung ke: C A 
Node E terhubung ke: F C B 
Node F terhubung ke: E C 

=== HASIL TRAVERSAL ==
BFS Traversal: A - D - B - C - E - F - 
DFS Traversal: A - B - C - D - E - F - 

=== HAPUS NODE E ===
Node E berhasil terhapus

=== REPRESENTASI ADJACENCY LIST ===
Node A terhubung ke: D B 
Node B terhubung ke: C A 
Node C terhubung ke: F D B 
Node D terhubung ke: C A 
Node F terhubung ke: C 

=== HASIL TRAVERSAL ===
BFS Traversal: A - D - B - C - F - 
DFS Traversal: A - B - C - D - F - 
```

### Penjelasan Guided

- **graph.h** berisi tipe `infoGraph` (char), struct `ElmNode` (info, visited, firstEdge, Next), struct `ElmEdge` (Node, Next), struct `Graph` (First), dan prototype semua prosedur dan fungsi.
- **InsertNode** menambah node baru di akhir list node (insert last). **FindNode** mencari alamat node berdasarkan infonya.
- **ConnectNode** membuat dua edge sekaligus (node1 ke node2 dan node2 ke node1) karena graph tidak berarah. Edge disisipkan di awal list edge (insert first), sehingga tetangga yang dihubungkan paling akhir muncul paling depan. Karena itu node A tercetak "terhubung ke: D B" padahal B dihubungkan lebih dulu daripada D.
- **PrintInfoGraph** mencetak adjacency list, yaitu tiap node beserta daftar tetangganya.
- **PrintBFS** memakai `queue`. Node awal dimasukkan ke queue dan ditandai `visited`. Selama queue belum kosong, node paling depan diambil, dicetak, lalu semua tetangga yang belum dikunjungi dimasukkan ke queue. Hasilnya A - D - B - C - E - F, yaitu A lebih dulu, lalu tetangganya (D, B), lalu tetangga dari mereka (C, E), dan terakhir F.
- **PrintDFS** memakai `stack`. Node awal di-push, lalu selama stack belum kosong node teratas di-pop, dan kalau belum dikunjungi maka dicetak dan semua tetangganya yang belum dikunjungi di-push. Karena stack bersifat LIFO dan tetangga terakhir di list edge adalah yang paling akhir di-push, penelusuran masuk dulu ke cabang B. Hasilnya A - B - C - D - E - F.
- **DeleteNode** menghapus node E dengan tiga tahap: memutus semua edge dari node lain yang menuju E (`DisconnectNode`), menghapus semua edge milik E, lalu melepas E dari list node dan men-`delete`-nya. Setelah E terhapus, adjacency list dan hasil penelusuran tidak lagi memuat E, dan tetangga F tinggal C saja.

---

## IV. UNGUIDED

Pada unguided dibuat ADT Graph tidak berarah dengan tipe data `char` pada file `graph.h` dan `graph.cpp`, lalu diuji pada `main.cpp` dengan graph pada Gambar 14-14 (node A sampai H, 10 edge: A-B, A-C, B-D, B-E, C-F, C-G, D-H, E-H, F-H, G-H). Soal terdiri dari tiga bagian: ADT Graph (Soal 1), prosedur `PrintDFS` (Soal 2), dan prosedur `PrintBFS` (Soal 3). Soal 3 pada modul tertulis "DFS" padahal prosedurnya bernama `PrintBFS`, sehingga dikerjakan sebagai penelusuran BFS.

**graph.h**

```cpp
#ifndef GRAPH_H_INCLUDE
#define GRAPH_H_INCLUDE

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);

// tambahan
adrNode FindNode(Graph G, infoGraph X);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif

```

**graph.cpp**

```cpp
#include "graph.h"

/* ---------- helper (internal) ---------- */
static void ResetVisited(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        P->visited = 0;
        P = P->Next;
    }
}

static void AddEdge(adrNode From, adrNode To) {
    adrEdge E = new ElmEdge;
    E->Node = To;
    E->Next = NULL;
    if (From->firstEdge == NULL) {
        From->firstEdge = E;
    } else {
        adrEdge Q = From->firstEdge;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = E;   // sisip di akhir agar urutan tetangga sesuai urutan connect
    }
}

static void DFS(adrNode N) {
    N->visited = 1;
    cout << N->info << " ";
    adrEdge E = N->firstEdge;
    while (E != NULL) {
        if (E->Node->visited == 0) {
            DFS(E->Node);
        }
        E = E->Next;
    }
}

/* ---------- primitif ---------- */
void CreateGraph(Graph &G) {
    G.first = NULL;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != NULL) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != NULL && P->info != X) {
        P = P->Next;
    }
    return P;
}

// graph tidak berarah: hubungan dibuat dua arah
void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) return;
    AddEdge(N1, N2);
    AddEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != NULL) {
        cout << P->info << " : ";
        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << E->Node->info << " ";
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

/* ---------- Soal 2: DFS ---------- */
void PrintDFS(Graph G, adrNode N) {
    if (N == NULL) return;
    ResetVisited(G);
    DFS(N);
    cout << endl;
}

/* ---------- Soal 3: BFS ---------- */
void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) return;
    ResetVisited(G);

    // antrian sederhana dengan array (jumlah antrian <= jumlah node)
    int n = 0;
    for (adrNode P = G.first; P != NULL; P = P->Next) n++;
    adrNode *Q = new adrNode[n];
    int head = 0, tail = 0;

    N->visited = 1;          // ditandai saat masuk antrian agar tidak dobel
    Q[tail++] = N;
    while (head < tail) {
        adrNode X = Q[head++];
        cout << X->info << " ";
        adrEdge E = X->firstEdge;
        while (E != NULL) {
            if (E->Node->visited == 0) {
                E->Node->visited = 1;
                Q[tail++] = E->Node;
            }
            E = E->Next;
        }
    }
    cout << endl;
    delete[] Q;
}

```

**main.cpp**

```cpp
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    for (char c = 'A'; c <= 'H'; c++) {
        InsertNode(G, c);
    }

    // sesuai Gambar 14-14
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    cout << "=== Info Graph ===" << endl;
    PrintInfoGraph(G);

    cout << "\nDFS : ";
    PrintDFS(G, FindNode(G, 'A'));

    cout << "BFS : ";
    PrintBFS(G, FindNode(G, 'A'));

    return 0;
}

```

**Output Unguided**

![Output Unguided](https://github.com/rismaauliyani12-arch/MODUL-14/blob/main/Screenshot%202026-12-21%20212537.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-14/blob/main/Screenshot%202026-12-21%20212537.png

### Penjelasan Unguided

- **graph.h** berisi tipe `infoGraph` (char), struct `ElmNode`, `ElmEdge`, dan `Graph` sesuai soal, prototype `CreateGraph`, `InsertNode`, `ConnectNode`, `PrintInfoGraph`, serta tambahan `FindNode`, `PrintDFS`, dan `PrintBFS`.
- **Soal 1 (ADT Graph)** : `CreateGraph` mengosongkan graph (`first = NULL`). `InsertNode` menambah node di akhir list. `ConnectNode` menghubungkan dua node dua arah dengan menyisipkan edge di akhir list edge, sehingga urutan tetangga sama dengan urutan koneksi di `main`. `PrintInfoGraph` mencetak tiap node beserta tetangganya. `FindNode` ditambahkan supaya `main.cpp` bisa mencari alamat node berdasarkan infonya.
- **Soal 2 (PrintDFS)** : memakai rekursi. Semua `visited` direset ke 0, lalu node ditandai dan dicetak, kemudian fungsi dipanggil lagi untuk setiap tetangga yang belum dikunjungi. Hasilnya `A B D H E F C G`, sama dengan contoh pada modul.
- **Soal 3 (PrintBFS)** : memakai queue dari array. Node awal dimasukkan ke queue dan ditandai `visited` saat masuk antrian supaya tidak masuk dua kali. Node paling depan dicetak, lalu semua tetangga yang belum dikunjungi dimasukkan ke queue. Hasilnya `A B C D E F G H`, sama dengan contoh pada modul.
- Pada guided, edge disisipkan di awal list (insert first) sehingga urutan tetangga terbalik dan hasil penelusurannya mengikuti urutan itu. Pada unguided, edge disisipkan di akhir list sehingga hasil penelusuran sesuai urutan alfabet seperti pada contoh modul.

---

## V. KESIMPULAN

Dari praktikum ini dapat disimpulkan bahwa graph tidak berarah dapat direpresentasikan dengan multilist, yaitu list node induk yang masing-masing memiliki list edge ke node tetangganya. Representasi ini bersifat dinamis sehingga node dan edge bisa ditambah atau dihapus kapan saja. Untuk penelusuran, BFS bekerja per level dengan bantuan queue sehingga node terdekat dari titik awal dikunjungi lebih dulu, sedangkan DFS bekerja sedalam mungkin pada satu cabang dengan bantuan stack atau rekursi. Urutan hasil penelusuran juga dipengaruhi oleh urutan edge pada list tetangga, yaitu insert first atau insert last saat menghubungkan node.
