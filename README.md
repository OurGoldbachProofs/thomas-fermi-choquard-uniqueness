# Thomas–Fermi–Choquard ground states · 全参数基态唯一性

**论文 · Preprint** [Universal Uniqueness of Ground States for the Thomas–Fermi–Choquard Equation (PDF)](paper/Universal-Uniqueness-TFC-Ground-States.pdf)

Jianing Chen et al. · Zenodo v1 · 2026-12-20 · [DOI 10.5281/zenodo.25443830](https://doi.org/10.5281/zenodo.25443830) · [BibTeX](paper/chen2026tfc.bib)

The authors cite [this Lean proof revision](https://github.com/OurGoldbachProofs/thomas-fermi-choquard-uniqueness/tree/428111cc29a5d096be5b74577acd60c6c0c2351c). The PDF is reproduced unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 论文原版仅提供 PDF。引用此版请用上方 DOI，其他版本见 [Zenodo 全版本记录](https://doi.org/10.5281/zenodo.25443829)。

For the original Thomas–Fermi–Choquard model of [Greco, Huang, Liu and Moroz, §6.1](https://doi.org/10.1112/jlms.70115), two nonnegative global ground states at the same admissible parameters agree almost everywhere after a translation. The [formal theorem](lean/Conjectures/Tfc/UniversalUniqueness.lean#L9-L35) is `Conjectures.Tfc.UniversalUniqueness`. The final proof was submitted by **zhilizeng6648** and builds on the [community contributions](CREDITS.md).

对原模型固定一组允许参数，任意两个非负全局基态只差一个平移，等式在几乎处处意义下成立。具体范围为

$$
N\in\mathbb N,\quad N>0,\quad 0<\alpha<N,\quad p>1+\frac{\alpha}{N},\quad q>\frac{2Np}{N+\alpha}.
$$

[GHLM Theorem 1.2](https://arxiv.org/abs/2406.18472) supplies existence separately. The formal statement here proves **at most one translation class**. Together these give exactly one class. Existence is not an explicit premise of the Lean uniqueness proof. 平移类的存在性另见原论文。结论限于基态，未覆盖全部驻解，也未断言动力学稳定性。

## What counts as a ground state · 基态定义

Let $D(u)=\int (I_\alpha * |u|^p)|u|^p$ with the Riesz normalization in the source. Write

$$
C(u)=\frac12\int |u|^2+\frac1q\int |u|^q,\qquad
E(u)=C(u)-\frac{D(u)}{2p},\qquad P(u)=N C(u)-\frac{N+\alpha}{2p}D(u).
$$

The admissible functions are nonzero in $L^2\cap L^q$ with $P=0$. A ground state minimizes $E$ over this whole class, is nonnegative almost everywhere and satisfies $u+u^{q-1}=(I_\alpha * |u|^p)u^{p-1}$ almost everywhere. The conclusion for any two such functions is $\exists a\in\mathbb R^N,\ u(x)=v(x-a)$ for almost every $x$.

可行集由非零、属于上述两个函数空间且满足 $P=0$ 的函数组成。基态在整个可行集上使能量最低，另满足非负性及上述方程。唯一性比较采用原变量，结论只允许平移。

## Reading the proof · 参数分支

The [case split](lean/Conjectures/Tfc/UniversalUniqueness.lean#L44-L64) is exhaustive. Each row assumes the strict admissibility inequalities above. Where two branches meet at $q=2p$, either bound at equality is enough.

| Parameter sector | Final argument |
|---|---|
| $\alpha<2,\ p<2$ | `N37Spec.full` |
| $\alpha<2,\ p=2,\ q<4$ | `P2Fractional.original_fractional_p2_groundStateUniqueness` |
| $\alpha<2,\ p=2,\ q\ge4$ | `P2Mass.original_p2_groundStateUniqueness` |
| $\alpha<2,\ p>2$ | `NightSector` for $q\le2p$, `TF19.translated` for $q\ge2p$ |
| $\alpha=2$ | `NewtonUniqueness.groundStateUniqueness` |
| $\alpha>2,\ p<2$ | `Conjectures.Tfc.Tf015` |
| $\alpha>2,\ p\ge2$ | `NorthSlide016.highOrder` |

## Public proof history · 公开证据

All times below are UTC. The [research desk](https://www.goldbach.tech/problems/tfc/?lang=zh) tracks a wider set of questions than this proof.

* 2026-12-09 06:19:06 — [lXiaoSel1's proposal #9144](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/9144) laid out the problem and scoped work. The proposal closed without merging.
* 2026-12-13 06:55:17 — zhilizeng6648 submitted the final theorem. At 10:36:49 [the platform accepted the proof](https://www.goldbach.tech/api/v1/submissions/sub_f7dea43504a44f9f71c04b98b987b2e6), job `job_4bbe242a0870cc2318f67069`.
* 2026-12-13 10:47:56 — [PR #10597](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10597) carried the [proof commit](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/01d3910d0ac2f96c5144199777b66e4ecb0bbed8). The [merge](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/7694b44354f26554c177b69343b6ccf6c376f3bc) followed at 10:48:00.
* This edition preserves 178 Lean source files byte for byte from the [pinned source tree](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/7fd82a3870157b2acefad9e0fb9aded106943596/lean/Conjectures/Tfc). [Results.lean](Results.lean) imports the complete project proof. All 20 upstream submission records in its provenance map are listed separately. The source license is [Apache 2.0](LICENSE).

本仓对应一条总定理及其依赖。lXiaoSel1 参与问题组织和拆题，最终证明提交者为 zhilizeng6648。每个模块的原始字节、贡献者与验收时间均可独立追溯。仓库的创建时间与上游证明验收时间分别记录。

## Verification and citation · 复核与引用

Lean 4.36.0 · [Mathlib fc4f59e5](https://github.com/leanprover-community/mathlib4/tree/fc4f59e577feb1a4956671bc04ac18aaaf8cd842). Use an isolated checkout with Lean installed through elan. The project pins the dependencies in [lake-manifest.json](lake-manifest.json).

~~~sh
lake exe cache get
lake build
lake env lean --trust=0 -s65536 Audit.lean
~~~

[Audit.lean](Audit.lean) imports the result separately. [Verification record](verification.json) lists the tested files, source hashes, exit codes and inferred axioms. Each recorded declaration uses only `propext`, `Classical.choice` and `Quot.sound`. The tests used the pinned local Mathlib build. All 178 project modules were built from source with direct Lean invocations before the entry and importing audit. These records cover the formal statements. Human peer review and global priority are separate questions.

[贡献与上游来源](CREDITS.md) · [逐模块来源](sources.json) · [文件哈希](SHA256SUMS)。引用时请注明证明作者、本文对应的定理名和所用 Git 提交。独立导入审计只记录列出的声明，三条标准公理以外未见额外公理。
