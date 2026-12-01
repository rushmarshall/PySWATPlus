<!-- fingerprint:eb431afc2b982acc5315155018865cc1 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-01 09:53 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.904812e-02 | 100.00% |
| PSO | 500 | 1.636787e-19 | 99.99% |
| GLUE | 500 | 6.752906e-01 | 100.00% |
| Sobol | 500 | 8.254160e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
