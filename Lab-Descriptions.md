# Lab Descriptions

This page contains brief lists of topics for each Foundations of Applied Mathematics lab, organized by lab manual.

### [Python Essentials](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/PythonEssentials.pdf)
- **Introduction to Python**: Writing a Python file and using the Python interpreter; syntax for variables, functions, data types, control flow, and comprehensions.
- **The Standard Library**: Built-in functions, namespaces, `import` syntax, and a few standard library modules.
- **Object-oriented Programming**: Python classes, including attributes, methods, and inheritance.
- **Introduction to NumPy**: _n_-dimensional `numpy` arrays, data access, array broadcasting, and universal functions.
- **Introduction to Matplotlib**: Creating line plots, histograms, scatter plots, heat maps, and contour maps with `matplotlib`; basic plot customization, including subplots, using the object-oriented `matplotlib` API.
- **Exceptions and File I/O**: Syntax for raising and handling exceptions, reading from and writing to files, and string formatting.
- **Unit Testing**: Introduction to the PyTest framework, including coverage tests; outline of the philosophy of test-driven development.
- **Profiling**: Why fast algorithms matter; the `%prun` profiler; common ways to speed up Python code, including `numba`.
- **Introduction to SymPy**: Using symbolic variables and expressions to solve equations, do linear algebra, and perform calculus.
- **Data Visualization**: Best practices for visualizing data, including tips for line plots, bar charts, histograms, scatter plots, and heat maps.

### [Volume 1](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/Volume1.pdf)
- **Linear Transformations**: Matrix representations of linear and affine transformations; the computational cost of applying linear transformations via matrix multiplication.
- **Linear Systems**: Gaussian elimination, the LU decomposition, and an introduction to `scipy.linalg` and `scipy.sparse`.
- **The QR Decomposition**: QR via modified Gram-Schmidt and Householder reflections; using the QR decomposition to solve systems and compute determinants.
- **Least Squares and Computing Eigenvalues**: Solving the normal equations via QR; using least squares to fit a lines, polynomials, circles, and ellipses; computing eigenvalues via the power method and the QR algorithm.
- **Image Segmentation**: Representing graphs with adjacency matrices; the Laplacian matrix and algebraic connectivity; working with images in Python; a graph-based image segmentation algorithm.
- **The SVD and Image Compression**: Computing the compact SVD (given an eigenvalue solver); using the truncated SVD for image compression.
- **Facial Recognition**: Representing a database of images as a single matrix; using the SVD to efficiently match images to the database.
- **Differentiation**: Comparison of symbolic differentiation (`sympy`), numerical differentiation (difference quotients), and differentiation packages (`autograd`).
- **Newton's Method**: Implementation of Newton's method in _n_ dimensions, including backtracking; basins of attraction.
- **Conditioning and Stability**: Matrix condition numbers; conditioning of root finding and eigenvalue solvers; stability of least squares; catastrophic cancellation.
- **Monte Carlo Integration**: Integration in _n_ dimensions with Monte Carlo sampling; convergence estimates using the Gaussian distribution as an example.
- **Importance Sampling**: Adjustments to Monte Carlo integration for small-volume or long-tail integrals.
- **Visualizing Complex-valued Functions**: Working with complex numbers in Python; counting zeros and poles of complex-valued functions.
- **The PageRank Algorithm**: The PageRank model; solving for PageRanks with various methods, including `networkx`; applications to NCAA basketball team rankings and Hollywood popularity rankings.
- **The Drazin Inverse**: Computing the Drazin inverse; applications to effective resistance and link prediction.
- **Iterative Solvers**: The Jacobi, Gauss-Seidel, and SOR methods for solving linear systems; application to Laplace's equation in 2 dimensions.
- **The Arnoldi Iteration**: Implementing the Arnoldi iteration; using Arnoldi to compute eigenvalues of arbitrary linear tranformations; Ritz values and convergence.
- **GMRES**: Implementing GMRES with restarts; convergence properties of GMRES.

### [Volume 2](https://github.com/Foundations-of-Applied-Mathematics/Labs/raw/master/docs/Volume2.pdf)
- **Linked Lists**: Implementation of a `LinkedList` class with `append()`, `remove()` and `insert`() methods; stacks, queues, and deques.
- **Binary Search Trees**: Recursion; implementation of a `BST` class with `insert()` and `remove()` methods; AVL trees.
- **Nearest Neighbor Search**: The nearest neighbor problem; using _k_-D trees to solve the nearest neighbor problem efficiently; constructing a _k_-nearest-neighbors classifier.
- **Breadth-first Search**: Adjacency dictionaries; breadth-first search for finding shortest paths; introduction to `networkx`; application to the "Six degrees of Kevin Bacon" problem.
- **Markov Chains**: Transition matrices and simulating transitions; steady state distributions; application to random sentence generation.
- **The Discrete Fourier Transform**: Working with sound clips in Python; generating tones and chords; implementation of the fast discrete Fourier transform.
- **Convolution and Filtering**: Efficient circular and linear convolution via the FFT; using the DFT to identify and filter unwanted signal frequencies in sounds and images.
- **Introduction to Wavelets**: Haar wavelets; the discrete wavelet transform in one and two dimensions; applications to image cleaning and data compression.
- **Polynomial Interpolation**: Lagrange, Barycentric Lagrange, and Chebyshev interpolation; application to air quality data.
- **Gaussian Quadrature**: Integration with Gauss-Legendre and Gauss-Chebyshev quadrature, in one and two dimensions.
- **One-dimensional Optimization**: Golden section search; Newton's method for optimization in 1 dimension; the secant method.
- **Newton and Quasi-Newton Methods**: Newton's method of optimization in _n_ dimensions; BFGS; the Gauss-Newton method.
- **Gradient Descent Methods**: The method of steepest descent; the conjugate gradient method; application to linear and logistic regression, including a binary logistic regression classifier.
- **CVXOPT**: Linear and quadratic programming using `cvxopt`, including l1 and l2 norm minimzation, transportation models, and allocation models.
- **Interior Point 1: Linear Programs**: An interior point solver for linear programs with equality constraints; application to least absolute deviations.
- **Interior Point 2: Quadratic Programs**: An interior point solver for linear programs with inequality constraints; applications to elastic membrane theory and Markowitz portfolio optimization.
- **Dynamic Programming**: The marriage problem; cake eating problems.
- **Policy Function Iteration**: Value iteration and policy iteration to solve a deterministic Markov decision process.