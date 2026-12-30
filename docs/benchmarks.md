<!-- fingerprint:6620c9b19d4ee58f8d74be3e36ecee73 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-30 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 6.976177e-01 | 100.00% |
| PSO | 500 | 5.816203e-22 | 100.00% |
| GLUE | 500 | 2.163713e+00 | 99.90% |
| Sobol | 500 | 6.737223e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
