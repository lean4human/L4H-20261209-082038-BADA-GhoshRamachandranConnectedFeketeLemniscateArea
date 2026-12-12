# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ghosh–Ramachandran’s question on Fekete polynomials and minimum lemniscate area for connected sets

## Original statement

    For every compact connected $K\subseteq\mathbb C$ and every integer $n\geq 1$, does every degree-$n$ Fekete polynomial $F_a$ of $K$ minimize unit-lemniscate area among the polynomials in $P_n(K)$? Equivalently, is it always true that
    $$
    m(\Lambda_{F_a})\leq m(\Lambda_p)
    \qquad\text{for every }p\in P_n(K)?
    $$

## Source or original work

    Subhajit Ghosh and Koushik Ramachandran, “A note on the Erdős minimal area problem,” arXiv:2604.03036v3 (27 August 2026), DOI 10.1090/proc/17897. Section Three, page ten, first paragraph after the proof of Proposition Three point Six, where the authors ask whether Fekete polynomials minimize area on connected sets. Section One, page one, defines the area comparison. Section Three, page four, defines the Fekete tuples and polynomials. The discussion of the closed unit disk on page two and the first numbered equation on page one imply a negative answer. The Fekete areas on that disk have a uniform positive lower bound. The paper credits Paul Erdős, Fritz Herzog and George Piranian with showing that the area infimum over all degrees is zero on the disk. Consequently, some admissible monic polynomial has smaller area than a Fekete polynomial of the same degree. A fixed Trureturing result also gives a degree-four counterexample on the closed real interval from minus twenty to twenty.

## Definitions and assumptions

    Let $P_n(K)$ be the monic complex polynomials of degree $n$ whose zeros all lie in $K$, with repeated zeros allowed. Let $\Lambda_p=\{z\in\mathbb C:|p(z)|<1\}$ and let $m$ denote planar Lebesgue measure.
    
    An $n$-tuple $a=(a_1,\dots,a_n)\in K^n$ is Fekete if it maximizes $\prod_{1\leq i<j\leq n}|a_i-a_j|$ over all of $K^n$. The associated polynomial is $F_a(z)=\prod_{i=1}^n(z-a_i)$. For $n=1$ the pairwise product is the empty product $1$.

## Source attribution

Authors: Subhajit Ghosh, Koushik Ramachandran

Location: Section Three, page ten, first paragraph after the proof of Proposition Three point Six, where the authors ask whether Fekete polynomials minimize area on connected sets. Section One, page one, gives the area definitions and the first numbered equation. The closed unit disk paragraph on page two supplies the bounds that imply the negative answer. Section Three, page four, defines the Fekete tuples and polynomials.

Registration kind: `written-result`

Subhajit Ghosh and Koushik Ramachandran posed the connected-set question and gave a disconnected counterexample in Proposition Three point Six. On page two they record a uniform positive lower bound for Fekete areas on the closed unit disk. They credit Paul Erdős, Fritz Herzog and George Piranian with showing that the area infimum over all degrees on that disk is zero. Together with the first numbered equation on page one, these statements imply a smaller-area admissible competitor in the same degree on the disk. The fixed Trureturing result gives a degree-four counterexample on the closed real interval from minus twenty to twenty.

Previous manuscript commit: `baf5dfcbe1dcad27bb22e0da4f071d94e25ca2d9`

## 中文题面

对任意紧致连通集 $K\subseteq\mathbb C$ 和任意整数 $n\geq 1$，$K$ 的每个 $n$ 次 Fekete 多项式 $F_a$ 是否都在 $P_n(K)$ 中使单位次水平集的面积最小？等价地，是否总有
$$
m(\Lambda_{F_a})\leq m(\Lambda_p)
\qquad\text{对所有 }p\in P_n(K)?
$$

## 中文来源说明

Subhajit Ghosh 与 Koushik Ramachandran，《A note on the Erdős minimal area problem》，arXiv:2604.03036v3（2026 年 8 月 27 日），DOI 10.1090/proc/17897。第三节第十页首段，紧接命题三点六的证明，作者在此询问 Fekete 多项式能否在连通集上实现面积最小值。第一节第一页定义面积比较，第三节第四页定义 Fekete 元组及多项式。第二页的闭单位圆盘段落与第一页第一式合起来蕴含否证。闭单位圆盘上的 Fekete 多项式的面积具有统一正下界。论文将该圆盘上所有次数的面积下确界为零归功于 Paul Erdős、Fritz Herzog 和 George Piranian。因此，在某个次数内，有一个合格首一多项式的面积严格小于同次 Fekete 多项式的面积。固定版本的 Trureturing 结果还在从负二十到二十的实闭区间上给出一个四次反例。
