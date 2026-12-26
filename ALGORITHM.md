# How the strobogrammatic prime search works

A **strobogrammatic prime** is a prime that looks the same after a 180° turn. This search looked for one longer than the 180,055-digit record that also reads the same backwards and in a mirror.

The program builds the symmetry into every candidate. It then rejects candidates as cheaply as it can: first by small divisors, then by a Fermat test on the CPU and the GPU. Only a candidate that survives both reaches the primality proof.

## 1. Build the candidates

1. Choose the length: **180,061 digits**, six more than the record. Longer numbers take longer to test and are slightly less likely to be prime, so the search stays just above the record.
2. Put a `1` at each end and fill the space between them with zeros.
3. Center a 23-digit block on the middle digit. Choose the block’s middle digit and the 11 digits to its left from `0`, `1` and `8`, and mirror them onto the right.
4. Call the result $N$.

**Why only `0`, `1` and `8`?** A half-turn reverses the order of the digits and turns each digit upside down. `0`, `1` and `8` look the same upside down, so a palindrome made from them survives the turn. They also look the same in a mirror, so every candidate is tetradic and dihedral too, like the record it chases. Allowing `6` and `9` would add candidates. But a number that uses them reads differently backwards (`619` becomes `916`), so it would lose the other two symmetries.

With $F=10^{90019}$ and the block’s value $c$, every candidate has the form

```math
N = 10^{180060} + c \cdot 10^{90019} + 1 = 10^{22}F^2 + cF + 1.
```

Twelve free digits give $3^{12}=531{,}441$ blocks. The all-zero block gives $10^{180060}+1$, which is composite, so **531,440** candidates remain.

### Why leave so many zeros?

The zeros make $N$ **sparse**, which pays off twice.

- **Fast arithmetic.** In base $B=10^6$, $N=B^{30010}+C_wB^{15003}+1$, where $C_w=10c$ fills only four digits of base $B$. Reducing a product modulo $N$ then takes a few vector additions instead of another large multiplication.
- **A cheap proof.** Subtracting 1 gives $N-1=10^{90019}(10^{90041}+c)$. The factor $F=10^{90019}=2^{90019}5^{90019}$ is completely factored, and it is nearly as large as $\sqrt N$. Section 4 turns it into a proof.

## 2. Sieve the candidates

For each prime $p$ up to $10^{11}$, discard every candidate that $p$ divides. The program does this without building any 180,061-digit numbers.

### Meet in the middle

The middle digit $d_0$ contributes $d_0\cdot10^{90030}$ to $N$. Each mirrored pair $d_s$ contributes $d_s(10^{90030-s}+10^{90030+s})$. Split the 12 slots into two groups of six, and let $A$ and $B$ be the groups’ contributions modulo $p$. With $R=(10^{180060}+1)\bmod p$, a candidate is divisible by $p$ exactly when

```math
(R+A)\bmod p=(-B)\bmod p.
```

For each sieve prime, the program does the following.

1. Compute the twelve slot weights modulo $p$. A digit 90,000 places from the end now contributes a small remainder.
2. Build two lists of $3^6=729$ remainders each.
3. Store one list in a hash table and probe it with the other. Compare the full remainders to rule out hash collisions, then mark the matching candidates as composite.

The arithmetic stays in Montgomery form with 128-bit products, so primes up to $10^{11}$ need no division. The divisibility condition is linear and homogeneous, so the Montgomery factor cancels. [primesieve](https://github.com/kimwalisch/primesieve) supplies the primes. The whole sieve took **18 minutes** on 16 cores.

| Sieve limit | Candidates left |
| --- | ---: |
| none | 531,440 |
| $10^3$ | 108,891 |
| $10^5$ | 65,309 |
| $10^7$ | 46,699 |
| $10^9$ | 36,131 |
| $10^{11}$ | **29,488** |

### The odds

A number near $N$ with no prime factor below $10^{11}$ is prime with probability about

```math
\frac{e^{\gamma}\ln 10^{11}}{\ln N}\approx\frac{1}{9{,}191},
```

where $\gamma$ is the Euler–Mascheroni constant. The 29,488 survivors were therefore expected to hold about 3.2 primes, with a 96% chance of at least one. The prime turned up after **16,444** tests. A wait at least that long happens about 17% of the time.

## 3. Screen with a Fermat test

For each candidate, compute $3^{N-1}\bmod N$. Fermat’s little theorem says every prime gives 1. Almost every composite gives something else. Two programs share the list.

- **CPU tester (`strobo_prp`).** Squares numbers in base $10^6$ with a double-precision fast Fourier transform (FFT) of 65,536 points from Apple’s vDSP library. Every squaring records its worst rounding error. A test whose error exceeds 0.30 is reported as an error, never as composite. The worst error in the whole run was 0.095. Sixteen candidates run at once, one per core.
- **GPU tester (`strobo_gpu`, Metal).** Computes each squaring **exactly** with number-theoretic transforms modulo two 31-bit primes, $15\cdot2^{27}+1$ and $27\cdot2^{26}+1$, and combines them with the Chinese remainder theorem. Montgomery multiplication avoids division. All carries stay in 32-bit integers, because 64-bit integer arithmetic was about 7× slower on Apple GPUs. Each batch tests 64 candidates together.
- **Shared queue.** Both testers shuffle the list the same way. The CPU takes candidates from the front and the GPU from the back. Each skips what the other has logged, so no candidate is tested twice.

### Where the speedups come from

| Technique | What it saves |
| --- | --- |
| Sparse modulus | Reducing modulo $N$ costs a few vector additions instead of two more full products. |
| Loose carries (CPU) | Carries move in independent passes, so no serial carry chain holds up the vector code. |
| Exact transforms (GPU) | Integer transforms have no round-off, so the GPU needs no error checks. |
| Folded multiplication (GPU) | The multiplication by 3 for each set exponent bit is merged into the next squaring’s input. |
| Batching (GPU) | One pass of each kernel advances 64 tests. |
| Shared queue | Each device works at its own pace. After an interruption, both skip the candidates already logged. |

On an Apple M3 Max, the CPU tester completed 45–65 tests an hour and the GPU tester 205–235. The search ran for 60 hours.

## 4. Turn the zeros into a primality proof

Subtracting 1 from $N$ leaves 90,019 trailing zeros, so

```math
F=10^{90019}=2^{90019}5^{90019}\quad\text{divides}\quad N-1.
```

That gives a large, completely factored part of $N-1$ for free. The proof never needs to factor the rest.

**First, restrict the possible factors.** [Pocklington’s theorem](https://t5k.org/prove/prove3_1.html) uses small integers called *witnesses* to show that every prime divisor of $N$ is 1 modulo $F$. In decimal, each such divisor ends in 90,018 zeros followed by a `1`.

**Then, rule out a composite factorization.** Both factors of any split would have to end that way. When you multiply them out, the leading `1` and the middle block of $N$ fix the product and the sum of the two remaining parts. For this block, no such parts exist.

<details>
<summary><strong>The exact proof</strong></summary>

### Write the prime in base F

Let $H=10^{22}$ and $c=81100181881118818100118$. Then

```math
N=HF^2+cF+1,\qquad c<F,\qquad H+1<F.
```

### Check the witnesses

For each $q$ in $\{2,5\}$, find a base $a$ with

```math
a^{N-1}\equiv1\pmod N,\qquad
\gcd\!\left(a^{(N-1)/q}-1,N\right)=1.
```

For a prime $p$ dividing $N$, the order of $a$ modulo $p$ divides $N-1$ but not $(N-1)/q$. So it contains the full power of $q$ in $N-1$. The order also divides $p-1$. Applying this argument for both 2 and 5 gives $F\mid p-1$.

**One large exponentiation covers both.** Compute $x=a^{(N-1)/10}\bmod N$ once and check $x^{10}\equiv1\pmod N$. Then use $\gcd(x^5-1,N)=1$ for the 2 witness and $\gcd(x^2-1,N)=1$ for the 5 witness. Base $a=3$ satisfies both.

### Use the middle block

Every prime divisor of $N$ is 1 modulo $F$, so every divisor is too. A composite $N$ would therefore factor as

```math
N=(uF+1)(vF+1),\qquad u,v\ge1.
```

Expanding gives $uvF+u+v=HF+c$. Since $c<F$, we get $uv\le H$. Also $(u-1)(v-1)\ge0$, so

```math
u+v\le uv+1\le H+1<F.
```

There is no carry into the next block, so $uv=H$ and $u+v=c$. But $c\approx8.1\cdot10^{22}$ is larger than $H+1$, so no such $u$ and $v$ exist, and $N$ is prime. Equivalently, $c^2-4H$ would have to equal $(u-v)^2$, and it is not a perfect square. This is Brillhart, Lehmer and Selfridge’s 1975 test (Theorem 5) in this setting.

</details>

### Two independent provers

A Python program using gmpy2 and a PARI/GP script each did the whole job on their own. Each rebuilt the digits and checked the symmetries, ran a BPSW test, and then ran the proof above.

| Prover | BPSW | Proof | Time |
| --- | --- | --- | ---: |
| Python + gmpy2 | passed | proven, base 3 for $q=2$ and $q=5$ | 8.3 h |
| PARI/GP | passed | proven, base 3 for $q=2$ and $q=5$ | 5.6 h |

Both ran at the same time on the same machine while the CPU tester kept working. The search accepts a prime only when both report it proven.

## 5. Check the search itself

A long run without a prime can mean bad luck or a bug. After about 7,200 tests with no prime, every stage was audited while the search kept running.

- **Sieve.** An independent NumPy sieve reproduced the 46,699 survivors below $10^7$ exactly. Above $10^7$, an instrumented copy of the sieve logged all 241,606 factors it found. Each one divides its full 180,061-digit number, and removing them reproduces the final list exactly.
- **Testers on a small family.** On 4,000 candidates of the 3,001-digit version, GMP found 21 probable primes, where about 19 were expected. The CPU tester found all 21, and the GPU tester agreed on every candidate it ran.
- **Testers at full size.** Each tester’s complete 180,061-digit result matched GMP’s, on a candidate the other tester had already tested. A full GPU batch of 64 matched GMP for its first 2,000 steps.
- **Algebraic factors.** Only 13 blocks give numbers with an obvious algebraic factorization. For example, two `1`s placed symmetrically make $N$ a product of two numbers of the form $10^k+1$. The sieve had already removed all 13.

The audit found one real defect before the prime appeared. PARI/GP’s default 8 MB stack was too small for the number’s digits, so the script now raises the limit. Without that fix, the PARI/GP proof would have crashed.

## Run the search yourself

On an Apple silicon Mac, build the programs with `bash build.sh`. Then sieve the candidates and start both testers. Each driver proves the first probable prime its tester finds, and the search stops once both proofs succeed.

```bash
mkdir run
./strobo_sieve 180060 12 1e11 run/cands_1e11.txt 16
caffeinate -is ./search.sh "$PWD/run" 180060 90019 cands_1e11.txt cpu 16 &
caffeinate -is ./search.sh "$PWD/run" 180060 90019 cands_1e11.txt gpu 64 &
python3 watch.py run
```

`watch.py` redraws the progress, the odds and the latest results every 30 seconds. Press Ctrl-C to close it; the search keeps running. `./stop.sh run` stops both testers and their drivers.
