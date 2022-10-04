# Euclid's division algorithm

Euclid's Division Algorithm is very similar to that of modern day long division.  It is a theorem that states for any two positive integers a and b there exist unique integers q and r such that b=aq+r with 0≤r<b 

First, we will quickly prove this theorem to be true.

## Proof:

First, we show that q and r exist. Consider the set S = {b − aq |x ∈ Z, b − aq ≥ 0} (or the set of all integers of the form b − aq with an integer q which happen to be non-negative).

Now we must show that S is nonempty. That is simple: if b ≥ 0, then b ∈ S (just take q = 0), while if b < 0, then take q = b and find that b(1 − a) ∈ S.

So S is nonempty and thus some q and r exist.  

Now we show that q and r are unique.

Assume for the sake of contradiction that we have two sets integers q and r, and q' and r' such that b = aq + r = aq' + r'
and both 0 ≤ r, r'< a.

Thus r − r' = (q' − q)a.

Note that, since 0 ≤ r < k and 0 ≤ r' < k, we have that |r − r'| < a.

We thus have that a > |r − r'| = |q' − q|a ≥ a,

and this would lead us to an absurd conclusion a > a which proves the uniqueness of q and r. 

# Euclidean Algorithm
Applying the Euclid's division algorithm iteratively leads to an interesting result: the greatest common divisor (GCD) of a and b.

This result is called the Euclidean Algorithm.  

Iterating the division algorithm gives us the following result (Note: we cease iterating the function when ${\bf{r}}_n$ =0): 

b = a ${\bf{q}}_1$ + ${\bf{r}}_1$ , 0 < ${\bf{r}}_1$ < a 

a = ${\bf{r}}_1$ ${\bf{q}}_2$ + ${\bf{r}}_2$, 0 < ${\bf{r}}_2$ < ${\bf{r}}_1$ 

${\bf{r}}_1$ = ${\bf{r}}_2$ ${\bf{q}}_3$ + ${\bf{r}}_3$ , 0 < ${\bf{r}}_3$ < ${\bf{r}}_2$

.

.

.

${\bf{r}}_n-3$ = ${\bf{r}}_n-2$ ${\bf{q}}_n-1$ + ${\bf{r}}_n-1$ , 0 < ${\bf{r}}_n-1$ < ${\bf{r}}_n-2$

${\bf{r}}_n-2$ =  ${\bf{q}}_n$ ${\bf{r}}_n-1$ + 0

Now, this tells us the ${\bf{r}}_n-1$ is the greatest common divisor of b. In shorthand, this can be expressed such that d = ax +by where d is the greatest common divisor of a and b.  

While this seems very complicated when looking at the abstract version, the concrete version is much more simple.  
![](https://cdn.inchcalculator.com/wp-content/uploads/2018/12/euclids-algorithm.png)


Sources:
Euclid’s Division Algorithm - Real Numbers | Class 10 Maths. (2020, November 24). GeeksforGeeks. https://www.geeksforgeeks.org/euclids-division-algorithm-real-numbers-class-10-maths/
Mays, M. E. (1985, June). ITERATING THE DIVISION ALGORITHM [Review of ITERATING THE DIVISION ALGORITHM]. https://www.researchgate.net/profile/M-Mays/publication/267836205_ITERATING_THE_DIVISION_ALGORITHM/links/549171e80cf222ada8591139/ITERATING-THE-DIVISION-ALGORITHM.pdf
Rediske de Almeida, M. V., Ribeiro, M., & Fiorentini, D. (2021). Mathematical Specialized Knowledge of a Mathematics Teacher Educator for Teaching Divisibility. PNA, 15(3), 187–210. https://doi-org.ezproxy.shsu.edu/10.30827/pna.v15i3.15778