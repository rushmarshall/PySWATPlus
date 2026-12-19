<!-- fingerprint:bc83d43deb0f9635a31bb70d01f0677b -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-19 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 2.724834e-02 | 99.93% |
| PSO | 500 | 8.122103e-19 | 100.00% |
| GLUE | 500 | 4.964135e-01 | 99.93% |
| Sobol | 500 | 8.323189e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
