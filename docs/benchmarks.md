<!-- fingerprint:18f8b76d1f93bbdf0e9e246faed2fa3b -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-24 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 8.212432e-02 | 100.00% |
| PSO | 500 | 6.588059e-16 | 100.00% |
| GLUE | 500 | 5.436391e-03 | 100.00% |
| Sobol | 500 | 9.544859e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
