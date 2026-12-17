<!-- fingerprint:263bd99462e9009cb583bcaadf588366 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-17 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 9.621606e-01 | 100.00% |
| PSO | 500 | 3.394639e-20 | 100.00% |
| GLUE | 500 | 1.329622e+00 | 100.00% |
| Sobol | 500 | 4.251240e-02 | 99.63% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
