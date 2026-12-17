# Dijkstra's Algorithm

## 📌 Overview
Dijkstra's Algorithm is a greedy graph algorithm used to find the **shortest distance from a single source vertex to all other vertices** in a weighted graph.

It works with graphs containing **non-negative edge weights**.

## ⚙️ Algorithm
1. Initialize the distance of every vertex as `INF` (infinity).
2. Set the source vertex's distance to `0`.
3. Use a Min Priority Queue to always select the vertex with the smallest known distance.
4. For each adjacent vertex:
   - Calculate the new possible distance.
   - If the new distance is smaller than the current distance, update it.
   - Push the updated distance into the priority queue.
5. Repeat until the priority queue becomes empty.

## 💻 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

const int INF = 1e9;

void dijkstra(int source, vector<vector<pair<int,int>>> &adj, int n)
{
    vector<int> dist(n, INF);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

    dist[source] = 0;
    pq.push({0, source});

    while(!pq.empty())
    {
        int d = pq.top().first;
        int u = pq.top().second;
        pq.pop();

        if(d > dist[u]) continue;

        for(auto edge : adj[u])
        {
            int v = edge.first;
            int w = edge.second;

            if(dist[u] + w < dist[v])
            {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    for(int i = 0; i < n; i++)
    {
        cout << "Distance to " << i << " = ";

        if(dist[i] == INF)
            cout << "INF" << endl;
        else
            cout << dist[i] << endl;
    }
}
```

## ⏱️ Time & Space Complexity

| Complexity | Value |
|---|---|
| Time | O((V + E) log V) |
| Space | O(V + E) |

Where:
- `V` = Number of vertices
- `E` = Number of edges

## ⚠️ Important Notes
- Works with non-negative edge weights only.
- Does not work correctly with negative edge weights.
- Uses a Min Priority Queue to efficiently select the vertex with the minimum distance.
- Can be used for both directed and undirected graphs.
- Unreachable vertices retain their distance as `INF`.

## 🎯 Applications
- GPS navigation and shortest-route finding.
- Network routing.
- Transportation and logistics.
- Finding shortest paths in weighted graphs.
