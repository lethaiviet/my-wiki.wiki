```C++
// #include <bits/stdc++.h>
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
//#define USE_INPUT_FILE 1

typedef pair<int, int> POS;

char WALL = '*';
char EMPTY = 'O';

char G[1001][1001];
vector<vector<int>> costs;
vector<vector<bool>> visited;

int R, C, Q;

POS SP, EP;

// struct Cell {
//     POS pos;
//     int cost;
//     Cell() {}
//     Cell(POS _pos, int _cost) : pos(_pos), cost(_cost) {}
// }

int dr[4] = {1, -1, 0, 0};
int dc[4] = {0, 0, 1, -1};

void calculatedCost()
{
    queue<POS> q;

    costs[SP.first][SP.second] = 0;
    q.push(SP);

    // POS cPos;

    while (!q.empty())
    {
        queue<POS> temp;

        while (!q.empty())
        {
            POS cPos = q.front();
            q.pop();

            // if (visited[cPos.first][cPos.second])
            //     continue;
            visited[cPos.first][cPos.second] = true;

            for (int i = 0; i < 4; i++)
            {
                int nr = dr[i] + cPos.first;
                int nc = dc[i] + cPos.second;

                if (nr < 0 || nc < 0 || nr >= R || nc >= C)
                {
                    continue;
                }

                if (visited[nr][nc])
                {
                    continue;
                }

                visited[nr][nc] = true;

                if (G[nr][nc] == WALL)
                {
                    costs[nr][nc] = -1;
                    continue;
                }

                costs[nr][nc] = costs[cPos.first][cPos.second] + 1;

                temp.push(POS(nr, nc));
            }
        }

        q = temp;
        temp = queue<POS>();
    }
}

void solution()
{
    cin >> R >> C >> Q;
    for (int r = 0; r < R; r++)
    {
        costs.push_back(vector<int>(C, -1));
        visited.push_back(vector<bool>(C, false));
        cin >> G[r];
    }

    int vr, vc;
    cin >> vr >> vc;
    SP = POS(vr - 1, vc - 1);

    calculatedCost();

    while (Q-- > 0)
    {
        cin >> vr >> vc;
        EP = POS(vr - 1, vc - 1);
        cout << costs[EP.first][EP.second] << "\n";
    }
}

int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
#ifdef USE_INPUT_FILE
    freopen("input.txt", "r", stdin);
#endif

    solution();
}
```

https://www.hackerearth.com/practice/algorithms/graphs/shortest-path-algorithms/practice-problems/algorithm/robot-in-grid-b7d391f7/