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

<hr >
<br/>

## Symmetric Encryption
* Main assumption: Sender and recipient share a common key 
* All classical encryption algorithms are private-key
* far most widely used

<br/>

### key words

**plaintext** - original message

**ciphertext** - coded message

**cipher** - algorithm for transforming plaintext to ciphertext

**key** -info used in cipher known only to sender/receiver

**encipher (encrypt)** - converting plaintext to ciphertext

**decipher (decrypt)** - recovering plaintext from ciphertext

**cryptography** - study of encryption principles/methods -> 密码学
 
**cryptanalysis (code breaking)** - study of principles/ methods of deciphering ciphertext without knowing key -> 密码分析 ->Objective to recover key, not just message ->cryptanalytic attack/cryptanalytic attack

**cryptology** - field of both cryptography and cryptanalysis
<br/>

### Two requirements for secure use of symmetric encryption

* a strong encryption algorithm

* a secret key is known only to sender/receiver

<br/>
<br/>

**cryptanalysis (code breaking)** - study of principles/ methods of deciphering ciphertext without knowing key -> 密码分析 ->Objective to recover key, not just message ->cryptanalytic attack/cryptanalytic attack
<br/>
<br/>

### Cryptanalytic Attacks

ciphertext only - only know algorithm & ciphertext, is statistical, know or can identify plaintext -> still need guess in sometimes

known plaintext - know/suspect plaintext & ciphertext

chosen plaintext - select plaintext and obtain ciphertext

chosen ciphertext

chosen text - select plaintext or ciphertext to en/decrypt

<br/>
<br/>

### unconditional security/conditional security -> 无条件安全，有条件安全

-> no matter how much computer power or time is available

-> given limited computing resources (eg time needed for calculations is greater than age of universe)

<br/>
<br/>
























