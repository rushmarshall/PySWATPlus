<!-- fingerprint:5fef4378e42116b42b248a25ae3e510d -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-12 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.233009e-01 | 99.68% |
| PSO | 500 | 1.202784e-22 | 100.00% |
| GLUE | 500 | 9.102605e-02 | 99.94% |
| Sobol | 500 | 4.708606e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
