

<!-- page 1 -->

The Ladder of Truncation P: Precision Loss of
Coarse-Grained Readings—Spectral Leakage
Theorems for Markov Chain Aggregation and the
Second-Order Certification Ceiling of Geometric
Bookkeeping
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 25, 2026
Abstract
Coarse-graining is a general operation in computation and reasoning that merges
fine-scale objects into coarse-scale readings: aggregation of Markov chains merges
microstates into macrostates, while bookkeeping in geometric combinatorics uses
low-order incidence data to provide certifiable bounds for complicated geometric
quantities.
This paper develops a quantitative theory of reading error for two
classes of coarse-graining. Its paradigm is first to define the error as a nonnegative
remainder and prove that it satisfies an identity, and then to close the remainder
against hidden structures outside the coarse-grained input by means of explicit
metrics. The first result is a spectral leakage theorem: for any finite irreducible
Markov chain and any partition of states, the change of the spectral gap before and
after aggregation is decomposed into the sum of a classical criterion term and a
leakage term, where the leakage term is nonnegative and satisfies an identity. When
the nearest spectral gap above the excited mode is strictly positive, the leakage term
is bounded above explicitly by the sum of the squares of two metrics divided by
that gap; in the degenerate repeated-root case where the gap vanishes, a linear
bound is given by Weyl’s inequality; and in the limit of detailed balance together
with flow consistency of the partition, it reduces exactly to the classical positive-
part criterion. The second result is a bookkeeping certification theorem: for four-
dimensional direction-separated tube families, Cauchy–Schwarz-type bookkeeping,
organized only through pairwise intersection volumes and shell counting, together
with all its grouped weighted organizations, is proved to certify dimension exactly
two. Both theorems are model-level diagnostic theorems: the former quantitatively
dissects the failure part of the aggregation criterion, and the latter pins down the
resolution ceiling of the weakest bookkeeping data; neither touches the upper or
lower bounds of the higher-dimensional Kakeya conjecture itself. The full proofs
are self-contained and use no unproved external input; numerical assertions are
accompanied by complete protocols and serve only for calibration at the level of
constants, without supporting any theorem statement.
1


<!-- page 2 -->

Keywords: aggregation operator; Markov chains; spectral gap; coarse-graining; leakage
term; Kakeya problem; combinatorial bookkeeping; shell packing; certified dimension;
Temple inequality
1
Introduction
Location of the problem. Merging fine-scale structures into coarse-scale readings is
one of the oldest operations in scientific computation, and its two typical forms are aggre-
gation in Markov chain theory and bookkeeping in geometric combinatorics. In Markov
chain theory, aggregation merges clusters of states into macrostates and characterizes
the relaxation rate of the merged process by the macroscopic spectral gap; mixing time
theory provides systematic analytical tools for the relation between the spectral gap and
the relaxation rate (Kemeny and Snell, 1960; Levin, Peres, and Wilmer, 2009; Montene-
gro and Tetali, 2006). Lumpability theory gives criteria for the legitimacy of merging,
but a quantitative criterion for the change of the spectral gap after merging has long
been missing outside the classical framework in which the chain satisfies detailed balance
and the partition satisfies flow consistency (Buchholz, 1994; Fiedler, 1973; Chung, 1997):
when the transition matrix does not satisfy detailed balance, or when the partition does
not satisfy the flow consistency condition, how much the spectral gap differs before and
after merging, and what determines this difference, have no general answer in the litera-
ture. In geometric combinatorics, bookkeeping uses low-order incidence data to provide
certifiable upper and lower bounds for complicated geometric quantities; in the Kakeya
problem, the dimension certification of purely combinatorial methods has long remained
at three, and this is a prominent example of such difficulties (Besicovitch, 1928; Wolff,
1995; Katz and Tao, 2002, 2000). The three-dimensional Kakeya conjecture has recently
achieved decisive progress (Wang and Zahl, 2025), but in higher-dimensional situations
the relation between different orders of data and the certified exponent is still far from
being clarified.
Statement of the results. These two classes of operations face the same theoretical
question: can the difference between a coarse-grained reading and the true value first be
defined as a nonnegative quantity, and then be controlled explicitly by structures outside
the coarse-grained input?
This paper gives two closed-form answers.
First, for any
finite irreducible transition matrix and any partition, the change of the spectral gap after
aggregation satisfies an identity: the change equals the sum of a classical criterion term
and a leakage term, and the leakage term is nonnegative; when the nearest spectral gap
above the excited mode is strictly positive, the leakage term is bounded above by the sum
of the squares of two metrics divided by that gap, and in the degenerate repeated-root case
where the gap vanishes it is controlled by a linear bound; the two metrics are, respectively,
the range of the exit probabilities from a cluster for states in the same cluster and the
operator norm of the symmetrization defect.
Second, for four-dimensional direction-
separated tube families, the above weakest bookkeeping, together with all its grouped
weighted organizations, certifies dimension exactly two—grouping cannot improve the
exponent, which shows that the source of exponent two is the data resolution itself rather
than the bookkeeping technique.
Relation of the method to the literature. The methodological common point of the
2


<!-- page 3 -->

two theorems is that the error is not an object to be estimated but an object to be defined.
The spectral leakage quantity is first defined by three computable spectral quantities,
and its nonnegativity is supplied by two classical tools, each responsible for one branch;
the leakage upper bound uses a variational characterization, the Temple inequality, and
the Weyl inequality, all of which are finite-dimensional textbook methods, while their
combination and the problem they close are new (Temple, 1928; Stewart and Sun, 1990).
The bookkeeping remainder is located by a squeezing argument, and its geometric core
is a self-contained spherical band count.
The relation to classical lumpability theory
is as follows: the classical criterion gives conditions under which merging is legitimate,
whereas the present theorem gives a quantitative dissection of the part in which the
criterion fails after merging, and it reduces exactly to the classical criterion when the
classical conditions are restored. The relation to combinatorial methods for Kakeya is
as follows: the known framework obtains dimension three from a branching structure
that uses incidence data of order three and higher, whereas the present theorem proves
that the weakest second-order data, together with all their grouped organizations, have
certification ceiling two, thereby providing a provable special case for the judgment that
“the exponent gap between two and three comes from the order of the data.”
Boundary statement. The first theorem holds for all finite irreducible chains and all
partitions: when the nearest spectral gap above the excited mode is strictly positive it
gives a quadratic bound, and in the degenerate repeated-root case where the gap vanishes
it gives a linear bound, both supported by the proof; the behavior when the gap tends
asymptotically to zero is listed as an open problem. The second theorem holds within an
explicitly defined bookkeeping model, and the model declaration precedes the theorem
statement.
All numerical readings serve only for calibration of constants and can be
independently recomputed from the protocols in the text; the upper-bound constants
have not been optimized for tightness, and the constant one in the Temple bound cannot
be improved on the equality family. These are the current forms of the theorems rather
than hidden assumptions.
2
Preliminaries: Spectral Tools
This section states and proves the finite-dimensional tools used later, so that the paper
is self-contained. The standard forms of Tool II and Tool III are found respectively in
Temple (1928) and Stewart and Sun (1990), and in Stewart and Sun (1990); the proofs
below do not rely on any unproved external input.
2.1
Variational Characterization
Lemma 1 (Tool I: Variational characterization). Let M be a real symmetric matrix of
order n, with eigenvalues arranged in increasing order ν1 ≤· · · ≤νn, and corresponding
orthonormal eigenvectors v1, . . . , vn. Then
ν2 = min{⟨u, Mu⟩: ∥u∥2 = 1, u ⊥v1}.
3


<!-- page 4 -->

Proof. Expand u = ∑︁
k≥2 ckvk. Then
⟨u, Mu⟩=
∑︂
k≥2
νkc2
k ≥ν2,
and equality is attained by taking u = v2.
2.2
Temple Inequality
Lemma 2 (Tool II: Temple inequality). Let M be symmetric, let u be a unit vector with
u ⊥v1, and write R = ⟨u, Mu⟩, with residual r = Mu −Ru and s = ∥r∥2. Suppose
ν3 > R, and let η be the nearest value in the spectrum of M that is strictly larger than R
(in this case η = ν3). Then
ν2 ≥R −
s2
η −R.
Proof. Write u = ∑︁
k ckvk, so that c1 = 0. Let d = R −ν2 ≥0, since u ⊥v1 implies
R ≥ν2, and let g = η −R = ν3 −R > 0. By the definition of R,
∑︂
k
(νk −R)c2
k = 0.
For k ≥3, we have νk ≥ν3 = R + g, hence
d c2
2 =
∑︂
k≥3
(νk −R)c2
k ≥g
∑︂
k≥3
c2
k = g(1 −c2
2),
that is, c2
2 ≥g/(d + g). On the other hand,
s2 =
∑︂
k
(νk−R)2c2
k = d2c2
2+
∑︂
k≥3
(νk−R)2c2
k ≥d2c2
2+g
∑︂
k≥3
(νk−R)c2
k = d2c2
2+g d c2
2 = d(d+g)c2
2 ≥dg.
Dividing both sides by g > 0 and rearranging gives ν2 ≥R −s2/(η −R).
2.3
Weyl Inequality
Lemma 3 (Tool III: Weyl inequality). Let M, N be real symmetric matrices of order n,
with eigenvalues in increasing order denoted by νk(M), νk(N). Then ∥νk(M) −νk(N)∥≤
∥M −N∥2 holds for all k.
Proof. By the Courant–Fischer min-max characterization,
νk(M) = max
dim S=k
min
x∈S, ∥x∥2=1⟨x, Mx⟩.
Take a k-dimensional extremal subspace SN for N such that
νk(N) =
min
x∈SN, ∥x∥2=1⟨x, Nx⟩.
4


<!-- page 5 -->

For x ∈SN,
⟨x, Mx⟩≤⟨x, Nx⟩+ ∥M −N∥2,
hence
min
x∈SN⟨x, Mx⟩≤νk(N) + ∥M −N∥2.
Taking the maximum gives
νk(M) ≤νk(N) + ∥M −N∥2.
Interchanging M and N gives the other side, and combining the two yields ∥νk(M) −
νk(N)∥≤∥M −N∥2.
We also use compression interlacing: if Z is an (n −k)-dimensional subspace of Rn
and M is symmetric, then the j-th eigenvalue ηj of PZMPZ on Z satisfies νj ≤ηj ≤νj+k.
We use the special case: the smallest eigenvalue of a symmetric matrix on an (n −k)-
dimensional compression does not exceed the (k +1)-th eigenvalue of the original matrix;
for k = 2, this gives λπ
intra ≤µ3.
3
Spectral Leakage of Aggregation: Definition, The-
orem, and Proof
3.1
Setting and Basic Objects
Let X = {1, . . . , n} be a finite state space, let P = (Pij) be an irreducible transition
matrix, and let π be its unique stationary distribution, satisfying πi > 0 and ∑︁
i πi =
1. Write D = diag(π1, . . . , πn). Define the time-reversal matrix P ∗= D−1P TD, the
symmetrized average A = (P + P ∗)/2, and the symmetrized Laplacian
L = I −D1/2AD−1/2.
Write SA = D1/2AD−1/2, so that L = I −SA. Since A is symmetric, SA is self-adjoint
with respect to the Euclidean inner product. The matrix A is a transition matrix; L is
a real symmetric positive semidefinite matrix whose null space is spanned by the vector
√π = (√π1, . . . , √πn), and whose zero eigenvalue is simple. Denote the eigenvalues of L
by
0 = µ1 < µ2 ≤µ3 ≤· · · ≤µn,
and define the microscopic spectral gap λ2 := µ2.
Let A = {C1, . . . , Ck}, k ≥2, be a partition of the state space. Define the intra-cluster
subspace
Zπ =
{︄
u : for every cluster C,
∑︂
i∈C
√πiui = 0
}︄
.
The dimension of Zπ is n −k, and every vector in Zπ is orthogonal to √π. Define
λπ
intra = min
{︃⟨u, Lu⟩
∥u∥2
2
: u ∈Zπ, u̸ = 0
}︃
.
5


<!-- page 6 -->

Equivalently, λπ
intra is the smallest eigenvalue of the compression PZLPZ on Zπ, where PZ
is the orthogonal projection onto Zπ with respect to the Euclidean inner product. By the
symmetry of L, if v ∈Zπ is a unit eigenvector of this compression, then PZLv = λπ
intrav.
Define the macroscopic reading. For clusters C, D, let
˜wCD =
∑︂
i∈C, j∈D
πiPij,
˜πC =
∑︂
i∈C
πi,
˜PCD = ˜wCD/˜πC.
When the chain satisfies detailed balance, ˜wCD = ˜wDC, and the macroscopic chain is
reversible. In the general case, define the symmetrized macroscopic conductance
ˆ˜wCD = ( ˜wCD + ˜wDC)/2.
On the cluster space Rk, define the macroscopic symmetrized matrix ˜A by
( ˜Af)C = 1
˜πC
∑︂
D
ˆ˜wCDfD.
Then ˜A is self-adjoint with respect to the weighted inner product ⟨f, g⟩˜π = ∑︁
C ˜πCfCgC,
and ˜A1 = 1, where 1 is the all-ones vector. Define the macroscopic Laplacian ˜L = I −˜A.
Let ˜λ2 be the smallest eigenvalue of ˜L on the subspace 1⊥
˜π = {f : ∑︁
C ˜πCfC = 0}.
Equivalently, ˜λ2 = 1 −ν, where ν is the largest eigenvalue of ˜A on 1⊥
˜π .
Define two hidden-structure metrics.
For i ∈X and a cluster D, write pi(D) =
∑︁
j∈D Pij. Define the flow-inconsistency metric
δflow = max
C,D max
i,j∈C |pi(D) −pj(D)|.
Define the irreversibility metric
ρ = ∥D1/2(A −P)D−1/2∥2.
When the chain satisfies detailed balance, A = P, hence ρ = 0.
Define the leakage
quantity
ℓ:= λπ
intra −λ2 −(λπ
intra −˜λ2)+,
where x+ = max{x, 0}.
We now give the lifting lemma used repeatedly in this chapter. Let Csym be the k-
dimensional subspace spanned by the cluster indicator vectors uC := (√πi1i∈C). Since
Zπ is exactly the space of all vectors orthogonal to every uC, we have Csym = Z⊥
π . The
set {eC := uC/√˜πC} is an orthonormal basis of Csym. For f ∈Rk, define the π-weighted
lift u = D1/2ιf, that is,
ui = √πifC(i).
Lemma 4 (π-weighted lifting). If f ∈1⊥
˜π and ∥f∥˜π = 1, then u satisfies: (i) ∥u∥2
2 = 1;
(ii) ⟨u, √π⟩= 0; (iii) ⟨u, (I −L)u⟩= ⟨f, ˜Af⟩˜π, and hence ⟨u, Lu⟩= 1 −⟨f, ˜Af⟩˜π. In
particular, if f is a unit eigenvector of ˜A on 1⊥
˜π with eigenvalue 1 −˜λ2, then u is a unit
vector orthogonal to √π, and ⟨u, Lu⟩= ˜λ2.
Proof. By definition,
∥u∥2
2 =
∑︂
i
πif 2
C(i) =
∑︂
C
˜πCf 2
C = ∥f∥2
˜π = 1,
6


<!-- page 7 -->

which gives (i). Next,
⟨u, √π⟩=
∑︂
i
ui
√πi =
∑︂
i
πifC(i) =
∑︂
C
˜πCfC = 0,
where the last step uses f ∈1⊥
˜π , giving (ii). For (iii), note that SA = D1/2AD−1/2, hence
⟨u, (I−L)u⟩= ⟨u, SAu⟩=
∑︂
i
ui
√πi
∑︂
j
Aijuj/√πj =
∑︂
i,j
πiAijfC(i)fC(j) =
∑︂
C,D
fCfD
∑︂
i∈C, j∈D
πiAij.
Since πiAij = πjAji, the double sum equals ∑︁
C,D ˆ˜wCDfCfD. On the other hand,
⟨f, ˜Af⟩˜π =
∑︂
C
˜πCfC( ˜Af)C =
∑︂
C,D
ˆ˜wCDfCfD.
Microscopic chain P on X
Symmetrized Lapla-
cian L = I −SA
Partition A =
{C1, . . . , Ck}
Macroscopic Laplacian
˜L = I −˜
A on clusters
Subspaces Zπ and Csym = Z⊥
π
with projections PZ and PC
time reversal and symmetrization
aggregation of conductances
induces
induces
compression and lift
lift to Rn
Leakage quantity ℓcompares λ2, λπ
intra,
and ˜λ2, and is controlled by δflow and ρ
Legend: blue boxes are microscopic objects, green boxes are macroscopic objects, orange is the
orthogonal decomposition, and purple is the derived nonnegative remainder ℓ.
Figure 1: Operator geometry of aggregation: microscopic dynamics, macroscopic reading, and
where the leakage quantity enters.
Therefore ⟨u, (I −L)u⟩= ⟨f, ˜Af⟩˜π, and hence ⟨u, Lu⟩= 1 −⟨f, ˜Af⟩˜π. The lemma is
proved.
3.2
Theorem One: Nonnegativity and Identity
Theorem 1 (Theorem One: Nonnegativity and identity). For any finite irreducible tran-
sition matrix P and any partition A, the leakage quantity satisfies ℓ≥0, and
˜λ2 −λ2 = (˜λ2 −λπ
intra)+ + ℓ.
7


<!-- page 8 -->

Proof. We discuss two branches.
Branch 1: ˜λ2 ≥λπ
intra. In this case (λπ
intra −˜λ2)+ = 0, hence ℓ= λπ
intra −λ2. The right-
hand side equals ˜λ2 −λ2, and the identity is obvious. Since Zπ ⊂√π
⊥, the variational
characterization gives
λ2 = min{⟨u, Lu⟩/∥u∥2
2 : u̸ = 0, u ⊥√π} ≤min{⟨u, Lu⟩/∥u∥2
2 : u ∈Zπ, u̸ = 0} = λπ
intra.
Hence ℓ= λπ
intra −λ2 ≥0.
Branch 2: ˜λ2 < λπ
intra. In this case (λπ
intra −˜λ2)+ = λπ
intra −˜λ2, hence ℓ= ˜λ2 −λ2.
Nonnegativity reduces to proving λ2 ≤˜λ2. Take f to be a unit eigenvector of ˜A on 1⊥
˜π
with eigenvalue 1 −˜λ2, and let u = D1/2ιf, that is, ui = √πifC(i). By the lifting lemma,
u is a unit vector, u ⊥√π, and ⟨u, Lu⟩= ˜λ2. By the variational characterization,
λ2 = min{⟨w, Lw⟩/∥w∥2
2 : w̸ = 0, w ⊥√π} ≤⟨u, Lu⟩= ˜λ2.
Thus ℓ= ˜λ2 −λ2 ≥0. Theorem One is proved.
3.3
Theorem Two: Explicit Upper Bound for Leakage
We continue with the above setting. Let Csym = Z⊥
π , let PC be the orthogonal projection
onto Csym, and let PZ be the orthogonal projection onto Zπ. Define the cross block
B := PZLPC.
B is a linear operator from Csym to Zπ. For Branch 1 and Branch 2, define the excited
mode and the Rayleigh value respectively as follows.
Branch 1: take v ∈Zπ to be a unit vector satisfying PZLv = λπ
intrav. Let R = λπ
intra.
Branch 2: take f to be a unit eigenvector of ˜A on 1⊥
˜π with eigenvalue 1 −˜λ2, and let
u = D1/2ιf. By the lifting lemma, u ∈Csym, ∥u∥2 = 1, u ⊥√π, and ⟨u, Lu⟩= ˜λ2. Let
R = ˜λ2.
Denote the excited mode uniformly by w, that is, w = v in Branch 1 and w = u in
Branch 2; in both branches ∥w∥2 = 1, w ⊥√π, and ⟨w, Lw⟩= R. Write the residual
s = ∥Lw −Rw∥2.
If the set {µj : µj > R} is nonempty, define ηL to be its minimum; if the set is empty,
write ηL = +∞. Call ηL the nearest spectral value above R.
Theorem 2 (Theorem Two: Explicit upper bound for leakage). With the above setting:
(1) The cross block satisfies
∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
.
(2) If ηL < +∞and R < µ3, then
ℓ≤
s2
ηL −R ≤∥B∥2
2
ηL −R.
(3) The linear bound
ℓ≤∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
8


<!-- page 9 -->

always holds. In particular, when there is no spectral value strictly larger than R, or
when R is a repeated eigenvalue of L so that the Temple denominator cannot provide a
positive gap, the linear bound (3) gives control in the degenerate branch. In Branch 1,
in the equality case R = µ3, ηL crosses µ3, the condition R < µ3 for the quadratic upper
bound fails, and this case is likewise covered by the linear bound (3).
Proof. First prove (1). Take the orthonormal basis eC = uC/√˜πC of Csym, where uC =
(√πi1i∈C). For any v ∈Zπ,
⟨v, LeC⟩= ⟨v, eC⟩−⟨v, SAeC⟩.
Since v ∈Zπ is orthogonal to Csym, ⟨v, eC⟩= 0, hence
⟨v, LeC⟩= −⟨v, SAeC⟩.
Write SP = D1/2PD−1/2. Then SA −SP = D1/2(A −P)D−1/2, hence
∥SA −SP∥2 = ρ.
Split SA as SP + (SA −SP), obtaining
|⟨v, LeC⟩| ≤|⟨v, SPeC⟩| + |⟨v, (SA −SP)eC⟩|.
Estimate the first term. By the definition of SPeC,
SPeC =
1
√˜πC
(√πipi(C))i∈X,
where pi(C) = ∑︁
j∈C Pij. Thus
⟨v, SPeC⟩=
1
√˜πC
∑︂
i
vi
√πipi(C).
For each cluster D, let
cD = 1
˜πD
∑︂
i∈D
πipi(C).
Since v ∈Zπ, for each D we have ∑︁
i∈D
√πivi = 0, hence
∑︂
i
vi
√πipi(C) =
∑︂
D
∑︂
i∈D
vi
√πi(pi(C) −cD).
By the weighted Cauchy–Schwarz inequality with weights πi,⃓⃓⃓⃓⃓
∑︂
D
∑︂
i∈D
vi
√πi(pi(C) −cD)⃓⃓⃓⃓⃓≤
(︄∑︂
i
v2
i
)︄1/2 (︄∑︂
i
πi(pi(C) −cD)2
)︄1/2
.
Since cD is the π-weighted average of pi(C) over the cluster D, and the range of pi(C)
within D does not exceed δflow, we have
|pi(C) −cD| ≤δflow.
9


<!-- page 10 -->

Therefore
∑︂
i
πi(pi(C) −cD)2 ≤δ2
flow
∑︂
D
∑︂
i∈D
πi = δ2
flow.
Hence
|⟨v, SPeC⟩| ≤δflow
√˜πC
∥v∥2.
Now estimate the second term. By the definition of the operator norm,
|⟨v, (SA −SP)eC⟩| ≤∥SA −SP∥2∥v∥2∥eC∥2 = ρ∥v∥2.
Combining the two terms gives, for any v ∈Zπ,
|⟨v, LeC⟩| ≤
(︃δflow
√˜πC
+ ρ
)︃
∥v∥2.
Therefore the norm of the C-th column of B satisfies
∥PZLeC∥2 ≤δflow
√˜πC
+ ρ.
Hence the Frobenius norm of B satisfies
∥B∥2
2 ≤
∑︂
C
(︃δflow
√˜πC
+ ρ
)︃2
.
Since ˜πC ≥˜πmin,
δflow
√˜πC
+ ρ ≤δflow + ρ
√˜πmin
.
Thus
∥B∥2 ≤∥B∥F ≤
√
k(δflow + ρ)
√˜πmin
.
This proves (1).
Now prove (2). First handle the residual structure in the two branches. Branch 1:
w = v ∈Zπ, R = λπ
intra, and PZLv = Rv. Thus
Lv −Rv = Lv −PZLv = (I −PZ)Lv = PCLv.
Therefore
s = ∥PCLv∥2 = ∥B∗v∥2 ≤∥B∥2,
where B∗= PCLPZ is the adjoint of B. Branch 2: w = u ∈Csym, R = ˜λ2. We need to
verify PCLu = Ru. By the definition of SA,
PCSAu =
∑︂
D
√πi( ˜Af)D
on i ∈D.
Since ˜Af = (1 −˜λ2)f, we have PCSAu = (1 −˜λ2)u. Hence
PCLu = u −PCSAu = ˜λ2u = Ru.
Therefore
Lu −Ru = Lu −PCLu = PZLu = Bu,
10


<!-- page 11 -->

and hence
s = ∥PZLu∥2 = ∥Bu∥2 ≤∥B∥2.
In both branches s ≤∥B∥2. In both branches R ≥λ2 (Branch 1 by the variational
characterization on Zπ ⊂√π
⊥, Branch 2 by Theorem One). Branch 2 has ˜λ2 < λπ
intra ≤
µ3, so R < µ3 holds automatically; Branch 1 has λπ
intra ≤µ3 (interlacing), and in the case
R < µ3 we apply the Temple inequality, while the equality case R = µ3 is covered by the
linear bound (3).
When R < µ3, apply the Temple inequality. In both branches w is a unit vector with
w ⊥√π, R = ⟨w, Lw⟩, and the residual is s = ∥Lw −Rw∥2. By the definition of ηL,
ηL is the nearest value in the spectrum of L that is strictly larger than R. The Temple
inequality gives
λ2 ≥R −
s2
ηL −R.
Hence
R −λ2 ≤
s2
ηL −R.
Branch 1 has ℓ= λπ
intra −λ2 = R −λ2; Branch 2 has ℓ= ˜λ2 −λ2 = R −λ2. Thus in both
branches we uniformly obtain
ℓ≤
s2
ηL −R.
Then, from s ≤∥B∥2, we obtain
ℓ≤∥B∥2
2
ηL −R.
This proves (2).
Finally prove (3). Write L in block form according to the orthogonal decomposition
Csym ⊕Zπ, and let
L0 = PCLPC + PZLPZ,
W = PCLPZ + PZLPC.
Then L = L0 + W, and the norm of the off-diagonal block of W satisfies
∥W∥2 = ∥B∥2.
On Csym, the Rayleigh quotient of PCLPC is
⟨f, (I −˜A)f⟩˜π
∥f∥2
˜π
.
Its zero eigenvalue corresponds to the constant vector; its smallest eigenvalue on 1⊥
˜π is
˜λ2. On Zπ, the smallest eigenvalue of PZLPZ is λπ
intra. Therefore, when the spectrum of
L0 is arranged in increasing order,
µ2(L0) = min(˜λ2, λπ
intra) = R.
Here the last step follows directly from the definitions in the two branches: Branch 1 has
λπ
intra ≤˜λ2, hence min = λπ
intra = R; Branch 2 has ˜λ2 < λπ
intra, hence min = ˜λ2 = R.
By the Weyl inequality,
λ2 = µ2(L0 + W) ≥µ2(L0) −∥W∥2 = R −∥B∥2.
11


<!-- page 12 -->

Hence
ℓ= R −λ2 ≤∥B∥2.
Combining with (1) gives (3). Theorem Two is proved.
Two remarks. First, the denominator in the Temple inequality must be a spectral
gap of L. Replacing ηL by an approximate block-diagonal spectrum or by the two-mode
difference |˜λ2 −λπ
intra| generally cannot preserve control on the residual spectral support,
because the residual may contain other eigenvector components. Second, on a closed
subspace containing only two spectral points, the Temple inequality can be equality, so
the structure of the constant one in this argument cannot be further improved by the
same residual estimate.
3.4
Limit Check and Structural Examples
Limit check. When δflow = 0 and ρ = 0, the chain satisfies detailed balance and the
partition is flow-consistent. Theorem Two (1) gives ∥B∥2 = 0, and Theorem Two (3)
gives ℓ≤0; combined with Theorem One, ℓ≥0, hence ℓ= 0. In this case the identity
in Theorem One reduces to
˜λ2 −λ2 = (˜λ2 −λπ
intra)+.
This is precisely the classical positive-part criterion for aggregation spectral effects in
reversible flow-consistent theory. Thus the spectral leakage theorem reduces exactly to
the classical criterion in the limit of detailed balance and flow consistency.
Structural Example One (structural sensitivity of flow inconsistency). Con-
sider a four-state chain, with clusters {1, 2} and {3, 4}, symmetric conductances W12 =
W21 = 0.2, W34 = W43 = 0.2, W13 = W31 = 0.8 + η, W24 = W42 = 0.8, and all other
cross-cluster entries zero, with transition probabilities given by Pij = Wij/ ∑︁
k Wik. When
η = 0, the chain is reversible and flow-consistent, ˜λ2 = 1.6, λπ
intra = λ2 = 0.4, and the
leakage is zero. When η > 0, the chain remains reversible (ρ = 0) but is flow-inconsistent:
for η = 0.1, δflow ≈0.018, and for η = 0.5, δflow ≈0.067, both positive; however, recompu-
tation shows that the leakage remains zero. The mechanism of zero leakage is structural:
the map σ (1 ↔3, 2 ↔4) preserves all conductances and the stationary distribution and
is an automorphism of the chain, so L commutes with σ, and the eigenspace decomposes
into two invariant subspaces according to the parity of σ. The nontrivial eigenvector
f = (−1, 1 + η, −1, 1 + η) in the σ-even subspace is π-weighted balanced on each cluster
(∑︁
i∈C πifi = 0); its π-weighted lift belongs to Zπ and is an exact eigenvector of L; its
eigenvalue 0.2(2+η)/(1+η) is exactly the global second eigenvalue of L for all η, because
the two eigenvalues 2 and (1.6 + 1.8η)/(1 + η) of the σ-odd subspace are always higher.
Hence λπ
intra = λ2, and by the definition in Theorem One, ℓ= 0. The perturbation in
η only changes the sizes of the eigenvalues and does not change the ordering that “the
global second eigenmode is the intra-cluster balanced mode”; the reader should not ex-
pect ℓto be positive from the general upper bound in Theorem Two—the upper bound
is not expected to be equality for general chains. This example is used to check the
definition and the direction of the identity, and does not participate in the proof of the
theorem.
Structural Example Two (irreversible excitation). The four rows of the tran-
sition matrix are (0.95, 0, 0.05, 0), (0.04, 0.91, 0, 0.05), (0.5, 0, 0.2, 0.3), (0, 0.5, 0.3, 0.2),
with the same partition as above. Direct computation gives ˜λ2 = 0.55, λ2 ≈0.0606,
12


<!-- page 13 -->

λπ
intra ≈0.0651, and leakage approximately 0.0045, which is positive and consistent
with the main inequalities of Theorem One and Theorem Two: here δflow = 0, and
the leakage is driven entirely by irreversibility (ρ ≈0.099); the excited mode gives
s2/(ηL −R) ≈0.0045 ≥ℓ.
Structural Example Three (necessity of the denominator: explicit violation
of an alternative form). Consider the following four-state chain, with partition {1, 2} |
{3, 4}, whose four transition rows are (0.6441, 0.0490, 0.2869, 0.0200), (0.0933, 0.4120, 0.4564, 0.0383),
(0.0861, 0.0719, 0.8254, 0.0166), (0.0796, 0.0799, 0.2198, 0.6207). Full recomputation gives:
λ2 ≈0.3954, λπ
intra ≈0.3956, the nearest spectral value above the excited mode ηL ≈
0.4426, ˜λ2 ≈0.5297; the leakage ℓ≈0.0001 is positive, and the Temple compatibility
reading ℓ(ηL −R)/s2 ≈0.67 does not exceed one, consistent with the main inequalities of
Theorem One and Theorem Two. On the same chain, replacing the correct denominator
ηL −R ≈0.047 by |˜λ2 −λπ
intra| ≈0.134, the alternative denominator is smaller by a factor
of 2.85, the alternative-form upper bound ℓ≤s2/|˜λ2 −λπ
intra| is lowered by a factor of
1.9, and it is explicitly violated at the base chain. This example uses an explicit matrix
to verify that “the denominator must be a spectral gap of L” and does not perform any
other proof function; the non-improvability of the Temple constant one is independently
supported by the two-mode identity in Appendix A.1. High-precision recomputed values
and recomputation details for all readings in this example are given in Appendix A.2.
4
Geometric Bookkeeping: Model, Lemma, and The-
orem
4.1
Bookkeeping Model and Certified Dimension
A direction δ-tube in four-dimensional space is a right circular cylinder whose axis is a
unit direction, whose cross-section perpendicular to the axis is a three-dimensional ball
of radius δ, and whose length is one. The volume of a single tube is (4/3)πδ3.
An admissible family satisfies two admission conditions. First, the spherical angular
separation of any two tube directions is at least δ; directions are represented on a hemi-
sphere, so the angle lies in [δ, π/2]. Second, the number of tubes N satisfies that µ := Nδ3
lies in an interval [µmin, µmax] independent of δ, where µmin > 0. The second condition
excludes the degenerate case in which an approximately single-tube family presses the
certified dimension down to one.
13


<!-- page 14 -->

Direction set on S3
with δ-separation
δ-tubes T1, . . . , TN
in R4 with length 1
Second-order input data:
N and all pairwise inter-
section volumes |Ti ∩Tj|
Cauchy–Schwarz bookkeeping
bound from A and I2
Geometric controls: shell
packing on directions and inter-
section volume scale ≍δ4/ sin θ
Grouped weighted organizations choose a partition
G, compute Bc =
A2
c
Ac+2I2,c , and output maxc Bc
realize tubes
provides
Legend: blue boxes are the admissible-family inputs, green boxes are the bookkeeping inputs
and base inequality, orange collects the geometric estimates that drive the exponent, and purple
is the grouped output that defines the certified dimension.
Figure 2: Information flow in the four-dimensional tube bookkeeping model: what data are
used, what geometric bounds are allowed, and how grouping enters.
The input of the bookkeeping protocol is the number of tubes N, all pairwise intersec-
tion volumes, and the direction set. Direction separation is an admission condition of the
admissible family and belongs to the a priori data of the problem; bookkeeping organizes
lower bounds only through pairwise intersection volumes and shell counting, and does
not use single-point multiplicity, does not use joint incidences of three or more points,
and does not use the global spatial distribution shape of the tube family. Bookkeeping
outputs a lower bound for the volume of the union for every admissible family. If the
output is of order δ4−d, the certified dimension is said to be d.
The grouped weighted bookkeeping class allows an arbitrary choice of subset partition
G = {G1, . . . , Gm}, where the partition criterion may be direction, position, or any other
standard. For each group Gc, let Ac be the total volume of tubes in the group, and
let I2,c be the sum of pairwise intersection volumes within the group. The intra-group
Cauchy–Schwarz lower bound is
Bc =
A2
c
Ac + 2I2,c
.
The total output is the maximum of the group outputs Bc. The certified value is defined
as follows: take the infimum over admissible families, then take the supremum over
partitions, and read the exponent of the resulting output.
14


<!-- page 15 -->

4.2
Shell-Packing Lemma
Lemma 5 (Shell packing). Let a set of directions on S3 have pairwise angular separation
at least δ, and take hemisphere representatives. Then for each direction i,
∑︂
j̸=i
1
θij
≤7π2δ−3(1 + o(1)),
δ →0;
and the number of directions whose angular distance from i is less than 5δ does not exceed
2563.
Proof. The volume of a spherical cap is
V (r) = 4π
∫︂r
0
sin2 φ dφ = π(2r −sin 2r).
Taking r = δ/2, from δ −sin δ ≥19δ3/120 we obtain that every δ/2-cap has volume at
least πδ3/7.
Layering: the m-th layer consists of directions with angular distance in [mδ, (m+1)δ).
The δ/2-caps in the same layer are pairwise disjoint and lie in the latitude band
[max(0, (m −1/2)δ), (m + 3/2)δ].
The volume of this band does not exceed 8π(m+3/2)2δ3, hence the number of directions
Nm in the m-th layer satisfies
Nm ≤56(m + 3/2)2.
Within the layer, θij ≥mδ, hence
∑︂1
θij
≤56
δ
∑︂(m + 3/2)2
m
≤56
δ
(︃M 2
2
+ 23M
4
)︃
,
where M = π/(2δ)(1 + o(1)). Substitution gives the main term 7π2δ−3(1 + o(1)), and the
correction term is O(δ), relatively lower order.
Neighbor bound: the δ/2-caps in the 5δ-neighborhood are disjoint and are contained
in the latitude band [0, 13δ/2]. The volume of this band is at most
4π(13δ/2)3
3
.
Dividing by πδ3/7 gives 15379/6 < 2564, and taking the integer bound gives that the
number of neighbors does not exceed 2563. The lemma is proved.
4.3
Intersection Volume:
Exact Formula and General Upper
Bound
Lemma 6 (Exact intersection volume). Let the angle between the axis directions of two δ-
tubes be θ ∈(0, π/2]. If the two axes intersect transversely near their respective midpoints
and δ ≤tan(θ/2)/2, then the intersection volume is exactly
2πδ4
sin θ .
15


<!-- page 16 -->

Proof. Take the axis of the first tube to be e1, and the axis of the second tube to be
u = cos θ · e1 + sin θ · e2.
The squared distances from a point x to the two axes are respectively
x2
2 + x2
3 + x2
4
and
(x1 sin θ −x2 cos θ)2 + x2
3 + x2
4.
Fix (x1, x2). The common part of the two cross-section constraints in the (x3, x4)-plane
is a disk with squared radius
δ2 −max(x2
2, (x1 sin θ −x2 cos θ)2),
and when this is nonnegative its area is
π
(︁
δ2 −max(x2
2, (x1 sin θ −x2 cos θ)2)
)︁
.
When max ≤δ2, write
u−= x2,
v−= x1 sin θ −x2 cos θ,
so that |u−| ≤δ, |v−| ≤δ. Solving gives
x1 = v−+ u−cos θ
sin θ
,
hence |x1| ≤δ cot(θ/2) ≤1/2; similarly |x · u| ≤1/2, so the axial constraints do not
truncate the integration region.
The absolute value of the Jacobian determinant of the change of variables (x1, x2) ↦→
(u−, v−) is 1/ sin θ, and the integration region is the square [−δ, δ]2. Thus
V =
π
sin θ
∫︂∫︂
(δ2 −max(u2, v2)) du dv.
The two symmetric regions together give integral 2δ4, hence V = 2πδ4/ sin θ. The lemma
is proved.
Lemma 7 (General upper bound for arbitrary placement). For two arbitrarily placed
tubes, the intersection volume does not exceed 2πδ4/ sin θ.
Proof. Translate coordinates so that the axis of the first tube is e1 and its center is at
the origin, and the axis of the second tube passes through a point p. After fixing (x1, x2),
the common area of the two cross-sections does not exceed the area of the smaller disk
π
(︁
δ2 −max(u2
−, v2
−)
)︁
.
The Jacobian determinant is still 1/ sin θ; a nonzero intersection volume occurs only
within |u−| ≤δ and |v−| ≤δ; the axial constraints only truncate the integration region.
Hence the volume does not exceed the integral value in the exact-formula lemma. The
lemma is proved.
16


<!-- page 17 -->

Corollary 1. From sin θ ≥2θ/π, the intersection volume does not exceed π2δ4/θ; the
shell-packing version of the upper-bound kernel for a single direction pair is
∑︂
j̸=i
1
sin θij
≤7
2π3δ−3(1 + o(1)).
Proof. From sin θ ≥2θ/π, we have 1/ sin θ ≤π/(2θ). Summing over j̸ = i and using
∑︁1/θij ≤7π2δ−3(1 + o(1)) from the shell-packing lemma gives
∑︂
1
sin θij
≤π
2 · 7π2δ−3(1 + o(1)) = 7
2π3δ−3(1 + o(1)).
4.4
Theorem Three: Certified Dimension Is Exactly Two
Theorem 3 (Theorem Three: Certified dimension is exactly two). The certified dimen-
sion of grouped weighted Cauchy–Schwarz bookkeeping is exactly two: every admissible
family is certified at least at the order
16
63π2µδ2(1 −o(1)),
and there exists an admissible family such that the optimal output under any partition
does not exceed the order
16π
9 δ2(1 + o(1)).
Proof. First prove the lower bound.
The ungrouped partition belongs to the admissible class, and the supremum covers it.
By the general upper bound for intersection volumes and the sine-version shell packing,
I2 =
∑︂
i<j
|Ti ∩Tj| ≤2πδ4 ∑︂
i<j
1
sin θij
= 2πδ4 · 1
2
∑︂
i
∑︂
j̸=i
1
sin θij
≤2πδ4 · 1
2 · N · 7
2π3δ−3(1 + o(1)) = 7
2π4Nδ(1 + o(1)) = 7
2π4µδ−2(1 + o(1)).
Write A = ∑︁
i |Ti| = (4/3)πNδ3 = (4/3)πµ. The Cauchy–Schwarz lower bound gives
| ∪Ti| ≥
A2
A + 2I2
.
Since A is of constant order while I2 is of order µδ−2, we have A/(2I2) →0, hence
| ∪Ti| ≥A2
2I2
(1 −o(1)).
Substituting the upper bound for I2,
A2
2I2
≥
(16/9)π2µ2
2 · (7/2)π4µδ−2 = (16/9)π2µ2
7π4µδ−2
=
16
63π2µδ2.
17


<!-- page 18 -->

Therefore every admissible family is certified at least at the order
16
63π2µδ2(1 −o(1)), and
the certified dimension is at least two.
Now prove the upper bound.
Cap-clustered construction: take a δ-separated direction set inside a spherical cap of
radius 0.9. Direct integration of the cap volume gives approximately 2.595, and counting
disjoint caps gives the capacity window
0.62δ−3(1 + o(1)) ≤N ≤5.79δ−3(1 + o(1)).
All tubes pass through a common point, and their centers are placed at the common
point. Tube pairs with angle at least 5δ satisfy the applicability condition of the exact
formula in the intersection-volume lemma; for each direction there are at most 2563 near-
neighbor pairs, and each pair has intersection volume at most the volume of a single tube,
so the total contribution is O(Nδ3) = O(µ). The main term is Θ(µ2δ−2), and the relative
deviation is o(1).
For any group Gc of any partition, let Nc be the number of tubes in the group,
let Ac = (4/3)πNcδ3 be the sum of volumes in the group, and let I2,c be the sum of
intersection volumes in the group. We discuss two branches.
Small-cluster branch: Nc ≤5128. In this case
Bc ≤Ac = 4
3πNcδ3 ≤4
3π · 5128 · δ3 = O(δ3).
Large-cluster branch: Nc > 5128. The directions within the group are still δ-separated,
and shell packing holds for subsets. Define a near-neighbor pair as a tube pair with angle
less than 5δ; each direction has at most 2563 near neighbors, so the number of near-
neighbor pairs is at most 2563Nc/2. The total number of pairs is Nc(Nc −1)/2, hence
the number of far pairs is at least
Nc(Nc −1)
2
−2563Nc
2
= Nc(Nc −2564)
2
.
Since Nc > 5128, we have Nc −2564 > Nc/2, hence the number of far pairs is at least
N 2
c /4. Each far pair has intersection volume at least 2πδ4, hence
I2,c ≥N 2
c
4 · 2πδ4 = π
2 N 2
c δ4.
Therefore
Bc ≤A2
c
2I2,c
≤(16/9)π2N 2
c δ6
πN 2
c δ4
= 16
9 πδ2.
Combining the two branches, every group satisfies
Bc ≤max
(︃16
9 πδ2, O(δ3)
)︃
= 16
9 πδ2(1 + o(1)).
The total output is the maximum over groups, so under this partition the output does
not exceed 16
9 πδ2(1 + o(1)). Since this bound holds for any partition, the output under
the optimal partition also does not exceed 16
9 πδ2(1 + o(1)). Taking the infimum over
families, there exists an admissible family such that the optimal output does not exceed
16π
9 δ2(1 + o(1)).
Combining with the lower bound, the certified dimension is exactly two. Theorem Three
is proved.
18


<!-- page 19 -->

5
Unified Perspective and Open Problems
5.1
Shared Structure
The two results in the preceding two chapters follow the same three-stage argumentative
structure. In the first stage, the difference between the coarse-grained reading and the
true value is defined as a nonnegative remainder, and the remainder is proved to satisfy an
identity. In the second stage, the remainder is controlled by explicit metrics outside the
coarse-grained input. In the third stage, the limiting degeneration is checked, confirming
that when the classical conditions are restored, the general theory reduces exactly to the
classical criterion.
In the aggregation case, the nonnegative remainder is the leakage quantity
ℓ= λπ
intra −λ2 −(λπ
intra −˜λ2)+.
Its nonnegativity is supplied by two branches: when ˜λ2 ≥λπ
intra, the inclusion Zπ ⊂√π
⊥
together with the variational characterization directly gives λ2 ≤λπ
intra; when ˜λ2 < λπ
intra,
the π-weighted lift u = D1/2ι ˜f gives a unit vector u satisfying u ⊥√π and ⟨u, Lu⟩= ˜λ2,
and the variational characterization then gives λ2 ≤˜λ2. The two branches are exhaustive,
and the identity
˜λ2 −λ2 = (˜λ2 −λπ
intra)+ + ℓ
holds together with nonnegativity.
The explicit control of the remainder is accomplished by two hidden-structure metrics:
the range of exit probabilities from a cluster for states in the same cluster, δflow, and the
operator norm of the symmetrization defect, ρ. The cross block B = PZLPC satisfies
∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
.
When the nearest spectral value ηL above the excited mode is strictly larger than the
Rayleigh value R and R < µ3, the Temple inequality gives
ℓ≤
s2
ηL −R ≤∥B∥2
2
ηL −R;
when ηL does not exist, R is a repeated eigenvalue of L, or R = µ3 so that the Temple
denominator cannot provide a positive gap, the Weyl inequality gives the linear bound
ℓ≤∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
.
The denominator here must be a spectral gap of L; replacing ηL by an approximate
block-diagonal spectrum or by the two-mode difference generally cannot control the other
eigenvalue components in the residual.
Limit degeneration check: when δflow = 0 and ρ = 0, the chain satisfies detailed
balance and the partition is flow-consistent, ∥B∥2 = 0, hence ℓ= 0, and the identity
reduces to
˜λ2 −λ2 = (˜λ2 −λπ
intra)+,
namely the classical positive-part criterion.
19


<!-- page 20 -->

In the bookkeeping case, the remainder is located by a squeezing argument. The
lower-bound side uses Cauchy–Schwarz-type bookkeeping: for every admissible family,
| ∪Ti| ≥
A2
A + 2I2
,
where A is the total tube volume and I2 is the sum of pairwise intersection volumes. By
the intersection-volume upper bound and shell packing, I2 is controlled by 7
2π4µδ−2(1 +
o(1)), so the output is at least
16
63π2µδ2(1 −o(1)).
The upper-bound side uses the cap-clustered construction: take a δ-separated direction
set inside a spherical cap of radius 0.9, with all tubes passing through a common point.
For any partition, the group output in the small-cluster branch is O(δ3); in the large-
cluster branch, near-neighbor pairs are at most 2563 per direction, and far pairs have
intersection volume at least 2πδ4, so the group output does not exceed 16
9 πδ2(1 + o(1)).
The total output is the maximum over groups, so the optimal output of this family under
any partition does not exceed
16π
9 δ2(1 + o(1)).
Combining with the lower bound, the certified dimension of grouped weighted Cauchy–
Schwarz bookkeeping is exactly two. Limit degeneration check: without grouping, the
lower-bound side is exactly the naive Cauchy–Schwarz output; grouping cannot improve
the exponent, which shows that the source of exponent two is the data resolution of
pairwise intersection volumes plus shell counting itself, rather than the grouping technique
of bookkeeping.
The common interpretation of the two results is: the precision loss of coarse-graining
is explicitly controlled by hidden structures outside the input resolution. In the aggre-
gation case, these are deviations from detailed balance and flow inconsistency; in the
bookkeeping case, these are joint incidences of three or more points. Both theorems are
model-level diagnostic theorems: the former quantitatively dissects the failure part of
the aggregation criterion, and the latter pins down the resolution ceiling of the weakest
bookkeeping data; neither touches the upper or lower bounds of the higher-dimensional
Kakeya conjecture itself.
5.2
Current Form of the Theorems and Proof Boundaries
The current form of the leakage theorem contains three components that are definitely
established. First, the nonnegativity and identity of the leakage quantity hold for any
finite irreducible chain and any partition, and the two branches of nonnegativity are
closed by the variational characterization and the π-weighted lift. Second, when ηL > R
and R < µ3, the quadratic upper bound given by the Temple inequality holds; when ηL
does not exist, in the repeated-root degeneration, or when R = µ3, the linear bound given
by the Weyl inequality holds. Third, in the limit of detailed balance and flow consistency,
the identity reduces exactly to the classical positive-part criterion.
The constant structure of Theorem Two (1) is
√
k(δflow + ρ)
√˜πmin
.
20


<!-- page 21 -->

The factor 1/√˜πmin here comes from the normalization of the orthonormal basis eC =
uC/√˜πC of Csym: the columns of the cross block B are computed with respect to eC, and
the irreversibility channel and the flow-inconsistency channel, after expansion in the same
basis, retain the cluster stationary-mass factor. This factor legally exists in the current
proof and cannot be directly removed by a finer inequality. Removing the 1/˜πmin and
√
k
factors requires a new mechanism, not merely a finer inequality. This is the boundary of
the current form of Theorem Two, not a hidden assumption.
The Temple constant one cannot be improved on the equality family. On a closed
subspace containing only two spectral points, ℓ(ηL−R) = s2 holds exactly, so the constant
structure of the quadratic upper bound cannot be further improved by the same residual
estimate. This equality is independently verified by an explicit three-state chain and does
not rely on asymptotic approximation.
The current form of the bookkeeping theorem also has clear boundaries. The lower-
bound constant 16/(63π2) is given directly by the general upper bound for intersection
volumes and the sine version of shell packing; the upper-bound constant 16π/9 is directly
supported by the group-output estimate in the large-cluster branch. The upper-bound
constant directly supported by the proof is 16π/9, and the upper-bound constant win-
dow has not been optimized for tightness. The statement that the certified dimension is
exactly two is a conclusion valid within the bookkeeping model; the model declaration
precedes the theorem statement, direction separation is an admission condition of admissi-
ble families, and bookkeeping organizes lower bounds only through pairwise intersection
volumes and shell counting, without using single-point multiplicity, joint incidences of
three or more points, or the global spatial distribution shape.
5.3
Open Problems
First, the degenerate behavior of the spectral leakage quantity when its denominator
tends asymptotically to zero is unproved. Numerical evidence suggests that the leakage
quantity decays faster than any power in this limit, but this is heuristic evidence and
does not constitute a theorem. A new mechanism is needed to control the distribution
of the residual spectral support as ηL −R tends to zero, in order to give a quantitative
rate.
Second, removing the 1/˜πmin and
√
k factors requires a new mechanism. The current
proof gives column–Frobenius control of the cross block B; when the cluster stationary
masses are highly nonuniform, the 1/√˜πmin factor may reflect a genuine structural de-
pendence, or it may be absorbed by a finer weighted operator norm or by inter-cluster
coupling structure. Both possibilities are undecided, and constant optimization cannot
replace structural analysis.
Third, the upper-bound constant window has not been optimized.
The constant
directly supported by the upper-bound side of the bookkeeping theorem is 16π/9; whether
there exists a smaller upper-bound constant for admissible families requires a refined
estimate of the sin θ distribution inside the cap cluster together with full-point machine
checking, and the current proof text does not support a stronger constant statement.
Fourth, the certified values of position-weighted and adaptively weighted bookkeeping
organizations are open.
The grouped weighted bookkeeping class allows an arbitrary
subset partition, and the total output is the maximum over groups; if position weighting
introduces global spatial distribution information of the tube family, it may change the
21


<!-- page 22 -->

relation between data resolution and the certified exponent. Whether a more general
admissible bookkeeping class has a uniform ceiling of exponent two is likewise open.
Fifth, extending the spectral leakage framework to non-finite state spaces requires con-
trol of infinite-dimensional boundary terms. The form is expected to be preserved: the
four-stage structure—nonnegative remainder, identity, explicit metric control, and limit
degeneration check—can be formally transferred; however, the constant structure, spec-
tral gap positivity, and compactness conditions need to be re-established in the infinite-
dimensional case, and no claim beyond finite-dimensional evidence is made here.
5.4
Methodological Boundaries
The quantitative conclusions of this chapter and the preceding two chapters are valid
within explicit models.
Numerical readings serve only for calibration at the level of
constants and do not support any theorem statement; theorem statements are supported
by the proof text, and numerical protocols can be independently recomputed from the
definitions in the text. Multiple rounds of revision and machine checking are the authors’
self-audit; passing machine checks does not mean that the theorems are free of gaps;
external independent review is a necessary step before closure. This boundary registration
does not weaken the proved conclusions, but it limits their scope of applicability: a
diagnostic theorem valid within a model is not equivalent to a complete classification
of more general coarse-graining problems, and each item in the list of open problems
requires an independent proof or counterexample, and cannot be automatically derived
from the existing identities and upper bounds.
6
Conclusion
This paper establishes two model-level quantitative theories concerning the precision loss
of coarse-grained readings: the spectral leakage theorem for Markov chain aggregation,
and the bookkeeping certification theorem for four-dimensional direction-separated tube
families. The two theories share the same argumentative paradigm: first define the error
as a nonnegative remainder and prove that it satisfies an identity; then explicitly control
the remainder by hidden structures outside the coarse-grained input; finally check the
limit degeneration when the classical conditions are restored. The conclusions are stated
below in three layers—“established unconditionally,” “established under conditions,” and
“undecided boundaries”—together with the scope of applicability and methodological
boundaries.
6.1
Conclusions Established Unconditionally
First, the nonnegativity and identity of the leakage quantity hold for any finite irreducible
transition matrix and any state partition. The leakage quantity is defined as
ℓ= λπ
intra −λ2 −(λπ
intra −˜λ2)+,
22


<!-- page 23 -->

and its nonnegativity is proved by exhausting two branches: when ˜λ2 ≥λπ
intra, the inclu-
sion Zπ ⊂√π
⊥together with the variational characterization directly gives λ2 ≤λπ
intra;
when ˜λ2 < λπ
intra, the π-weighted lift
u = D1/2ι ˜f,
ui = √πi ˜fC(i),
gives a unit vector u satisfying u ⊥√π and ⟨u, Lu⟩= ˜λ2, and the variational characteri-
zation then gives λ2 ≤˜λ2. Combining the two branches gives
˜λ2 −λ2 = (˜λ2 −λπ
intra)+ + ℓ.
This identity is the basis of all subsequent quantitative control; its proof uses only the
finite-dimensional variational characterization and the weighted structure of the partition,
and does not rely on any unproved external input.
Second, the column–Frobenius control of the cross block holds. Let Csym = Z⊥
π , with
orthonormal basis
eC = uC
√˜πC
,
uC = (√πi1i∈C),
and the cross block B = PZLPC satisfies
∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
.
The key to the proof is column-by-column estimation: for v ∈Zπ, split ⟨v, LeC⟩into
the flow-inconsistency channel and the irreversibility channel; the former uses the zero
sum of v on each cluster to eliminate constants and controls the range by δflow, while
the latter controls the operator norm by ρ. After the two channels are expanded in the
same orthonormal basis, the factor 1/√˜πC remains in the column bound, and Frobenius
summation gives the factor 1/√˜πmin.
This factor legally exists in the current proof
structure and is not a consequence of notational choice.
Third, the quadratic upper bound and the linear bound for leakage hold. When the
nearest spectral value ηL above the excited mode is strictly larger than the Rayleigh value
R and R < µ3, the Temple inequality gives
ℓ≤
s2
ηL −R ≤∥B∥2
2
ηL −R;
when ηL does not exist, R is a repeated eigenvalue, or R = µ3, the Weyl inequality gives
the linear bound
ℓ≤∥B∥2 ≤
√
k(δflow + ρ)
√˜πmin
.
The residual structure in both branches satisfies s ≤∥B∥2: the residual in Branch 1 is
PCLv, and the residual in Branch 2 is PZLu, the latter given by the macroscopic eigen
equation PCLu = ˜λ2u. The Temple constant one can be equality on a closed subspace
containing only two spectral points, so the constant structure of the quadratic upper
bound cannot be further improved by the same residual estimate.
Fourth, the limit degeneration holds. When δflow = 0 and ρ = 0, the chain satisfies
detailed balance and the partition is flow-consistent, ∥B∥2 = 0, hence ℓ= 0, and the
identity reduces to
˜λ2 −λ2 = (˜λ2 −λπ
intra)+,
23


<!-- page 24 -->

namely the classical positive-part criterion. This degeneration is exact, not asymptotic.
Fifth, the bookkeeping certification theorem holds within the explicit model.
For
four-dimensional direction-separated tube families, grouped weighted Cauchy–Schwarz
bookkeeping, which organizes lower bounds only through pairwise intersection volumes
and shell counting, has certified dimension exactly two: every admissible family is certified
at least at the order
16
63π2µδ2(1 −o(1)),
and there exists an admissible family such that the optimal output under any partition
does not exceed
16π
9 δ2(1 + o(1)).
The lower bound is given by the general upper bound for intersection volumes and the sine
version of shell packing; the upper bound is given by the cap-clustered construction, in
which there are at most 2563 near-neighbor pairs per direction, far pairs have intersection
volume at least 2πδ4, the small-cluster branch output is O(δ3), and the large-cluster
branch output does not exceed 16
9 πδ2. The upper-bound constant directly supported by
the proof is 16π/9.
6.2
Conclusions Established under Conditions
The quadratic upper bound in the spectral leakage theorem depends on the Temple
condition ηL > R and R < µ3. Here ηL must be the nearest value in the spectrum of L
that is strictly larger than R; replacing ηL by an approximate block-diagonal spectrum
or by the two-mode difference |˜λ2 −λπ
intra| generally cannot control the other eigenvalue
components in the residual. When the Temple condition fails, the conclusion degenerates
to the linear bound rather than the quadratic bound. This condition is not a technical
assumption but a structural prerequisite of the Temple method.
The conclusion of the bookkeeping theorem depends on the explicit declaration of
the bookkeeping model: direction separation is an admission condition of admissible
families; bookkeeping organizes lower bounds only through pairwise intersection volumes
and shell counting, and does not use single-point multiplicity, joint incidences of three
or more points, or the global spatial distribution shape of the tube family; admissible
families satisfy that µ = Nδ3 lies in a compact interval independent of δ. The statement
that the certified dimension is exactly two is a conclusion valid within this model; whether
more general bookkeeping classes outside the model have the same ceiling is outside the
scope of this paper.
Neither theorem touches the upper or lower bounds of the higher-dimensional Kakeya
conjecture itself. The spectral leakage theorem is a quantitative dissection of the Markov
chain aggregation criterion; the bookkeeping theorem is a model-level diagnosis of the
resolution ceiling of second-order data. Both are diagnostic theorems, not a complete
classification of more general coarse-graining problems.
6.3
Undecided Boundaries
First, the degenerate behavior of the spectral leakage quantity when its denominator
tends asymptotically to zero is unproved. Numerical evidence suggests that the leakage
24


<!-- page 25 -->

quantity decays faster than any power in this limit, but this is heuristic evidence and
does not constitute a theorem. A new mechanism is needed to control the distribution
of the residual spectral support as ηL −R tends to zero, in order to give a quantitative
rate.
Second, removing the 1/˜πmin and
√
k factors requires a new mechanism. The cur-
rent proof gives column–Frobenius control of the cross block; when the cluster stationary
masses are highly nonuniform, the 1/√˜πmin factor may reflect a genuine structural de-
pendence, or it may be absorbed by a finer weighted operator norm or by inter-cluster
coupling structure. Both possibilities are undecided, and constant optimization cannot
replace structural analysis.
Third, the upper-bound constant window has not been optimized.
The constant
directly supported by the upper-bound side of the bookkeeping theorem is 16π/9; whether
there exists a smaller upper-bound constant for admissible families requires a refined
estimate of the sin θ distribution inside the cap cluster together with full-point machine
checking, and the current proof text does not support a stronger constant statement.
Fourth, the certified values of position-weighted and adaptively weighted bookkeeping
organizations are open.
The grouped weighted bookkeeping class allows an arbitrary
subset partition, and the total output is the maximum over groups; if position weighting
introduces global spatial distribution information of the tube family, it may change the
relation between data resolution and the certified exponent. Whether a more general
admissible bookkeeping class has a uniform ceiling of exponent two is likewise open.
Fifth, extending the spectral leakage framework to non-finite state spaces requires
control of infinite-dimensional boundary terms. The four-stage structure—nonnegative
remainder, identity, explicit metric control, and limit degeneration check—can be formally
transferred; however, the constant structure, spectral gap positivity, and compactness
conditions need to be re-established in the infinite-dimensional case, and no claim beyond
finite-dimensional evidence is made here.
6.4
Methodological Boundaries and Scope of Applicability
The quantitative conclusions of this paper are valid within explicit models. Numerical
readings serve only for calibration at the level of constants and do not support any
theorem statement; theorem statements are supported by the proof text, and numerical
protocols can be independently recomputed from the definitions in the text. Multiple
rounds of revision and machine checking are the authors’ self-audit; passing machine
checks does not mean that the theorems are free of gaps; external independent review is
a necessary step before closure.
This boundary registration does not weaken the proved conclusions, but it limits their
scope of applicability: a diagnostic theorem valid within a model is not equivalent to a
complete classification of more general coarse-graining problems, and each item in the
list of open problems requires an independent proof or counterexample, and cannot be
automatically derived from the existing identities and upper bounds. The value of the two
theorems lies in the verifiable quantitative structure they provide: the leakage quantity
is decomposed into a classical criterion term and a nonnegative leakage term, and the
leakage term is explicitly controlled by two hidden-structure metrics; the bookkeeping
output is squeezed to the order δ2, and grouping cannot improve the exponent. These
structures are the starting point for subsequent work, not the endpoint.
25


<!-- page 26 -->

Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Kemeny, John G., and J. Laurie Snell. Finite Markov Chains. Princeton, NJ: D. Van
Nostrand, 1960.
[2] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 98 (1973): 298–305.
[3] Buchholz, Peter. “Exact and Ordinary Lumpability in Finite Markov Chains.” Jour-
nal of Applied Probability 31, no. 1 (1994): 59–75.
[4] Levin, David A., Yuval Peres, and Elizabeth L. Wilmer. Markov Chains and Mixing
Times. Providence, RI: American Mathematical Society, 2009.
[5] Montenegro, Ravi, and Prasad Tetali. “Mathematical Aspects of Mixing Times in
Markov Chains.” Foundations and Trends in Theoretical Computer Science 1, no. 3
(2006): 237–354.
[6] Besicovitch, Abram S. “On Kakeya’s Problem and a Similar One.” Mathematische
Zeitschrift 27, no. 1 (1928): 312–320.
[7] Wolff, Thomas. “An Improved Bound for Kakeya Type Maximal Functions.” Revista
Matem´atica Iberoamericana 11, no. 3 (1995): 651–674.
[8] Katz, Nets Hawk, and Terence Tao. “New Bounds for Kakeya Problems.” Journal
d’Analyse Math´ematique 87 (2002): 231–263.
[9] Wang, Hong, and Joshua Zahl. “Volume Estimates for Unions of Convex Sets, and
the Kakeya Set Conjecture in Three Dimensions.” arXiv:2502.17655 (2025).
[10] Temple, George. “The Theory of Rayleigh’s Principle as Applied to Continuous
Systems.” Proceedings of the Royal Society A 119, no. 782 (1928): 276–293.
[11] Stewart, G. W., and Ji-guang Sun. Matrix Perturbation Theory. Boston: Academic
Press, 1990.
[12] Chung, Fan R. K. Spectral Graph Theory. Providence, RI: American Mathematical
Society, 1997.
[13] Meyn, Sean P., and Richard L. Tweedie. Markov Chains and Stochastic Stability.
London: Springer-Verlag, 1993.
[14] Katz, Nets Hawk, and Terence Tao. “Recent Progress on the Kakeya Conjecture.”
arXiv:math/0010069 (2000).
26


<!-- page 27 -->

[15] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation.” Zenodo, 2026.
[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries.” Zenodo, 2026.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation.” Zenodo, 2026.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping Re-
calculation of the Four-Dimensional Kakeya Combinatorial Ceiling.” Zenodo, 2026.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta Truncation
and the Three-Layer Rigid Architecture.” Zenodo, 2026.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification.” Zenodo, 2026.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary.” Zenodo, 2026.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of Injec-
tivity at the Budget Crossing.” Zenodo, 2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[26] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
[27] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
[28] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation O: The Certified
Value of the Four-Dimensional Kakeya Second-Order Cauchy–Schwarz Bookkeeping
Is Exactly Two, and the Calibration of the Necessity of Third-Order Data.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23258251.
27


<!-- page 28 -->

Appendix A: Explicit Constructions and Counterex-
ample Families
A.0 Computation Conventions and Ledger
All matrices in this appendix are transition matrices, that is, row sums are one and entries
are nonnegative; spectral quantities are computed directly according to the definitions
in the main text; readings are given to four decimal places; symmetric matrices are
subjected to dense eigenvalue decomposition; residuals are computed directly by matrix–
vector multiplication, without intermediate approximation.
The ledger is disclosed before the readings, and states are divided into three classes.
A passed item refers to a construction for which machine checking has been completed
and consistency has been verified; a pending item refers to a construction that has been
registered but whose recomputation or delivery has not yet been completed, and before
recomputation or delivery its readings retain the status of “registered values” and must
not be silently read as recomputed values; a not-started item refers to a construction for
which the explicit matrix has not yet been delivered. Pending items must be completed
in order before the file is locked, after which the readings are backfilled and the status is
updated.
A-0 (passed): All readings, nonnegativity, and equality identities of the three-state
two-mode system in A.1 passed machine checking, and the core ratio was verified to the
order of 10−10; recomputing with the four-decimal printed matrix gives core ratio 1.0000,
and the deviation from exact equality at the structural level is within printing precision.
A-1 (recomputed this time, passed): All readings of the printed matrix in A.2 have
been recomputed, including the spectrum, λ2, λπ
intra, ηL, ˜λ2, the leakage quantity, the
excited-mode residual, the Temple compatibility reading, and the violation factor of the
alternative denominator; the identity-level check of construction validity tr(L) = 4 −
tr(A) ≈1.4978 is consistent with the reported spectrum. The original pending entry A-1
(full-reading recomputation of the rounded matrix) is closed with this recomputation,
and A.2 is finalized based on the recomputed readings of the printed matrix.
A-2 (closed): The two-mode equality statement guarded by the original pending entry
A-2 (Z-minimality) is withdrawn with the re-solution of the base chain: recomputation
shows that the spectral support of the intra-cluster minimal mode of the printed matrix
is dominated by the second eigenmode, and the two-mode closed structure does not hold.
The function of this statement is independently undertaken by the two-mode identity in
A.1, and the pending entry is closed.
Event registration: The spectral data of the original construction in A.2 and the
printed matrix break at the transcription layer—the trace of the reported spectrum
(0, 1.2886, 1.3333, 1.7063) is 4.3282 > 4 = n, violating the identity tr(L) = n −tr(A) ≤n
(SA is similar to the stochastic matrix A, whose trace is nonnegative), and therefore
it cannot be the spectrum of the defined operator. The spectral-data inversion route is
withdrawn, and this break is intercepted as a standing clause by clause two (identity-level
check) of the assembly self-check in B.0.
Pending entry A-3: The explicit matrices for Batch Two (intermediate spectral family)
and Batch Three (Weyl degenerate family) have not been delivered, and their readings
temporarily follow the registered values in the main text and this appendix; upon delivery,
they must be backfilled together with the full-point verification that “the core ratio under
28


<!-- page 29 -->

the corrected denominator does not exceed one.”
Withdrawal registration: The readings “parameter tends to zero equality” and “strong
perturbation point 0.989” of the original interpolation family are withdrawn with the re-
solution of the base chain, are placed on the reconstruction list in Appendix B, and will
be backfilled after reconstruction.
A.1 Two-Mode Closed System: Equality Witness for the Temple
Constant
Lemma 8 (Two-mode identity). For any finite irreducible chain and any partition, sup-
pose the excited-mode unit vector u is orthogonal to √π, and the spectral support of u with
respect to L contains only two eigenvalues µa < µb, where µa is the second eigenvalue of
L (µa = λ2), and µb is the nearest value in the spectrum strictly larger than R. Write
R = ⟨u, Lu⟩and s = ∥Lu −Ru∥2. Then
R −λ2 =
s2
µb −R =
s2
ηL −R.
When u is the intra-cluster minimal mode (Branch 1) or the macroscopic minimal mode
(Branch 2), ℓ(ηL −R) = s2 holds exactly.
Proof. Write u = cava+cbvb, with c2
a+c2
b = 1. Then R = µac2
a+µbc2
b. Direct computation
gives
s2 = (µb −µa)2c2
ac2
b,
and
µb −R = (µb −µa)c2
a.
Dividing the two equations gives
s2
µb −R = (µb −µa)c2
b = R −µa.
By the assumption µa = λ2, we obtain R −λ2 = s2/(µb −R); by the assumption that
µb is the nearest spectral value above R, ηL = µb, hence R −λ2 = s2/(ηL −R). When u
is the Branch 1 excited mode, ℓ= R −λ2 (in this case ˜λ2 ≥λπ
intra = R); when u is the
Branch 2 excited mode, take the π-weighted lift
u = D1/2ι ˜f,
ui = √πi ˜fC(i),
where ˜f is a unit eigenvector of the macroscopic symmetrized matrix ˜A on 1⊥
˜π . By the
lifting lemma in the main text, u is a unit vector, u ⊥√π, ⟨u, Lu⟩= ˜λ2 = R, and by the
identity in Theorem One, ℓ= ˜λ2−λ2 = R−λ2, ηL = µb. In both cases ℓ(ηL−R) = s2.
Explicit three-state chain. States {1, 2, 3}, partition {1, 2} | {3}, and the three
transition rows are respectively
(0.0000, 0.6667, 0.3333),
(0.4000, 0.0000, 0.6000),
(0.2500, 0.7500, 0.0000).
29


<!-- page 30 -->

The stationary distribution is π = (0.2500, 0.4167, 0.3333). Machine-checked readings
are: the spectrum of L is (0, 1.2764, 1.7236); λ2 = 1.2764; λintra and ˜λ2 are both 1.5000,
exactly equal; ηL = 1.7236; residual s = 0.2236; leakage ℓ= 0.2236; δflow = 0.2667,
ρ = 0.0000; core ratio ℓ(ηL −R)/s2 = 1.0000000000.
Three remarks. First, this chain is reversible but flow-inconsistent, and the leakage
is driven entirely by flow inconsistency, consistent with the limit check in the main text.
Second, ˜λ2 = λintra lies exactly on the boundary between Branch 1 and Branch 2, and
the equality equations of the two branches are witnessed simultaneously on the same set
of readings. Third, in the three-state chain, any vector orthogonal to √π whose Rayleigh
value is strictly less than µ3 automatically satisfies the two-mode assumption of Lemma
A.1 (the spectral support is {µ2, µ3}, µa = λ2, µb = ηL); the degenerate direction u = v3
makes R = µ3, above which there is no spectral value, and is excluded by the existence
of µb in the lemma assumption. The Rayleigh value 1.5000 of the excited mode of this
chain is strictly less than 1.7236 = µ3, so the equality of Lemma A.1 holds exactly for
this chain, and the non-improvability of the Temple constant one is directly verified by
an explicit matrix rather than supported only by numerical approximation.
Footnote (printing precision). The core ratio 1.0000000000 reported in the third
remark is the printed reading for the unrounded construction; recomputing directly with
the four-decimal printed matrix gives core ratio 1.0000, and the deviation from exact
equality at the structural level is within printing precision. The equality of Lemma A.1
holds exactly for the unrounded construction.
A.2 Explicit Zero Point for the Alternative-Denominator Coun-
terexample (Batch One)
This chain is the four-state chain cited in Structural Example Three of the main text,
with partition {1, 2} | {3, 4}. The four transition rows are respectively
(0.6441, 0.0490, 0.2869, 0.0200),
(0.0933, 0.4120, 0.4564, 0.0383),
(0.0861, 0.0719, 0.8254, 0.0166),
(0.0796, 0.0799, 0.2198, 0.6207).
The stationary distribution is π ≈(0.1957, 0.1028, 0.6523, 0.0492); the chain is nearly re-
versible, and πiPij and πjPji agree within four-decimal precision. Full-reading recompu-
tation (residuals computed directly by matrix–vector multiplication) gives: the spectrum
of L is (0, 0.3954, 0.4426, 0.6597); λ2 = 0.3954; λπ
intra = 0.3956; ηL = 0.4426; ˜λ2 = 0.5297;
the high-precision recomputed value of the leakage ℓis approximately 1.32 × 10−4 (the
four-decimal reading in the main text is 0.0001), positive and with positivity holding
above printing precision; δflow = 0.1878; the high-precision recomputed value of ρ is ap-
proximately 3.2×10−5, appearing as zero within four-decimal precision; the excited-mode
residual is s = 0.0030, and the Temple compatibility reading ℓ(ηL −R)/s2 ≈0.67, not
exceeding one; the linear bound of Theorem Two (3) is
√
k(δflow + ρ)/√˜πmin ≈0.49,
with a margin of more than three orders of magnitude, likewise consistent with the main
inequality; the identity-level check of construction validity tr(L) = 4 −tr(A) ≈1.4978 is
consistent with the reported spectrum. All the above readings are recomputed values.
30


<!-- page 31 -->

Explicit violation of the alternative form. Taking |˜λ2 −λπ
intra| ≈0.134 as the
denominator, the core ratio has denominator smaller by a factor of 2.85 than the correct
denominator ηL −λπ
intra ≈0.047; after accounting for the Temple compatibility reading
0.67, the alternative-form upper bound ℓ≤s2/|˜λ2 −λπ
intra| is lowered by a factor of 1.9
and is explicitly violated at the base chain. The statement that “the denominator must
be a spectral gap of L” is verified by direct recomputation of the explicit matrix and does
not rely on an asymptotic family.
Remark. This chain was formerly constructed by spectral-data inversion; after tran-
scription to four decimal places, the reported spectrum systematically deviates from the
printed matrix, and the deviation is diagnosed at the identity level (the spectral-data
inversion route is withdrawn; see the event registration in A.0). This chain is finalized
based on the printed matrix, and all readings are recomputed values; the original inter-
polation family is withdrawn with the re-solution of the base chain, its Temple equality
function is independently undertaken by A.1, and the failure function of the alternative
denominator is undertaken by the recomputed readings of this chain, with no functional
gap.
A.3 Intermediate Spectral Family (Batch Two): Pending Section
The explicit construction in this section has not been delivered and is registered as pend-
ing entry A-3. Delivery must satisfy: six states and three clusters, with intra-cluster
conductance 0.5 and inter-cluster conductances of type 0.02/0.2/0.02; base-chain read-
ings ˜λ2 = 0.181, macroscopic second-smallest mode 0.894, λintra = 1.532; and two verifi-
cation goals. First, at the base chain, the upper bound with denominator λintra −˜λ2 is
violated, the corrected denominator is the nearest value 0.894 above R in the spectrum
of L, and the intervention of the macroscopic second-smallest mode is the mechanism of
this counterexample. Second, at the strong perturbation point the core ratio with the
corrected denominator is approximately 0.33. Before delivery, the above readings follow
the registered values in the main text and this appendix.
A.4 Weyl Degenerate Family (Batch Three): Pending Section
The explicit construction has not been delivered and is registered as pending entry A-3.
Delivery must give an explicit chain with ˜λ2 = λintra exactly equal, with positive leakage,
with ℓ/∥B∥2 not exceeding 0.05, and with the two spectral readings printed as equal,
verifying the linear bound ℓ≤∥B∥2 of the degenerate branch of Theorem Two in the
main text.
A.5 Summary
A.1 The two-mode closed system supports “the Temple constant one cannot be improved
(exact equality),” and the machine-check status is passed (A-0).
A.2 The explicit four-state chain supports “the denominator must be a spectral gap
of L (the alternative form is explicitly violated),” and the readings are recomputed values
(A-1, including the identity-level check).
31


<!-- page 32 -->

A.3 The intermediate spectral family supports “the denominator λintra −˜λ2 is not
valid; the strong-perturbation corrected ratio is 0.33,” pending entry A-3.
A.4 The Weyl degenerate family supports “the linear bound ℓ≤∥B∥2 of the degen-
erate branch,” pending entry A-3.
In the summary table, the pending A-3 row must not be changed to passed before
delivery; the A.1 and A.2 rows have passed and are not changed by the pending status
of A.3 and A.4.
Appendix B: Numerical Protocols
B.0 Three-Layer Structure
All numerical work in this protocol is executed in three layers in order: assembly self-
check, cross-validation, and readings.
The assembly self-check is executed with point-by-point assertions and contains two
standing clauses. Clause one: for each test point, the residual norm of the excited mode
must not exceed the norm of the coupling block; this clause is used to intercept assembly
errors, once intercepted a historical assembly error, and has been standing since then.
Clause two: the spectral readings reported by each explicit construction must first pass
the identity-level check tr(L) = n−tr(A) (whose direct corollary is that the spectral trace
does not exceed n); this clause is the first-layer machine check of explicit constructions,
precedes all numerical readings, and is used to intercept breaks at the transcription layer
of constructions.
Cross-validation uses closed-form readings or already-verified readings as anchors to
calibrate the pipeline, and readings are produced only after cross-validation passes. A
valid cross-validation anchor must satisfy two conditions: first, the anchor value comes
from a closed-form derivation or an already machine-checked construction; second, the
anchor value does not depend on a registered value that has not yet been recomputed.
Using an unrecomputed registered value for cross-validation does not constitute indepen-
dent calibration; it is equivalent to self-certification, and such anchors are registered as
“assembly self-check passed, numerical cross-validation pending,” and are converted to
valid anchors only after the corresponding deliverables are backfilled. Readings are the
numerical values entering the main text and appendices; they serve only for constant
calibration and do not support any theorem statement, and each reading can be indepen-
dently recomputed from this protocol. Passing the preceding layer is the prerequisite for
the legitimacy of readings in the next layer; a pending cross-validation does not block the
registration of readings, but it blocks the claim that “cross-validation has all passed.”
B.1 Protocol One (Spectral Leakage Calibration)
The symmetrized Laplacian is explicitly constructed from the stationary distribution
and then densely diagonalized; the intra-cluster subspace is explicitly constructed by an
orthonormal basis matrix, and its restricted matrix and eigenvectors are obtained by
symmetric eigenvalue decomposition; residuals are computed directly by matrix–vector
32


<!-- page 33 -->

multiplication; the macroscopic chain is constructed by aggregating total flows; δflow and
ρ are computed directly from their definitions.
Family One: convex combinations of reversible flow-consistent base chains and ir-
reversible chains, with thirteen logarithmically uniform interpolation points; power-law
calibration readings: the power-law exponent of the leakage quantity with respect to ρ
is approximately 1.99, and ℓ/ρ2 stabilizes between 0.46 and 1.16 (registered values, to be
backfilled after rerunning the base chain). The originally registered asymptotic Temple
core-ratio readings of this family and the registered readings of the original construction
in Appendix A.2 belong to the same base chain, and are withdrawn with the finaliza-
tion of A.2 by recomputation using the printed matrix; the Temple equality property is
independently undertaken by A.1.
Family Two: flow-inconsistency perturbations of reversible flow-consistent base chains,
with seven uniform points; power-law exponent approximately 2.10, and the ratio stabi-
lizes between 0.67 and 1.26.
Family Three (counterexample family, containing three batches; explicit matrices in
Appendix A). Batch One: the explicit matrix and full readings of the near-degenerate
base chain are given in Appendix A.2 (recomputation of the printed matrix passed; pend-
ing entries A-1 and A-2 closed); the alternative form |˜λ2 −λπ
intra| is explicitly violated at
the base chain (its denominator is smaller by a factor of 2.85 than the correct denominator
ηL−λπ
intra, and after accounting for the Temple compatibility reading 0.67, the alternative
upper bound is lowered by a factor of 1.9); the core ratio under the corrected denominator
is approximately 0.67, not exceeding one. Batch Two: six-state three-cluster intermedi-
ate spectral family (intra-cluster conductance 0.5, inter-cluster type 0.02/0.2/0.02, base
chain ˜λ2 ≈0.181, macroscopic second-smallest mode ≈0.894, λintra ≈1.532), verifying
the failure of the denominator λintra −˜λ2 when the macroscopic second-smallest mode in-
tervenes; the core ratio at the strong perturbation point under the corrected denominator
is approximately 0.33 (explicit matrix pending entry A-3). Batch Three: degenerate-point
family with ˜λ2 = λintra, verifying the Weyl degenerate bound ℓ≤∥B∥2, with ratio ℓ/∥B∥2
not exceeding 0.05 (explicit matrix pending entry A-3). Before the explicit matrices of
Batches Two and Three are delivered, they retain the status of registered values; before
the full-point verification of A-3 is backfilled, the readings involving Batches Two and
Three in the main text are not changed to checked.
Family Four: two hundred random chains with four to six states, half reversible and
half irreversible, with random partitions; nonnegativity of leakage passes globally; on the
degenerate family, the leakage tends to zero faster than any power.
B.2 Protocol Two (Bookkeeping Calibration)
On the S3 hemisphere, δ-separated direction sets with separation threshold 0.1 and size
128, of three types: random greedy inside a spherical cap, random greedy on the whole
hemisphere, and normalized integer-quadruple lattice points. For each type and for group
numbers 1, 2, 4, 8, 16, partition by nearest direction center (three random seeds), and
output according to the Cauchy–Schwarz formula with shell-packing upper bounds as
input, taking the maximum over seeds. Readings: the cap-clustered and uniform types
both have output of order δ2 under any group number, and the ratio of output to δ2
stabilizes between 0.91 and 2.11; as the group number increases, the output decreases
monotonically with no exponent gain; sub-cap scaling confirms that subgroup outputs
33


<!-- page 34 -->

have the same constant order as the whole family.
B.3 Protocol Three (Cross-Validation)
The valid cross-validation anchor for the spectral pipeline is the closed-form reading of
the reversible flow-consistent base chain: ˜λ2 = 1.6, λintra = 0.4, leakage 0. This anchor
comes from closed-form derivation and an already machine-checked construction, and
constitutes independent calibration.
The cross-validation anchor for the near-degenerate family is λ2 = 0.3954, λπ
intra =
0.3956, ηL = 0.4426, ˜λ2 = 0.5297 (explicit matrix in Appendix A.2, recomputation
passed, including the identity-level check), constituting a fully valid anchor.
The cross-validation anchor for the Branch 2 intermediate spectral family is ˜λ2 ≈
0.181, macroscopic second-smallest mode ≈0.894, λintra ≈1.532; this anchor cites the
deliverable in Appendix A.3, and A.3 is a pending section. According to the valid-anchor
criterion in B.0, this anchor is registered as “assembly self-check passed, numerical cross-
validation pending (to be backfilled after delivery of A-3),” and does not participate in
the claim that “cross-validation has all passed.”
The cross-validation anchor for the bookkeeping pipeline is the cap-clustered capacity
upper and lower bounds 0.62δ−3 and 5.79δ−3. The upper bound 5.79δ−3 comes from direct
integration of the spherical cap volume and counting disjoint caps, constituting indepen-
dent calibration; the lower bound 0.62δ−3 comes from a machine-checked registered value
of random greedy filling, and according to the second condition of the valid-anchor crite-
rion in B.0 (the anchor value does not depend on an unrecomputed registered value), it is
registered as “numerical cross-validation pending (to be backfilled after greedy machine
checking),” and together with the upper bound constitutes a semi-valid anchor.
Cross-validation status is registered in four classes:
the spectral pipeline closed-
form anchor passed; the near-degenerate family anchor is fully valid (A.2 recomputation
passed); the Branch 2 intermediate spectral family anchor has passed assembly self-check
and numerical cross-validation is pending (A-3); the bookkeeping pipeline capacity upper-
bound anchor passed, and the lower-bound anchor is pending (greedy machine-check
backfill). The claim that “cross-validation has all passed” holds only after all anchors are
converted to valid anchors; before that, the discipline for readings entering the main text
remains unchanged, namely numerical values serve only for constant calibration and do
not support theorem statements.
B.4 Execution Order before Locking the File
After machine checking resumes, execute in order. Step one: deliver the explicit construc-
tions and full-point verification of Batches Two and Three (pending entry A-3), together
with the full-point verification that “the core ratio under the corrected denominator does
not exceed one”; the deliverables must first pass the two clauses of the assembly self-check
in B.0 (residual–coupling-block assertion and identity-level check). Step two: reconstruct
the interpolation of Family One, and backfill the power-law and Temple ratio readings.
Step three: synchronously update the ledger in Appendix A and the cross-validation
status in Appendix B; after the A-3 row and the Family One readings are converted to
passed, “cross-validation has all passed” can hold, and the readings involving Batches
Two and Three in the main text can be converted to checked. Before the three steps are
34


<!-- page 35 -->

completed, all pending items in this appendix retain the status of registered values, and
later filling must not be passed off as already checked.
35
