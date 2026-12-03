<!-- fingerprint:6179c8e4c6d1ccab2fda9efecb5df04d -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-03 09:53 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 6.330622e-02 | 100.00% |
| PSO | 500 | 3.828118e-24 | 100.00% |
| GLUE | 500 | 2.935014e-02 | 100.00% |
| Sobol | 500 | 4.792482e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
