<!-- fingerprint:2658a1eca481c0b910e31d95db0775e2 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-26 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 2.686546e-01 | 100.00% |
| PSO | 500 | 1.817218e-21 | 100.00% |
| GLUE | 500 | 3.120576e-01 | 100.00% |
| Sobol | 500 | 2.204486e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
