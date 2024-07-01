DFS, BFS 두가지 모두 그래프를 탐색하는 방법이다.

# 그래프
## 그래프의 종류 
1. 방향성 (무방향 그래프, 방향 그래프)
2. 순환성 (순환 그래프, 비순환 그래프)

## 트리
방향성 비순환 그래프 

![image](https://github.com/heehminh/algorithm/assets/76530562/95b46495-7363-429f-8642-98df010e396c) <br />
연결요소 4개 

## 코드 
파이썬에는 그래프를 제공하는 기본 라이브러리가 없다. 


![image](https://github.com/heehminh/algorithm/assets/76530562/02bbc699-a0b4-4969-af10-9d58056d12a3)
<br />

1. 인접행렬 (간선이 있는 경우 1, 없는 경우 0으로 모든 경우의 수에 공간이 할당된다)
2. 인접리스트 (간선이 없는 경우엔 공간 할당 x)

인접행렬은 간선이 많은 그래프의 경우 사용한다. 간선의 개수에 관계없이 공간복잡도: O(E^2), 시간복잡도: O(1)
인접리스트는 간선이 적은 그래프의 경우 사용한다. 간선의 개수만큼 공간이 할당되기 때문에 공간복잡도: O(E), 시간복잡도: O(E)

|정점의 개수|간선의 개수|구현 방식|
|-|-|-|
|N|N^2|인접행렬|
|N|2N|인접리스트|


DFS, BFS, 백트래킹은 모두 완전탐색 알고리즘이다. 최악의 경우 모든 노드를 탐색한다.
- 최단거리를 구할 때는 BFS를 사용한다.
- DFS는 재귀, BFS는 큐로 구현한다.
- 가지치기를 하면 백트래킹 

# DFS (Depth First Search): 깊이 우선 탐색 
스택 or 재귀를 사용해 구현한다.

```python
# 인접행렬
adj = [[0] * 13 for _ in range(13)]
adj[0][1] = adj[0][7] = 1 
adj[1][2] = adj[1][5] = 1 
# .. 간선 정의 

# 재귀함수 
def dfs_recur(now): # now: 현재 방문한 노드 
    for nxt in range(13): # nxt: 다음 방문하려는 노드
        if adj[now][nxt] == 1:
            print(nxt)
            dfs_recur(nxt)
            
dfs_recur(0) # 루트노드 0으로 시작

# 스택 
def dfs_stk(start):
    visited = [False] * 13 # 방문 여부 저장
    stk = [start] # 시작 노드를 스택에 추가 

    while stk:
        now = stk.pop() # 스택의 최상단 노드
        if not visited[now]:
            print(now)
            visited[now] = True 
            # 인접 노드를 스택에 추가 (내림차순으로 추가하여 순서 유지)
            for nxt in range (12, -1, -1):
                if adj[now][nxt] == 1 and not visited[nxt]:
                    stk.append(nxt)

dfs_stk(0)
```

# BFS 
큐를 사용해 구현한다.

```python
# BFS 구현 
from collections import deque

adj = [[0] * 13 for _ in range(13)] # 13 * 13 짜리 행렬 
adj[0][1] = adj[0][7] = 1
adj[1][2] = adj[1][5] = 1 
# ... 들어가는 간선을 정의 

# 재귀함수
def bfs():
    dq = deque()
    dq.append(0) # root 노드
    while dq: 
        now = dq.popleft()
        print(now)
        for nxt in range(13):
            if adj[now][nxt] == 1:
                dq.append(nxt)
                
bfs()
```

DFS, BFS 공통점 
- 그래프 탐색 알고리즘이다.
- 완전 탐색 알고리즘이다. (장점: 모든 경우의 수를 다 살펴보기 때문에 반드시 답을 찾을 수 있다. 단점: 느리다.)

차이점
- 최단거리탐색을 할 때 보통은 BFS를 사용하는 것이 더 빠르다

시간복잡도
- 인접행렬: O(V^2)
- 인접리스트: O(V+E)
