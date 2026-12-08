<!-- fingerprint:3d8e94eada9e0cf6e61e057a80150708 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-08 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 4.979520e-01 | 100.00% |
| PSO | 500 | 1.454947e-19 | 100.00% |
| GLUE | 500 | 9.627345e-01 | 99.99% |
| Sobol | 500 | 1.520579e-02 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
