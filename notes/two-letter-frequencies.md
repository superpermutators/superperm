# Minimum combined frequency of two letters in a superpermutation

Let $S(r)$ be the shortest length of a superpermutation on $r$ letters.
Fix two distinct letters $a,b$ in an alphabet of size $n\ge 4$, and let
$c_a,c_b$ be their respective counts in a superpermutation. Put $k=n-2$,
$m=n-1$, and $N=m!$.

The smallest possible value of $c_a+c_b$ is $2N+k!$. At that sum the
possible ordered pairs are exactly

$$
(c_a,c_b)=(N+kj,\,N+k!-kj),\qquad 0\le j\le (k-1)!,\quad j\in\mathbb Z.
$$

For each of these pairs the shortest word has length $n!+(n-1)!+S(k)$.
On seven letters the minimum sum is $1560$, attained by 25 ordered pairs
from $(720,840)$ to $(840,720)$ in steps of five. The shortest length at
each pair is $5913$, using $S(5)=153$.
[Five-letter minimum](https://superpermutations.com/n/5)

## Counting broken rotation steps

Choose one occurrence of each permutation in the word. There are $N$
rotation classes. Call a step $p\to \rho(p)$ broken if the chosen
occurrence of $\rho(p)$ does not start one position after that of $p$,
where $\rho$ is left rotation. Label the step by the first letter of $p$.
Write $B$ for the total number of broken steps and $B_x$ for the number
labelled $x$. Every class has a break, so $B\ge N$.

For a fixed letter $x$, the chosen windows with $x$ at a given offset
use $N$ distinct positions of $x$, one from each rotation class. Let
$A_i$ be that set of positions for offset $i$, starting from zero, and
write $e_x=c_x-N$. A position in $A_i\cap A_{i+1}$ comes from two
windows whose starts differ by one. Their overlap forces them to be
successive rotations in the same class. Conversely, every unbroken
step whose label differs from $x$ appears in exactly one such
intersection. There are $m$ steps in the cycle with labels different
from $x$, so

$$
B-B_x=\sum_{i=0}^{n-2}(N-|A_i\cap A_{i+1}|)\le m e_x.
$$

The inequality follows because $|A_i\cup A_{i+1}|\le c_x$.
Adding the bounds for $a,b$ gives $m(e_a+e_b)\ge 2B-B_a-B_b\ge B\ge N$.
In particular, $e_a+e_b\ge N/m=k!$.

## Equality

At the minimum sum, all of these inequalities are equalities. Each
rotation class has one break, labelled $a$ or $b$, and every actual
position of either letter is used by at least one of any two adjacent
offsets. Thus the common part of two consecutive unchosen windows
contains neither letter. A start outside the word's range is treated
as unchosen, with the same condition on actual positions in the common
part.

The chosen windows of a rotation class now form one consecutive row.
With break label $x$, its first window is $qx$ and its last window is
$xq$, where $q$ orders the other $m$ letters. The difference between
the last start in one row and the first start in the next is at least
two. At a difference of two the next window must be $\rho(q)x$. The
other ordering of the two appended letters gives a rotation in the
row just used. At a difference of at least three, the first two
positions of the old final window must be $a,b$ in some order. All
its other positions lie in the common part of the next two unchosen
windows. The same argument backwards forces the last two positions
of the new first window to be $a,b$ in some order. The argument also
applies at the ends of the word.

Group the rows joined by differences of two into maximal blocks. In a
block the label $x$ is fixed. The other specified letter $y$ is at the
end of $q$ in the first row and at its front in the last row. This takes
$m-1$ left rotations, and a full turn would repeat a row. So there are
exactly $m$ rows. The block starts with $Ryx$ and ends with $xyR$, where
$R$ is a permutation of the $k$ remaining letters.

Fix a cyclic order of the remaining letters. A block with label $a$
fixes the gap of $b$ in this cyclic order and runs through all positions
of $a$ in the resulting cycle. A block with label $b$ does the reverse.
Any two blocks of opposite labels for the same cyclic order have a row
in common. To obtain it, place both letters in their prescribed gaps,
in either order if the gaps coincide. So each cyclic order uses one
label throughout, and coverage requires all $k$ choices of the other
letter's gap. There is therefore one block for each $R$. Since
$B-B_a=me_a$, the number of blocks labelled $b$ is $e_a$. If $j$ of
the $(k-1)!$ cyclic orders use label $b$, then $e_a=kj$. This gives
the claimed restriction on the frequency pair.

## Length and construction

Let $d(R,R')$ be $k$ minus the largest suffix-prefix overlap of $R$
and $R'$. Between blocks, the last window $xyR$ and the next first
window $R'y'x'$ have starts at least three apart. Any overlap is
between the ordinary parts $R,R'$, so the difference of starts is
at least $2+d(R,R')$. Counting $n$ letters for the first window,
$n-1$ for the span of starts within each row, and at least two for
each transition between rows gives

$$
|W|\ge n+(n-1)N+2(N-1)+\sum d(R,R')
     = n!+N+k+\sum d(R,R').
$$

The sum follows the order of the blocks. Joining the ordinary
permutations in that order at maximum overlap gives a $k$-letter
superpermutation of length $k+\sum d(R,R')$, which is at least $S(k)$.

For the construction, take the order of first appearances of the
permutations in a shortest $k$-letter word. Joining them at maximum
overlap cannot increase its length and still covers them all, so
$k+\sum d(R,R')=S(k)$. Choose the label independently for each cyclic
order. For every $R$, start with $q=Ry$, write the $m$ successive
rotations of $q$ as rows $qxq$, and overlap successive rows by $n-2$
letters. Join the blocks using the maximum overlaps of the ordinary
permutations. For each cyclic order, every rotation class occurs in
the unique block corresponding to the gap of $y$ after deleting $x$.
A block contributes $m$ copies of $x$ and $m+1$ of $y$, since each
overlap within the block identifies one copy of $y$. Overlaps between
blocks use only ordinary letters. This realizes the required frequency
pair and length for each $j$.

Johnston's Lemma 5 already gives the 25 seven-letter examples from
the classical recursive word. Swapping the two letters in one of its
24 blocks changes their counts by five in opposite directions.
[Johnston, Lemma 5](https://arxiv.org/abs/1303.4150)

The companion repository contains the Lean 4 theorem
`Superpermutation.pair_frequency_exact`, its seven-letter specialization
using $S(5)=153$, and a Python script that generates and checks all
25 seven-letter cases. ChatGPT and Codex assisted with proof development
and formalization.
[Proof and checker](https://github.com/quasar2333/superpermutation-pair-frequency/tree/6f62fb3d11ed4b25b66a13b46349543001ff8061) ·
[Superpermutators discussion](https://groups.google.com/g/superpermutators/c/U-esjLt5wBM)
