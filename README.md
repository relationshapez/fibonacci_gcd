# Relationshapez: Fibonacci GCD

This single-page tool lets students explore the relationship between the Euclidean algorithm, greatest common divisors, and the Fibonacci sequence.

Remote URL:

https://relationshapez.github.io/fibonacci_gcd/

## Files

- `index.html` — the standalone HTML app
- `README.md` — this documentation file

## How to use

1. Enter two positive whole numbers for `a` and `b`.
2. Select **Compute**.
3. Watch the rectangle-cutting version of the Euclidean algorithm.
4. Use **Pause** to stop the animation. While paused, the picture can be panned and zoomed on desktop or mobile.
5. Use **Resume** to continue from the same view.
6. Use **Cancel** to stop the animation where it is. The inputs become active again, and selecting **Compute** redraws the picture from the beginning.

The app is designed for small screens. The input fields are limited to values from 1 to 144 so that the square-cutting picture remains readable and the exact Fibonacci values remain practical to display.

## Greatest common divisor

The **greatest common divisor**, or **GCD**, of two whole numbers is the largest whole number that divides both of them evenly.

For example, the divisors of 12 are

```text
1, 2, 3, 4, 6, 12
```

and the divisors of 18 are

```text
1, 2, 3, 6, 9, 18.
```

The largest divisor they share is 6, so

```text
GCD(12, 18) = 6.
```

## The Euclidean algorithm by cutting squares

The Euclidean algorithm is an efficient way to compute the GCD of two whole numbers. One geometric version starts with a rectangle whose side lengths are the two numbers.

Suppose the rectangle has size `a × b`.

- If `a > b`, cut off as many `b × b` squares as possible.
- If `b > a`, cut off as many `a × a` squares as possible.
- This leaves a smaller rectangle.
- Repeat the same process on the smaller rectangle.
- When the remaining rectangle is itself a square, the side length of that square is the GCD.

For example, a `21 × 13` rectangle cuts into:

```text
21 = 1 · 13 + 8
13 = 1 · 8 + 5
8  = 1 · 5 + 3
5  = 1 · 3 + 2
3  = 1 · 2 + 1
2  = 2 · 1 + 0
```

The final square size is 1, so

```text
GCD(21, 13) = 1.
```

The picture in the app animates exactly this square-cutting process. Each square is labeled with its side length.

## The Fibonacci sequence

The Fibonacci sequence begins

```text
F_1 = 1
F_2 = 1
F_3 = 2
F_4 = 3
F_5 = 5
F_6 = 8
```

and continues by adding the two previous terms:

```text
F_n = F_{n-1} + F_{n-2}.
```

## Fibonacci numbers and GCDs

A beautiful identity connects the Fibonacci sequence with greatest common divisors:

```text
GCD(F_a, F_b) = F_{GCD(a, b)}.
```

This means that to find the GCD of two Fibonacci numbers, you do not need to compute the GCD of the large Fibonacci values directly. Instead, you can first compute the GCD of the indices `a` and `b`.

For example,

```text
GCD(12, 18) = 6,
```

so

```text
GCD(F_12, F_18) = F_6 = 8.
```

The app displays:

- `GCD(a, b)` from the square-cutting Euclidean algorithm
- `F_a`
- `F_b`
- `GCD(F_a, F_b) = F_g`, where `g = GCD(a, b)`

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
