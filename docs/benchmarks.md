<!-- fingerprint:2c5db5e5ad3ab0ffcd4ccc079c7174df -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-16 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.809353e-01 | 100.00% |
| PSO | 500 | 8.640211e-20 | 100.00% |
| GLUE | 500 | 8.854565e-02 | 99.91% |
| Sobol | 500 | 5.274986e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
