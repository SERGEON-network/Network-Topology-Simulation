import networkx as nx
import matplotlib.pyplot as plt

# Create a new graph
G = nx.Graph()

# Add devices (nodes)
devices = ["PC1", "PC2", "Switch", "Router", "Internet"]
G.add_nodes_from(devices)

# Add connections (edges)
connections = [
    ("PC1", "Switch"),
    ("PC2", "Switch"),
    ("Switch", "Router"),
    ("Router", "Internet")
]
G.add_edges_from(connections)

# Draw network topology
plt.figure(figsize=(8, 6))
pos = nx.spring_layout(G)
nx.draw(G, pos, with_labels=True, node_color="skyblue", node_size=2000, font_size=10, font_weight="bold", edge_color="gray")
plt.title("Network Topology Diagram")
plt.savefig("network_topology.png")
plt.show()
