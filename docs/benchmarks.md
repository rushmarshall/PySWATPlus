<!-- fingerprint:57e4722a82af64233030585a01e0b534 -->
# Calibration Algorithm Benchmarks

*Last updated: 2027-01-02 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.298097e-01 | 100.00% |
| PSO | 500 | 1.757210e-18 | 100.00% |
| GLUE | 500 | 6.193342e-01 | 99.99% |
| Sobol | 500 | 5.925135e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
