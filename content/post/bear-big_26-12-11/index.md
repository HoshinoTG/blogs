---
title: 熊大在2026年12月11日间的一些神奇的算法
slug: bear-big_26-12-11
date: 2026-12-11T11:00:00+08:00
lastmod: 2026-12-11T11:00:00+08:00
image: cover.jpg
categories:
    - technology
tags:
    - c++
    - coding
    - study
---


### this content is mainly about DFS(lca),but I'm not sure about that

大法师吹泡泡:

``` c++
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5;
vector <int > T[N];
int oula[N*2],dep[N+N],d[N],first_[N],st[N][20];
int lg[20];
int times,n,q,x,y;
void dfsou(int x,int fa){
    oula[++times] = x; // 记录欧拉序
    first_[x] = times; // 记录x第一次出现
    d[x] = d[fa] + 1; // 推理x深度
    dep[times] = dep[fa]+1; // 记录欧拉序列的每个点深度
    for(auto k : T[x]){
        if(k==fa)continue;
        dfsou(k,x);
        oula[++times] == x; // 记录欧拉序的每个点和深度
        dep[times] = d[x];
    }
}

int lca(int x,int y){
    int a = first_[x],b = first_[y];
    int l = lg[b-a+1];
    int p = dep[st[a][l]] > dep[st[b-(1<<l>+1)][l]]? st[b-(1<<l)+1][l]:st[a][l];
    return oula[p];
}

int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin >> n >> q;
    for(int i = 1;i < q;i ++){
        cin >> x >> y;
        T[x].push_back(y);
        T[y].push_back(x);
    }
    dfsou(1,0);
    for(int i = 1 ;i <=n;i ++){
        st[i][0] = i;
    }
    for(int l = 2;l <= n;l ++){
        lg[l] = lg[l>>1]+1;
    }
    for(int l = 1;l <= lg[n];l ++){
        for(int i = 1;i < n+n - 1;i ++)
        if(i + (1<<l) <= 2*n - 1){
            int r = i + (1 << l-1);
            st[i][l] = dep[st[i][i-1]]>dep[st[r][i-1]] ? st[r][l-1]:st[i][l-1];
        }
    }
    while(q--){
        cin >> x >> y;
    }
}
```

大法师吹泡泡2:

```cpp

#include<bits/stdc++.h>

using namespace std;
string a;
const int N = 20005;

int T[N][26],check[N],_size[N],cnt = 0;

void build(string s){
    int p = 1 ;
    _size[p]++;
    for(auto c:s){
        if(T[p][c-'a'] == 0){
            cnt ++;
            T[p][c-'a'] = cnt;
        }
        p = T[p][c-'a'];
        _size[p]++;
    }
    check[p] = true;
}

int find(string t){
    int p = 1;
    for(auto c:t){
        if(T[p][c-'a']) p = T[p][c-'a'];
        else return 0;
    }
    return _size[p];
}

int main(){
    int n,m;
    cin >> n >> m;
    for(int i = 0;i < n;i ++){
        cin >> a;
        build(a);
    }
}

```
熊大的意识流写法：

```cpp
#include<bits/stdc++.h>

const int N = 1e5+5;

char a[N],b[N];
cin >> a+1 >> b+1;

int len = strlen(b+1);

for(int i = 1;i < len;i ++){
    int j = pre[i];
    while(j > 0 && b[i+1] !== b[j+1]) j = pre[j];
    if(b[i+1] == b[j+1])j ++;
    pre[i+1] = j;
}

```
后来改成这样了(依旧未完成)：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5+5;

char a[N],b[N];
int pre[N];

int main(){
    cin >> a[1] >> b[1];
    int len = strlen(b+1);
    for(int i = 1;i < len;i ++){
        int j = pre[i];
        while(j > 0 && b[i+1] != b[j+1]) j = pre[j];
        if(b[i+1] == b[j+1])j ++;
        pre[i+1] = j;
    }
    int k = strlen(a+1);
    for(int i  = 1;i <= k;i ++){
        int m = 0, j = pre[0];
        // while(a[i+j] == b[j+1])m++,j++;
        // 优化
        while(j>0 && a[1+1] != b[j+1]) j = pre[j];
        if(j == len){
            // 在a中找到相同的字符串p
            cout << i-len+1 << endl;
            break;
        }
    }
}
```