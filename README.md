# A 180,061-digit strobogrammatic prime

**Jason Shweiri** · 25 December 2026 · [Full decimal expansion](record.md) · [Search and proof](ALGORITHM.md) · [Verify the prime](#verify-the-prime)

This prime has **180,061 digits**, only **21** of them nonzero. It reads the same backwards, upside down and in a mirror.

```math
P = 10^{180060} + 81100181881118818100118 \cdot 10^{90019} + 1
```

Written out, $P$ is a `1`, then 90,018 zeros, the block `81100181881118818100118`, another 90,018 zeros and a final `1`. The middle block is itself a palindrome.

## Three kinds of symmetry

With `1` drawn as a straight stroke and `0` and `8` drawn symmetrically, the same number belongs to all three classes.

- **[Strobogrammatic prime](https://t5k.org/glossary/page.php?sort=Strobogrammatic).** A 180° turn leaves $P$ unchanged. The traditional decimal convention fixes `0`, `1` and `8` and exchanges `6` and `9`.
- **[Tetradic prime](https://mathworld.wolfram.com/TetradicNumber.html).** Because $P$ is a palindrome using only `0`, `1` and `8`, it also stays the same when reflected across either the horizontal or vertical axis.
- **[Dihedral prime](https://mathworld.wolfram.com/DihedralPrime.html).** The original, its half-turn, its mirror image and the half-turn of its mirror image must all be prime. Here all four views give the same prime, $P$.

## Record comparison

As of **25 December 2026**, $P$ appears to be the largest known proven tetradic prime, dihedral prime and strobogrammatic prime under the conventions above. It surpasses [Darren Bedwell’s previous 180,055-digit record](https://t5k.org/primes/page.php?id=89907) by **six digits**.

```math
B = 10^{180054} + 8 \cdot \frac{10^{58567}-1}{9} \cdot 10^{60744} + 1
```

[MathWorld’s record table](https://mathworld.wolfram.com/IntegerSequencePrimes.html) lists $B$ under tetradic primes. [World!Of Numbers](https://www.worldofnumbers.com/palprim2.htm) identifies all three symmetries. The November 2026 *Guidebook of Prime Numbers* also gives $B$ as the apparent non-repunit record for [dihedral primes](https://rxiv.org/pdf/2611.0055v1.pdf#page=35) and [strobogrammatic primes](https://rxiv.org/pdf/2611.0055v1.pdf#page=69).

The strobogrammatic comparison depends on how the digits are drawn. On some calculators, `2` and `5` also survive a half-turn. That broader convention admits [larger examples](https://t5k.org/top20/page.php?id=53). The comparison counts proven primes and excludes [repunit candidates](https://t5k.org/top20/page.php?id=57) known only to be probable primes.

## Verify the prime

The [proof in Section 4](ALGORITHM.md#4-turn-the-zeros-into-a-primality-proof) uses base 3 to show that every prime divisor of $P$ must be congruent to 1 modulo $10^{90019}$. The middle block then rules out a product of two such factors.

To check the [decimal expansion](record.md), run this command from the repository folder.

```bash
tr -d '\r\n' < record.md | shasum -a 256
```

The SHA-256 digest of the digits is

```text
ea26e4437d039ce54e3a16db6ab3c5a598c7bac0eddbec377317823fe9f9eb80
```

The digest checks the file. The calculation below checks primality independently of the file.

<details>
<summary><strong>Optional Python check of the primality proof</strong></summary>

Install gmpy2 with `python3 -m pip install gmpy2` and paste this block into Python 3. The modular exponentiation can take several hours.

```python
from gmpy2 import gcd, mpz, powmod

F = mpz(10)**90019
H = 10**22
c = 81100181881118818100118
P = H*F**2 + c*F + 1

if not (0 < H and H + 1 < c < F):
    raise ValueError("The coefficient bound failed")

x = powmod(3, (P - 1) // 10, P)
if powmod(x, 10, P) != 1:
    raise ValueError("The Fermat congruence failed")

for q in (2, 5):
    if gcd(powmod(x, 10 // q, P) - 1, P) != 1:
        raise ValueError(f"The order test failed for q={q}")

print("Proved P prime.")
```

This check implements the final proof directly. It skips the search and the preliminary probable-prime test.

</details>

---

[Related project · A 10,127-digit strobogrammatic emirp](https://github.com/JShweiri/strobogrammatic-emirp) · [A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
