<!-- fingerprint:a5e547ea2cdd60d1b161fbf180181cce -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-27 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 8.351897e-02 | 100.00% |
| PSO | 500 | 6.948311e-19 | 100.00% |
| GLUE | 500 | 1.160843e+00 | 100.00% |
| Sobol | 500 | 6.872178e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
