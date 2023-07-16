**Degree**: This algorithm ranks nodes based on their degree centrality, which is the number of edges connected to a node. Nodes with higher degrees are considered more important in terms of their connectivity within the network.

**Maximum Neighborhood Component (MNC)**: MNC identifies subnetworks that contain nodes with high degrees and have dense connections among themselves. These subnetworks are considered important as they represent highly interconnected regions within the network.

**BottleNeck**: This algorithm identifies nodes that act as bottlenecks or "bridges" between different network modules. These nodes are crucial for maintaining communication between different parts of the network.

**Density of Maximum Neighborhood Component (DMNC)**: DMNC identifies subnetworks with high connectivity and a high density of connections within themselves. It considers both the degree and density of nodes when ranking their importance.

**Edge Percolated Component (EPC)**: EPC identifies subnetworks that have a significant number of edges compared to the average edge density in the network. These subnetworks represent regions with dense connections and are considered important.

**MCC: MCC (Maximal Clique Centrality)** identifies cliques within the network, which are fully connected subnetworks where each node is connected to every other node in the clique. MCC ranks nodes based on their participation in the largest cliques, indicating their importance in highly connected regions.

**DMNC (Density of Maximum Neighborhood Component) Plus**: This algorithm combines the features of both DMNC and MCC, considering both node density and clique centrality.