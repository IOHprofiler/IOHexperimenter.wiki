### F1: OneMax (Hamming Distance）
It asks to optimize <img src="http://chart.googleapis.com/chart?cht=tx&chl= $OM:\{0,1\} \rightarrow [0..n], x \mapsto \sum_{i=1}^n{x_i}$" style="border:none;">. The problem has a very smooth and non-deceptive fitness landscape.  Due to the well-known coupon collector effect, it is relatively easy to make progress when the function values are small, and the probability to obtain an improving move decreases considerably with increasing function value.

### F2: LeadingOnes
The problem asks to maximize the function <img src="http://chart.googleapis.com/chart?cht=tx&chl= $LO:\{0,1\}^n \to [0..n], x\mapsto \max \{i \in [0..n] \mid \forall {j} \le {i}: x_j=1\} = \sum_{i=1}^n{\prod_{j=1}^i{x_i}}$" style="border:none;">, which counts the number of initial ones.

### F3: A Linear Function with Harmonic Weights
The problem is a linear function <img src="http://chart.googleapis.com/chart?cht=tx&chl= $f:\{0,1\}^n \to \R, x \mapsto \sum_{i} i x_i$" style="border:none;"> with harmonic weights.

### F4-F17: The W-model


### F18: Low Autocorrelation Binary Sequences (LABS)
The Low Autocorrelation Binary Sequences (LABS) problem poses a non-linear objective function over a binary sequence space, with the goal to maximize the reciprocal of the sequence's autocorrelation:

<img src="http://chart.googleapis.com/chart?cht=tx&chl=  $ \frac{n^2}{2E(S)} \text{ with } E(S) = \sum_{k=1}^{n-1}\left(\sum_{i=1}^{n-k}s_i\cdot s_{i+k}\right)^2$" style="border:none;">

where the sequence is of length n <img src="http://chart.googleapis.com/chart?cht=tx&chl= $S:=\left(s_1,\ldots,s_n\right)$" style="border:none;"> with <img src="http://chart.googleapis.com/chart?cht=tx&chl= $s_i=\pm 1$" style="border:none;"> . To obtain a pseudo-Boolean problem, we use the straightforward interpretation  <img src="http://chart.googleapis.com/chart?cht=tx&chl= $s_i=2x_i-1$" style="border:none;"> for all  <img src="http://chart.googleapis.com/chart?cht=tx&chl= $i \in [n]$" style="border:none;">. 

### F19-F21: The Ising Model
The classical Ising model \cite{Ising_Barahona1982} considers a set of spins placed on a regular lattice <img src="http://chart.googleapis.com/chart?cht=tx&chl= $G=([n],E)$" style="border:none;">, where each edge <img src="http://chart.googleapis.com/chart?cht=tx&chl= $(i,j) \in {E}$" style="border:none;"> is associated with an interaction strength <img src="http://chart.googleapis.com/chart?cht=tx&chl= $J_{ij}$" style="border:none;">. Given a configuration of <img src="http://chart.googleapis.com/chart?cht=tx&chl= $n$" style="border:none;"> spins, <img src="http://chart.googleapis.com/chart?cht=tx&chl= $S:=\left(s_1,\ldots,s_n\right)$" style="border:none;">, this problem poses a quadratic function, representing the system's energy and depending on its structure <img src="http://chart.googleapis.com/chart?cht=tx&chl= $J_{ij}$" style="border:none;">. Assuming zero external magnetic fields and using <img src="http://chart.googleapis.com/chart?cht=tx&chl= $s_i=2x_i-1$" style="border:none;"> we obtain the following pseudo-Boolean maximization problem:

<img src="http://chart.googleapis.com/chart?cht=tx&chl= $[ISING:]  \sum\limits_{\{i,j\} \in {E}} \left[x_{i}x_{j} - \left(1-x_{i} \right)\left(1-x_{j} \right) \right] $" style="border:none;">

F19 considers the one-dimensional ring, F20 considers the two-dimensional torus, and F21 considers the two-dimensional triangular.


### F22: Maximum Independent Vertex Set
### F23: N-Queens Problem