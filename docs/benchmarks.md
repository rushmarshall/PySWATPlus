<!-- fingerprint:0d013e566d1e81bc66b2a25e9aebcd59 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-18 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 3.471868e-01 | 99.97% |
| PSO | 500 | 6.519176e-19 | 100.00% |
| GLUE | 500 | 9.731860e-01 | 99.98% |
| Sobol | 500 | 3.061204e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
