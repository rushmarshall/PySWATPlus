<!-- fingerprint:a41d588f65f03462f317c398249194a8 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-22 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 5.464335e-01 | 98.97% |
| PSO | 500 | 3.040934e-22 | 100.00% |
| GLUE | 500 | 3.524390e+00 | 89.94% |
| Sobol | 500 | 4.181484e-02 | 99.63% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
