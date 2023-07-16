**Degree**: This algorithm ranks nodes based on their degree centrality, which is the number of edges connected to a node. Nodes with higher degrees are considered more important in terms of their connectivity within the network.

**Maximum Neighborhood Component (MNC)**: MNC identifies subnetworks that contain nodes with high degrees and have dense connections among themselves. These subnetworks are considered important as they represent highly interconnected regions within the network.

**BottleNeck**: This algorithm identifies nodes that act as bottlenecks or "bridges" between different network modules. These nodes are crucial for maintaining communication between different parts of the network.

**Density of Maximum Neighborhood Component (DMNC)**: DMNC identifies subnetworks with high connectivity and a high density of connections within themselves. It considers both the degree and density of nodes when ranking their importance.

**Edge Percolated Component (EPC)**: EPC identifies subnetworks that have a significant number of edges compared to the average edge density in the network. These subnetworks represent regions with dense connections and are considered important.

**MCC: MCC (Maximal Clique Centrality)** identifies cliques within the network, which are fully connected subnetworks where each node is connected to every other node in the clique. MCC ranks nodes based on their participation in the largest cliques, indicating their importance in highly connected regions.

**DMNC (Density of Maximum Neighborhood Component) Plus**: This algorithm combines the features of both DMNC and MCC, considering both node density and clique centrality.

**Eccentricity**: Eccentricity refers to the maximum shortest path length between a node and all other nodes in the network. In simpler terms, it measures the longest distance between a node and any other node in the network. Nodes with lower eccentricity values are considered more central and influential in the network. CytoHubba calculates eccentricity as a measure of node centrality.

**Closeness**: Closeness centrality is a measure that quantifies how quickly a node can reach all other nodes in the network. It is calculated by summing up the shortest path lengths from a node to all other nodes and taking the reciprocal. In other words, closeness centrality measures the average shortest path length from a node to all other nodes. Nodes with higher closeness centrality are considered more central and have quicker access to information flow in the network.