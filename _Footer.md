The algorithms
A. Local-based Methods
Here we state notations used for describing these methods. We assume that a biological network G = (V, E) is an undirected network, where V is the collection of nodes within the network and E is the edge set. We can use another notation G = (V(G), E(G)) to represent a network, where V(G) is the collection of nodes in a network G, and E(G) is the collection of edges in a network G. For a set S, we use |S| to denote its cardinality (i.e. the number of elements in the set).

Local based method only considers the direct neighborhood of a vertex. Given a node v, N(v) denotes the collections of its neighbors. There are four local based methods shown as follows:

1. Degree method (Deg)

Deg(v)=|N(v)|.

2. Maximum Neighborhood Component (MNC)

MNC(v) = |V(MC(v))|, where MC(v) is a maximum connected component of the G[N(v)] and G[N(v)] is the induced subgraph of G by N(v).

3. Density of Maximum Neighborhood Component (DMNC)

Based on MNC, Lin et. al. proposed DMNC(v) = |E(MC(v))|/ |V(MC(v))|ε, where ε = 1.7 [[10](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B10)].

4. Maximal Clique Centrality (MCC)

To increase the sensitivity and specificity, we propose MCC to discover featured nodes. The intuition behind MCC is that essential proteins tend to be clustered in a yeast protein-protein interaction network [[17](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B17)]. Given a node v, the MCC of v is defined asMCC(v) = ∑C∈S(v)(|C| - 1)! , where S(v) is the collection of maximal cliques which contain v, and (|C|-1)! is the product of all positive integers less than |C|. If there is no edge between the neighbors of the node v, then MCC(v) is equal to its degree.

B. Global-based methods
In cytoHubba we implement six node ranking methods based on shortest paths and one method based percolated connectivity. Before we introduce the shortest based methods, let us introduce some notation. The length of a shortest path between nodes u and v is denoted as dist(u, v). Let C(v) be the component which contains node v. The dist(u, v) is equal to infinite if C(v) ≠ C(w), and it makes methods of this category cannot be applied to networks with disconnected components. To overcome this problem, we enhance the original methods [[11](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B11)-[16](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B16)], and the score of a node in a connected network computed by enhanced method is the same as that computed by original one.

1. Closeness (Clo)
Clo(v)=∑w∈V1dist(v,w)
2. EcCentricity (EC)

EC(v)=|V(C(v))||V|×1max{dist(v,w):w∈C(v)}
3. Radiality (Rad)

Rad(v)=|V(C(v))||V|×∑w∈C(v)(ΔC(v)+1−dist(v,w))max{dist(v,w):w∈C(v)}, where ΔC(v) is the maximum distance between any two vertices of the component C(v).

4. BottleNeck (BN)

Let Ts be a shortest path tree rooted at node s. BN(v) = ∑s∈Vps(v)where ps(v) = 1 if more than |V(Ts)|/4 paths from node s to other nodes in Ts meet at the vertex v; otherwise ps(v) = 0.

5. Stress (Str)

Str(v) = ∑s≠t≠v∈C(v)σst(v), where σst (v) is the number of shortest paths from node s to node t which use the node v.

6. Betweenness (BC)

BC(v)=∑s≠t≠v∈C(v)σst(v)σst, where σst is the number of shortest paths from node s to node t.

7. Edge Percolated Component (EPC)

Given a threshold (0 ≤ the threshold≤ 1), we create 1000 reduced networks by assigning a random number between 0 and 1 to every edge and remove edges if their associated random numbers are less than the threshold.

Let the Gk be the reduced network generated at the kth time reduced process. If nodes u and v are connected in Gk, set δkvt to be 1; otherwise δkvt=0. For a node v in G, EPC(v) is defined as EPC(v)=1|V|∑1000k=1∑t∈Vδkvt.

The demo dataset and evaluation
Database of Interacting Proteins used in this study is from DIP database ([[18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B18)])(http://dip.doe-mbi.ucla.edu/, version: 20140117). Essential protein lists are collected from Saccharomyces Genome Deletion Project (SGDP) [[19](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B19)] and Saccharomyces Genome Database (SGD) [[20](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4290687/#B20)]. The protein ID match table from Uniprot ID to NCBI gene id is downloaded from Uniprot ftp site.

The PPI network is loaded to cytoscape and calculated by 11 methods using cytoHubba plugin. Precision of each method is estimated by the performance of the method to include essential proteins in the top × ranked list (x = 10, 20, 30 ..... 100) by Precision:

Precision=thenumberofessentialproteinsthenumberofproteinsintop×rankedproteins