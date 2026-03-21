# Quantization of PageRank

This repository contains code that takes in a directed graph and performs both the classical and quantum PageRank algorithms by simulating a random walk on the nodes. This implementation is based directly on the theoretical framework presented in *Google in a Quantum Network* by G.D. Paparo and M.A. Martin-Delgado (https://arxiv.org/abs/1112.2079).

---

# Google Matrix

The goal of PageRank is to rank network nodes based on the structure of incoming and outgoing links between them.

We start with a directed graph with $N$ nodes where each node represents a website. Following the paper's convention, a directed edge $(u,v)$ implies that website $v$ contains an outgoing link pointing to website $u$.

From a random walk perspective, classical PageRank operates as follows:

- With probability $\alpha$ (the damping factor), a surfer follows an outgoing link uniformly.
- With probability $1 - \alpha$, the surfer jumps to a completely random node.

One important caveat is the presence of **dangling nodes** (pages with no outgoing links). To prevent the walk from becoming trapped, these nodes are connected to all nodes (including themselves) before normalization.

### Google Matrix

$$
G = \alpha E + (1 - \alpha)\frac{1}{N}\mathbf{1}
$$

where $E$ is the **column-stochastic matrix derived from the adjacency matrix**, and the second term is the random jump matrix where every entry is $1/N$.

As the number of steps increases, the Markov chain converges to a unique stationary distribution $T$ satisfying:

$$
T = G T
$$

---

# Szegedy's Quantization of Markov Chains

## Bipartite Hilbert Space

We define a Hilbert space over directed edges:

$$
\mathcal{H} = \mathrm{span}\{ |i\rangle_1 |j\rangle_2 \} = \mathbb{C}^N \otimes \mathbb{C}^N
$$

- $|i\rangle_1$: departure register  
- $|j\rangle_2$: arrival register  

---

## State Preparation ($|\phi_j\rangle$)

For each node $j$, define:

$$
|\phi_j\rangle = |j\rangle \otimes \sum_{i=0}^{N-1} \sqrt{G_{ij}} \, |i\rangle
$$

This encodes the classical transition probabilities into quantum amplitudes.

---

## Quantum Walk Operator

Define the projector:

$$
\Pi = \sum_{j=0}^{N-1} |\phi_j\rangle \langle \phi_j|
$$

The unitary walk operator is:

$$
U = \mathrm{SWAP} \cdot (2\Pi - I)
$$

---

## Even-Step Evolution

To preserve directionality, we evolve in **even steps**:

$$
U^2
$$

This ensures the system returns to the departure register.

---

## Quantum PageRank

The quantum walk does not converge to a stationary state. Instead, we compute the time-averaged distribution:

$$
T_q = \frac{1}{m} \sum_{t=1}^{m} P(2t)
$$

where $P(2t)$ is the probability distribution obtained after measuring the first register at step $2t$.

---

# Testing

## 1. Define the Adjacency Matrix

We use the convention:

$$
A_{ij} = 1 \quad \text{means} \quad j \to i
$$

```python
# Example: Node 0 -> Node 1, Node 1 is a dead end
A_custom = np.array([
    [0, 0],
    [1, 0]
])
$$T_q = \frac{1}{m} \sum_{t=1}^{m} P(2t)$$

*(Where $P(2t)$ is the probability distribution obtained after measuring the first register at step $2t$.)*



# Testing

To apply this implementation to an arbitrary directed graph, follow the procedure outlined below

### 1. Define the Adjacency Matrix
This implementation strictly follows the column-oriented convention of the paper. When defining your matrix $A$, the entry $A_{ij} = 1$ indicates a directed edge from node $j$ to node $i$. This means a node's **outgoing links** are stored in its vertical column.

```python

# Example: Node 0 points to Node 1, Node 1 is a dead end
A_custom = np.array([
    [0, 0],  # Incoming to Node 0
    [1, 0]   # Incoming to Node 1 (receives from Node 0)
])
```

### 2. Convertion to Google Matrix
Pass your adjacency matrix to the matrix builder, and then feed the resulting Google Matrix to both the classical and quantum pageRank:

```python
# 1. Build the Google Matrix
G_custom = build_google_matrix(A_custom)

# 2. Visualize the network
draw_graph(A_custom, "My Custom Network")

# 3. Calculate rankings
c_rank = get_classical_pagerank(G_custom)
q_rank = build_quantum_pagerank(G_custom)

# 4. Compare results
print_results(G_custom, c_rank, q_rank, "CUSTOM GRAPH RESULTS")
```

### 3. Adjustable Parameters
You can tweak the behavior of the walk by adjusting the following optional arguments in the functions:

* **`alpha` (in `build_google_matrix`)**: The classical damping factor (default **0.85**). This dictates the probability of a surfer following a link versus jumping any node randomly.
* **`steps` (in `build_quantum_pagerank`)**: The number of discrete $U^2$ quantum walk steps to simulate before time-averaging (default **20**). Increasing this provides a more mathematically rigorous approximation of the infinite time-averaged limit for the Instantaneous Quantum PageRank, but will proportionally increase the Qiskit simulation runtime.
* **`steps` (in `get_classical_pagerank`)**: The number of power iterations used to find the classical stationary distribution (default **1000**).


