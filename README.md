# A 180,061-digit strobogrammatic prime

**Jason Shweiri** · 25 December 2026 · [Full decimal expansion](record.md) · [Search and proof](ALGORITHM.md) · [Verify the prime](#verify-the-prime)

This prime has **180,061 digits**, only **21** of them nonzero. Rotate it by 180° and it stays the same. It also reads the same backwards and in a mirror.

```math
P = 10^{180060} + 81100181881118818100118 \cdot 10^{90019} + 1
```

Written out, $P$ is a `1`, then 90,018 zeros, the block `81100181881118818100118`, 90,018 more zeros and a final `1`. Every digit is `0`, `1` or `8`, and the number is a palindrome. That makes it **strobogrammatic**, **tetradic** and **dihedral**.

It exceeds [Darren Bedwell’s 180,055-digit record](http://www.worldofnumbers.com/palprim2.htm) by **6 digits**:

```math
B = 10^{180054} + 8 \cdot \frac{10^{58567}-1}{9} \cdot 10^{60744} + 1
```

*World!Of Numbers* recorded Bedwell’s prime on 8 September 2007 as tetradic, dihedral and strobogrammatic. It remained the largest known strobogrammatic prime until this one. This counts the usual upside-down digits `0`, `1`, `6`, `8` and `9`. Some larger primes read the same upside down only on a calculator display, where `2` and `5` also keep their shape.

## Verify the prime

Download and extract the [source ZIP](strobogrammatic%20prime%20search%20source.zip). Either command below proves the prime on its own. Run it from the extracted folder.

With Python 3 and gmpy2 (`pip install gmpy2`):

```bash
python3 prove_strobo.py 180060 90019 81100181881118818100118
```

With PARI/GP (`brew install pari` on macOS):

```bash
echo 'strobo_proof(180060, 90019, "81100181881118818100118")' | gp -q prove_strobo.gp
```

Each prover builds the full decimal string and checks the symmetry digit by digit. It then runs a BPSW test and finishes with an N−1 primality proof. Expect `RESULT: PROVEN PRIME, reads the same upside down, backwards and in a mirror` from Python and `PARI RESULT: PROVEN PRIME, same upside down` from PARI/GP. Both report witness base 3 for $q=2$ and $q=5$.

Each proof runs for hours on one core. On an Apple M3 Max that was still running the search, PARI/GP took 5.6 hours and Python took 8.3 hours. The ZIP’s `proofs` folder holds the transcripts from that run.

To check that [record.md](record.md) holds the same number, hash its digits:

```bash
tr -d '\n' < record.md | shasum -a 256
```

Expect `ea26e4437d039ce54e3a16db6ab3c5a598c7bac0eddbec377317823fe9f9eb80`, the hash in the Python transcript.

---

[Related project · A 10,127-digit strobogrammatic emirp](https://github.com/JShweiri/strobogrammatic-emirp) · [A 495,044-digit reversible semiprime](https://github.com/JShweiri/emirpimes)
