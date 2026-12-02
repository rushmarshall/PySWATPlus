<!-- fingerprint:e65592f1faf427d64455fd22ccf41664 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-02 09:53 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 6.353134e-01 | 99.97% |
| PSO | 500 | 2.296466e-20 | 100.00% |
| GLUE | 500 | 6.092126e-01 | 99.98% |
| Sobol | 500 | 5.363574e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
