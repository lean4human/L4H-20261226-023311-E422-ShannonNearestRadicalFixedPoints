# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Fixed points among the first ten million terms of Shannon’s nearest radical sequence

## Original statement

    Among indices $1\le n\le10^7$ of Shannon’s nearest unused sequence with a shared factor and new adjacent product radical, $a(n)=n$ holds exactly for $n\in\{1,2,235,1307939\}$.

## Source or original work

    Scott R. Shannon recorded the four fixed points in the fourth revision.

## Definitions and assumptions

    Start with $a(1)=1$ and $a(2)=2$. Write $\operatorname{rad}(t)$ for the product of the distinct prime divisors of $t$. At step $n\ge3$ put $u=a(n-1)$. Among unused positive integers $x$ with $\gcd(x,u)>1$ and
    $$\operatorname{rad}(xu)\ne\operatorname{rad}(a(j)a(j+1))\quad(1\le j\le n-2),$$
    choose one minimizing $|x-u|$. In a tie choose the smaller integer.
