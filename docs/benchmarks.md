<!-- fingerprint:90a121e1cd204f19acb0653932633d3a -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-23 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 6.165497e-01 | 100.00% |
| PSO | 500 | 8.609238e-19 | 100.00% |
| GLUE | 500 | 5.723327e-01 | 100.00% |
| Sobol | 500 | 6.164720e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
