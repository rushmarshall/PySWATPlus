<!-- fingerprint:d2cb4a3ad83c26c587795ed26cdbce15 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-11-30 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 5.305647e-01 | 99.97% |
| PSO | 500 | 6.591688e-25 | 100.00% |
| GLUE | 500 | 3.513804e-01 | 99.94% |
| Sobol | 500 | 4.182268e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
