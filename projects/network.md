# How community structure affects network diffusion

**NETS 3120 · Graph analysis · Community detection · Simulation**

On a 300-node network, starting with the most connected nodes reached only **32 nodes**. A greedy strategy reached **133**. I investigated why the choice of starting points mattered so much.

Louvain community detection identified five communities with a modularity of 0.7618. Although the mean shortest path was only 3.31 edges, a node with many neighbors could still have most of its connections inside one community.

| Starting point selection | Nodes reached |
| --- | ---: |
| Degree | 32 |
| Eigenvector centrality | 33 |
| Betweenness centrality | 108 |
| Greedy selection | 133 |
| Final allocation and timing strategy | 136 |

I compared dividing starting points equally across communities, allocating them by community size and adjusting them based on simulation results. I also varied timing to bring peak activity close to step 10.

The biggest gain came from changing how I selected starting points. Refining allocation and timing added just three nodes of reach over greedy selection on this graph.

[Back to portfolio](https://github.com/elizabethluo7)
