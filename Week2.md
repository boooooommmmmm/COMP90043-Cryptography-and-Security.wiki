# Week2
<br/>
## Euclid's algorithm
Let a, b, q, r be integers with such that a = qb + r . Then gcd(a, b) = gcd(b, r ).<br />
gcd(33, 21)
33 = 1 * 21 + 12 gcd(21, 12)
21 = 1 * 12 + 9 gcd(12, 9)
12 = 1 * 9 + 3 gcd(9, 3)
9 = 3 * 3 + 0 gcd(3, 0)
Table: Determination of gcd(33, 21)<br />

## Modular Multiplicative Inverse
X 圈乘n y = 1;
then we say y is the **multiplicative inverse** of x. It is denoted by y = x^(-1) usually. <br />

## Determining multiplicative inverse
gcd[a, b] := ax + by:
gcd(a, n) = 1.

## Extend Euclid's algorithm
gcd(a, b) = at = x a + y b;<br />
If gcd(n, a) is 1; xn + ya = 1. -> ya = 1 mod n.