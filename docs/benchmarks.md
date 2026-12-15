<!-- fingerprint:81774cedc1f25e52c5b79e72b5679896 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-15 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 4.235341e-02 | 100.00% |
| PSO | 500 | 5.678486e-21 | 100.00% |
| GLUE | 500 | 1.184323e-01 | 100.00% |
| Sobol | 500 | 3.037363e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
