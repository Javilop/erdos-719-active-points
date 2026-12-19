# Persistence of active points in tetrahedron packings

[Paper](paper.pdf) · [LaTeX source](paper.tex) · [Integer certificates](data) · [Checked bounds](counts.txt)

For every family of $h$ triples on 27 points, with $m$ the maximum number of tetrahedra sharing no triple, we prove

$$h-3m\le\operatorname{ex}_3(27,K_4^{(3)}).$$

This extends the rank-three case of [Erdős Problem 719](https://www.erdosproblems.com/719) through order 27. The proof does not require the exact Turán number. We also obtain a lower bound of 180 on its increment from 26 to 27.

Theorem 2 is independent of the order. Under the two local covering conditions in Section 2, take a packing of $p$ triples in the link of one point, where no pair repeats. Remove every four-set through that point and every four-set containing a chosen triple. If another active point $x$ disappears, its original link packing number satisfies $58p_x+29\le57p$. In particular, deletion at a point of minimum link packing number preserves all other active points.

## Reproduce the arithmetic

Use Python 3.11 or later with only its standard library. The checker uses integers and exact fractions. It requires neither an optimizer nor a computer algebra package.

```sh
python3 -B -O ci/check.py > reproduced.txt
diff -u counts.txt reproduced.txt
python3 -B -O ci/transfers.py
python3 -B -O ci/identities.py
python3 -B -O ci/negative.py
```

- [check.py](ci/check.py) runs [clone.py](ci/clone.py) to verify the increment and checks all 14 incidence certificates. It checks signs and the allowed indices, recomputes all local minima and compares the integer totals with the published ones.
- [potential.py](ci/potential.py) derives the prices and verifies the packing lemma inequalities directly for all four-tuples in every potential table used by the certificates.
- [residual.py](ci/residual.py) constructs packing weights using integer arithmetic. [transfers.py](ci/transfers.py) checks the last inequalities with all eight combinations of possible degree drops and direct maximization over all nodes of every transfer function.
- [squares.py](ci/squares.py) enumerates 2,136 six-point classes, covers all $2^{20}$ labelled masks and evaluates the square contributions. Equation signs, overlap factors and conventions are given in [Section 5 of the previous article](https://github.com/Javilop/erdos-719-local-squares/blob/ae903cc0c1006bc786fc98ef393266d6b2e6dfc5/paper.pdf).
- [identities.py](ci/identities.py) checks the five designs, tests the counting identities on sample triple systems, expands the squares on examples and tests the complement-link counts.
- [negative.py](ci/negative.py) corrupts the increment certificate, packing tables and selected incidence certificates in 62 tests. Each case must fail at the expected check.

The [Actions workflow](.github/workflows/verify.yml) runs these checks and records the commit, the file digests and the numerical output. The proof combines the written arguments in the paper with exact finite computation. The examples and rejection tests are additional controls.

## Earlier results

- [The twenty-six-point theorem](https://github.com/Javilop/erdos-719-johnson-potential/blob/0a849427d29d18425df1b0ac68ebd485563cf8d2/paper.pdf) supplies the starting order, the increment at 26 points, the neighbourhood potential and the score tables adapted in Sections 8 and 9.
- [The twenty-four-point theorem](https://github.com/Javilop/erdos-719-rotational-design/blob/55c47fb2daec7b7f2e7dce58b46f50e9426c5649/paper.pdf) supplies the residual sampling estimate.
- [The twenty-one-point theorem](https://github.com/Javilop/erdos-719-local-squares/blob/ae903cc0c1006bc786fc98ef393266d6b2e6dfc5/paper.pdf) gives the general score identities.
- [Packing nine triples](https://github.com/Javilop/erdos-719-link-covers/blob/6929656f4423321bcf5b69bb7e81b2a28060f6a1/nine.pdf) and [deleting ten triples](https://github.com/Javilop/erdos-719-twenty-one/blob/dcefb839b33b163effcc9dcff3b4b9c95b03f050/paper.pdf) supply the covering estimates in the link argument.
- [Tight families of four-sets](https://github.com/Javilop/erdos-719-tight-families/blob/08dab950350e33a88115d428701059229bbee3c3/paper.pdf) supplies a covering estimate for packing number through 29, its equality statement through 23 and the point-link lemma.
- [The shadow theorem](https://github.com/Javilop/erdos-719-shadow-defects/blob/71f0b0d7997cb7d095626c3cf09d9dec83f31395/paper.pdf) excludes families with at most thirteen active points.

The cited papers have their own computational dependencies. The link argument builds on work by [C. Davis and contributors](https://github.com/1337isnot1337/solved-conjectures/blob/9a18b679ae4035ffba65a6470a998b47b4fe9e46/research/erdos-719-clique-decomposition/LINK-REDUCTION.md).

## Attribution and licensing

Javi Lopez used OpenAI Codex extensively in the research, proof development, coding, testing and writing. The paper, original exposition and data are [CC BY 4.0](LICENSE-DATA). The original verification code is [MIT](LICENSE). See the [source notes](THIRD-PARTY-NOTICES.md).
