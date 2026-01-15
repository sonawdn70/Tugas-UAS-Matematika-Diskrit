# Tugas-UAS-Matematika-Diskrit
# NAMA      : SONA WIDYANTO
# NIM           : TI.25.C5
# KELAS      : 312510321
# DOSEN    : Dr. Muhamad Fatchan, S.Kom., M.Kom.


PRAKTIKUM: IMPLEMENTASI GRAPH DALAM PYTHON
Tujuan Praktikum

Mahasiswa mampu:
1. Membuat graph menggunakan daftar kedekatan
2. Menambahkan edge (sisi)
3. Melakukan DFS dan BFS
4. Memahami perbedaan traversal graph

🔹 Praktikum 1: Membuat Graph (Adjacency List)
Langkah 1: Buat class Graph
class Graph:
    def __init__(self, vertices):
        self.V = vertices
        self.graph = [[] for _ in range(vertices)]

    def add_edge(self, u, v):
        self.graph[u].append(v)
        self.graph[v].append(u)


🔹 Praktikum 2: Menambahkan Edge
Langkah 2: Buat objek graph
g = Graph(4)

g.add_edge(0, 1)
g.add_edge(0, 2)
g.add_edge(1, 2)
g.add_edge(2, 3)

  ~ Ilustrasi graph:
  0 —— 1
  |   /
  |  /
  2 —— 3


🔹 Praktikum 3: DFS (Depth First Search)
Langkah 3: Tambahkan fungsi DFS
def dfs(self, v, visited):
    visited[v] = True
    print(v, end=" ")

    for neighbor in self.graph[v]:
        if not visited[neighbor]:
            self.dfs(neighbor, visited)

  ~ Panggil DFS
  print("DFS:")
  visited = [False] * g.V
  g.dfs(0, visited)

  ~ Output contoh:
  DFS:
  0 1 2 3


🔹 Praktikum 4: BFS (Breadth First Search)
Langkah 4: Tambahkan fungsi BFS
def bfs(self, start):
    visited = [False] * self.V
    queue = []

    queue.append(start)
    visited[start] = True

    while queue:
        current = queue.pop(0)
        print(current, end=" ")

        for neighbor in self.graph[current]:
            if not visited[neighbor]:
                queue.append(neighbor)
                visited[neighbor] = True

  ~ Panggil BFS
  print("\nBFS:")
  g.bfs(0)

  ~ Output contoh:
  BFS:
  0 1 2 3


🔹 Praktikum 5: Perbandingan DFS & BFS
| DFS                         | BFS                   |
| --------------------------- | --------------------- |
| Menyelam ke dalam dulu      | Melebar dulu          |
| Menggunakan rekursi / stack | Menggunakan queue     |
| Cocok pencarian jalur       | Cocok jarak terpendek |
