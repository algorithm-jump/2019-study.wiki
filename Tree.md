# 트리

## 정의
그래프의 일종으로, 여러 노드가 한 노드를 가리킬 수 없는 구조이다.<br>
간단하게는 회로가 없고, 서로 다른 두 노드를 잇는 길이 하나뿐인 그래프이다.

- 비선형 구조 -> 데이터가 계층적으로 구성
- 하나의 루트 노드를 가짐
- 노드는 0개 이상의 자식 노드를 가지고, 노드들은 간선으로 연결됨

## 사례
- 폴더 구조
- DOM
- 선택지

## 용어
<img src="https://t1.daumcdn.net/cfile/tistory/2672FD3D5892B6BE0E" width="600"> 

- 루트 노드(Root Node) : 트리 구조에서 최상위에 존재하는 A와 같은 노드
- 자식 노드(Node) : 트리의 구성요소에 해당하는 A,B,C,D,E,F,G,H,I,J와 같은 요소
- 간선(Edge) : 노드와 노드를 연결하는 연결설
- 단말 노드(Terminal Node(Leaf Node)) : 밑으로 또 다른 노드가 연결되어 있지 않은 H,I,J,F,G와 같은 노드
- 서브 트리(Sub-Tree) : 큰 트리(전체)에 속하는 작은 트리
- Level : 트리에서 각 층별로 숫자를 매김
- Height : 트리의 최고 레벨 (3)

## 종류
- 이진 트리(Binary Tree)
- 이진 탐색 트리(Binary Search Tree)
- 균형 트리(AVL, Red-Black Tree)
- 완전 이진 트리(Complete Binary Tree)
- 전 이진 트리(Full Binary Tree or Strictly Binary Tree)
- 포화 이진 트리(Perfect Binary Tree)
- 이진 힙(Min Heap, Max Heap)
- 트라이(trie, == 접두사 트리(Prefix Tree))

## 구현 방법
### 인접 배열 이용
- 1차원 배열에 자신의 부모 노드만 저장하는 방법
  - 트리는 부모 노드를 0개 또는 1개를 가지기 때문
  - 부모 노드를 0개: 루트 노드
- 이진 트리의 경우, 2차원 배열에 자식 노드를 저장하는 방법
  - 이진 트리는 각 노드가 최대 두 개의 자식을 갖는 트리이기 때문
  - Ex) A[i][0]: 왼쪽 자식 노드, A[i][1]: 오른쪽 자식 노드
 
### 인접 리스트 이용
- 가중치가 없는 트리의 경우
  - ArrayList< ArrayList > list = new ArrayList<>();
- 가중치가 있는 트리의 경우
  - class Node { int num, dist; // 노드 번호, 거리 } 정의
  - ArrayList[] list = new ArrayList[정점의 수 + 1];

### 참고
- https://gmlwjd9405.github.io/2018/08/12/data-structure-tree.html
- https://monsieursongsong.tistory.com/6?category=754667