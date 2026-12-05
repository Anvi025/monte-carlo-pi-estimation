# monte-carlo-pi-estimation
Monte Carlo estimation of π in C, exploring geometric probability, numerical approximation, statistical error and convergence analysis.

This project implements the Monte Carlo method in C to estimate the mathematical constant π using random sampling and geometric probability.

The objective is to explore the relationship between probability, numerical approximation and computational accuracy, while investigating how sample size influences the convergence of the estimated value of π.

Mathematical Background

Consider a unit circle of radius 1 inscribed within a square of side length 2.

Area of the circle = π

Area of the square = 4

For a uniformly distributed random point (x, y) within the square, the probability that the point lies inside the circle is:

P = π / 4

A point lies inside or on the unit circle if:

x² + y² ≤ 1

By generating N random points and counting the number of points M that fall inside the circle, π can be approximated as:

π ≈ 4M / N

According to the Law of Large Numbers, the estimated value converges to π as the number of random samples increases, under ideal independent uniform sampling.
