<!-- fingerprint:9fa6bbbf9cb5dcf480cea1933da68a1d -->
# Calibration Algorithm Benchmarks

*Last updated: 2027-01-01 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 2.557539e-02 | 100.00% |
| PSO | 500 | 2.692246e-23 | 100.00% |
| GLUE | 500 | 1.510212e-01 | 99.97% |
| Sobol | 500 | 7.258153e-05 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
