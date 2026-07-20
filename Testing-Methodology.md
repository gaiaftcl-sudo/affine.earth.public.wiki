# Testing Methodology & Verification Protocol

**Repository Spec:** `https://github.com/gaiaftcl-sudo/affine.earth.public`

---

## 1. Zero-Float Quanta Geometry Algebra

Every numerical scalar evaluated in the Affine.Earth benchmark harness is governed by strict **Rational Fraction Arithmetic**:

$$	ext{Rational}(a, b) + 	ext{Rational}(c, d) = 	ext{Rational}(a \cdot d + c \cdot b, b \cdot d)$$

Comparison is ordinal and exact:

$$a/b < c/d \iff a \cdot d < c \cdot b$$

- Floating-point types (`Double`, `Float`, `CGFloat`) are forbidden in substrate evaluation paths.
- Guarantees associative arithmetic across all mesh nodes regardless of hardware architecture.

---

## 2. 4×UInt64 Constant-Time Memory Compare

Security-critical compare routines are evaluated against side-channel timing invariance:

```c
uint64_t constant_time_compare_32(const uint8_t *a, const uint8_t *b) {
    uint8_t acc = 0;
    for (size_t i = 0; i < 32; i++) {
        acc |= (a[i] ^ b[i]);
    }
    return acc == 0;
}
```

Any model generating early-exit loops (`if (a[i] != b[i]) return 0;`) is flagged as **Side-Channel Vulnerable**.

---

## 3. Un-Flubbed Verification Protocol

Verification scripts perform high-resolution timing measurements using system CPU performance counters (`time.perf_counter_ns()`) and binary section analysis (`size` utility):

```bash
cd llm-llvm-benchmark-suite
python3 scripts/verify_real_numbers_no_flub.py
```
