# Connection problem
M - number of operations  
N - number of objects  
## Quick find  
1 2 3 4 5 6 7  <-- nodes  
4 4 3 3 2 3 3  <-- set number  
{1,2} {3,4,6,7} {5} <-- sets of connected nodes  

Comlexity  
init: N  
union: N  
connected: 1  
worst case: MN

## Quick union
We can make a forest
1 2 3 4 5 6 7  <-- nodes  
1 1 2 2 5 5 6  <-- root  
{1,2,3,4} {5,6,7} <-- sets of connected nodes  

Comlexity  
init: N  
union: N  
connected: N  
worst case: MN  
it faster in general, but has a problem with tall trees  

## Weighted quick union
Same as a quick union, but we connect a small tree to bigger one.  
So we will create widest tree instead of taller one.  
  
Comlexity: logN
worst case: N + MlogN


## Weighted quick union with path compression
Instead of link roots of 2 trees we will detach node of 1st tree and link it to it`s root and link 2nd tree to the same root. We will make a flat tree.  
  
Comlexity: log*N (log star function)  
worst case: N + Mlog*N  
slowly growing function

# Percolation
The system (square) is percolated when top and bottom are connected.