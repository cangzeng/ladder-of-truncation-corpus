

<!-- page 1 -->

The Ladder of Truncation N: Sign Criterion for
Coalescence Spectral Effects—Spectral Decomposition
Theorem for Flow-Consistent Coalescence of
Reversible Chain Flows
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 9, 2026
Abstract
For the direction of the effect of a coalescence operator on the spectral gap,
the naive expectation is compression. In this paper, within the framework of flow-
consistent coalescence of finite-state irreducible reversible Markov chains, we prove
that compression never occurs—either expansion or equality occurs, and the sign
and magnitude are completely determined by the main criterion. Theorem 1 gives
an orthogonally invariant decomposition of the symmetrized Laplacian: under a
flow-consistent partition, both the cluster-constant subspace and the intra-cluster
π-zero-sum subspace are invariant subspaces, and the spectrum is the union of the
two restricted spectra; the restriction to the cluster-constant subspace is Euclidean-
isometric to the symmetrized Laplacian of the coalesced chain. Theorem 2 gives
the main criterion: the change in the spectral gap caused by coalescence equals
the positive part of the difference between the macroscopic spectral gap and the
intra-cluster spectral value. The change is positive (strict expansion) if and only if
the macroscopic bottleneck is slower than the slowest intra-cluster mode eliminated
by coalescence; equality holds if and only if coalescence is lossless. From this follow
a universal non-compression corollary, an equality criterion, and a cluster-constant
criterion for Fiedler vectors. The sign non-compression conclusion can be strength-
ened to arbitrary partitions: as long as the microscopic chain is reversible and the
macroscopic chain is defined by total-flow aggregation, the isometry of the lift map
and Dirichlet-form consistency yield that the macroscopic spectral gap is not smaller
than the microscopic spectral gap, without requiring the flow-consistent assump-
tion. Theorem 3 gives a complete closed-form solution on the two-cluster two-state
fully symmetric conductance family; the expansion magnitude explicitly depends
on the intra-cluster conductance proportion and the directional asymmetry of inter-
cluster conductance, with the latter entering in square-root form. Four falsifiable
predictions follow, covering sign direction, magnitude formula, monotone amplifica-
tion of asymmetry, and design rules. Four groups of machine checks independently
verify all numerical assertions: 300 random instances satisfy non-compression (in a
single protocol run, strict expansion accounts for 91.7%, equality for 8.3%, and the
proportion fluctuates slightly with the random seed, while nonnegativity is guaran-
teed by the universal non-compression corollary), 60 random parameter sets agree
with the closed form, three state criteria are hit, and the design-rule demonstration
1


<!-- page 2 -->

is confirmed. The conclusions of the whole paper are divided by condition strength
into a sign layer, a magnitude layer, an explicit closed-form layer, and a design-rule
layer, with clear applicability ranges for each layer, which cannot substitute for one
another.
Keywords: Markov chains; reversible chains; spectral gap; coalescence; flow-consistent
partition; spectral decomposition; sign criterion; coarse-graining.
1
Introduction
1.1
Position of the Problem
The spectral gap is the spectral measure of the relaxation rate of Markov chains and
weighted networks. For a finite-state irreducible reversible chain, the second eigenvalue
of the symmetrized Laplacian characterizes the exponential rate at which the chain con-
verges to its stationary distribution. Coalescence merges state clusters into macroscopic
states and is one of the topological operators of the constrained-network framework.
The naive expectation is that coalescence discards microscopic structure, and hence the
spectral gap should compress.
Numerical experiments repeatedly give the opposite direction: expansion. This paper
upgrades this contrast into a theorem. Within the framework of flow-consistent coales-
cence of reversible chains, compression never occurs, and when expansion occurs and
by how much are completely determined by the main criterion. This framework covers
the operator semantics of spectral diagnostic protocols: the spectral gap is the rate of
information transfer between coarse and fine scales, coalescence is coarse-graining, and
the criterion answers when coarse-graining is lossless, when it is expansive, and what the
exact magnitude of expansion is.
1.2
Conditional Stratification and Core Questions
The conclusions of this paper are divided by condition strength into four layers. The
first layer is the sign layer: as long as the microscopic chain is irreducible and reversible,
the partition is arbitrary, and the macroscopic chain is defined by total-flow aggregation,
the macroscopic spectral gap is not smaller than the microscopic spectral gap.
This
conclusion does not require a flow-consistent partition; its proof uses only the isometry
of the lift map and Dirichlet-form consistency. The second layer is the magnitude layer:
adding a flow-consistent partition on top of the sign layer, the change in the spectral gap
equals the positive part of the macroscopic spectral gap minus the intra-cluster spectral
value. The third layer is the explicit closed-form layer: restricted to the two-cluster two-
state fully symmetric conductance family, the closed-form solution explicitly depends on
the intra-cluster proportion and the directional asymmetry of inter-cluster conductance.
The fourth layer is the design-rule layer: the same chain can be lossless or expansive
under different coalescence schemes, and the spectral effect is determined jointly by the
scheme and the chain.
2


<!-- page 3 -->

This stratification itself is one of the core contributions. The error of the naive ex-
pectation lies in equating loss of structure with loss of rate, ignoring that losing slow
modes can raise the apparent rate. The robustness of the sign conclusion (not depending
on flow consistency) and the precise conditions of the magnitude formula (depending on
flow consistency and reversibility) must be stated separately and cannot substitute for
one another.
1.3
Discipline
There are two disciplines. First, epistemic stratification: classical facts, the theorems
of this paper, and machine-checked evidence are separated into three layers. Second,
scope declaration: the theorems of this paper cover reversible chains, flow-consistent
coalescence, and the symmetrized Dirichlet metric; non-reversible chains and spectral
readings outside the Dirichlet metric are outside the binding range of the criterion. No
unproved conjecture is used in the whole paper.
1.4
Structure of the Paper
Chapter 2 establishes the preliminary framework: reversible chains and conductance
networks, the definition and necessary-and-sufficient conditions of flow-consistent coales-
cence, the inner products and orthogonal complements of two coordinate systems, and
the variational characterization of the spectral gap. Chapter 3 proves the spectral de-
composition theorem. Chapter 4 proves the main criterion and gives three corollaries.
Chapter 5 gives the complete closed form for the two-cluster two-state fully symmetric
family. Chapter 6 gives four falsifiable predictions. Chapter 7 discusses open bound-
aries and conditional stratification. Chapter 8 registers the interface position and open
boundaries of this paper in the Ladder of Truncation series. Chapter 9 summarizes.
2
Preliminaries: Reversible Chains, Flow-Consistent
Coalescence, and Spectral Gap
2.1
Reversible Chains, Conductance Networks, and the Sym-
metrized Laplacian
This chapter fixes a finite state space X = {1, 2, . . . , n}, n ≥2. All chains are assumed
irreducible, so that the stationary distribution is unique and the spectral gap is well de-
fined. The purpose of this chapter is to place the three basic objects needed for the later
spectral decomposition in the same coordinate system: the conductance structure of a re-
versible chain, the macroscopic chain of flow-consistent coalescence, and the symmetrized
Laplacian together with the Dirichlet form. To avoid mixing the function coordinate and
the symmetrized coordinate later, this chapter explicitly distinguishes the inner products,
subspaces, and orthogonal complements in the two coordinate systems.
3


<!-- page 4 -->

Let P = (Pij)i,j∈X be a transition matrix satisfying Pij ≥0 and, for each i, ∑︁
j∈X Pij =
1. The stationary distribution is denoted by π = (πi)i∈X, satisfying πi > 0, ∑︁
i πi = 1,
and πP = π. If for all i, j ∈X,
πiPij = πjPji,
then the chain is called reversible. Reversibility is equivalent to the detailed balance
condition.
On a reversible chain define the unnormalized conductance wij = πiPij. By detailed
balance, wij = wji, so w = (wij) is a symmetric nonnegative matrix. To simplify con-
stants, we always assume below that the conductance has been normalized, i.e.,
∑︂
i,j∈X
wij = 1.
If the actual conductance matrix differs by a positive proportionality constant, the sym-
metrized Laplacian and the spectral gap are unchanged, so this normalization loses no
generality. Define the degree of each state by
di =
∑︂
j∈X
wij.
Since ∑︁
j Pij = 1, we obtain
di =
∑︂
j
πiPij = πi.
Thus, under the normalization convention of this chapter, the stationary distribution
coincides with the degree:
πi = di,
∑︂
i
di = 1.
At the same time the transition probabilities can be written as
Pij = wij
di
.
This gives the standard correspondence between reversible chains and weighted undi-
rected graphs: the vertex weight is di, the edge weight is wij, and transitions proceed in
proportion to edge weights.
Define the symmetrizing matrix
S = D−1/2wD−1/2,
where D = diag(d1, . . . , dn). Elementwise,
Sij =
wij
√︁
didj
.
From wij = wji we obtain Sij = Sji, so S is symmetric. Define the symmetrized Laplacian
L = I −S = I −D−1/2wD−1/2.
L is symmetric and positive semidefinite, with smallest eigenvalue 0, corresponding to the
constant vector. Since the chain is irreducible, the second smallest eigenvalue is strictly
positive. Define the microscopic spectral gap by
λ2(L) = the second smallest eigenvalue of L.
4


<!-- page 5 -->

The Dirichlet form is defined by
E(f) = 1
2
∑︂
i,j∈X
wij(fi −fj)2,
where f = (fi)i∈X is a real-valued function. We prove below that it is compatible with
the inner product and the operator I −P in the f-coordinate.
In the f-coordinate, the inner product is the stationary weighted inner product
⟨f, h⟩π =
∑︂
i∈X
πifihi.
The norm is denoted by ∥f∥2
π = ⟨f, f⟩π. Expanding the Dirichlet form:
E(f) = 1
2
∑︂
i,j
wij(f 2
i + f 2
j −2fifj) =
∑︂
i,j
wijf 2
i −
∑︂
i,j
wijfifj =
∑︂
i
dif 2
i −
∑︂
i,j
wijfifj.
On the other hand,
⟨f, (I −P)f⟩π =
∑︂
i
πif 2
i −
∑︂
i
πifi(Pf)i =
∑︂
i
dif 2
i −
∑︂
i,j
wijfifj.
Therefore
E(f) = ⟨f, (I −P)f⟩π.
From this we obtain the variational characterization of the spectral gap:
λ2(L) = min
{︄
E(f)
∥f∥2
π
:
∑︂
i
πifi = 0, f̸ = 0
}︄
.
This characterization depends only on reversibility and the stationary weighted inner
product, and requires no coalescence partition.
In the symmetrized coordinate, let
gi = √πifi =
√︁
difi.
Then the Euclidean inner product satisfies
⟨g, h⟩=
∑︂
i
gihi =
∑︂
i
πifihi = ⟨f, h⟩π.
At the same time,
(Lg)i = √πi((I −P)f)i.
Thus L is self-adjoint under the Euclidean inner product, and the spectral gap is un-
changed. In what follows, whenever the symmetrized coordinate is used, the inner prod-
uct is always the Euclidean inner product; whenever the f-coordinate is used, the inner
product is always the π-inner product. Mixing the two coordinates is a source of many
errors in subspace characterizations, and this chapter isolates this issue explicitly.
5


<!-- page 6 -->

2.2
Partitions, Total-Flow Aggregation, and Flow-Consistent
Coalescence
Let A = {A1, . . . , Ak} be a partition of X: each Ar is nonempty, the Ar are pairwise
disjoint, and ∪k
r=1Ar = X. The cluster Ar is called a macroscopic state. For any two
clusters A, B ∈A, define the total inter-cluster conductance
˜wAB =
∑︂
i∈A
∑︂
j∈B
wij.
Define the macroscopic degree
˜dA =
∑︂
B∈A
˜wAB =
∑︂
i∈A
di.
Since in this chapter ∑︁
i di = 1, the macroscopic stationary distribution is
˜πA = ˜dA.
Define the macroscopic transition probability
˜PAB = ˜wAB
˜dA
.
First, ˜P is a stochastic matrix. Indeed,
∑︂
B∈A
˜wAB =
∑︂
i∈A
∑︂
j∈X
wij =
∑︂
i∈A
di = ˜dA,
so ∑︁
B ˜PAB = 1. Second, the macroscopic chain is reversible:
˜πA ˜PAB = ˜wAB = ˜wBA = ˜πB ˜PBA.
This step uses only wij = wji, and requires no additional property of the partition.
Therefore, as long as the microscopic chain is reversible, the macroscopic chain obtained
by total-flow aggregation is automatically reversible. Intra-cluster transitions wij, i, j ∈
A, are all counted in the macroscopic self-loop ˜wAA.
However, spectral decomposition requires a stronger condition: coalescence must not
merely add total flows; it must also ensure that the microscopic conditional probabilities
do not split among states within a cluster. For this purpose we define a flow-consistent
(lumpable) partition.
Definition 2.1 (Flow-consistent partition). A partition A is called flow-consistent,
or lumpable, if for any A, B ∈A there exists a constant cAB ≥0 such that for every
i ∈A,
∑︂
j∈B
Pij = cAB.
Equivalently, starting from any state in the same cluster A, the one-step transition prob-
ability of entering another cluster B is the same. If B = A, then the row-sum condition
automatically gives
∑︂
j∈A
Pij = 1 −
∑︂
B̸=A
cAB,
6


<!-- page 7 -->

so this constant also depends only on A.
It must be emphasized here: the flow-consistent condition uses the conditional prob-
ability sum ∑︁
j∈B Pij, not the unnormalized raw conductance sum ∑︁
j∈B wij.
Since
wij = diPij, and the degrees di of different states in the same cluster may differ, the
two are generally not equivalent. If expressed in terms of unnormalized flows, the correct
condition is
∑︁
j∈B wij
di
is the same for i ∈A.
Therefore, unnormalized flows must be divided by the degree of the starting state before
comparison.
Remark (literature attribution). The flow-consistent condition in Definition 2.1
is exactly the ordinary lumpability condition in the literature on lumpability of finite
Markov chains: for all clusters A, B, the inter-cluster one-step transition probability sum
∑︁
j∈B Pij is constant over i ∈A. This condition has been systematically studied since the
founding of finite chain theory; Buchholz (1994) gave criteria and algorithmic character-
izations of ordinary lumpability and exact lumpability, and the coalescence construction
of this paper agrees with it at the level of conditions. The contribution of this paper
is not the condition itself, but its spectral consequences: flow consistency makes the
cluster-constant subspace an invariant subspace of the transition operator, thereby sup-
porting the orthogonal spectral decomposition of Chapter 3, the positive-part formula of
Chapter 4, and the explicit closed form of Chapter 5; Prediction 1 of Chapter 6 further
shows that even without flow consistency, the sign-level non-compression still holds for
arbitrary partitions. This conditional stratification is new information in this paper.
Proposition 2.1 (Flow consistency and invariance of the cluster-constant
subspace). Let A be a partition, and define the cluster-constant subspace
C = {f ∈RX : if i, j belong to the same cluster A, then fi = fj}.
Then A is flow-consistent if and only if P preserves C, i.e., for every f ∈C, Pf ∈C.
Proof. First suppose A is flow-consistent. Take f ∈C. For i ∈A, write the constant
value of f on cluster B as ˜fB. Then
(Pf)i =
∑︂
j∈X
Pijfj =
∑︂
B∈A
∑︂
j∈B
Pijfj =
∑︂
B∈A
cAB ˜fB.
The right-hand side depends only on A, not on the specific position of i in A, so Pf is
constant on each cluster, i.e., Pf ∈C.
Conversely, suppose P preserves C. Fix A, B ∈A. Take f to be the indicator function
of cluster B, i.e., fj = 1 if j ∈B, and fj = 0 otherwise. This f belongs to C. For i ∈A,
(Pf)i =
∑︂
j∈B
Pij.
Since Pf ∈C, the right-hand side must be constant over i ∈A. Therefore ∑︁
j∈B Pij
is the same for i ∈A. Since A, B are arbitrary, A is flow-consistent. This proves the
statement.
Proposition 2.2 (Macroscopic probability consistency under flow consis-
tency). If A is flow-consistent, then the constant cAB in Definition 2.1 equals the macro-
scopic transition probability ˜PAB:
cAB = ˜PAB = ˜wAB
˜dA
.
7


<!-- page 8 -->

Proof. By flow consistency,
˜wAB =
∑︂
i∈A
∑︂
j∈B
wij =
∑︂
i∈A
di
∑︂
j∈B
Pij =
∑︂
i∈A
dicAB = ˜dAcAB.
Therefore cAB = ˜wAB/ ˜dA = ˜PAB. This proves the statement.
Proposition 2.2 shows that under the flow-consistent condition, the macroscopic tran-
sition probability can be obtained either by total-flow aggregation or directly from the
microscopic conditional probability cAB, and the two paths agree.
If the partition is
not flow-consistent, total-flow aggregation still defines a macroscopic chain, but cAB may
not exist, the microscopic conditional probabilities split within clusters, and P no longer
preserves C.
State 1
State 2
State 3
State 4
State 5
Cluster A
Cluster B
Cluster C
intra
intra
inter
inter
Macro A
Macro B
Macro C
total flow
total flow
total flow
coalescence
Legend: Blue boxes are microscopic states. Dashed green boxes are clus-
ters (a partition). Orange boxes are macroscopic states. Arrows in-
dicate representative conductance links and aggregated total flows.
Figure 1: Flow-consistent coalescence: microscopic states are grouped into clusters, and total
inter-cluster flow defines the macroscopic chain.
We give a minimal non-flow-consistent example to clarify the boundary. Take a three-
state path graph, with states 1 and 2 adjacent, and states 2 and 3 adjacent, conductances
w12 = w23 = 1, and all other off-diagonal conductances zero. Before normalization, the
degrees are d1 = 1, d2 = 2, d3 = 1, total degree 4, so the stationary distribution is
π = (1/4, 1/2, 1/4). The transition probabilities satisfy P12 = 1, P23 = 1/2, P21 = 1/2,
P32 = 1. Take the partition A = {1, 2}, B = {3}. For the two states in A, the probabilities
of entering B are respectively
∑︂
j∈B
P1j = P13 = 0,
∑︂
j∈B
P2j = P23 = 1/2.
They are not equal, so this partition is not flow-consistent. Take the cluster-constant
function f = (1, 1, 0). A direct calculation gives
(Pf)1 = 1,
(Pf)2 = (1/2) · 1 + (1/2) · 0 = 1/2,
(Pf)3 = 1.
Pf is not constant on the cluster {1, 2}, so C is not an invariant subspace of P. Therefore
the flow-consistent condition cannot be omitted.
In what follows in this chapter, unless it is explicitly stated that only total-flow ag-
gregation is performed, coalescence means flow-consistent coalescence.
Total-flow ag-
gregation always gives a reversible macroscopic chain; flow consistency further ensures
8


<!-- page 9 -->

that the microscopic conditional probabilities do not split within clusters and makes the
cluster-constant subspace an invariant subspace.
2.3
Two Coordinate Systems, Orthogonal Complements, and
Invariant Subspaces
In the f-coordinate, the inner product is the π-inner product ⟨·, ·⟩π. The cluster-constant
subspace is denoted by C. Its π-orthogonal complement is
C⊥=
{︄
h ∈RX : for every cluster A ∈A,
∑︂
i∈A
πihi = 0
}︄
.
Define the intra-cluster π-zero-sum subspace
Z =
{︄
h ∈RX : for every cluster A ∈A,
∑︂
i∈A
πihi = 0
}︄
.
Clearly Z = C⊥. This equality holds only in the f-coordinate with the π-inner product. If
one switches to the symmetrized coordinate and the Euclidean inner product, the correct
orthogonal complement changes form.
Proposition 2.3 (Self-adjointness and invariance of the orthogonal comple-
ment). If the microscopic chain is reversible, then P is self-adjoint in ℓ2(π), i.e., for any
f, h,
⟨Pf, h⟩π = ⟨f, Ph⟩π.
Therefore I −P is also self-adjoint. If C is an invariant subspace of P, then Z = C⊥is
also an invariant subspace of P, and is also an invariant subspace of I −P.
Proof. Self-adjointness:
⟨Pf, h⟩π =
∑︂
i
πi(Pf)ihi =
∑︂
i
∑︂
j
πiPijfjhi.
By detailed balance πiPij = πjPji, we obtain
∑︂
i
∑︂
j
πiPijfjhi =
∑︂
j
∑︂
i
πjPjifjhi =
∑︂
j
πjfj(Ph)j = ⟨f, Ph⟩π.
Thus P is self-adjoint, and I −P is self-adjoint.
If C is invariant, take h ∈Z = C⊥. For any f ∈C,
⟨f, Ph⟩π = ⟨Pf, h⟩π = 0,
because Pf ∈C and h ∈C⊥. Therefore Ph ∈C⊥= Z, so Z is invariant. This proves
the statement.
In the symmetrized coordinate, let gi = √πifi. Then the cluster-constant subspace C
in the f-coordinate becomes
Csym =
{︃
g ∈RX :
gi
√πi
is constant on each cluster
}︃
.
9


<!-- page 10 -->

Equivalently, g ∈Csym if and only if there exist constants cA such that for every i ∈A,
gi = √πicA.
Its Euclidean orthogonal complement is
C⊥
sym =
{︄
g ∈RX : for every cluster A,
∑︂
i∈A
√πigi = 0
}︄
.
This is because Csym is spanned by the vectors √πi1A(i), and the Euclidean orthogonality
condition is precisely that the inner product with these vectors vanishes.
Note that
one cannot directly call C⊥
sym the “intra-cluster zero-sum subspace” without stating the
coordinate; in the f-coordinate it is Z; in the symmetrized coordinate it is the form
above. In what follows, whenever the “cluster-constant subspace” and the “intra-cluster
π-zero-sum subspace” are involved, they are by default expressed in the f-coordinate
with the π-inner product; if the coordinate is switched, they are rewritten synchronously
according to the transformation given in this section.
Combining Propositions 2.1 and 2.3, we obtain the operator basis for the later spectral
decomposition:
Proposition 2.4 (Invariant decomposition of a flow-consistent reversible
chain).
Let the microscopic chain be reversible, and let the partition A be flow-
consistent. Then the cluster-constant subspace C and the intra-cluster π-zero-sum sub-
space Z are both invariant subspaces of I −P, and
RX = C ⊕Z
is an orthogonal direct sum. The symmetrized Laplacian L likewise has the corresponding
invariant decomposition Csym ⊕C⊥
sym in the symmetrized coordinate.
Proof. By Proposition 2.1, P preserves C, so I −P preserves C. By Proposition 2.3,
Z = C⊥is preserved. The direct sum and orthogonality follow directly from the definition
of C⊥. The symmetrized-coordinate version follows from the coordinate transformation
preserving the inner product and invariance. This proves the statement.
2.4
Spectral Gap, Isometric Embedding, and the Basic Non-
Compression Fact
Let A be an arbitrary partition. Define the lift map ι: from a macroscopic function
˜f = ( ˜fA)A∈A to a microscopic function f = ι ˜f, by the rule
if i ∈A, then fi = ˜fA.
That is, the macroscopic function is pulled back to a cluster-constant function. Denote
the macroscopic Dirichlet form by
¯E( ˜f) = 1
2
∑︂
A,B∈A
˜wAB( ˜fA −˜fB)2,
and the macroscopic stationary inner product by
⟨˜f, ˜h⟩˜π =
∑︂
A∈A
˜πA ˜fA˜hA.
10


<!-- page 11 -->

The macroscopic spectral gap is defined by
˜λ2 = min
{︄¯E( ˜f)
∥˜f∥2
˜π
:
∑︂
A
˜πA ˜fA = 0, ˜f̸ = 0
}︄
.
Proposition 2.5 (Isometry of the lift and consistency of the Dirichlet form).
For any partition A, without requiring flow consistency, the lift map ι is a π-isometric
embedding, and for any macroscopic function ˜f,
E(ι ˜f) = ¯E( ˜f).
Proof. First look at the norm:
∥ι ˜f∥2
π =
∑︂
i∈X
πi(ι ˜f)2
i =
∑︂
A∈A
∑︂
i∈A
πi ˜f 2
A =
∑︂
A∈A
˜πA ˜f 2
A = ∥˜f∥2
˜π.
Next look at the Dirichlet form. For f = ι ˜f, if i, j belong to the same cluster A, then
fi −fj = 0; if i ∈A, j ∈B and A̸ = B, then fi −fj = ˜fA −˜fB. Therefore
E(f) = 1
2
∑︂
i,j
wij(fi −fj)2 = 1
2
∑︂
A,B
∑︂
i∈A
∑︂
j∈B
wij( ˜fA −˜fB)2 = 1
2
∑︂
A,B
˜wAB( ˜fA −˜fB)2 = ¯E( ˜f).
This proves the statement.
Corollary 2.6 (Non-compression sign under arbitrary partitions). For any
reversible microscopic chain and any partition, without requiring flow consistency,
λ2 ≤˜λ2.
That is, the macroscopic spectral gap is not smaller than the microscopic spectral gap,
and compression never occurs.
Proof. Take any macroscopic zero-mean function ˜f, i.e., ∑︁
A ˜πA ˜fA = 0. By Proposi-
tion 2.5, f = ι ˜f satisfies
∑︂
i
πifi =
∑︂
A
˜πA ˜fA = 0,
and ∥f∥π = ∥˜f∥˜π, E(f) = ¯E( ˜f). Therefore f is a microscopic zero-mean test function.
The microscopic spectral gap is the minimum of the Dirichlet quotient over zero-mean
functions, so
λ2 ≤E(f)
∥f∥2
π
=
¯E( ˜f)
∥˜f∥2
˜π
.
Taking the infimum over macroscopic zero-mean ˜f, we obtain λ2 ≤˜λ2. This proves the
statement.
Corollary 2.6 uses only the inclusion relation of the lifted subspace and the consistency
of the Dirichlet form; it does not require flow consistency, nor does it require spectral
decomposition. It gives a robust lower bound for the sign conclusion. The role of flow
consistency is to further orthogonally decompose the microscopic function space into a
cluster-constant part and an intra-cluster fluctuation part, thereby writing the micro-
scopic spectral gap as the minimum of the macroscopic spectral gap and the intra-cluster
spectral value. This structure will be used in the later theorems.
11


<!-- page 12 -->

2.5
Condition Checklist and Scope of Applicability
The conditions established in this chapter can be summarized as follows.
First, reversibility and the stationary weighted inner product are the basis of the
variational characterization of the microscopic spectral gap. Reversibility gives that P
is self-adjoint in ℓ2(π), thereby ensuring that the orthogonal complement of an invariant
subspace remains invariant. This condition is used for spectral decomposition and the
magnitude formula.
Second, flow-consistent coalescence is the necessary and sufficient condition for the
cluster-constant subspace C to be an invariant subspace of P. If only total-flow aggrega-
tion is performed, the macroscopic chain is always reversible and row sums are 1, but P
need not preserve C, and spectral decomposition need not hold. In what follows, when-
ever spectral decomposition and the main criterion are stated, flow-consistent coalescence
is assumed.
Third, the symmetrized Laplacian L is self-adjoint under the Euclidean inner product,
and the corresponding operator I −P in the f-coordinate is self-adjoint under the π-
inner product. The inner products, orthogonal complements, and subspace forms of the
two coordinate systems must be used synchronously: in the f-coordinate, C⊥= Z =
{∑︁
i∈A πihi = 0}; in the symmetrized coordinate, C⊥
sym = {∑︁
i∈A
√πigi = 0}.
Fourth, the non-compression sign λ2 ≤˜λ2 holds for arbitrary partitions and does not
require flow consistency. Flow consistency is the condition for obtaining the spectral union
decomposition, the intra-cluster spectral value, and the magnitude equality. Therefore, in
the subsequent arguments, the sign part and the magnitude part have different condition
strengths and cannot substitute for one another.
Fifth, non-reversible chains are not within the symmetrized self-adjoint framework of
this chapter. If one only discusses the pointwise equality of the Dirichlet form on cluster-
constant functions, then flow consistency and the lift construction can still be formally
defined; but P is generally no longer self-adjoint in ℓ2(π), the invariant decomposition
of C and Z does not automatically hold, and the spectral union decomposition and the
magnitude formula need separate scrutiny.
3
Theorem One: Spectral Decomposition of Flow-
Consistent Reversible Chains
This chapter, under the joint assumption of a finite-state irreducible reversible chain
and flow-consistent coalescence, gives the invariant subspace decomposition of the sym-
metrized Laplacian. All conclusions are rigorously proved; necessity of conditions and
boundary counterexamples are listed separately at the end, in order to distinguish the
coverage of the theorem from cases outside its scope.
3.1
Statement and Coordinate Systems
We continue the notation of Chapter 2. The state space X = {1, . . . , n} is finite, the
chain is irreducible and reversible, the stationary distribution is π, and the normalized
12


<!-- page 13 -->

conductance is w, satisfying wij = wji and ∑︁
i πi = 1. Take πi = di = ∑︁
j wij. The
symmetrized Laplacian is
L = I −D−1/2wD−1/2,
where D = diag(π1, . . . , πn). The transition matrix P satisfies Pij = wij/πi. Let A =
{A1, . . . , Ak} be a flow-consistent partition of X, k ≥2. Flow consistency means: for any
A, B ∈A, there exists a constant cAB such that for every i ∈A,
∑︂
j∈B
Pij = cAB.
By Proposition 2.2 of Chapter 2, cAB equals the macroscopic transition probability ˜PAB =
˜wAB/ ˜dA, where
˜wAB =
∑︂
i∈A
∑︂
j∈B
wij,
˜dA =
∑︂
i∈A
πi.
The macroscopic stationary distribution is ˜πA = ˜dA, the macroscopic chain is reversible,
and its symmetrized Laplacian is denoted by ˜L.
This chapter involves two coordinate systems, which must be explicitly distinguished.
The first is the f-coordinate. A function f = (fi)i∈X takes real values, and the inner
product is the stationary weighted inner product
⟨f, h⟩π =
∑︂
i∈X
πifihi.
In this coordinate, the transition operator is P, and the Laplacian-type operator is I −P.
Define the cluster-constant subspace
C = {f ∈RX : if i, j belong to the same cluster A, then fi = fj}.
Define the intra-cluster π-zero-sum subspace
Z =
{︄
h ∈RX : for every cluster A ∈A,
∑︂
i∈A
πihi = 0
}︄
.
The second is the symmetrized coordinate. Let
gi = √πifi,
i.e., g = D1/2f. The Euclidean inner product is denoted by ⟨g, h⟩= ∑︁
i gihi. In this
coordinate, the symmetrized Laplacian is L, and
Lg = D1/2(I −P)f.
The cluster-constant subspace in the symmetrized coordinate becomes
Csym =
{︃
g ∈Rn :
gi
√πi
is constant on each cluster
}︃
.
Its Euclidean orthogonal complement is
Zsym = C⊥
sym =
{︄
g ∈Rn : for every cluster A ∈A,
∑︂
i∈A
√πigi = 0
}︄
.
13


<!-- page 14 -->

In the f-coordinate, the π-orthogonal complement of C is exactly Z; in the symmetrized
coordinate, the Euclidean orthogonal complement of Csym is exactly Zsym.
The two
correspond to each other via g = D1/2f.
Theorem One. Let the microscopic chain be irreducible and reversible, and let the
partition A be flow-consistent. Then the following conclusions hold.
First, C and Z are both invariant subspaces of I −P, and
RX = C ⊕Z
is a π-orthogonal direct sum.
Second, Csym and Zsym are both invariant subspaces of L, and
Rn = Csym ⊕Zsym
is a Euclidean orthogonal direct sum.
Third, the spectrum of L equals the union of the two restricted spectra, counted with
algebraic multiplicity:
spec(L) = spec(L|Csym) ∪spec(L|Zsym).
Fourth, there exists a Euclidean isometry
U : ℓ2(˜π) →Csym,
such that
U −1(L|Csym)U = ˜L.
Therefore, the restriction of L to Csym is isometrically isomorphic to the symmetrized
Laplacian of the coalesced chain; its spectrum equals the spectrum of the coalesced chain.
Rn (symmetrized coordinate)
Csym (cluster-constant)
Zsym (intra-cluster)
orthogonal projection
orthogonal projection
L|Csym
L|Zsym
˜L (coalesced chain)
Euclidean isometry U
Legend: Theorem One splits the symmetrized space into two orthogonal in-
variant subspaces. The macroscopic operator appears as the restriction
on Csym via an isometry, while Zsym contains purely intra-cluster modes.
Figure 2: Operator-level picture of the invariant decomposition and the macroscopic isometry
in Theorem One.
14


<!-- page 15 -->

3.2
Proof
The proof is divided into three steps. The first step treats the cluster-constant subspace
and the macroscopic restriction on it; the second step treats its orthogonal complement,
namely the intra-cluster π-zero-sum subspace; the third step combines the two invariant
subspaces into an orthogonal direct sum of the whole space and reads off the spectrum.
Step One: C is invariant under P, and the restriction is isometrically isomor-
phic to the macroscopic chain
Take f ∈C. For each cluster A, write the constant value of f on A as ˜fA. Then for
i ∈A,
(Pf)i =
∑︂
j∈X
Pijfj =
∑︂
B∈A
∑︂
j∈B
Pijfj =
∑︂
B∈A
(︄∑︂
j∈B
Pij
)︄
˜fB.
By the definition of flow consistency, ∑︁
j∈B Pij = cAB is constant for i ∈A. By Proposi-
tion 2.2 of Chapter 2, cAB = ˜PAB. Therefore
(Pf)i =
∑︂
B∈A
˜PAB ˜fB.
The right-hand side depends only on A, not on the specific position of i in A. Hence Pf
is constant on each cluster, i.e., Pf ∈C. Moreover, the action of P on C agrees with the
action of the macroscopic transition matrix ˜P on macroscopic functions:
(Pf) corresponds to the macroscopic function ˜P ˜f.
Therefore C is an invariant subspace of P, and hence of I −P. After symmetrization,
Csym is an invariant subspace of L.
Next verify the isometric isomorphism. Define the lift map
ι : RA →C,
by the rule: if i ∈A, then (ι ˜f)i = ˜fA. By Proposition 2.5 of Chapter 2, ι is a π-isometric
embedding, and for any macroscopic function ˜f,
E(ι ˜f) = ¯E( ˜f).
In the f-coordinate,
E(f) = ⟨f, (I −P)f⟩π,
and the macroscopic Dirichlet form satisfies
¯E( ˜f) = ⟨˜f, (I −˜P) ˜f⟩˜π.
Since the action of P on C corresponds to ˜P, and ι preserves the inner product and the
Dirichlet form, we obtain
(I −P)|C is isometrically conjugate to I −˜P via ι.
In the symmetrized coordinate, let
U ˜f = D1/2ι ˜f.
Then U is a Euclidean isometry from ℓ2(˜π) to Csym, and
U −1(L|Csym)U = ˜L.
Here ˜L is the symmetrized Laplacian of the coalesced chain. Step One is proved.
15


<!-- page 16 -->

Step Two: Z is invariant under P
First confirm that the π-orthogonal complement of C is exactly Z. For any h ∈RX,
h ∈C⊥
if and only if for every cluster A,
⟨1A, h⟩π =
∑︂
i∈A
πihi = 0.
This is precisely the definition of Z. Therefore
Z = C⊥.
Since the microscopic chain is reversible, P is self-adjoint in ℓ2(π). Indeed, for any f, h,
⟨Pf, h⟩π =
∑︂
i
∑︂
j
πiPijfjhi =
∑︂
j
∑︂
i
πjPjifjhi =
∑︂
j
πjfj(Ph)j = ⟨f, Ph⟩π.
The second equality uses detailed balance πiPij = πjPji. Therefore I −P is also self-
adjoint.
Since C is an invariant subspace of P, take h ∈Z = C⊥. For any f ∈C,
⟨f, Ph⟩π = ⟨Pf, h⟩π = 0,
because Pf ∈C and h ∈C⊥. Hence Ph ∈C⊥= Z. Therefore Z is an invariant subspace
of P, and hence of I −P.
One can also verify this directly cluster by cluster. For h ∈Z, fix cluster A, and
compute
∑︂
i∈A
πi(Ph)i =
∑︂
i∈A
∑︂
j∈X
πiPijhj =
∑︂
j∈X
(︄∑︂
i∈A
πiPij
)︄
hj.
By detailed balance,
∑︂
i∈A
πiPij = πj
∑︂
i∈A
Pji.
If j ∈B, then by the definition of flow consistency, ∑︁
i∈A Pji = cBA, independent of the
position of j in B. Therefore
∑︂
i∈A
πi(Ph)i =
∑︂
B∈A
cBA
∑︂
j∈B
πjhj = 0.
The last equality uses h ∈Z. Hence Ph ∈Z. This direct verification agrees with the
self-adjointness argument.
After symmetrization, let Zsym = D1/2Z. Since L = D1/2(I −P)D−1/2, if g ∈Zsym,
then D−1/2g ∈Z, so
Lg = D1/2(I −P)(D−1/2g) ∈D1/2Z = Zsym.
Therefore Zsym is an invariant subspace of L. Step Two is proved.
16


<!-- page 17 -->

Step Three: Orthogonal direct sum and spectral union
Since Z = C⊥, in the f-coordinate there is a π-orthogonal direct sum
RX = C ⊕Z.
In the symmetrized coordinate, the Euclidean orthogonal direct sum is
Rn = Csym ⊕Zsym.
Moreover, I −P preserves C and Z, and L preserves Csym and Zsym. Therefore, under
this orthogonal decomposition, the matrix of L is block diagonal. Taking an orthonormal
basis of Csym and an orthonormal basis of Zsym, and combining them into an orthonormal
basis of Rn, the matrix of L in this basis is
(︄
L|Csym
0
0
L|Zsym
)︄
.
Thus the characteristic polynomial of L equals the product of the two restricted charac-
teristic polynomials:
det(λI −L) = det(λI −L|Csym) · det(λI −L|Zsym).
Therefore, counted with algebraic multiplicity,
spec(L) = spec(L|Csym) ∪spec(L|Zsym).
Finally, by Step One, L|Csym is conjugate to ˜L via the Euclidean isometry U, so
spec(L|Csym) = spec(˜L).
Theorem One is proved.
3.3
Direct Structure
The spectral decomposition given by Theorem One can be used directly for spectral gap
readings. Since the microscopic chain is irreducible, the zero eigenspace of L is spanned
by the constant function, and the constant belongs to Csym. Any nonzero vector in Zsym
has overall π-mean zero and is π-orthogonal to the constant, so L|Zsym contains no zero
eigenvalue. Write
λintra = min spec(L|Zsym),
and denote the macroscopic spectral gap by ˜λ2 = λ2(˜L). If the macroscopic chain has at
least two clusters and is irreducible, then the zero eigenvalue of ˜L is simple, so the second
smallest eigenvalue of L is
λ2(L) = min(˜λ2, λintra).
This equality is the operator basis of the later magnitude criterion. It shows that the
microscopic spectral gap is determined jointly by the macroscopic bottleneck and the
slowest intra-cluster mode; flow consistency and reversibility ensure that these two sources
lie respectively on the orthogonal invariant subspaces Csym and Zsym, so that they can be
computed separately and then the minimum taken.
17


<!-- page 18 -->

3.4
Necessity of Conditions and Applicability Boundary
The following discussion clarifies the coverage of Theorem One. All counterexamples are
direct calculations and involve no heuristic speculation.
First, the flow-consistent condition cannot be omitted.
Take the three-state path
graph, with states 1 and 2 adjacent, and states 2 and 3 adjacent, conductances w12 =
w23 = 1, and all other off-diagonal conductances zero. Then the degrees are d1 = 1,
d2 = 2, d3 = 1, total degree 4, and the stationary distribution is π = (1/4, 1/2, 1/4). The
transition probabilities are
P12 = 1,
P21 = 1/2,
P23 = 1/2,
P32 = 1.
Take the partition A = {1, 2}, B = {3}. For the two states in A, the one-step probabilities
of entering B are respectively
∑︂
j∈B
P1j = P13 = 0,
∑︂
j∈B
P2j = P23 = 1/2.
They are not equal, so the partition is not flow-consistent. Take the cluster-constant
function f = (1, 1, 0). A direct calculation gives
(Pf)1 = 1,
(Pf)2 = 1/2,
(Pf)3 = 1.
Pf is not constant on the cluster A = {1, 2}, so C is not an invariant subspace of P.
The spectrum of the microscopic symmetrized Laplacian is {0, 1, 2}, and the spectrum of
the macroscopic coalesced chain’s symmetrized Laplacian is {0, 4/3}. The macroscopic
spectral gap 4/3 is not a microscopic eigenvalue, and the spectral union decomposition
fails. This shows that the flow-consistent assumption of Theorem One is a necessary
component and cannot be replaced by merely assuming that “a reversible chain and a
partition are given.”
Second, the reversibility condition cannot be omitted. Reversibility gives that P is
self-adjoint in ℓ2(π), thereby ensuring that the orthogonal complement of the cluster-
constant subspace remains invariant. If the chain is not reversible, even if the partition
is flow-consistent so that C is invariant under P, the P-invariance of Z = C⊥does not
automatically hold, and the spectral union decomposition cannot be derived from the
conclusions of this chapter. The sign conclusion may still hold for non-reversible chains,
but the magnitude equality and spectral decomposition need separate scrutiny and are
not within the coverage of Theorem One.
Third, the flow-consistent condition uses conditional probability sums, not unnormal-
ized conductance sums. For i ∈A, it requires that ∑︁
j∈B Pij be independent of i. If
unnormalized flows are used instead, one must divide by the degree πi of the starting
state, i.e., require that
∑︁
j∈B wij
πi
be independent of i ∈A. The two are generally not equivalent.
Fourth, the two coordinate systems cannot be mixed. In the f-coordinate, the π-
orthogonal complement of the cluster-constant subspace C is
Z =
{︄
h : for every cluster A,
∑︂
i∈A
πihi = 0
}︄
.
18


<!-- page 19 -->

In the symmetrized coordinate, the Euclidean orthogonal complement of Csym is
Zsym =
{︄
g : for every cluster A,
∑︂
i∈A
√πigi = 0
}︄
.
If one directly applies “constant on each cluster” and “zero sum on each cluster” to the
symmetrized coordinate, one obtains incorrect subspace characterizations. All invariance,
orthogonality, and spectral union conclusions of Theorem One are based on the coordinate
correspondence declared in this section.
In summary, under the joint assumption of an irreducible reversible chain and flow-
consistent coalescence, the spectral decomposition of Theorem One holds rigorously; when
flow consistency is absent or the chain is non-reversible, the spectral union decomposition
does not automatically hold. The later magnitude criterion depends on the spectral union
structure of this chapter, while the sign non-compression conclusion can be discussed
separately under weaker conditions.
4
Theorem Two: The Main Criterion
4.1
Statement
Let the microscopic chain be irreducible and reversible, with state space X, stationary
distribution π, and normalized conductance w, satisfying wij = wji, πi = di = ∑︁
j wij,
and ∑︁
i πi = 1. Let A be a flow-consistent partition of X, and suppose A contains at
least two clusters. The meaning of flow consistency follows Chapters 2 and 3: for any
A, B ∈A, there exists a constant cAB such that for every i ∈A,
∑︂
j∈B
Pij = cAB,
and cAB = ˜PAB = ˜wAB/ ˜dA.
Denote the microscopic symmetrized Laplacian by L, and the symmetrized Laplacian
of the macroscopic coalesced chain by ˜L. Denote the microscopic spectral gap by λ2, i.e.,
the second smallest eigenvalue of L. Denote the macroscopic spectral gap by ˜λ2, i.e.,
the second smallest eigenvalue of ˜L. By Theorem One of Chapter 3, in the symmetrized
coordinate L decomposes orthogonally as
Rn = Csym ⊕Zsym,
where Csym is the cluster-constant subspace and Zsym is its Euclidean orthogonal com-
plement. L preserves both subspaces, and the restriction of L to Csym is isometrically
conjugate to ˜L.
Define the intra-cluster spectral value by
λintra = min spec(L|Zsym).
If Zsym = {0}, i.e., every cluster is a single state, then by convention λintra = +∞. Since
the microscopic chain is irreducible, Zsym contains no constant function, so when Zsym is
nonzero, λintra > 0.
19


<!-- page 20 -->

Define the spectral gap change caused by coalescence by
∆= ˜λ2 −λ2.
Theorem Two. Under the joint assumption of an irreducible reversible chain and a
flow-consistent partition, the spectral gap change satisfies the positive-part formula
∆= (˜λ2 −λintra)+,
where (x)+ = max(x, 0). Equivalently,
if ˜λ2 ≤λintra, then λ2 = ˜λ2, ∆= 0;
if ˜λ2 > λintra, then λ2 = λintra, ∆= ˜λ2 −λintra > 0.
From this follow three corollaries.
Corollary One, universal non-compression. In the flow-consistent reversible frame-
work, ∆≥0, i.e., the macroscopic spectral gap is not smaller than the microscopic
spectral gap, and compression never occurs.
Corollary Two, equality criterion. ∆= 0 if and only if ˜λ2 ≤λintra, if and only if the
microscopic Fiedler vector can be taken to be a cluster-constant function, i.e., coalescence
is lossless.
Corollary Three, magnitude reading. In the strictly expansive case, ∆> 0, and the
expansion magnitude is exactly the difference between the macroscopic bottleneck rate
˜λ2 and the slowest intra-cluster mode rate λintra eliminated by coalescence.
In addition, the sign non-compression conclusion can hold under weaker conditions.
For an arbitrary partition, without requiring flow consistency, as long as the microscopic
chain is reversible and the macroscopic chain is irreducible,
λ2 ≤˜λ2.
Therefore ∆= ˜λ2 −λ2 ≥0.
This strengthening covers only the sign direction, not
the magnitude formula.
The magnitude formula ∆= (˜λ2 −λintra)+ depends on the
flow-consistent partition, because only flow consistency ensures that the cluster-constant
subspace is an invariant subspace of the transition operator, thereby ensuring the spectral
union decomposition of Chapter 3.
4.2
Proof
The proof is divided into four parts. The first part derives the minimum structure of the
microscopic spectral gap from the spectral decomposition of Chapter 3. The second part
derives the positive-part formula. The third part proves the three corollaries. The fourth
part separately proves the strengthened sign non-compression under arbitrary partitions.
Part One: Minimum structure of the microscopic spectral gap
By Theorem One of Chapter 3, under the flow-consistent reversible assumption, the
spectrum of L, counted with algebraic multiplicity, satisfies
spec(L) = spec(L|Csym) ∪spec(L|Zsym).
20


<!-- page 21 -->

Moreover, the restriction of L to Csym is isometrically conjugate to the macroscopic
symmetrized Laplacian ˜L, so
spec(L|Csym) = spec(˜L).
The microscopic chain is irreducible, so the zero eigenspace of L is one-dimensional and
spanned by the constant function. The constant function belongs to Csym. The macro-
scopic chain has at least two clusters and is irreducible, so the zero eigenvalue of ˜L is
simple, and its second smallest eigenvalue is ˜λ2 > 0. Zsym is Euclidean orthogonal to the
constant function, so L|Zsym contains no zero eigenvalue. Therefore all eigenvalues of L
can be ordered as
0 < min(˜λ2, λintra) ≤· · · .
Here λintra = min spec(L|Zsym) is the minimum of the restricted spectrum on Zsym. If
Zsym = {0}, then λintra = +∞, and in this case the positive spectrum of L comes entirely
from Csym. Hence the second smallest eigenvalue of L, i.e., the microscopic spectral gap,
satisfies
λ2 = min(˜λ2, λintra).
This step is rigorous. It uses only the orthogonal invariant decomposition of Chapter 3,
the spectral union relation, microscopic irreducibility, and macroscopic irreducibility. No
approximation or heuristic assumption is used.
Part Two: Positive-part formula
From Part One,
λ2 = min(˜λ2, λintra).
Therefore
∆= ˜λ2 −λ2 = ˜λ2 −min(˜λ2, λintra).
There are two cases.
If ˜λ2 ≤λintra, then min(˜λ2, λintra) = ˜λ2, so
∆= ˜λ2 −˜λ2 = 0.
If ˜λ2 > λintra, then min(˜λ2, λintra) = λintra, so
∆= ˜λ2 −λintra > 0.
Combining the two cases gives
∆= max(˜λ2 −λintra, 0) = (˜λ2 −λintra)+.
The positive-part formula is proved.
Part Three: The three corollaries
Corollary One follows directly from the positive-part formula. Since (˜λ2 −λintra)+ ≥0,
we have ∆≥0. That is, the macroscopic spectral gap is not smaller than the microscopic
spectral gap, and compression never occurs.
The proof of Corollary Two is as follows. If ∆= 0, then the positive-part formula
gives ˜λ2 ≤λintra. By Part One, λ2 = min(˜λ2, λintra) = ˜λ2. Therefore the microscopic
21


<!-- page 22 -->

second smallest eigenvalue comes from Csym.
The corresponding microscopic Fiedler
vector belongs to Csym, i.e., is a cluster-constant function. Conversely, if the microscopic
Fiedler vector can be taken to be a cluster-constant function, then this vector belongs to
Csym, so λ2 is an eigenvalue of L|Csym. But the spectrum of L|Csym equals the spectrum
of ˜L, whose second smallest eigenvalue is ˜λ2, so λ2 = ˜λ2. Then from λ2 = min(˜λ2, λintra),
we obtain ˜λ2 ≤λintra, and hence ∆= 0. The equality criterion is proved.
Corollary Three is read directly from the condition for strict expansion. If ∆> 0,
then the positive-part formula gives ˜λ2 > λintra, and
∆= ˜λ2 −λintra.
Here ˜λ2 is the bottleneck rate of the macroscopic chain, and λintra is the slowest intra-
cluster mode rate eliminated by coalescence. Their difference is the expansion magnitude.
This proves the statement.
Part Four: Strengthened sign non-compression under arbitrary partitions
Now remove the flow-consistent assumption. Let A be an arbitrary partition, requiring
only that the microscopic chain be irreducible and reversible and the macroscopic chain
be irreducible. Define the macroscopic total-flow aggregation
˜wAB =
∑︂
i∈A
∑︂
j∈B
wij,
the macroscopic stationary distribution
˜πA =
∑︂
i∈A
πi,
and the macroscopic transition
˜PAB = ˜wAB
˜πA
.
Since wij = wji, we have ˜wAB = ˜wBA, so
˜πA ˜PAB = ˜wAB = ˜wBA = ˜πB ˜PBA.
Therefore the macroscopic chain is reversible, and the macroscopic symmetrized Laplacian
˜L and macroscopic spectral gap ˜λ2 are well defined.
Define the lift map ι: from a macroscopic function ˜f = ( ˜fA)A∈A to a microscopic
function f = ι ˜f, by the rule
if i ∈A, then fi = ˜fA.
By Proposition 2.5 of Chapter 2, ι is a π-isometric embedding, and for any macroscopic
function ˜f,
E(ι ˜f) = ¯E( ˜f).
Here E is the microscopic Dirichlet form and ¯E is the macroscopic Dirichlet form. If ˜f
satisfies the macroscopic zero-mean condition
∑︂
A
˜πA ˜fA = 0,
22


<!-- page 23 -->

then f = ι ˜f satisfies the microscopic zero-mean condition
∑︂
i
πifi =
∑︂
A
˜πA ˜fA = 0.
Moreover,
∥f∥π = ∥˜f∥˜π,
E(f) = ¯E( ˜f).
The microscopic spectral gap is the minimum of the Dirichlet quotient over microscopic
zero-mean functions:
λ2 = min
{︄
E(f)
∥f∥2
π
:
∑︂
i
πifi = 0, f̸ = 0
}︄
.
The macroscopic spectral gap is the minimum of the Dirichlet quotient over macroscopic
zero-mean functions:
˜λ2 = min
{︄¯E( ˜f)
∥˜f∥2
˜π
:
∑︂
A
˜πA ˜fA = 0, ˜f̸ = 0
}︄
.
For any macroscopic zero-mean ˜f, the lifted f = ι ˜f is a microscopic zero-mean function,
so
λ2 ≤E(f)
∥f∥2
π
=
¯E( ˜f)
∥˜f∥2
˜π
.
Taking the infimum over macroscopic zero-mean ˜f, we obtain
λ2 ≤˜λ2.
Therefore ∆= ˜λ2 −λ2 ≥0. This proof does not use flow consistency, nor does it use
the invariance of the cluster-constant subspace. It uses only the inclusion relation of the
lifted subspace and the consistency of the Dirichlet form. Hence the sign non-compression
holds for arbitrary partitions.
It must be emphasized that Part Four gives only the sign direction.
The magni-
tude formula ∆= (˜λ2 −λintra)+ depends on the minimum structure of Part One, and
that structure depends on the orthogonal invariant decomposition brought by the flow-
consistent partition. If the partition is not flow-consistent, the cluster-constant subspace
C is no longer an invariant subspace of the transition operator, the spectrum of L can-
not be decomposed as the union of L|Csym and L|Zsym, and λintra cannot be interpreted
as the restricted spectral value on the orthogonal complement. Therefore, under a non-
flow-consistent partition, the sign conclusion still holds, but the magnitude cannot be
obtained by the positive-part formula and must be computed directly as the difference
between the macroscopic and microscopic spectral gaps.
4.3
Readings
The positive-part formula splits the spectral effect of coalescence into a comparison be-
tween two rates. The macroscopic spectral gap ˜λ2 is the bottleneck rate of the chain after
coalescence. The intra-cluster spectral value λintra is the slowest intra-cluster mode rate
eliminated by coalescence. If the macroscopic bottleneck is slower than or equal to the
23


<!-- page 24 -->

slowest intra-cluster mode, i.e., ˜λ2 ≤λintra, then the microscopic spectral gap is deter-
mined by the macroscopic bottleneck, coalescence does not change the spectral gap, and
the change is zero. If the macroscopic bottleneck is faster than the slowest intra-cluster
mode, i.e., ˜λ2 > λintra, then the microscopic spectral gap is determined by that intra-
cluster slow mode; after coalescence eliminates this slow mode, the apparent spectral gap
rises to the macroscopic bottleneck, and the difference is ˜λ2 −λintra.
Therefore, expansion is not the generation of new information, but a parallax after the
slow mode is eliminated. Coalescence indeed discards structure, but discarding structure
is not equivalent to losing rate. If the discarded structure contains modes slower than
the macroscopic bottleneck, then the relaxation after coalescence appears faster; if none
of the discarded modes is slower than the macroscopic bottleneck, the spectral gap is
unchanged. The naive expectation equates loss of structure with loss of rate, ignoring
that losing a slow mode raises the apparent rate. The positive-part formula makes this
intuition precise as a computable criterion.
4.4
Boundaries, Necessity of Conditions, and Risks
First, the flow-consistent condition cannot be omitted. The positive-part formula de-
pends on the spectral union decomposition of Chapter 3, and the spectral union decom-
position depends on the flow-consistent partition making the cluster-constant subspace
an invariant subspace of the transition operator. If the partition is not flow-consistent,
a cluster-constant function may split within a cluster after transition, C is no longer an
invariant subspace of P, and the spectrum of L cannot be written as the union of the
restricted spectra on Csym and Zsym. In this case the sign conclusion is still guaranteed
by Part Four, but the magnitude formula does not hold. A direct counterexample is the
three-state path graph partition {{1, 2}, {3}} discussed in Chapter 3: this partition is
not flow-consistent, the macroscopic spectral gap is not a microscopic eigenvalue, and the
spectral union decomposition fails. Therefore the magnitude part of Theorem Two must
explicitly state the flow-consistent assumption.
Second, the reversibility condition cannot be omitted.
Reversibility gives that P
is self-adjoint in ℓ2(π), thereby ensuring that the π-orthogonal complement Z of C is
invariant under P, and ensuring that L is self-adjoint in the symmetrized coordinate.
If the chain is not reversible, even if the partition is flow-consistent, the invariance of
Z does not automatically hold, and the spectral union decomposition and positive-part
formula cannot be derived from this chapter. The sign non-compression may still hold
for non-reversible chains, but the magnitude reading must be computed separately and
is not within the coverage of Theorem Two.
Third, the sign non-compression under arbitrary partitions is a rigorous conclusion
and does not depend on flow consistency. The proof uses only the isometry of the lift
map and the consistency of the Dirichlet form. This conclusion covers non-flow-consistent
partitions, so for design-rule predictions the sign direction is robust. But the magnitude
reading must distinguish cases: for a flow-consistent partition it can be read by the
positive-part formula; for a non-flow-consistent partition one should directly compute
the difference between the macroscopic and microscopic spectral gaps, and cannot treat
λintra as the restricted spectral value on the orthogonal complement.
Fourth, boundary cases require separate conventions. If every cluster of the partition
is a single state, then Zsym = {0}, and the intra-cluster spectral value has no finite
24


<!-- page 25 -->

value.
In this case by convention λintra = +∞, and the positive-part formula gives
∆= 0, consistent with the fact that coalescence does nothing. If the partition has only
one cluster, then the macroscopic chain is a single state, the macroscopic spectral gap
is undefined, and this is outside the scope of Theorem Two. If the macroscopic chain
has multiple clusters but irreducibility fails, the definition of the macroscopic spectral
gap requires additional treatment; under the conditions that the microscopic chain is
irreducible and the partition covers the whole space, the macroscopic chain is irreducible,
so this case does not occur.
Fifth, the choice of spectral gap metric is a substantive boundary. Here λ2, ˜λ2, and
λintra all refer to the spectral gap of the symmetrized Laplacian in the Dirichlet-form
sense. If other operator readings are used, such as the modular spectral gap or other
non-symmetrized conventions, the positive-part formula does not automatically hold. The
choice of metric can change the magnitude reading, and can even produce a phenomenon
in which one metric changes while another does not. Therefore Theorem Two is binding
only for the symmetrized Dirichlet spectral gap declared in this chapter.
Sixth, numerical verification can be performed by parameterized simulation. When
randomly generating reversible chains, one may take the number of states between 4 and
8, add a uniform background conductance to a random symmetric conductance matrix
to ensure connectivity, and randomly choose a partition into 2 to 4 clusters. For each
instance, compute the second eigenvalue of the microscopic symmetrized Laplacian and
the second eigenvalue of the symmetrized Laplacian of the macroscopic coalesced chain,
and compare the difference.
If the partition is flow-consistent, one may additionally
compute the minimum of the restricted intra-cluster spectrum and check the positive-
part formula. If the partition is not flow-consistent, only check the sign non-compression
and do not apply the magnitude formula. Such simulations rely only on dense eigenvalue
solving and Dirichlet quotient computation and require no external data source.
In summary, under the joint assumption of an irreducible reversible chain and a flow-
consistent partition, both the sign and the magnitude of Theorem Two hold rigorously.
Sign non-compression still holds for arbitrary partitions and is a more robust underlying
conclusion; the magnitude formula strictly depends on flow consistency and reversibility.
The two types of conclusions have different condition strengths and cannot substitute for
one another.
5
Theorem Three:
Explicit Closed-Form Criterion
for the Two-Cluster Two-State Fully Symmetric
Family
This chapter, within the framework of the spectral decomposition of Chapter 3 and the
main criterion of Chapter 4, gives a complete closed-form solution for a four-state two-
cluster family. The reversibility, flow consistency, and irreducibility of this family can be
verified item by item, so the spectral decomposition, the intra-cluster spectral value, and
the macroscopic spectral gap can all be computed exactly, and the positive-part formula
of the main criterion becomes an explicit expression on this family.
25


<!-- page 26 -->

5.1
Family Definition and Topological Specification
Take the state space X = {1, 2, 3, 4}, with partition
A = {1, 2},
B = {3, 4}.
The conductance matrix W is a symmetric nonnegative matrix. The intra-cluster con-
ductances are defined by
W12 = W21 = a,
W34 = W43 = c.
The inter-cluster conductances are configured in a fully symmetric pattern: each micro-
scopic state connects to the two states of the opposite cluster with two conductances α
and β. Specifically,
W13 = W31 = α,
W24 = W42 = α,
W14 = W41 = β,
W23 = W32 = β.
All other off-diagonal entries are zero. The parameters satisfy
a ≥0,
c ≥0,
α ≥0,
β ≥0,
dA = a + α + β > 0,
dB = c + α + β > 0,
α + β > 0.
These conditions ensure that every state has positive degree, the macroscopic chain has
at least two clusters, and the total inter-cluster flow is nonzero. Below we assume the
overall chain is irreducible; if a = 0 or c = 0, the two states within a cluster can still be
connected through the opposite cluster as long as α + β > 0.
The degrees of the states are
d1 = d2 = dA = a + α + β,
d3 = d4 = dB = c + α + β.
Define the intra-cluster proportions
rA = a
dA
,
rB = c
dB
,
and write
s =
√︁
dAdB.
From the definitions we immediately obtain
α + β
dA
= 1 −rA,
α + β
dB
= 1 −rB.
Flow consistency is verified as follows. For any state i in cluster A, the sum of one-step
transition probabilities of entering cluster B is
∑︂
j∈B
Pij = α + β
dA
,
independent of the specific position of i in A. For any state i in cluster B, the sum of
one-step transition probabilities of entering cluster A is
∑︂
j∈A
Pij = α + β
dB
,
also independent of the position of i in B.
Therefore the partition {A, B} is flow-
consistent.
Since W is symmetric, the microscopic chain is reversible.
The spectral
decomposition of Chapter 3 and the main criterion of Chapter 4 both apply to this
family.
26


<!-- page 27 -->

5.2
Symmetrized Laplacian
Let D = diag(d1, d2, d3, d4). The symmetrized Laplacian is
L = I −D−1/2WD−1/2.
Elementwise, L is:
L11 = L22 = L33 = L44 = 1;
L12 = L21 = −a
dA
= −rA;
L34 = L43 = −c
dB
= −rB;
L13 = L31 = −α
s ,
L24 = L42 = −α
s ;
L14 = L41 = −β
s ,
L23 = L32 = −β
s .
All other entries are zero. The matrix L is symmetric and self-adjoint under the Euclidean
inner product.
5.3
Intra-Cluster Invariant Subspace and Intra-Cluster Spec-
tral Value
In the symmetrized coordinate, the intra-cluster π-zero-sum subspace is spanned by two
orthonormal vectors:
eA = 1
√
2(1, −1, 0, 0),
eB = 1
√
2(0, 0, 1, −1).
Since the two states within a cluster have equal stationary mass,
∑︂
i∈A
√πieA,i = 0,
∑︂
i∈B
√πieB,i = 0.
Therefore eA and eB belong to the symmetrized version of the intra-cluster π-zero-sum
subspace. By Theorem One of Chapter 3, this subspace is an invariant subspace of L.
Compute LeA. Using the explicit entries of 5.2:
LeA = 1
√
2
⎛
⎜
⎜
⎜
⎝
1 + rA
−(1 + rA)
(β −α)/s
(α −β)/s
⎞
⎟
⎟
⎟
⎠.
Thus the projection of LeA onto eA is
eA · LeA = 1 + rA.
The projection onto eB is
eB · LeA = β −α
s
.
27


<!-- page 28 -->

Similarly compute LeB. We obtain
eA · LeB = β −α
s
,
eB · LeB = 1 + rB.
Therefore the restriction matrix of L on the intra-cluster subspace is
Mintra =
⎛
⎜
⎝
1 + rA
β −α
s
β −α
s
1 + rB
⎞
⎟
⎠.
This matrix is symmetric. Its eigenvalues are
λintra± = 1 + rA + rB
2
±
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
The smaller one is the intra-cluster spectral value:
λintra = 1 + rA + rB
2
−
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
Since L is positive semidefinite and this subspace is orthogonal to the constant function,
λintra > 0.
5.4
Macroscopic Coalesced Chain and Macroscopic Spectral Gap
The macroscopic clusters are A and B. The total inter-cluster conductance is
˜wAB = 2(α + β).
The macroscopic degrees are
˜dA = 2dA,
˜dB = 2dB.
The macroscopic stationary distribution is proportional to the macroscopic degree, and
the macroscopic transition probabilities are
˜PAB = ˜wAB
˜dA
= α + β
dA
= 1 −rA,
˜PBA = ˜wAB
˜dB
= α + β
dB
= 1 −rB.
The macroscopic chain is reversible. The nonzero eigenvalue of the symmetrized Laplacian
of a two-state chain equals ˜PAB + ˜PBA. Therefore the macroscopic spectral gap is
˜λ2 = (1 −rA) + (1 −rB) = 2 −rA −rB.
This result can also be read from Theorem One of Chapter 3: the restriction of L to
the cluster-constant subspace is isometrically conjugate to the macroscopic symmetrized
Laplacian, whose positive spectrum is the single point {˜λ2}.
28


<!-- page 29 -->

5.5
Explicit Form of the Main Criterion
By Theorem Two of Chapter 4, in the flow-consistent reversible framework, the spectral
gap change caused by coalescence is
∆= (˜λ2 −λintra)+,
where (x)+ = max(x, 0). Substituting the closed forms of 5.3 and 5.4, we obtain
∆=
⎛
⎝2 −rA −rB −
⎡
⎣1 + rA + rB
2
−
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
⎤
⎦
⎞
⎠
+
.
Simplify the expression inside the parentheses:
2 −rA −rB −1 −rA + rB
2
= 1 −3
2(rA + rB).
Therefore
∆=
⎛
⎝1 −3
2(rA + rB) +
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
⎞
⎠
+
.
This is the explicit closed-form criterion for this family.
When the square-root term
is sufficiently large or rA + rB is sufficiently small, ∆> 0, and coalescence is strictly
expansive; otherwise ∆= 0, and coalescence is lossless.
5.6
Symmetric Subfamily: Threshold and Magnitude
Let a = c and α = β. Then
rA = rB = r =
a
a + 2α,
dA = dB = a + 2α.
The off-diagonal term (β −α)/s = 0. The intra-cluster restriction matrix degenerates to
a diagonal matrix, and the intra-cluster spectral value is
λintra = 1 + r.
The macroscopic spectral gap is
˜λ2 = 2 −2r.
The strict expansion condition is
˜λ2 > λintra,
i.e.,
2 −2r > 1 + r,
equivalently,
r < 1
3.
The expansion magnitude is
∆= ˜λ2 −λintra = (2 −2r) −(1 + r) = 1 −3r.
29


<!-- page 30 -->

When r = 1/3, ∆= 0, and coalescence is lossless. When r > 1/3, ˜λ2 ≤λintra, the
microscopic spectral gap is determined by the macroscopic bottleneck, ∆= 0, and coa-
lescence is also lossless. Therefore r = 1/3 is the threshold separating strict expansion
from losslessness, and in the strict expansion region the magnitude is the linear function
1 −3r of r.
5.7
Monotonicity and Square-Root Law of Inter-Cluster Asym-
metry
Fix a, c, and α + β. Then dA, dB, rA, and rB are all unchanged, and the macroscopic
spectral gap
˜λ2 = 2 −rA −rB
remains unchanged. The intra-cluster spectral value as a function of α −β is
λintra = C −
√︄
K + (α −β)2
dAdB
,
where
C = 1 + rA + rB
2
,
K =
(︃rA −rB
2
)︃2
.
As |α −β| increases, the square-root term strictly increases, so λintra strictly decreases.
The positive-part difference
∆= (˜λ2 −λintra)+
monotonically increases with |α −β|. If initially ˜λ2 ≤λintra, then ∆= 0; when |α −β|
exceeds a threshold that makes λintra fall below ˜λ2, ∆begins to be positive and continues
to increase.
The dependence is of square-root form: the dependence of λintra on the asymmetry
α −β is through
√︄
K + (α −β)2
dAdB
,
not linearly. Therefore the response of the expansion magnitude to the directional asym-
metry of inter-cluster conductance has a square-root-type monotone amplification.
5.8
Conditions, Boundaries, and Verification Methods
The conditions under which the closed form of this family holds are as follows.
First, reversibility. W is symmetric, detailed balance automatically holds, and the
microscopic chain is reversible.
Second, flow consistency. The partition {1, 2} and {3, 4} is flow-consistent under the
fully symmetric inter-cluster topology; see 5.1. Therefore the spectral decomposition of
Chapter 3 and the main criterion of Chapter 4 apply.
Third, irreducibility. If a, c > 0 and α + β > 0, the overall chain is connected. If
a = 0 or c = 0, as long as α + β > 0, the overall chain is still connected; in this case the
direct intra-cluster edge is missing, but the equal intra-cluster degrees are guaranteed by
the fully symmetric inter-cluster structure, and the spectral decomposition still holds.
30


<!-- page 31 -->

Fourth, macroscopic chain irreducibility. This requires α+β > 0. If α+β = 0, there is
no flow between the two clusters, the macroscopic chain is disconnected, the macroscopic
spectral gap is undefined, and this is outside the scope of this family.
Fifth, spectral gap definition. All spectral gaps in this chapter refer to the second
eigenvalue of the symmetrized Laplacian in the Dirichlet-form sense. Other metric read-
ings are outside the scope of this criterion.
Boundary cases require separate attention. If only α = β but a̸ = c, then rA̸ = rB.
Although the intra-cluster restriction matrix is diagonal, the intra-cluster spectral value
is min(1 + rA, 1 + rB), and the macroscopic spectral gap is 2 −rA −rB. In this case the
expansion condition is not simply r < 1/3, but must be judged by the general positive-
part formula of 5.5. If one of α and β is zero and the other is positive, the family is
still connected, the closed form still holds, but the inter-cluster direction is completely
asymmetric. If a or c is zero, rA or rB is zero, and the square-root term in the closed
form is still well defined.
Numerical verification can be performed by parameterized simulation.
Randomly
generate a, c, α, β uniformly in [0.05, 1], and construct the 4 × 4 conductance matrix W.
Compute all eigenvalues of the symmetrized Laplacian L, and take the second smallest
as the microscopic spectral gap. Construct the macroscopic coalesced chain and compute
its second eigenvalue as the macroscopic spectral gap. Compute the smaller eigenvalue
of the intra-cluster restriction matrix Mintra as the intra-cluster spectral value. Compare
the three with the closed forms of 5.4 and 5.3. One may also fix a, c and α+β, scan α−β,
and check that λintra strictly decreases as |α −β| increases, and that the positive part of
∆is monotone. All computations rely only on dense eigenvalue solving and closed-form
arithmetic and require no external data source.
The closed form of this family strictly depends on the fully symmetric inter-cluster
topology. If the inter-cluster connection pattern is changed, both the total inter-cluster
flow and the intra-cluster restriction matrix change, and the formulas of 5.3 to 5.7 no
longer apply directly. The magnitude criterion depends on the flow-consistent reversible
framework of Chapter 4; if the partition is not flow-consistent, sign non-compression may
still hold, but the magnitude cannot use the closed form of this chapter.
6
Falsifiable Predictions
6.1
Conditional Stratification and Falsification Logic
This chapter gives four predictions that can be tested instance by instance. The four
predictions have different condition strengths and must be stated separately; one cannot
use the same set of assumptions to cover all conclusions.
The first layer is the sign layer. As long as the microscopic chain is irreducible and
reversible, the partition is arbitrary, and the macroscopic chain is defined by total-flow
aggregation, the macroscopic spectral gap is not smaller than the microscopic spectral
gap.
This layer does not require flow consistency, does not require invariance of the
cluster-constant subspace, and does not require spectral union decomposition. Its falsi-
fication method is: give an irreducible reversible microscopic chain and a partition such
31


<!-- page 32 -->

that the macroscopic spectral gap is strictly smaller than the microscopic spectral gap.
The second layer is the magnitude layer. On top of the sign layer, add a flow-consistent
partition. Then the cluster-constant subspace is an invariant subspace of the transition
operator, the symmetrized Laplacian decomposes orthogonally into a macroscopic part
and an intra-cluster part, and the spectral gap change equals the positive part of the
macroscopic spectral gap minus the intra-cluster spectral value. Its falsification method
is: give a flow-consistent reversible instance whose spectral gap change is not equal to
this positive part.
The third layer is the explicit closed-form layer. On top of the magnitude layer, restrict
to the two-cluster two-state fully symmetric conductance family. Then the macroscopic
spectral gap, the intra-cluster spectral value, and the expansion magnitude all have closed-
form expressions, and the inter-cluster directional asymmetry enters in square-root form.
Its falsification method is: give an instance satisfying the parameter conditions of this
family whose directly computed spectral values disagree with the closed form, or whose
monotonicity direction is reversed.
The fourth layer is the design-rule layer. The same microscopic chain can undergo
different coalescence schemes. Natural community partitions are usually flow-consistent,
and coalescence is lossless; cross-community pairing partitions may be flow-consistent,
or may only perform total-flow aggregation.
In either case, sign non-compression is
guaranteed by the first layer; if a magnitude reading is required, one must verify flow
consistency and use the second layer, or directly compute the difference between the
macroscopic and microscopic spectral gaps. Its falsification method is: give two partitions
of the same chain such that one exhibits compression, or the natural community partition
produces a nonzero change, or the sign direction of the cross-community pairing partition
contradicts the first layer.
The following expands each item. All decision quantities are finite-dimensional exact
computation quantities: microscopic spectral gap, macroscopic spectral gap, intra-cluster
spectral value, Dirichlet quotient. No external data source is required, and no statistical
inference is required.
6.2
Prediction One: Non-Compression under Arbitrary Parti-
tions
Statement. Let the microscopic chain be irreducible and reversible, with finite state
space, stationary distribution π, and normalized conductance w, satisfying wij = wji,
πi = di = ∑︁
j wij, ∑︁
i πi = 1. Let the partition contain at least two clusters. Define the
total-flow aggregation
˜wAB =
∑︂
i∈A
∑︂
j∈B
wij,
the macroscopic stationary distribution
˜πA =
∑︂
i∈A
πi,
and the macroscopic transition
˜PAB = ˜wAB
˜πA
.
32


<!-- page 33 -->

Then the macroscopic chain is reversible, the macroscopic spectral gap ˜λ2 is well defined,
and
λ2 ≤˜λ2.
That is, the macroscopic spectral gap is not smaller than the microscopic spectral gap,
and compression never occurs. This conclusion does not require the partition to be flow-
consistent.
Proof sketch. Define the lift map: given a macroscopic function ˜f, let the micro-
scopic function f be constant ˜fA on each cluster A. By Proposition 2.5 of Chapter 2,
the lift map is a π-isometric embedding, and the microscopic Dirichlet form equals the
macroscopic Dirichlet form pointwise. If ˜f is a macroscopic zero-mean function, then
the lifted f is a microscopic zero-mean function. The microscopic spectral gap is the
minimum of the Dirichlet quotient over microscopic zero-mean functions, so it does not
exceed the lifted quotient. Taking the infimum over all macroscopic zero-mean functions
gives λ2 ≤˜λ2. This proof uses only the inclusion relation of the lifted subspace and the
consistency of the Dirichlet form; it does not use flow consistency, self-adjointness, or
spectral union decomposition.
Boundaries and special cases.
If the partition has only one cluster, then the
macroscopic chain is a single state, the macroscopic spectral gap is undefined, and this
is outside the scope of this prediction. If the macroscopic chain has multiple clusters
but irreducibility fails, the definition of the macroscopic spectral gap requires additional
treatment; under the conditions that the microscopic chain is irreducible and the partition
covers the whole space, the macroscopic chain is irreducible, so this case does not occur.
If some intra-cluster states are unreachable in the microscopic chain, then microscopic
irreducibility has already been violated and is outside the assumptions.
Falsification method. Construct an irreducible reversible microscopic chain and a
partition, and directly compute the second eigenvalue of the microscopic symmetrized
Laplacian and the second eigenvalue of the symmetrized Laplacian of the macroscopic
total-flow aggregation chain. If ˜λ2 < λ2 occurs, this prediction is falsified. One coun-
terexample is sufficient.
6.3
Prediction Two: Magnitude Formula in the Flow-Consistent
Reversible Framework
Statement. On top of the microscopic reversibility assumption of Prediction One, add
flow consistency of the partition. Flow consistency means: for any clusters A and B,
there exists a constant cAB such that for every i in A,
∑︂
j∈B
Pij = cAB.
Then the cluster-constant subspace is an invariant subspace of the symmetrized Lapla-
cian, and its orthogonal complement is the intra-cluster π-zero-sum subspace. Denote
the macroscopic spectral gap by ˜λ2, and denote the intra-cluster spectral value by λintra,
i.e., the minimum eigenvalue of the restriction of the symmetrized Laplacian to the
intra-cluster π-zero-sum subspace. If this subspace is the zero subspace, by convention
λintra = +∞. Define the spectral gap change
∆= ˜λ2 −λ2.
33


<!-- page 34 -->

Then
∆= (˜λ2 −λintra)+,
where (x)+ = max(x, 0). Equivalently, if ˜λ2 ≤λintra, then ∆= 0; if ˜λ2 > λintra, then
∆= ˜λ2 −λintra > 0.
Proof sketch. By the spectral decomposition of Chapter 3, the spectrum of the
symmetrized Laplacian equals the union of the macroscopic restricted spectrum and the
intra-cluster restricted spectrum. The microscopic spectral gap equals the minimum of
the two:
λ2 = min(˜λ2, λintra).
Therefore
∆= ˜λ2 −min(˜λ2, λintra) = (˜λ2 −λintra)+.
This formula depends on flow consistency, because only flow consistency can ensure that
the cluster-constant subspace is invariant, thereby ensuring spectral union decomposition.
If the partition is not flow-consistent, a cluster-constant function may split within a
cluster after transition, spectral union decomposition does not hold, and λintra cannot be
interpreted as the restricted spectral value on the orthogonal complement.
Falsification method. Construct an irreducible reversible chain and a flow-consistent
partition, and independently compute the microscopic spectral gap, the macroscopic spec-
tral gap, and the minimum restricted intra-cluster eigenvalue. If the change ∆is not
equal to (˜λ2 −λintra)+, this prediction is falsified. One may also check two directions: if
˜λ2 ≤λintra while ∆is nonzero; or if ˜λ2 > λintra while ∆is not equal to ˜λ2 −λintra.
Boundaries and special cases. If every cluster is a single state, then the intra-
cluster subspace is the zero subspace, λintra = +∞, and ∆= 0, consistent with the
fact that coalescence does nothing. If macroscopic irreducibility fails, the macroscopic
spectral gap is undefined, and this is outside the scope of this prediction. If the chain
is not reversible, even if the partition is flow-consistent, the invariance of the orthogonal
complement does not automatically hold, and the magnitude formula cannot be applied.
6.4
Prediction Three: Square-Root Monotonicity of the Two-
Cluster Fully Symmetric Family
Statement. Take the four-state two-cluster fully symmetric family. States 1, 2 belong to
cluster A, and states 3, 4 belong to cluster B. The intra-cluster conductances are a and
c, and the inter-cluster conductances are configured in the fully symmetric pattern: each
microscopic state connects to the two states of the opposite cluster with two conductances
α and β. Specifically,
W12 = W21 = a,
W34 = W43 = c,
W13 = W31 = α,
W24 = W42 = α,
W14 = W41 = β,
W23 = W32 = β.
Write
dA = a + α + β,
dB = c + α + β,
rA = a
dA
,
rB = c
dB
.
34


<!-- page 35 -->

The macroscopic spectral gap is
˜λ2 = 2 −rA −rB.
The intra-cluster spectral value is
λintra = 1 + rA + rB
2
−
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
The expansion magnitude is
∆= (˜λ2 −λintra)+.
Fix a, c, and α + β. Then dA, dB, rA, rB, and ˜λ2 are all unchanged. As |α −β| increases,
the second term inside the square root, (α −β)2/(dAdB), strictly increases, so λintra
strictly decreases, and the positive part ∆monotonically increases. The dependence is
of square-root form, not linear.
Falsification method. Fix a, c, and α + β, and scan α −β over the range where
α, β ≥0 and α + β is fixed. For each value, directly compute the smaller eigenvalue of
the intra-cluster restriction matrix and compare with the closed form. If |α−β| increases
while λintra does not decrease, or the positive part ∆does not monotonically increase, or
the closed form disagrees with the direct computation, this prediction is falsified. One
may also fix other parameters and vary only the difference between α and β to check the
square-root-type response.
Boundaries and special cases. If α = β, the off-diagonal term is zero, and the
intra-cluster spectral value degenerates to 1 + (rA + rB)/2 −|rA −rB|/2, i.e., min(1 +
rA, 1 + rB). If further a = c, then rA = rB = r, the intra-cluster spectral value is 1 + r,
the macroscopic spectral gap is 2 −2r, the strict expansion condition is r < 1/3, and
the expansion magnitude is 1 −3r. If a or c is zero, as long as α + β > 0, the family is
still connected, and the closed form still holds. If α + β = 0, the macroscopic chain is
disconnected, the macroscopic spectral gap is undefined, and this is outside the scope of
this prediction.
6.5
Prediction Four: Design Rules on the Same Chain
Statement.
The same microscopic chain can exhibit different spectral effects under
different coalescence schemes. Consider a two-community chain: states 0, 1 belong to
community A, and states 2, 3 belong to community B. The intra-community conductance
is 4.0, i.e., W01 = W23 = 4.0. The inter-community conductances are connected in the
fully symmetric pattern: take α = 0.15, β = 0.1, i.e.,
W02 = W20 = α,
W13 = W31 = α,
W03 = W30 = β,
W12 = W21 = β.
All other off-diagonal entries are zero. The degrees of the four states are all 4.25.
Coalescence scheme one takes the natural community partition {0, 1} and {2, 3}. This
partition is flow-consistent: the total probability for state 0 to enter the other cluster is
α+β = 0.25, and the total probability for state 1 to enter the other cluster is β+α = 0.25,
so they are equal; the same holds for the other cluster. Therefore Prediction Two applies.
A direct computation gives a microscopic spectral gap of about 0.1176, a macroscopic
35


<!-- page 36 -->

spectral gap of about 0.1176, and a change of zero. Natural community coalescence is
lossless.
Coalescence scheme two takes the cross-community pairing partition {0, 2} and {1, 3}.
First check flow consistency: the sum of one-step transition probabilities from state 0
into cluster {1, 3} is (4.0 + 0.1)/4.25, and the sum from state 2 into cluster {1, 3} is
(0.1 + 4.0)/4.25, so they are equal, about 0.9647; the sums from states 1 and 3 into
the opposite cluster are similarly equal. Hence in this instance the pairing partition is
flow-consistent, and Prediction Two applies directly: the directly computed intra-cluster
spectral value is about 0.1176, the change given by the positive-part formula is about
1.8118, consistent with the direct macroscopic reading.
At the same time, sign non-
compression is guaranteed by Prediction One—this conclusion requires only that the
microscopic chain be reversible and that the macroscopic chain be defined by total-flow
aggregation, and it does not reverse even if the partition is not flow-consistent. A direct
computation gives a microscopic spectral gap of about 0.1176, a macroscopic spectral gap
of about 1.9294, and a change of about 1.8118.
It must be emphasized that the flow consistency of the pairing partition in this instance
is a special case of the fully symmetric inter-cluster topology and the four-state equal-
degree structure, not a general property of cross-community pairing partitions. If the
topology, parameters, or partition change, the flow consistency of the pairing partition
must be rechecked according to the procedure of Appendix C.3 before deciding whether
the magnitude reading uses the positive-part formula or direct macroscopic computation.
Design rule. Therefore it can be stated as: for the same chain, natural community
coalescence is usually lossless, and coalescence crossing community boundaries is usually
expansive. The spectral effect is determined by the coalescence scheme, not only by the
chain itself.
Falsification method. For the above parameterized chain, compute the microscopic
spectral gap, macroscopic spectral gap, and change for the natural community partition
and the cross-community pairing partition separately. If the natural community partition
produces a nonzero change, or the cross-community pairing partition exhibits compres-
sion, or the same chain gives the same spectral effect under the two partitions, this
prediction is falsified.
Boundaries and special cases. The flow consistency of the cross-community pair-
ing partition depends on the fully symmetric topology and the specific definition of the
partition; this instance is verified to satisfy it, and other instances must be checked one
by one. If the partition is not flow-consistent, sign non-compression is always guaran-
teed by Prediction One; if the magnitude formula is required, one should first verify
flow consistency, or directly compute the difference between the macroscopic and micro-
scopic spectral gaps. If macroscopic irreducibility fails, the macroscopic spectral gap is
undefined, and this is outside the scope of this prediction.
6.6
Risks, Boundaries, and Limitations
First, the sign conclusion and the magnitude conclusion have different condition strengths.
Sign non-compression holds for arbitrary partitions, requiring only that the microscopic
chain be irreducible and reversible and that the macroscopic chain be defined by total-flow
aggregation. The magnitude formula requires a flow-consistent partition, because spectral
union decomposition depends on the invariance of the cluster-constant subspace. The
36


<!-- page 37 -->

explicit closed form further requires the two-cluster two-state fully symmetric topology.
The three types of conclusions cannot substitute for one another.
Second, the determination of flow consistency must use conditional probability sums,
not unnormalized conductance sums. For different starting states in the same cluster,
the sum of one-step transition probabilities into another cluster must be the same. If
unnormalized flows are used, one must divide by the degree of the starting state before
comparison. The natural community partition in the design-rule example satisfies this
condition; the flow consistency of the cross-community pairing partition depends on the
specific partition and topology and should not be assumed a priori.
Third, macroscopic chain reversibility automatically holds for total-flow aggregation.
As long as the microscopic chain is reversible, wij = wji, then ˜wAB = ˜wBA, so the
macroscopic chain is reversible. But macroscopic reversibility is not equivalent to spectral
union decomposition.
Spectral union decomposition also requires flow consistency to
make the cluster-constant subspace invariant. If the partition is not flow-consistent, the
sign conclusion still holds, but the magnitude cannot use the positive-part formula.
Fourth, the definition of the spectral gap is a substantive boundary.
All spectral
gaps in this chapter refer to the second eigenvalue of the symmetrized Laplacian in the
Dirichlet-form sense. If the modular spectral gap or another non-symmetrized convention
is used, the magnitude formulas of Predictions Two and Three do not automatically hold,
and there may even be a phenomenon in which one metric changes while another does
not. The choice of metric is outside the binding range of the criterion of this chapter.
Fifth, non-reversible chains are not covered by the magnitude formula. Sign non-
compression may still hold for non-reversible chains, but the symmetrized self-adjointness
is missing, the invariance of the orthogonal complement of the cluster-constant subspace
does not automatically hold, and spectral union decomposition and the positive-part
formula require separate scrutiny. If one only discusses the pointwise equality of the
Dirichlet form on cluster-constant functions, flow consistency and the lift construction
can still be formally defined, but the magnitude conclusion cannot be derived from this
chapter.
Sixth, numerical verification uses parameterized simulation.
When randomly gen-
erating reversible chains, one may take the number of states between 4 and 8, add a
uniform background conductance to a random symmetric conductance matrix to ensure
connectivity, and randomly choose a partition into 2 to 4 clusters. For each instance,
compute the second eigenvalue of the microscopic symmetrized Laplacian and the second
eigenvalue of the symmetrized Laplacian of the macroscopic total-flow aggregation chain,
and check non-compression. If the partition is flow-consistent, additionally compute the
minimum restricted intra-cluster eigenvalue and check the positive-part formula. If the
partition is not flow-consistent, check only the sign direction. The two-cluster fully sym-
metric family is parameterized by a, c, α, β in positive ranges, and the closed form and
monotonicity are checked. All computations rely only on dense eigenvalue solving and
closed-form arithmetic and require no external data source.
In summary, the four predictions cover the four levels of sign, magnitude, explicit
closed form, and design rule. Prediction One holds rigorously for arbitrary partitions;
Prediction Two holds rigorously in the flow-consistent reversible framework; Prediction
Three holds rigorously within the two-cluster two-state fully symmetric family; Predic-
tion Four gives a lossless instance on the natural community partition and an expansive
instance on the cross-community pairing partition, where the sign direction is guaranteed
by Prediction One, and the magnitude reading uses the positive-part formula or direct
37


<!-- page 38 -->

computation according to the flow-consistency condition.
7
Open Boundaries and Honest Statements
This chapter clarifies the scope of applicability of the conclusions of this paper, the con-
ditional stratification, and boundary cases. All spectral gaps in the paper refer to the
second eigenvalue of the symmetrized Laplacian in the Dirichlet-form sense; all coales-
cence refers to the macroscopic chain defined by total-flow aggregation, where a flow-
consistent partition is an additional condition for obtaining spectral union decomposition
and the magnitude formula. The following items explain the boundaries of the sign con-
clusion, the magnitude formula, the intra-cluster spectral value, the choice of metric, and
machine-check coverage.
7.1
Conditional Stratification of the Sign Conclusion and the
Magnitude Formula
The conclusions of this paper are divided into two layers with different condition strengths,
which cannot substitute for one another.
The first layer is the sign conclusion. For an irreducible reversible chain, under an
arbitrary partition, as long as the macroscopic chain is defined by total-flow aggregation,
the macroscopic spectral gap is not smaller than the microscopic spectral gap, and com-
pression never occurs. The proof of this conclusion uses only the isometry of the lift map
and the consistency of the Dirichlet form; it does not require flow consistency, does not
require invariance of the cluster-constant subspace, and does not require spectral union
decomposition. For a non-reversible chain, if the partition is flow-consistent, the Dirichlet
form is pointwise equal on cluster-constant functions under lifting, and the inclusion rela-
tion of the lifted subspace still gives that the macroscopic spectral gap is not smaller than
the microscopic spectral gap. This argument does not use self-adjointness, so reversibility
is not a necessary condition for the sign conclusion. The sign conclusion covers arbitrary
partitions of reversible chains, and flow-consistent coalescence of non-reversible chains.
The second layer is the magnitude formula. Under the joint assumption of an irre-
ducible reversible chain and a flow-consistent partition, the spectral gap change satisfies
the positive-part formula: the change equals the positive part of the macroscopic spectral
gap minus the intra-cluster spectral value. This formula depends on the spectral decom-
position of Chapter 3, and the spectral decomposition depends on the flow-consistent
partition making the cluster-constant subspace an invariant subspace of the transition
operator, and on reversibility making the orthogonal complement of this subspace still
invariant. If the partition is not flow-consistent, a cluster-constant function may split
within a cluster after transition, spectral union decomposition does not hold, and the
magnitude cannot use the positive-part formula. If the chain is not reversible, even if
the partition is flow-consistent, the invariance of the orthogonal complement does not
automatically hold, and spectral union decomposition and the magnitude formula cannot
be derived from this paper. Therefore, reversibility carries the magnitude formula and
spectral decomposition, not the sign direction.
38


<!-- page 39 -->

The choice of metric is another substantive boundary.
All spectral gaps, spectral
gap changes, and intra-cluster spectral values in this paper refer to readings of the sym-
metrized Laplacian in the Dirichlet-form sense. If the modular spectral gap or another
non-symmetrized convention is used, the magnitude reading may change, and there may
even be a phenomenon in which one metric changes while another does not. Readings
outside the Dirichlet metric are outside the binding range of the criterion of this paper. If
there are observations of non-universal direction, they can only come from differences in
metric convention or direct readings of non-symmetric operators, not from the coverage
of the sign conclusion of this paper.
7.2
Computation Boundary of the Intra-Cluster Spectral Value
For flow-consistent coalescence of a general reversible chain, the intra-cluster spectral
value is defined as the minimum eigenvalue of the restriction of the symmetrized Laplacian
to the intra-cluster π-zero-sum subspace. This subspace is orthogonal to the cluster-
constant subspace and is guaranteed to be invariant by Theorem One of Chapter 3.
The intra-cluster spectral value generally has no closed-form expression, but it can be
computed numerically: construct the symmetrized Laplacian, take an orthonormal basis
of the intra-cluster π-zero-sum subspace, and compute the minimum eigenvalue of the
restriction matrix.
The explicit closed form holds only for the two-cluster two-state fully symmetric
family. The inter-cluster conductances of this family are configured in a fully symmetric
pattern: each microscopic state connects to the two states of the opposite cluster with
two conductances α and β.
Under this topology, the intra-cluster restriction matrix
degenerates to a 2 × 2 symmetric matrix, whose eigenvalues have a square-root closed
form. If the inter-cluster connection pattern is changed, both the total inter-cluster flow
and the intra-cluster restriction matrix change, and the closed form no longer applies
directly. Therefore, the explicit criterion of Chapter 5 is a family-level conclusion, not a
universal closed form for general reversible chains.
7.3
Interpretation Boundary of the Expansion Reading
The parallax reading given in Chapter 4 is an explanation at the level of spectral struc-
ture: coalescence eliminates intra-cluster structure faster than the macroscopic bottleneck
if and only if there exists an intra-cluster mode slower than the macroscopic bottleneck,
and the relaxation after coalescence appears faster. Expansion is a parallax after the
slow mode is eliminated, not the generation of new information. This explanation lo-
cates the error of the naive expectation clearly, but it does not constitute a quantitative
correspondence at the level of information measures. Rates in the information-theoretic
sense, entropy production, channel capacity, or other measures require separate analysis
and cannot be read directly from the spectral gap change.
7.4
Machine-Check Boundary
All machine checks in this paper are finite-dimensional exact computations, with no sta-
tistical component and no external data source. They can be independently reproduced
39


<!-- page 40 -->

by parameterized simulation.
Machine check one tests non-compression under arbitrary partitions. Randomly gen-
erate 300 irreducible reversible chains, with the number of states between 4 and 8, add
a uniform background conductance of 0.02 to a random symmetric conductance matrix
to ensure connectivity, and randomly choose a partition into 2 to 4 clusters. For each
instance, compute the second eigenvalue of the microscopic symmetrized Laplacian and
the second eigenvalue of the symmetrized Laplacian of the macroscopic total-flow aggre-
gation chain. The minimum margin is negative zero, i.e., zero within machine precision,
and the nonnegative prediction holds. Strictly expansive instances account for 91.7%,
and equality instances account for 8.3%. The protocol is dense eigenvalue solving.
Machine check two tests the closed-form solution of the two-cluster two-state fully
symmetric family. Randomly generate 60 parameter sets, with a, c, α, β uniformly chosen
in 0.05 to 1. Compute the macroscopic spectral gap and the intra-cluster spectral value
by the closed form of Chapter 5, and compare with direct computation from the 4 ×
4 symmetrized matrix and the coalesced chain.
All 60 sets agree, with residuals not
exceeding 10−10. The protocol is dense eigenvalue solving plus closed-form arithmetic.
Machine check three tests the three-state criterion. The equality state gives a change
of zero; the strict expansion state gives a change of 1.2; the mixed state gives a change
of 0.2108. All three states are hit. The protocol is the same as machine check two.
Machine check four tests the design rule. Construct a two-community chain, with
intra-community conductance 4.0, inter-community conductances connected in the fully
symmetric pattern, and α = 0.15, β = 0.1. The natural community partition gives a
microscopic spectral gap of about 0.1176, a macroscopic spectral gap of about 0.1176,
and a change of zero. The cross-community pairing partition gives a microscopic spec-
tral gap of about 0.1176, a macroscopic spectral gap of about 1.9294, and a change of
about 1.8118. The sign direction of the cross-community pairing partition is guaranteed
by arbitrary-partition non-compression; the magnitude reading uses the positive-part
formula or directly computes the difference between the macroscopic and microscopic
spectral gaps according to the flow-consistency condition. The protocol is the same as
machine check one.
Machine checks cover a finite parameter range and cannot replace a general proof.
The general proofs are given in Chapters 3, 4, and 5. The role of machine checks is to
independently verify numerical assertions and boundary cases.
7.5
Status of Classical Facts
The correspondence between reversible chains and conductance networks, the variational
characterization of the spectral gap, the relation between the Dirichlet form and the
symmetrized Laplacian, and the basic properties of lumpability are all established basic
facts in the literature. The use of these facts in this paper is limited to statement and
assembly, and no re-proof is claimed. The contributions of this paper are: under the
flow-consistent reversible framework, giving the orthogonal invariant decomposition and
spectral union structure of the symmetrized Laplacian; deriving the positive-part formula
for the spectral gap change; giving the explicit closed form for the two-cluster two-state
fully symmetric family; and clarifying the conditional stratification of the sign conclusion
and the magnitude formula, so that arbitrary-partition sign non-compression and the
magnitude criterion under the flow-consistent framework each occupy their proper place.
40


<!-- page 41 -->

7.6
Risks and Limitations
First, the sign conclusion for non-reversible chains depends on flow-consistent coalescence
and the definition of the Dirichlet-form reading. If other non-symmetrized spectral read-
ings are used, the conclusion needs to be re-examined. This paper does not claim that
the magnitude formula holds for non-reversible chains.
Second, the magnitude formula strictly depends on reversibility and a flow-consistent
partition. Under a non-flow-consistent partition, the sign direction may still hold, but the
magnitude cannot use the positive-part formula and must directly compute the difference
between the macroscopic and microscopic spectral gaps.
Third, the explicit closed form covers only the two-cluster two-state fully symmetric
family. For general families, the intra-cluster spectral value requires numerical computa-
tion, and the closed form does not directly apply.
Fourth, the choice of metric is a substantive boundary. The criterion of this paper
is binding only for the symmetrized Dirichlet spectral gap. Under other metrics, the
magnitude and even the sign direction of spectral readings require separate analysis.
Fifth, machine checks cover a finite parameter range and finite number of states and
cannot replace a general proof. The general proofs and boundary counterexamples have
been given in Chapters 2 to 6. The role of machine checks is to provide a repeatable
numerical verification path.
The above boundaries do not weaken the core conclusions of this paper; rather, they
place the conclusions within a precise conditional framework. Sign non-compression holds
for arbitrary partitions of reversible chains and for flow-consistent coalescence of non-
reversible chains; the magnitude formula holds for flow-consistent coalescence of reversible
chains; the explicit closed form holds within the two-cluster two-state fully symmetric
family. The three types of conclusions have different condition strengths and different
scopes of applicability and cannot substitute for one another.
8
Series Interface and Open Boundaries
8.1
Position of the Coalescence Operator in the Series Spec-
trum
This paper is the N-th paper in the Ladder of Truncation series. The series uses trun-
cation, coalescence, and splitting as basic topological operators: Paper A (Zhou and
Zhou, 2026A) establishes a unified criterion for hard truncation, soft truncation, and
meta-truncation; Paper K (Zhou and Zhou, 2026K) gives the adjoint construction of
coalescence and splitting; Paper B (Zhou and Zhou, 2026B) provides the paradigm of
algebraic hard truncation; Paper H (Zhou and Zhou, 2026H) gives the residue reading
for the same operator family with residue as boundary. This paper treats the most hard-
enable link in this family: coalescence on finite-state reversible chains, whose spectral
consequences can be completely proved, constituting an instance of a hardened layer of
the series at the Markov-chain spectral level.
The coalescence in this paper is the instantiation at the spectral level of the coalescence
operator referred to in Paper A. The macroscopic stationary distribution ˜πA = ∑︁
i∈A πi
41


<!-- page 42 -->

is precisely the cluster-level aggregation of the series information ledger; the isometry of
the lift map (Proposition 2.5) ensures that the ledger is conserved under coalescence, and
cluster-level readings do not falsify microscopic information. This is the concrete form
at the spectral level of the series discipline of information conservation: coalescence loses
structure, but loss of structure is not equivalent to loss of rate (the parallax reading of
Chapter 4), and the information ledger itself is lossless.
8.2
Interfaces with Previous Theorems
First, the theme of Paper C (Zhou and Zhou, 2026C) is spectral gap preservation and
regularity boundaries. This paper gives its reverse precise form: coalescence never com-
presses the spectral gap (Corollary 2.6, Prediction One), and spectral gap preservation is
exactly the equality case of flow-consistent coalescence (the equality criterion of Theorem
Two). The regularity boundary problem of Paper C—what kind of structural perturba-
tion preserves the spectral gap—corresponds in this paper to the comparison of “which
is slower, the macroscopic bottleneck or the slowest intra-cluster mode.”
Second, Paper M (Zhou and Zhou, 2026M) establishes a conditional bidirectional
theorem for spectral gap closure for the Burgers equation, and its characteristic trans-
port network criterion gives a necessary and sufficient condition for spectral gap closure.
Theorem Two of this paper is the closure criterion on the discrete Markov chain side:
λ2 = min(˜λ2, λintra). Both sides share the same structure: the spectral gap is determined
by the minimum of the bottleneck rate and the slowest internal mode rate, and the closure
condition is the condition under which the two align.
Third, Paper J (Zhou and Zhou, 2026J) registers the failure of injectivity at the
budget crossing. Appendix D.2 of this paper gives the corresponding failure coordinate
on non-reversible chains: spectral union decomposition does not hold, and the deviation
of the positive-part formula is about 0.005.
The failure manifests as a failure of the
magnitude reading, not a reversal of the sign direction—sign non-compression still holds
under flow-consistent coalescence of non-reversible chains (Proposition D.1).
Fourth, the geometric soft truncation anatomy of Paper D (Zhou and Zhou, 2026D)
and the bookkeeping recalculation of the four-dimensional Kakeya combinatorial ceiling
of Paper E (Zhou and Zhou, 2026E) represent the geometric line and combinatorial line
of the series, and Paper I (Zhou and Zhou, 2026I) establishes the registration convention
for the application landscape and open boundaries. This paper is on the spectral line
and shares with the three papers the same machine-check discipline: bookkeeping before
assertion, protocol before numerical values (Chapter 7 and Appendix A).
Fifth, the three-layer rigid architecture of Paper F (Zhou and Zhou, 2026F) corre-
sponds in this paper to the two disciplines of Chapter 1 and the honest statements of
Chapter 7; the categorical unification of Paper G (Zhou and Zhou, 2026G) suggests the
functorial direction of the spectral decomposition of this paper (see the open problem
registration in 8.3).
8.3
Open Problem Registration
Following the convention established in Paper I, this paper registers the interface gaps
with the rest of the series before closing.
42


<!-- page 43 -->

First, general magnitude criterion for non-reversible chains. The sign conclusion has
been established (Proposition D.1), and the failure mechanism has been located (the or-
thogonal complement of the cluster-constant subspace is no longer invariant, and spectral
union decomposition does not hold), but a general non-reversible coalescence magnitude
criterion has not yet been established and awaits later papers.
Second, classification of metric sensitivity. Appendix D.3 shows that the coalescence
effect can disappear under the modular spectral gap, and the choice of spectral gap metric
is a substantive boundary. The complete classification of coalescence effects under the
modular metric and the Dirichlet metric, and its interaction with the regularity boundary
of Paper C, has not yet been completed.
Third, boundary of family closed forms. The closed form of Chapter 5 depends on
the fully symmetric inter-cluster topology. Under multi-cluster or asymmetric topologies,
the intra-cluster spectral value can only be computed numerically, and a general closed
form is open.
Fourth, functorialization of spectral decomposition. Formulating Theorem One as a
natural transformation between the coalescence operator and the spectral gap reading,
so that a change of coalescence scheme appears as a natural transformation between
functors rather than case-by-case computation, is the next step toward connecting with
the categorical unification of Paper G.
Fifth, connection between the spectral line and the number-theoretic line.
Paper
L (Zhou and Zhou, 2026L) establishes a truncation coordinate at the number-theoretic
layer, and this paper establishes a truncation coordinate at the spectral layer; the map
between the two coordinates has not yet been established.
8.4
Machine Checks and Debt Settlement
The four groups of machine checks in Appendix A and the algorithm descriptions in Ap-
pendix C constitute the independently reproducible numerical foundation of this paper:
all machine checks are finite-dimensional exact computations, with no statistical com-
ponent and no external data source. Random instances do not archive random seeds;
nonnegativity is guaranteed by Corollary 2.6, and a reproducer using any seed should
pass, with instance split proportions fluctuating slightly with the seed (registration in
Appendix A.7). Apart from this, this paper has no unsettled computational debt: all
key numerical values of the four groups of machine checks have been independently re-
produced, and the computational specifications of the two non-reversible symmetrization
conventions have been given completely (Appendix C.9).
9
Conclusion
9.1
Conditional Framework and Core Questions
The spectral gap characterizes the relaxation rate of a Markov chain, and coalescence
merges microscopic states into macroscopic states. The naive expectation is: coalescence
discards microscopic structure, so the spectral gap should compress. This paper addresses
43


<!-- page 44 -->

this problem within the framework of finite-state, irreducible, reversible chains and flow-
consistent coalescence, and divides the conclusions by condition strength into four layers:
the sign layer, the magnitude layer, the explicit closed-form layer, and the design-rule
layer. The four layers have different scopes of applicability and cannot substitute for
one another. Chapter 8 registers the interface positions and open boundaries of these
conclusions in the Ladder of Truncation series.
The sign layer requires only that the microscopic chain be irreducible and reversible,
the partition be arbitrary, and the macroscopic chain be defined by total-flow aggregation.
The magnitude layer adds a flow-consistent partition on top of the sign layer, thereby
ensuring that the cluster-constant subspace is an invariant subspace of the transition op-
erator and that the symmetrized Laplacian decomposes orthogonally into a macroscopic
part and an intra-cluster part. The explicit closed-form layer is further restricted to the
two-cluster two-state fully symmetric conductance family. The design-rule layer discusses
the differences in spectral effects of the same chain under different coalescence schemes,
where the sign direction is guaranteed by the sign layer, and the magnitude reading
uses the positive-part formula or direct computation according to the flow-consistency
condition.
9.2
Spectral Decomposition and Magnitude Criterion
Under the joint assumption of an irreducible reversible chain and a flow-consistent par-
tition, the symmetrized Laplacian decomposes orthogonally under the Euclidean inner
product as
Csym ⊕Zsym,
where Csym is the cluster-constant subspace and Zsym is its Euclidean orthogonal com-
plement, i.e., the symmetrized version of the intra-cluster π-zero-sum subspace. Both
subspaces are invariant, and the spectrum, counted with algebraic multiplicity, equals
the union of the two restricted spectra. The restriction of L to Csym is isometrically
conjugate to the symmetrized Laplacian of the macroscopic coalesced chain. Therefore
the microscopic spectral gap satisfies
λ2 = min(˜λ2, λintra),
where ˜λ2 is the macroscopic spectral gap and λintra is the minimum of the restricted intra-
cluster spectrum. If the intra-cluster subspace is the zero subspace, then by convention
λintra = +∞.
From this we obtain the positive-part formula for the spectral gap change:
∆= (˜λ2 −λintra)+.
When ˜λ2 ≤λintra, the change is zero, and coalescence is lossless. When ˜λ2 > λintra, the
change equals ˜λ2 −λintra, and coalescence is strictly expansive. Expansion is not the
generation of new information, but a parallax after intra-cluster modes slower than the
macroscopic bottleneck are eliminated. The naive expectation equates loss of structure
with loss of rate, ignoring that losing a slow mode raises the apparent rate.
The sign non-compression conclusion can hold under weaker conditions. For an ar-
bitrary partition, without requiring flow consistency, as long as the microscopic chain
is irreducible and reversible and the macroscopic chain is defined by total-flow aggrega-
tion, the lift map is an isometric embedding, and the microscopic Dirichlet form equals
44


<!-- page 45 -->

the macroscopic Dirichlet form pointwise on cluster-constant functions. The inclusion
relation of the lifted subspace directly gives
λ2 ≤˜λ2.
This proof does not use self-adjointness, spectral union decomposition, or the intra-cluster
spectral value.
Therefore the sign direction holds for arbitrary partitions, while the
magnitude formula strictly depends on the flow-consistent partition and reversibility.
For non-reversible chains, if the partition is flow-consistent, the Dirichlet form is still
pointwise equal on cluster-constant functions under lifting, and sign non-compression still
holds. But when reversibility is absent, the transition operator is no longer self-adjoint
under the stationary weighted inner product, the orthogonal complement of the cluster-
constant subspace is not automatically invariant, and spectral union decomposition and
the positive-part formula cannot be derived from the framework of this paper. Reversibil-
ity carries the magnitude formula and spectral decomposition, not the sign direction.
9.3
Explicit Family and Design Rules
The two-cluster two-state fully symmetric family gives a complete closed form. States 1, 2
belong to cluster A, and states 3, 4 belong to cluster B. The intra-cluster conductances
are a and c, and the inter-cluster conductances are configured in the fully symmetric
pattern: each microscopic state connects to the two states of the opposite cluster with
two conductances α and β. Write the intra-cluster proportions
rA =
a
a + α + β ,
rB =
c
c + α + β .
The macroscopic spectral gap is
˜λ2 = 2 −rA −rB.
The intra-cluster spectral value is
λintra = 1 + rA + rB
2
−
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
The expansion magnitude is the positive part of the difference. The directional asymme-
try of inter-cluster conductance enters the square root in squared form, and then affects
the intra-cluster spectral value through the square-root function. When a, c, and α + β
are fixed, the macroscopic spectral gap is unchanged, increasing |α −β| strictly decreases
the intra-cluster spectral value, and the positive part of the expansion magnitude mono-
tonically increases, with a square-root-type response.
In the symmetric subfamily a = c, α = β, write the common intra-cluster proportion
r. The macroscopic spectral gap is 2 −2r, and the intra-cluster spectral value is 1 + r.
Strict expansion holds if and only if r < 1/3, and the expansion magnitude is 1 −3r.
r = 1/3 is the threshold; when r > 1/3, the change is zero, and coalescence is lossless.
The design rule is embodied by two coalescence schemes on the same chain. The
natural community partition is flow-consistent, coalescence is lossless, and the microscopic
and macroscopic spectral gaps are equal. The cross-community pairing partition is also
45


<!-- page 46 -->

verified to be flow-consistent (Chapter 6), its sign direction is guaranteed by Prediction
One, and its magnitude is given by Prediction Two with the same reading. In general,
the flow consistency of the cross-community pairing partition cannot be assumed a priori:
when it is satisfied, the magnitude reading uses the positive-part formula; when it is not,
one reads the direct difference between the macroscopic and microscopic spectral gaps,
and the sign direction in both cases is guaranteed by arbitrary-partition non-compression.
The same chain exhibits different spectral effects under different coalescence schemes,
showing that the spectral effect is determined jointly by the coalescence scheme and the
chain, not only by the chain itself.
9.4
Machine-Check Reproduction
All four groups of machine checks are hit, and all are finite-dimensional exact com-
putations, with no statistical component and no external data source.
They can be
independently reproduced by parameterized simulation.
Machine check one tests non-compression under arbitrary partitions. Randomly gen-
erate 300 irreducible reversible chains, with the number of states between 4 and 8, add
a uniform background conductance of 0.02 to a random symmetric conductance matrix
to ensure connectivity, and randomly choose a partition into 2 to 4 clusters. For each in-
stance, compute the second eigenvalue of the microscopic symmetrized Laplacian and the
second eigenvalue of the symmetrized Laplacian of the macroscopic total-flow aggregation
chain. The minimum margin is negative zero, i.e., zero within machine precision, and the
nonnegative prediction holds. Strictly expansive instances are 275, accounting for 91.7%;
equality instances are 25, accounting for 8.3%. Nonnegativity is guaranteed by Corollary
2.6, and the split proportions fluctuate slightly with the random seed (Appendix A.7).
Machine check one tests the sign layer, not the magnitude layer.
Machine check two tests the closed-form solution of the two-cluster two-state fully
symmetric family. Randomly generate 60 parameter sets, with a, c, α, β uniformly chosen
in 0.05 to 1. Compute the macroscopic spectral gap and the intra-cluster spectral value
by the closed form, and compare with direct computation from the 4 × 4 symmetrized
matrix and the coalesced chain. All 60 sets agree, with maximum residual not exceeding
10−10.
Machine check three tests the three-state criterion. The equality state gives a change
of zero; the strict expansion state gives a change of 1.2; the mixed state gives a change
of 0.2108. All three states are hit.
Machine check four tests the design rule. Construct a two-community chain, with
intra-community conductance 4.0, inter-community conductances connected in the fully
symmetric pattern, and α = 0.15, β = 0.1. The natural community partition gives a
microscopic spectral gap of about 0.1176, a macroscopic spectral gap of about 0.1176, and
a change of zero. The cross-community pairing partition is verified to be flow-consistent,
giving a microscopic spectral gap of about 0.1176, a macroscopic spectral gap of about
1.9294, and a change of about 1.8118, with the sign direction and magnitude guaranteed
by Prediction One and Prediction Two respectively.
46


<!-- page 47 -->

9.5
Boundaries and Limitations
First, reversibility carries the magnitude formula and spectral decomposition. On non-
reversible chains, sign non-compression may still hold under flow-consistent coalescence,
but the magnitude formula does not automatically hold.
Second, the flow-consistent partition carries spectral union decomposition. Under a
non-flow-consistent partition, the cluster-constant subspace is not necessarily an invariant
subspace of the transition operator, and the spectrum cannot be written as the union
of the macroscopic restricted spectrum and the intra-cluster restricted spectrum. In this
case the sign direction is still guaranteed by arbitrary-partition non-compression, but the
magnitude must directly compute the difference between the macroscopic and microscopic
spectral gaps.
Third, the explicit closed form covers only the two-cluster two-state fully symmetric
family. If the inter-cluster connection pattern is changed, both the total inter-cluster flow
and the intra-cluster restriction matrix change, and the closed form does not directly
apply.
Fourth, the choice of metric is a substantive boundary. All spectral gaps, spectral
gap changes, and intra-cluster spectral values in this paper refer to readings of the sym-
metrized Laplacian in the Dirichlet-form sense. Readings under the modular spectral
gap or other non-symmetrized conventions require separate analysis and are outside the
binding range of the criterion of this paper.
Fifth, machine checks cover a finite parameter range and finite number of states and
cannot replace a general proof. The general proofs and boundary counterexamples have
been given in Chapters 2 to 7. The role of machine checks is to provide a repeatable
numerical verification path.
9.6
Overall Assessment
Under the joint assumption of an irreducible reversible chain and a flow-consistent parti-
tion, the spectral decomposition, the positive-part formula, and the explicit family closed
form hold rigorously. Sign non-compression holds for arbitrary partitions and is a more ro-
bust underlying conclusion; the magnitude formula holds in the flow-consistent reversible
framework; the explicit closed form holds within the two-cluster two-state fully symmetric
family. The three types of conclusions have different condition strengths, different scopes
of applicability, and cannot substitute for one another.
The sign problem of the spectral gap is completely answered under clear conditions:
compression never occurs; equality holds if and only if the macroscopic bottleneck does
not exceed the slowest intra-cluster mode; in the strictly expansive case, the magnitude
equals the difference between the macroscopic bottleneck and the slowest intra-cluster
mode. The directional asymmetry of inter-cluster conductance amplifies expansion in
square-root form. The design rule shows that the same chain can be lossless or expansive
under different coalescence schemes. All numerical assertions are independently verified
by four groups of machine checks; in machine check one, the proportions of strictly expan-
sive and equality instances (91.7% and 8.3%) are descriptive readings of a single protocol
run, fluctuate slightly with the random seed, and nonnegativity itself is guaranteed by
the universal non-compression corollary. The boundary statements and conditional strat-
ification together ensure that the conclusions are not overextended.
47


<!-- page 48 -->

Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Levin, David A., Yuval Peres, and Elizabeth L. Wilmer. Markov Chains and Mixing
Times. Providence, RI: American Mathematical Society, 2009.
[2] Diaconis, Persi, and Laurent Saloff-Coste. “Comparison Theorems for Reversible
Markov Chains.” The Annals of Applied Probability 3, no. 3 (1993): 696–730.
[3] Saloff-Coste, Laurent. “Lectures on Finite Markov Chains.” In Lectures on Proba-
bility Theory and Statistics, edited by Pierre Bernard, 301–413. Lecture Notes in
Mathematics 1665. Berlin: Springer, 1997.
[4] Lov´asz, L´aszl´o. “Random Walks on Graphs: A Survey.” In Combinatorics, Paul
Erd˝os is Eighty, Vol. 2, 1–46. Budapest: J´anos Bolyai Mathematical Society, 1993.
[5] Kemeny, John G., and J. Laurie Snell. Finite Markov Chains. Princeton, NJ: D. Van
Nostrand, 1960.
[6] Buchholz, Peter. “Exact and Ordinary Lumpability in Finite Markov Chains.” Jour-
nal of Applied Probability 31, no. 1 (1994): 59–75.
[7] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 2 (1973): 298–305.
[8] Chung, Fan R. K. Spectral Graph Theory. CBMS Regional Conference Series in
Mathematics 92. Providence, RI: American Mathematical Society, 1997.
[9] Cheeger, Jeff. “A Lower Bound for the Smallest Eigenvalue of the Laplacian.” In
Problems in Analysis, edited by R. C. Gunning, 195–199. Princeton, NJ: Princeton
University Press, 1970.
[10] Courant, Richard, and David Hilbert. Methods of Mathematical Physics. Vol. 1. New
York: Interscience Publishers, 1953.
[11] Aldous, David J., and James A. Fill. Reversible Markov Chains and Random Walks
on Graphs. Unfinished monograph, 2002.
[12] Montenegro, Ravi, and Prasad Tetali. “Mathematical Aspects of Mixing Times in
Markov Chains.” Founded and Trends in Theoretical Computer Science 1, no. 3
(2006): 237–354.
[13] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
48


<!-- page 49 -->

[14] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation B: The Paradigm
of Algebraic Hard Truncation.” Zenodo, 2026.
[15] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation C: Spectral Gap
Preservation and Regularity Boundaries.” Zenodo, 2026.
[16] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation.” Zenodo, 2026.
[17] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation E: Bookkeeping Re-
calculation of the Four-Dimensional Kakeya Combinatorial Ceiling.” Zenodo, 2026.
[18] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation F: Meta Truncation
and the Three-Layer Rigid Architecture.” Zenodo, 2026.
[19] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation G: Categorical
Unification.” Zenodo, 2026.
[20] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation H: Residue as
Boundary.” Zenodo, 2026.
[21] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation I: Application
Landscape and Open Boundaries.” Zenodo, 2026.
[22] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation J: Failure of Injec-
tivity at the Budget Crossing.” Zenodo, 2026.
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
Appendix A: Machine-Check Protocol and Results
This appendix gives the complete protocols, parameter settings, and decision criteria of
the four groups of machine checks in the paper. All machine checks are finite-dimensional
exact computations, with no statistical component and no external data source. A re-
producer can directly compute item by item according to the topological specifications
and parameters in this appendix.
49


<!-- page 50 -->

A.1 Complete Topological Specification of the Explicit Family
The conductance matrix of the two-cluster two-state fully symmetric family is defined as
follows. States 1, 2 belong to cluster A, and states 3, 4 belong to cluster B. The intra-
cluster conductances are a (states 1-2) and c (states 3-4). The inter-cluster conductances
are configured in the fully symmetric pattern: α connects states 1-3 and 2-4, and β
connects states 1-4 and 2-3. That is, each microscopic state connects to the two states
of the opposite cluster with two conductances α and β. Arranged from state 1 to 4, the
conductance matrix W is: Row 1: 0, a, α, β Row 2: a, 0, β, α Row 3: α, β, 0, c Row 4:
β, α, c, 0 The degrees of the states are
dA = a + α + β,
dB = c + α + β.
The intra-cluster proportions are
rA = a
dA
,
rB = c
dB
.
Write s = √dAdB. All closed forms and all machine-check readings in this paper are based
on this specification; any other inter-cluster topology gives different numerical values and
does not belong to this family.
A.2 Explicit Closed Form
The symmetrized Laplacian is
L = I −D−1/2WD−1/2,
where D = diag(dA, dA, dB, dB). Substituting W from A.1 gives the explicit form of L:
Row 1: 1, −rA, −α/s, −β/s Row 2: −rA, 1, −β/s, −α/s Row 3: −α/s, −β/s, 1, −rB Row
4: −β/s, −α/s, −rB, 1 The macroscopic coalesced chain is a two-state chain, with inter-
cluster conductance 2(α + β), cluster degrees 2dA and 2dB, and its spectral gap closed
form is
macroscopic spectral gap = 2 −rA −rB.
The restriction of L to the intra-cluster zero-sum subspace (basis vectors taken as the
antisymmetric unit vector of cluster A and the antisymmetric unit vector of cluster B) is
the 2 × 2 matrix: Row 1: 1 + rA, (β −α)/s Row 2: (β −α)/s, 1 + rB Its two eigenvalues
are
1 + rA + rB
2
±
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
The smaller one is the intra-cluster spectral value. In the symmetric subfamily (a = c
and α = β, write r = rA = rB), it degenerates to: macroscopic spectral gap 2 −2r,
intra-cluster spectral value 1 + r, strict expansion if and only if r < 1/3, and expansion
magnitude 1 −3r.
50


<!-- page 51 -->

A.3 Machine Check One:
Non-Compression under Arbitrary
Partitions
Randomly generate 300 irreducible reversible chains: the number of states is between 4
and 8, add a uniform background conductance of 0.02 to a random symmetric conduc-
tance matrix to ensure connectivity, and randomly choose a partition into 2 to 4 clusters;
the partition is not required to be flow-consistent. For each instance, compute the micro-
scopic spectral gap (second eigenvalue of the symmetrized Laplacian) and the macroscopic
spectral gap (second eigenvalue of the symmetrized Laplacian of the total-flow aggrega-
tion chain, where the macroscopic transition matrix includes intra-cluster transitions as
self-loops). The decision quantity is the margin macroscopic minus microscopic.
Result: the minimum margin is negative zero, i.e., zero within machine precision,
and the nonnegative prediction holds. Strictly expansive instances are 275, accounting
for 91.7%; equality instances are 25, accounting for 8.3%. The appearance of equality
instances is not necessarily related to the flow consistency of the partition; it only means
that in that instance the macroscopic spectral gap does not exceed the eliminated intra-
cluster mode.
Machine check one tests the sign layer, not the magnitude layer.
The magnitude
formula is tested by machine checks two and three on flow-consistent partitions. The
protocol is dense eigenvalue solving.
A.4 Machine Check Two: Closed-Form Solution of the Explicit
Family
According to the topology of A.1, randomly generate 60 parameter sets, with a, c, α, β
uniformly chosen in 0.05 to 1. Use the closed form of A.2 to compute the macroscopic
spectral gap and the intra-cluster spectral value, and compare with direct computation
from the 4 × 4 symmetrized matrix and the coalesced chain.
Result: all 60 sets agree, with maximum residual not exceeding 10−10. The protocol
is dense eigenvalue solving plus closed-form arithmetic.
A.5 Machine Check Three: Three-State Criterion
All according to the topology of A.1. Equality state: intra-cluster rate 1, inter-cluster
rates each 0.25 (intra-cluster proportion 2/3); the criterion gives a change of zero, and
direct computation gives zero. Strict expansion state: intra-cluster rate 0.2, inter-cluster
rates 0.8 and 0 (proportion 0.2); the criterion gives 1.2, and direct computation gives 1.2.
Mixed state: intra-cluster rates 0.7 and 0.2, inter-cluster rates 0.3 and 0.5; the criterion
gives 0.2108, and direct computation gives 0.2108. All three states are hit. The protocol
is the same as machine check two.
A.6 Machine Check Four: Design Rule
Construct a two-community chain: each community has two states, intra-community
conductance 4.0, inter-community conductances connected in the fully symmetric pattern
of A.1, and α = 0.15, β = 0.1. The degrees of the four states are all 4.25.
51


<!-- page 52 -->

Coalescence scheme one takes the natural community partition {0, 1} and {2, 3}. This
partition is flow-consistent: the total probability for state 0 to enter the other cluster is
α+β = 0.25, and the total probability for state 1 to enter the other cluster is β+α = 0.25,
so they are equal; the same holds for the other cluster. A direct computation gives a
microscopic spectral gap of about 0.1176, a macroscopic spectral gap of about 0.1176,
and a change of zero. Natural community coalescence is lossless.
Coalescence scheme two takes the cross-community pairing partition {0, 2} and {1, 3}.
Flow consistency check: the sum of one-step transition probabilities from state 0 into
cluster {1, 3} is (4.0 + 0.1)/4.25, and the sum from state 2 into cluster {1, 3} is (0.1 +
4.0)/4.25, so they are equal, about 0.9647; the sums from states 1 and 3 into the opposite
cluster are similarly equal. Hence in this instance the pairing partition is flow-consistent,
and Prediction Two applies directly: the directly computed intra-cluster spectral value
is about 0.1176, the change given by the positive-part formula is about 1.8118, consistent
with the direct macroscopic reading. A direct computation gives a microscopic spectral
gap of about 0.1176, a macroscopic spectral gap of about 1.9294, and a change of about
1.8118.
It must be emphasized that the flow consistency of the pairing partition in this instance
is a special case of the fully symmetric topology and the four-state equal-degree structure,
not a general property of cross-community pairing partitions. When reproducing this
machine check under other topologies, one should first check flow consistency according
to Appendix C.3, and then decide whether the magnitude reading uses the positive-part
formula or direct macroscopic computation; the sign direction is always guaranteed by
arbitrary-partition non-compression and is independent of flow consistency.
The same chain has two fates, confirming that the spectral effect is determined jointly
by the coalescence scheme and the chain, not only by the chain itself. The protocol is
the same as machine check one.
A.7 Reproduction Guidelines
All four machine checks are dense eigenvalue solving plus closed-form arithmetic. Direct
computation item by item according to the topological specification of A.1 and the pa-
rameters of A.3 to A.6 should yield the same readings. Reproducers should note: the
random components in machine check one and the second scheme of machine check four
do not archive random seeds; nonnegativity is guaranteed by Corollary 2.6, and a re-
producer using any seed should pass all non-compression decisions, with instance split
proportions (strict expansion and equality) fluctuating within a small range with the seed
and not affecting any theorem-level conclusion. The readings of machine checks two and
three are determined by fixed parameters and are independent of the seed. Also note:
if machine check one and the second scheme of machine check four do not satisfy flow
consistency under other topologies, only the sign direction is tested; the partitions of ma-
chine checks two, three, and the first scheme of machine check four are flow-consistent, so
both the sign direction and the magnitude formula are tested. Appendix C provides com-
plete executable key algorithm descriptions; implementing them reproduces all numerical
values.
52


<!-- page 53 -->

Appendix B: Step-by-Step Derivation of Theorem Three
This appendix gives the complete step-by-step derivation of the two-cluster two-state
fully symmetric family from definition to closed form. Each step states the premises and
the applicability boundary. The entire derivation uses only the topological specification
of Appendix A.1 and the general conclusions of Chapters 3 and 4.
B.1 Family and Notation
States 1, 2 belong to cluster A, and states 3, 4 belong to cluster B. The intra-cluster
conductances are a (states 1-2) and c (states 3-4). The inter-cluster conductances are α
(states 1-3, 2-4) and β (states 1-4, 2-3). Write
dA = a + α + β,
dB = c + α + β,
s =
√︁
dAdB,
rA = a
dA
,
rB = c
dB
.
The stationary distribution is proportional to the degrees: each state in cluster A has sta-
tionary mass dA/[2(dA +dB)], and each state in cluster B has stationary mass dB/[2(dA +
dB)]. The spectral gap refers to the second eigenvalue of the symmetrized Laplacian
(identity minus D−1/2WD−1/2).
Flow consistency verification. For any state i in cluster A, the sum of one-step tran-
sition probabilities of entering cluster B is
α + β
dA
= 1 −rA,
independent of the specific position of i in cluster A. For any state i in cluster B, the sum
of one-step transition probabilities of entering cluster A is
α + β
dB
= 1 −rB,
independent of the position of i in cluster B. Therefore the partition {A, B} is flow-
consistent.
Since W is symmetric, the microscopic chain is reversible.
The spectral
decomposition of Chapter 3 and the main criterion of Chapter 4 apply.
B.2 Explicit Form of the Symmetrized Laplacian
Since the two states within a cluster have equal degrees, D−1/2WD−1/2 introduces only
the factor 1/dA on intra-cluster blocks of cluster A, the factor 1/dB on intra-cluster blocks
of cluster B, and the factor 1/s on inter-cluster blocks. Writing out the entries gives L:
L11 = L22 = L33 = L44 = 1;
L12 = L21 = −a/dA = −rA;
L34 = L43 = −c/dB = −rB;
L13 = L31 = −α/s,
L24 = L42 = −α/s;
L14 = L41 = −β/s,
L23 = L32 = −β/s.
All other entries are zero. L is symmetric and self-adjoint under the Euclidean inner
product. The entire derivation below starts from this explicit form.
53


<!-- page 54 -->

B.3 Step One: Verification of the Two Invariant Subspaces
The symmetrized version of the cluster-constant subspace consists of vectors of the form
(cA
√dA, cA
√dA, cB
√dB, cB
√dB). Take the macroscopic mode vector
g1 = (
√︁
dA(1 −rB),
√︁
dA(1 −rB), −
√︁
dB(1 −rA), −
√︁
dB(1 −rA)).
We verify component by component that Lg1 = (2 −rA −rB)g1.
The first component of Lg1:
1·
√︁
dA(1−rB)+(−rA)·
√︁
dA(1−rB)+(−α/s)·(−
√︁
dB(1−rA))+(−β/s)·(−
√︁
dB(1−rA))
= (1 −rA)
√︁
dA(1 −rB) + α + β
s
√︁
dB(1 −rA).
Since s = √dAdB, the second term equals (α + β)(1 −rA)/√dA. Also, since α + β =
dA(1 −rA), the first term (1 −rA)√dA(1 −rB) = (α + β)(1 −rB)/√dA. Combining,
α + β
√dA
[(1 −rB) + (1 −rA)] = α + β
√dA
(2 −rA −rB) = (1 −rA)
√︁
dA(2 −rA −rB).
This is exactly the first component of (2−rA −rB)g1. The second component is the same
as the first by the symmetric structure.
The third component:
(−α/s)
√︁
dA(1−rB)+(−β/s)
√︁
dA(1−rB)+1·(−
√︁
dB(1−rA))+(−rB)·(−
√︁
dB(1−rA))
= −α + β
s
√︁
dA(1 −rB) −(1 −rB)
√︁
dB(1 −rA).
The first term equals −(α+β)(1−rB)/√dB, and the second equals −(α+β)(1−rA)/√dB.
Combining,
−α + β
√dB
(2 −rA −rB) = −(1 −rB)
√︁
dB(2 −rA −rB).
This is exactly the third component of (2−rA−rB)g1. The fourth component is the same
as the third. Therefore Lg1 = (2−rA−rB)g1. g1 belongs to the cluster-constant subspace,
so the cluster-constant subspace is invariant under L. Its eigenvalue is 2 −rA −rB, i.e.,
the macroscopic spectral gap.
Verification of the invariance of the intra-cluster subspace. Take
eA = 1
√
2(1, −1, 0, 0),
eB = 1
√
2(0, 0, 1, −1).
Compute LeA. From the explicit form of B.2,
LeA = 1
√
2
⎛
⎜
⎜
⎜
⎝
1 + rA
−(1 + rA)
(β −α)/s
(α −β)/s
⎞
⎟
⎟
⎟
⎠.
The first two components are negatives of each other, and the last two are negatives of
each other, so LeA still belongs to the intra-cluster subspace. Similarly LeB also belongs
to the intra-cluster subspace. The two subspaces are orthogonal and their dimensions are
complementary (2 + 2 = 4), so the spectrum of L equals the union of the two restricted
spectra. This step is the direct verification of Theorem One of Chapter 3 on this family.
54


<!-- page 55 -->

B.4 Step Two: Matrix Elements of the Intra-Cluster Restriction
From the explicit form of B.2, compute the three matrix elements one by one.
Diagonal element one: eA · LeA = 1 + rA. Diagonal element two: eB · LeB = 1 + rB.
Off-diagonal element: eA · LeB. A calculation gives
eA · LeB = β −α
s
.
Therefore the intra-cluster restriction matrix is
Mintra =
⎛
⎜
⎝
1 + rA
β −α
s
β −α
s
1 + rB
⎞
⎟
⎠.
Its eigenvalues are
1 + rA + rB
2
±
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
The smaller one is the intra-cluster spectral value. The directional asymmetry (α −β)
of inter-cluster conductance appears squared inside the square root, and the square-root
structure follows.
B.5 Step Three: Closed Form of the Macroscopic Spectral Gap
The coalesced chain is a two-state chain: inter-cluster conductance t = 2(α + β), cluster
degrees DA = 2dA, DB = 2dB. The nonzero eigenvalue of the symmetrized Laplacian of
a two-state chain is
t
(︃1
DA
+ 1
DB
)︃
= α + β
dA
+ α + β
dB
= (1 −rA) + (1 −rB) = 2 −rA −rB.
The closed form of the macroscopic spectral gap is proved.
B.6 Step Four: Degeneration of the Symmetric Subfamily
Let a = c, α = β, and write the common intra-cluster proportion r = a/(a + 2α). Then
rA = rB = r, the off-diagonal element is zero, the intra-cluster spectral value degenerates
to 1 + r, and the macroscopic spectral gap is 2 −2r. Strict expansion holds if and only if
2−2r > 1+r, i.e., r < 1/3. The expansion magnitude is exactly (2−2r)−(1+r) = 1−3r,
a linear function of r. Equality holds if and only if r ≥1/3.
B.7 Step Five: Monotonicity of Asymmetry
Fix a, c, and α+β. Then dA, dB, rA, rB, and the macroscopic spectral gap 2−rA −rB are
all unchanged. By B.4, the second term inside the square root, (α −β)2/(dAdB), strictly
increases with |α −β|, so the intra-cluster spectral value strictly decreases. The positive
part of the expansion magnitude strictly increases with |α −β|. The monotonicity is
proved, and the monotone channel is a square-root law: the dependence of the magnitude
on asymmetry is through the square-root function.
55


<!-- page 56 -->

B.8 Relation to Theorems One and Two
This derivation is the explicit implementation of the spectral decomposition of Chapter
3 and the main criterion of Chapter 4 on the four-state two-cluster family: B.3 gives the
two invariant subspaces and their spectral union, B.5 and B.4 give the closed forms of the
two restricted spectra, B.6 gives the equality and magnitude criteria, and B.7 gives the
monotone amplification law of asymmetry. General reversible chains outside the family
are covered by the abstract proofs of Chapters 3 and 4.
Appendix C: Key Algorithm Descriptions
This appendix gives the key algorithm descriptions for reproducing all machine checks
and closed forms. All algorithms rely only on dense eigenvalue solving and elementary
arithmetic and require no external data source. The following is organized by function.
C.1 Spectral Gap of the Symmetrized Laplacian
Input: conductance matrix W (n × n symmetric nonnegative matrix), with positive row
sums.
Step one: compute the degree vector d, whose i-th component is the sum of the i-th
row of W.
Step two: construct the diagonal matrix D−1/2, whose i-th diagonal entry is d−1/2
i
.
Step three: construct the symmetrized Laplacian
L = I −D−1/2WD−1/2.
Step four: compute all eigenvalues of L, arranged in ascending order.
Step five: take the second eigenvalue as the spectral gap and return.
Boundary handling: if n < 2, the spectral gap is undefined; return an error. If W
is not irreducible, the second eigenvalue may be zero or repeated, and the spectral gap
definition requires additional treatment; all instances in this appendix are guaranteed
irreducible.
C.2 Total-Flow Aggregation Coalescence
Input: conductance matrix W, partition as a list of clusters, each cluster being a list of
state indices.
Step one: let the number of clusters be k, and initialize the k × k macroscopic con-
ductance matrix Wm to zero.
Step two: for each pair of clusters (r, s), take the submatrix of W with row indices in
cluster r and column indices in cluster s, sum it, and assign it to the (r, s) entry of Wm.
Step three: return Wm.
Note: this step corresponds to total-flow aggregation and does not require the parti-
tion to be flow-consistent. If the partition is flow-consistent, Wm agrees with conditional
probability aggregation; if the partition is not flow-consistent, Wm is still well defined and
56


<!-- page 57 -->

the macroscopic chain is reversible, but the cluster-constant subspace is not necessarily
invariant.
C.3 Flow-Consistency Decision
Input: transition matrix P, partition as a list of clusters.
Step one: for each pair of clusters (A, B), take the first state i0 in A, and compute
the sum c0 of its one-step transition probabilities into B.
Step two: for every other state i in A, compute the sum ci of its one-step transition
probabilities into B. If there exists ci̸ = c0 (within numerical tolerance), decide that the
partition is not flow-consistent and return false.
Step three: after all cluster pairs pass the check, return true.
Numerical tolerance: 10−10 is recommended. If the conductance matrix has dimen-
sional differences, the tolerance should be adjusted according to the matrix scale.
C.4 Construction of the Explicit Family
Input: parameters a, c, α, β.
Step one: initialize a 4 × 4 zero matrix W.
Step two: set W12 = W21 = a.
Step three: set W34 = W43 = c.
Step four: set W13 = W31 = W24 = W42 = α.
Step five: set W14 = W41 = W23 = W32 = β.
Step six: return W.
Note: this construction corresponds to the fully symmetric inter-cluster topology,
where each microscopic state connects to the two states of the opposite cluster with two
conductances α and β.
C.5 Explicit Closed Form
Input: parameters a, c, α, β.
Step one: compute dA = a + α + β, dB = c + α + β.
Step two: compute rA = a/dA, rB = c/dB.
Step three: compute the macroscopic spectral gap = 2 −rA −rB.
Step four: compute the intra-cluster spectral value
1 + rA + rB
2
−
√︄(︃rA −rB
2
)︃2
+ (α −β)2
dAdB
.
Step five: return the macroscopic spectral gap and the intra-cluster spectral value.
C.6 Parameterized Simulation of Machine Check One
Set the number of states n randomly chosen between 4 and 8. Generate an n × n ran-
dom matrix, take its symmetric part and add a uniform background conductance of 0.02
57


<!-- page 58 -->

to ensure connectivity, and set the diagonal to zero. Randomly permute the state in-
dices and split into 2 to 4 clusters. For each instance, compute the microscopic spectral
gap according to C.1, and compute the macroscopic spectral gap according to C.1 after
computing the macroscopic conductance matrix according to C.2. Record the margin as
macroscopic spectral gap minus microscopic spectral gap. Repeat 300 times, and count
the minimum margin and the number of strictly expansive instances.
C.7 Parameterized Simulation of Machine Check Two
Set parameters a, c, α, β uniformly randomly chosen in 0.05 to 1. Construct W according
to C.4, and compute the closed form according to C.5. Compute the microscopic spec-
tral gap according to C.1, and the macroscopic spectral gap according to C.2. Direct
computation of the intra-cluster spectral value: construct the symmetrized Laplacian L,
take the intra-cluster antisymmetric basis vectors eA and eB, construct the 2 × 2 restric-
tion matrix, and take the smaller eigenvalue. Record the maximum residual between the
closed form and the direct computation. Repeat 60 times.
C.8 Parameter Settings of Machine Checks Three and Four
Machine check three uses three fixed parameter sets: equality state a = 1, c = 1, α =
0.25, β = 0.25; strict expansion state a = 0.2, c = 0.2, α = 0.8, β = 0; mixed state
a = 0.7, c = 0.2, α = 0.3, β = 0.5. For each set, compute the change according to C.1 and
C.2.
Machine check four uses fixed parameters a = 4, c = 4, α = 0.15, β = 0.1. The natural
community partition is {0, 1} and {2, 3}; the cross-community pairing partition is {0, 2}
and {1, 3}.
For both partitions, the magnitude reading must first pass the flow-consistency de-
cision of C.3 before choosing the reading path.
The natural community partition is
flow-consistent: the sum of probabilities for each state in a cluster to enter the opposite
cluster is 0.25. The pairing partition is also flow-consistent: the sums of probabilities for
states 0 and 2 to enter the opposite cluster are both 4.1/4.25, and similarly for states 1
and 3. Therefore both partitions read the magnitude according to Prediction Two: the
intra-cluster spectral value is directly computed via the restriction matrix of C.7, the
change is given by the positive-part formula, and the direct macroscopic chain reading is
used as a cross-check. When reproducing this machine check under other topologies, the
flow consistency of the pairing partition must be re-determined: if it passes, read by the
above positive-part formula path; if it does not pass, the magnitude is read directly as
the macroscopic spectral gap minus the microscopic spectral gap, and the sign direction
in both cases is guaranteed by arbitrary-partition non-compression.
C.9 Symmetrization Conventions for Non-Reversible Instances
For non-reversible chains, this paper uses two explicitly specified symmetrization con-
ventions. They degenerate to the same object in the reversible case; within the same
reading chain, the spectral gap, intra-cluster restriction, and predicted change must be
taken from the same convention and must not be mixed.
58


<!-- page 59 -->

Convention one (symmetrized Laplacian convention). Take the stationary distribution
π, and let A = (P + P ∗)/2, where P ∗is the stationary adjoint, P ∗
ij = πjPji/πi. Define
the symmetrized Laplacian
L = I −D1/2AD−1/2,
where D = diag(π1, . . . , πn). The intra-cluster subspace is taken as the Euclidean zero-
sum space, i.e., the subspace of vectors whose components in each cluster sum to zero; the
basis vectors are the antisymmetric unit vectors of each cluster, and the restriction matrix
elements are the Euclidean inner products of basis vector pairs. The spectral gap reading
is the second smallest eigenvalue of L. The first set of readings in Appendix D.2 and the
algebraic spectral gap in Appendix D.3 are computed according to this convention.
Convention two (stationary inner product convention). In the f-coordinate, take the
intra-cluster π-zero-sum subspace
Z =
{︄
f : for every cluster A,
∑︂
i∈A
πifi = 0
}︄
.
Each vector in Z satisfies π-weighted zero sum on each cluster. Take one π-zero-sum
primitive vector per cluster as a basis: in the two-cluster case,
u1 = (π2, −π1, 0, 0),
u2 = (0, 0, π4, −π3).
Componentwise verification: π1 ·π2 +π2 ·(−π1) = 0, π3 ·π4 +π4 ·(−π3) = 0, so u1, u2 ∈Z;
their supports are disjoint, so they are π-orthogonal. A is self-adjoint under the stationary
inner product ⟨f, h⟩π = ∑︁
i πifihi. With U = [u1, u2] as columns, solve the symmetric
generalized eigenvalue problem
U T diag(π)AUf = λ U T diag(π)Uf,
where both matrices on the two sides are symmetric (the symmetry of the left side is
guaranteed by the symmetry of diag(π)A). The resulting λ is the transition unit reading,
and the spectral gap unit reading is 1 −λ. A nonsingular linear transformation of the
basis does not change the generalized eigenvalues, so the scaling of the basis does not
affect the reading. The second set of readings in Appendix D.2 is computed according to
this convention.
For non-reversible chains, spectral union decomposition does not hold, the magnitude
formula does not apply, and only the sign direction is checked.
Appendix D: Scope Boundary Example Set
This appendix gives three boundary examples to clarify the scope of applicability of the
conclusions of this paper. All examples are finite-dimensional exact computations and
can be independently reproduced.
59


<!-- page 60 -->

D.1 Reversibility Boundary of the Sign Conclusion
Proposition D.1. Let the microscopic chain be irreducible, and let the partition be
flow-consistent. If the spectral gap is defined as the second eigenvalue of the symmetrized
Laplacian in the Dirichlet-form sense, and symmetrization uses the arithmetic mean of
the operator and its adjoint under the stationary inner product, then the macroscopic
spectral gap is not smaller than the microscopic spectral gap, and compression never
occurs. This conclusion does not require the microscopic chain to be reversible.
Proof. For a flow-consistent partition, the macroscopic conductance equals the sum of
all inter-cluster conductances, and the macroscopic stationary distribution equals the sum
of intra-cluster stationary masses. For any macroscopic function f, its lift in the cluster-
constant subspace satisfies: the microscopic Dirichlet quotient equals the macroscopic
Dirichlet quotient. This pointwise equality uses only flow consistency and summation
of stationary masses, not self-adjointness. Cluster-constant functions form a subspace of
the microscopic function space, and the minimum over a subspace is not smaller than the
minimum over the whole space. Therefore the macroscopic spectral gap is not smaller
than the microscopic spectral gap. This proves the statement.
The proof of this proposition does not require reversibility. Reversibility carries spec-
tral union decomposition and the magnitude formula, not the sign direction.
Numerical verification can be performed by parameterized simulation.
Randomly
generate 3000 non-reversible flow-consistent coalescence instances: the number of states
is between 4 and 8, generate a random row-stochastic transition matrix, construct a
flow-consistent partition, and compute the microscopic symmetrized spectral gap and
the macroscopic symmetrized spectral gap. Record the minimum margin. The expected
result is zero within machine precision or positive, with no compression counterexample.
Boundary note. This proposition uses the symmetrized arithmetic mean convention.
If other non-symmetrized readings are used, the conclusion needs to be re-examined. This
proposition covers only the sign direction, not the magnitude formula. On non-reversible
chains, the cluster-constant subspace is no longer an invariant subspace of the transition
operator, spectral union decomposition does not hold, and the magnitude cannot use the
positive-part formula.
D.2 Failure of the Magnitude Criterion on Non-Reversible Chains
Take a four-state non-reversible chain, with partition cluster A equal to states 1, 2, and
cluster B equal to states 3, 4. The transition matrix is: Row 1: 0.95, 0, 0.05, 0 Row 2:
0.04, 0.91, 0, 0.05 Row 3: 0.5, 0, 0.2, 0.3 Row 4: 0, 0.5, 0.3, 0.2 Each row sums to one. Flow
consistency check: the inter-cluster transition probabilities of states 1, 2 are both 0.05,
and those of states 3, 4 are both 0.5, so the coalesced chain is defined. The macroscopic
transition matrix is two by two, with first row 0.95 and 0.05, and second row 0.5 and 0.5.
The stationary distribution is about (0.7248, 0.1843, 0.0577, 0.0332), obtained by directly
solving πP = π and normalizing.
This chain is not reversible: detailed balance fails, for example π1P12 = 0 while π2P21
is about 0.0074.
The spectral gap reading uses the operator symmetrization convention: take A = (P +
P ∗)/2, where P ∗is the stationary adjoint (P ∗
ij = πjPji/πi), and A is self-adjoint under the
stationary inner product. Direct computation gives a microscopic spectral gap of about
60


<!-- page 61 -->

0.060556 (the spectrum of the symmetrized operator is 0, 0.060556, 0.542949, 1.136495),
a macroscopic spectral gap of 0.55, and an actual change of about 0.489444.
The first convention (formal application of the reversible procedure, specification in
Appendix C.9, convention one): the restriction of the symmetrized Laplacian L = I −
D1/2AD−1/2 to the intra-cluster Euclidean zero-sum subspace (basis vectors (1, −1, 0, 0)/
√
2
and (0, 0, 1, −1)/
√
2) has two eigenvalues about 0.055221 and 1.136459, with minimum
0.055221. The positive-part difference predicts a change of about 0.494779, with a differ-
ence from the actual value of about 0.005335.
The second convention (stationary inner product convention, specification in Ap-
pendix C.9, convention two): the Rayleigh stationary value of A on the intra-cluster
π-zero-sum subspace
Z = {f : π1f1 + π2f2 = 0, π3f3 + π4f4 = 0}.
Using the π-zero-sum basis u1 = (π2, −π1, 0, 0), u2 = (0, 0, π4, −π3), solve the symmetric
generalized eigenvalue problem. The transition unit readings λ are about 0.934949 and
−0.124949, and converting to spectral gap units (1 −λ) gives 0.065051 and 1.124949,
with minimum intra-cluster reading 0.065051. The predicted change is about 0.484949,
with a difference from the actual value of about 0.004495.
The two conventions give different predicted values, but the criterion fails in the same
way, with errors both about 0.005. Failure mechanism: the eigenvalues of the micro-
scopic symmetrized operator are about 0, 0.060556, 0.542949, 1.136495, and the macro-
scopic spectral gap 0.55 is not in this spectrum.
In the non-reversible case, cluster-
constant functions are no longer an invariant subspace of the microscopic symmetrized
operator, the decomposition of the coalesced spectrum as the union of the macroscopic
and intra-cluster spectra does not hold, and the positive-part formula loses its basis. The
sign conclusion still holds: the change is positive, consistent with Proposition D.1.
Boundary note. This example does not weaken the sign conclusion of Proposition
D.1; it only shows that the magnitude formula strictly depends on reversibility. The
mechanism by which the magnitude formula fails on non-reversible chains is the failure
of spectral union decomposition, not a reversal of the sign direction.
D.3 Metric Sensitivity
Take the lazy four-cycle: four states arranged in a ring, with conductance (1 −ε)/2
between each pair of adjacent states, self-loop conductance ε at each state, and ε = 0.1.
The partition is the diagonal coalescence: cluster A equals states 1, 3, and cluster B
equals states 2, 4. Flow consistency holds: each state has the same inter-cluster neighbor
structure. The coalesced chain is a two-state chain with inter-cluster conductance 1.8.
Spectral reading comparison (microscopic, macroscopic): the algebraic spectral gap
(one minus the second eigenvalue, i.e., the Dirichlet gap of this paper) is (0.9, 1.8), expan-
sive; the modular spectral gap (one minus the modulus of the second largest eigenvalue) is
(0.2, 0.2), unchanged. The microscopic spectrum is 1, 0.1, 0.1, −0.8, and the macroscopic
spectrum is 1, −0.8. The near-periodic odd mode of the microscopic chain (eigenvalue
−0.8) dominates the modular reading, and the coalesced chain exactly retains the same
odd mode, so the modular reading does not move; the Dirichlet reading is dominated by
the slow even mode, and coalescence doubles it.
61


<!-- page 62 -->

For the same coalescence and the same chain, the two standard metrics give completely
different magnitudes, even one changing while the other does not. This example shows
that the choice of metric is a substantive boundary, not a disclaimer: the choice of metric
can change the magnitude reading of the coalescence effect, and the criterion of this
paper is binding only for the symmetrized Dirichlet gap. At the same time it confirms
the robustness of the sign: there is no compression under either metric.
62
