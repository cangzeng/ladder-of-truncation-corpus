

<!-- page 1 -->

The Ladder of Truncation C: Spectral Gap
Preservation and Regularity
Boundaries—Second-Order Convergence of Elliptic
Operator Discretizations and the Infeasibility
Boundary Calibration for the Three-Dimensional
Navier–Stokes Problem
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 5, 2026
Abstract
Truncation analysis usually takes finite-dimensional algebraic structures as its
objects: loss of divisibility, mutation of axioms, discrete jumps. This paper extends
that analytical framework to infinite-dimensional partial differential operators and
examines the form in which truncation appears when it faces continuous objects
rather than algebraic sequences. The answer unfolds in a three-layer structure. The
first layer is a spectral gap preservation theorem: the discretization of a second-
order uniformly elliptic operator is encoded as a constraint network, the standard
Rayleigh quotient spectral gap and the mass-weighted generalized spectral gap are
defined, and it is proved that any weight-preserving isometric extension operator
with stability constant cP has a coarse-level spectral gap no smaller than c2
P times
the fine-level spectral gap; in the conforming embedding case cP = 1, and the
theorem reduces to the classical subspace monotonicity. This theorem compresses
the erosion of the spectrum by coarse graining into a single geometric constant.
The second layer is a second-order convergence theorem: the spectral gap of a con-
forming bilinear element discretization converges to the continuous first eigenvalue
with second-order accuracy, the error coefficient has the exact value π4/6, and the
error expansion is 2π2 ± (π4/6)h2 + (π6/180)h4 + O(h6), where the sign is deter-
mined by the mass encoding method; the direction of approximation is a property
of the encoding, while the convergence order and the positive limit are encoding
invariants. The third layer is translation and calibration: the Navier–Stokes regu-
larity problem is translated into the language of truncation; the global regularity of
the two-dimensional case is equivalent to the preservation of weighted spectral gap
positivity throughout the entire process, while in the three-dimensional case the
scaling supercriticality of the nonlinear convection term prevents the spectral lower
bound estimate from closing; this paper registers the three-dimensional regularity
problem as an open node and does not claim to prove any new case of it. The
full text completes numerical cross-validation by sparse and dense eigenvalue solves
1


<!-- page 2 -->

on parameterized meshes, and all numerical assertions can be recomputed item by
item from closed-form spectral formulas.
Keywords: truncation; spectral gap; elliptic operator; finite element eigenvalues; Navier–
Stokes equations; coarse graining; stability constant; mass-weighted spectral gap
1
Introduction
Truncation’s canonical case comes from finite-dimensional algebra. The Cayley–Dickson
ladder encounters a discrete loss of divisibility at the sedenions: the spectral gap—here
meaning the injection gap of a finite-dimensional constraint network, whose definition is
given in earlier works of this series—jumps from positive to zero (Hurwitz 1898; Baez
2002), and this jump cannot be interpolated within the category. The common structure
of such events is: the sequential extension of objects fails at a certain level, the failure
appears as a discrete event, and a rigid residue condenses at the truncation point.
This paper asks: when the objects of the sequence are no longer finite-dimensional
algebras but infinite-dimensional differential operators, how should the same set of ques-
tions be formulated.
Partial differential equations provide a natural testing ground,
because they carry their own spectral theory, and the lowest positive eigenvalue—the
spectral gap—plays exactly the role of algebraic connectivity in the finite-dimensional
case. Two opposite physical forms obtain a unified formulation in spectral coordinates:
elliptic regularity is the benign case of spectral gap preservation, in which the velocity
field maintains controllable transfer of energy and information at all scales; singularity
is the critical case of spectral gap closure, in which small-scale information cannot be
carried by coarse scales after a certain level. The propositions of truncation theory can
therefore be precisely tested: the spectral gap preservation theorem is a valid theorem
in the elliptic case, while in the three-dimensional Navier–Stokes case the failure to close
the spectral lower bound lies exactly at the arithmetic center of the open difficulty of the
problem.
This paper observes three disciplines. First, epistemic stratification: theorems and
proofs, framework-internal conventional definitions, and registration of open nodes are
stated in three separate layers and are not conflated. Second, numerical reproducibility:
all numerical assertions are accompanied by parameterized mesh protocols and results,
and readers who execute the protocol step by step should obtain exactly the same results.
Third, open nodes are registered truthfully: the three-dimensional Navier–Stokes regu-
larity problem is a Millennium Prize problem, and this paper does not claim to prove any
new case of it; it only gives the precise form of the problem in truncation coordinates and
a calibration of the root of the difficulty. The honest boundary of this paper is declared
already in the introduction: the translation between spectral gaps and information mea-
sures is a framework-internal definitional convention rather than an external theorem;
the bidirectional proposition in the regularity section is given as a conditional statement,
and its converse strict proof lies beyond the scope of this paper.
The organization of the full text is as follows. Chapter 2 establishes the constraint-
network encoding of elliptic operators, distinguishes the standard Rayleigh quotient spec-
tral gap from the mass-weighted generalized spectral gap, and explains the respective
2


<!-- page 3 -->

norm forms of weight-preserving isometric extension and conforming embedding. Chap-
ter 3 proves the spectral gap preservation theorem, gives the definitional direction of
the stability constant, the conforming degeneracy condition, and the quantitative erosion
boundary of lossy extension. Chapter 4 establishes the second-order convergence theo-
rem, gives a closed-form spectral expansion on the unit square and uniform mesh, and
proves the exact values of the error coefficients and their encoding dependence. Chap-
ter 5 translates the Navier–Stokes equations into a dynamic constraint network, gives
the strict form of full-process preservation of two-dimensional spectral gap positivity and
the coordinate calibration of the failure of the three-dimensional spectral lower bound to
close. Chapter 6 provides an epistemological stratification and boundary calibration of
the statements of the full text. Chapter 7 gives the position of this paper in the ladder of
truncation: how the three questions of signature, mechanism, and residue of a truncation
event are transferred from the algebraic level to the operator level, and which branch of
the three questions each of the three layers of results in this paper undertakes. Chapter 8
summarizes the structure, dependencies, and risk limitations of the results. Appendices
A to F give the machine-check protocol, counterexample set, closed-form spectral deriva-
tions, function space specifications, error coefficient sign mechanism, and dependency
checklist.
2
Preliminaries:
Constraint Network Encoding of
Elliptic Operators
This chapter establishes the objects, notation, and applicability boundaries that will be
used repeatedly in the sequel. The core task is: to write the discretization of a second-
order uniformly elliptic operator as a constraint network, and to define the “spectral
gap” precisely as the minimal ratio between the energy constraint of this network and
the weight distribution. In order to prevent later theorems from becoming misaligned
among different Rayleigh quotient forms, this chapter simultaneously distinguishes the
standard Rayleigh quotient spectral gap and the mass-weighted generalized spectral gap,
and explains under what conditions the two can substitute for each other and under what
conditions they must be treated separately.
2.1
Continuous Elliptic Problem and Spectral Gap
Let Ωbe an open domain in Rd with bounded and sufficiently regular boundary; in the
sequel, the unit square with d = 2 is mainly used as the finite element verification domain,
but the definitions in this section apply to more general second-order uniformly elliptic
problems. Consider the operator under homogeneous Dirichlet boundary conditions
Lu = −∂i(aij∂ju) + cu,
where the coefficients satisfy the uniform ellipticity condition: there exists a constant
θ > 0 such that for almost every x ∈Ωand every vector ξ ∈Rd,
aij(x)ξiξj ≥θ∥ξ∥2.
3


<!-- page 4 -->

At the same time, assume that aij is bounded and measurable, and c ≥0. If c = 0,
then L degenerates to a divergence-form elliptic operator; if c > 0, the zeroth-order term
further raises the spectral lower bound. The boundary condition is u = 0 on ∂Ω.
The weak form is: find u ∈H1
0(Ω) such that for all v ∈H1
0(Ω),
∫︂
Ω
aij∂ju∂iv dx +
∫︂
Ω
cuv dx = λ
∫︂
Ω
uv dx.
The corresponding bilinear form is denoted by
a(u, v) =
∫︂
Ω
aij∂ju∂iv dx +
∫︂
Ω
cuv dx.
By uniform ellipticity and the Poincar´e inequality, a(·, ·) is coercive on H1
0(Ω), and there
exists a constant α > 0 such that a(u, u) ≥α∥u∥2
H1. The first eigenvalue is characterized
by the min–max principle:
λ1 = min
{︃a(u, u)
∫︁
Ωu2dx : u ∈H1
0(Ω), u̸ = 0
}︃
.
If c = 0, then λ1 is precisely the Poincar´e constant on this domain; if c > 0, then λ1 is
not smaller than the Poincar´e constant. λ1 > 0 is the fundamental expression of elliptic
regularity in spectral coordinates.
The conditional boundary must be made explicit here. Boundedness of the domain
is the key premise for λ1 > 0; if Ωis unbounded, the continuous spectrum may reach
down to zero. Boundary regularity can be weakened to a Lipschitz boundary in order
to guarantee the trace theorem and compact embedding for H1
0; but if the conforming
finite element eigenvalue error theory is used later, convexity or higher smoothness is
usually also required in order to exclude low-regularity interference near the boundary.
Symmetry of the coefficients aij is not a necessary condition for the definition of λ1, but
in order to keep the discrete matrix symmetric, the sequel defaults to aij = aji.
2.2
Discrete Constraint Network:
Stiffness, Mass, and Two
Kinds of Spectral Gap
Lay a uniform mesh of step size h on Ω, and take nodal degrees of freedom. Taking the
two-dimensional bilinear element as an example, the basis function on each rectangular
element is a bilinear polynomial, and the global basis functions φi satisfy φi(xj) = δij.
The discrete function space is denoted by Vh = span{φi}. For uh = ∑︁
i viφi, its coefficient
vector is denoted by v = (vi).
The stiffness matrix Kh and mass matrix Mh are defined by
(Kh)ij = a(φi, φj),
(Mh)ij =
∫︂
Ω
φiφj dx.
Kh is symmetric positive semidefinite; after eliminating boundary degrees of freedom un-
der homogeneous Dirichlet boundary conditions, Kh is symmetric positive definite. Mh is
symmetric positive definite. If lumped mass encoding is used, Mh is replaced by a diag-
onal matrix whose diagonal entries are the row sums of the corresponding basis function
4


<!-- page 5 -->

mass vectors; in the simplest uniform-mesh lumped-mass case, Mh is proportional to the
identity matrix.
The mass-weighted generalized spectral gap is defined by
∆gen(Wh) = min
{︃v⊤Khv
v⊤Mhv : v̸ = 0
}︃
.
This is the smallest positive eigenvalue of the generalized eigenvalue problem Khv =
λMhv. Since Mh is positive definite, one can define the normalized Laplacian
˜Lh = M −1/2
h
KhM −1/2
h
.
Let w = M 1/2
h
v. Because Mh is symmetric positive definite, this transformation is invert-
ible, and
v⊤Khv
v⊤Mhv = (M −1/2
h
w)⊤Kh(M −1/2
h
w)
w⊤w
= w⊤(M −1/2
h
KhM −1/2
h
)w
w⊤w
.
Therefore
∆gen(Wh) = λmin(˜Lh).
This step is a strict identity and does not depend on any approximation. It shows that the
mass-weighted generalized spectral gap is equivalent to the standard smallest eigenvalue
of the normalized Laplacian.
On the other hand, the abstract statement of the spectral gap preservation theorem
in the sequel uses the standard Rayleigh quotient form. Define the standard spectral gap
by
∆std(Wh) = min
{︃v⊤Ahv
v⊤v
: v̸ = 0
}︃
,
where Ah is the constraint matrix. Ah can be taken as the stiffness matrix Kh, or as a
scale-normalized five-point stiffness matrix. The advantage of the standard spectral gap
is that the action of an isometric extension operator P on the Euclidean norm can enter
the Rayleigh quotient inequality directly; the disadvantage is that the weight distribution
information of the mass matrix is temporarily hidden in the scale choice of Ah.
The relation between the two spectral gaps is as follows. If Mh = µhI, where µh > 0
is a scalar, then
v⊤Khv
v⊤Mhv = 1
µh
· v⊤Khv
v⊤v .
Hence
∆gen(Wh) = ∆std(Wh)
µh
.
In particular, if Ah has already absorbed the scale factor 1/µh, then ∆gen and ∆std agree
numerically. The lumped-mass five-point difference encoding belongs precisely to this
case: its mass matrix is proportional to the identity matrix, and the generalized eigenvalue
problem degenerates to a standard eigenvalue problem. In contrast, in the consistent-mass
bilinear element encoding, Mh is not a scalar multiple of the identity matrix, and ∆gen
and ∆std are generally different and must be related through the normalized Laplacian
˜Lh.
This yields the first applicability boundary of this chapter: the subsequent abstract
spectral gap preservation theorem is stated in the standard Rayleigh quotient form; when
the mass matrix is a scalar identity matrix, the theorem can be transferred directly to
5


<!-- page 6 -->

the mass-weighted generalized form; when the mass matrix is non-scalar, the stability of
the extension operator under the mass inner product requires an additional factor, and
the conclusion of the standard form cannot be carried over unconditionally.
2.3
Weight-Preserving Isometric Extension and Conforming Em-
bedding
Let WH and Wh be two discrete encodings of the same continuous object, with H > h.
Consider a linear operator
P : VH →Vh.
Under the standard Euclidean norm, P is called an isometric extension if for all v ∈VH,
∥Pv∥= ∥v∥.
If it is further required that each column of P is a unit basis vector and that the supports
of different columns are mutually disjoint, then P is called a weight-preserving isometric
extension. In this case P ⊤P = I. The meaning of weight preservation is: the weights of
the coarse-level nodes are carried completely to the fine level, without copying, merging,
or scaling. Isometry guarantees that the extension does not inject Euclidean norm out of
nothing.
In the mass-weighted generalized form, the natural inner product is not the Euclidean
inner product but v⊤Mhv. At this point “isometry” should be changed to isometry in
the mass inner product:
(Pv)⊤Mh(Pv) = v⊤MHv,
∀v ∈VH.
Conforming embedding is a typical special case of this situation. Take the coarse mesh
nodes to be a subset of the fine mesh nodes, and the coarse basis functions are reproduced
exactly in the fine space. Then the extension operator P extends coarse nodal values to
the fine mesh according to the values of the coarse basis functions at the fine nodes. If
consistent-mass bilinear elements are used, then two identities hold simultaneously:
(Pv)⊤Kh(Pv) = v⊤KHv,
(Pv)⊤Mh(Pv) = v⊤MHv.
The first identity expresses exact preservation of energy, and the second identity expresses
exact preservation of the mass-weighted inner product. Therefore, conforming embedding
gives the identity case with stability constant equal to 1 in the mass-weighted generalized
spectral gap framework. It must be emphasized that conforming embedding is generally
not a weight-preserving isometric extension in the sense of disjoint indicator columns;
its isometry holds in the mass inner product, not automatically in the Euclidean norm.
Conflating the two will cause a mismatch between the extension operator hypothesis and
the norm form.
This yields the second applicability boundary of this chapter: weight-preserving iso-
metric extension is suitable for the standard Rayleigh quotient form; conforming embed-
ding is suitable for the mass-weighted generalized form and is supported by the double
identities of energy and mass. When discussing spectral gap preservation later, one must
first declare whether the standard form or the mass-weighted generalized form is being
used.
6


<!-- page 7 -->

2.4
Two Classical Inputs and Their Applicability Boundaries
All analytical derivations in this paper rely on only two classical inputs. The first is the
min–max principle and its subspace restriction form. The second is the error theory of
conforming finite element eigenvalues. The boundaries of use of the two inputs must be
stated clearly, in order to avoid mistaking superconvergence phenomena under specific
geometries for general theorems.
The first classical input is the Courant–Fischer min–max principle. For the continuous
problem, the first eigenvalue can be written as
λ1 = inf{R(u) : u ∈H1
0(Ω), u̸ = 0},
where
R(u) = a(u, u)
∫︁
Ωu2dx.
For the discrete subspace Vh, the discrete first eigenvalue can be written as
λ1,h = inf{R(v) : v ∈Vh, v̸ = 0}.
If the two discrete spaces satisfy VH ⊂Vh, then for any v ∈VH, its Rayleigh quotient
R(v) also belongs to the candidate set for Vh. Therefore
inf
v∈Vh R(v) ≤inf
v∈VH R(v).
Hence
λ1,h ≤λ1,H.
This is monotonicity under conforming subspace nesting: as the space is refined, the
discrete first eigenvalue decreases monotonically.
This conclusion holds for both the
standard Rayleigh quotient and the mass-weighted generalized Rayleigh quotient, because
the Rayleigh quotient is a ratio at the level of function spaces and is independent of the
choice of a specific basis.
But if the two spaces are not nested, or if the extension
operator is not an embedding but a transport with compression, overlap, or scaling, then
monotonicity no longer holds automatically.
The second classical input is the conforming finite element eigenvalue error theory. For
convex domains or domains with sufficiently smooth boundaries, if the first eigenfunction
is sufficiently smooth, the conforming finite element discrete eigenvalue converges to the
continuous eigenvalue at order h2:
λ1,h = λ1 + O(h2).
More precisely, the eigenvalue error is controlled by the square of the energy norm of
the eigenfunction interpolation error. For Q1 bilinear elements, the energy norm of the
interpolation error is O(h), so the eigenvalue error is O(h2). This conclusion belongs to
Babuˇska–Osborn type error theory and is treated systematically in Strang–Fix analysis
and Boffi’s survey.
Here one must carefully distinguish strict conclusions from strengthened conclusions
under specific geometries. On general convex or smooth domains, O(h2) is a strict result;
but the higher-order expansion O(h4) is not an automatic corollary for general domains; it
requires additional symmetry, a uniform mesh, and higher regularity of the eigenfunctions.
On the unit square and a uniform mesh, the sine function is simultaneously a modal basis
7


<!-- page 8 -->

for both the continuous and discrete problems, so one can expand explicitly and obtain
higher-order terms.
When exact error coefficients are involved later, this closed-form
spectral structure under this specific geometry is used, rather than treating O(h4) as a
general theorem.
In addition, “conforming” in conforming finite element error theory means that the
discrete space is a subspace of the continuous space. Nonconforming elements, mixed
elements, or lumped-mass encoding may destroy nesting, so monotonicity and error or-
der need separate analysis.
The lumped-mass five-point difference encoding and the
consistent-mass bilinear element encoding share the same stiffness structure, but the
mass encoding is different, causing the signs of the error coefficients to be opposite. This
phenomenon is an encoding property, not a property of the continuous first eigenvalue;
the continuous limit and the convergence order are the cross-encoding invariants.
2.5
Interface Rules for Spectral Gap, Extension, and Norm
Combining the above definitions, the interface rules used in the sequel are as follows.
First, the continuous spectral gap λ1 is defined by the infimum of the Rayleigh quotient
on H1
0(Ω), and λ1 > 0 is guaranteed by boundedness of the domain and homogeneous
Dirichlet boundary conditions.
Second, the spectral gap of the discrete constraint network Wh has two formulations:
the standard form and the mass-weighted generalized form. The standard form is
∆std(Wh) = min
{︃v⊤Ahv
v⊤v
: v̸ = 0
}︃
.
The mass-weighted generalized form is
∆gen(Wh) = min
{︃v⊤Khv
v⊤Mhv : v̸ = 0
}︃
.
The two are related through the normalized Laplacian ˜Lh = M −1/2
h
KhM −1/2
h
.
When
Mh is a scalar identity matrix, the two differ only by a known scale factor; when Mh is
non-scalar, they cannot be substituted for each other.
Third, weight-preserving isometric extension is defined under the Euclidean norm, i.e.
∥Pv∥= ∥v∥, with mutually disjoint column supports. It serves spectral gap preservation
in the standard Rayleigh quotient form. Conforming embedding is defined under the
mass inner product, i.e.
(Pv)⊤Mh(Pv) = v⊤MHv, and is often accompanied by the
energy identity (Pv)⊤Kh(Pv) = v⊤KHv. It serves the conforming degeneracy of the
mass-weighted generalized form.
Fourth, any subsequent proposition of the form “the coarse-level spectral gap is not
smaller than a constant times the fine-level spectral gap” must simultaneously declare
three things: whether the spectral gap uses the standard form or the mass-weighted
generalized form; whether the extension operator satisfies Euclidean isometry or mass-
inner-product isometry; and whether the stability constant compensates only for energy
compression or also includes the norm compression factor. If any one of these is missing,
the scope of the proposition will drift.
Fifth, “spectral gap preservation” in this paper does not mean that the spectral gap
is numerically unchanged, but that the coarse-level spectral gap has a positive lower
8


<!-- page 9 -->

bound jointly controlled by the fine-level spectral gap and the extension stability con-
stant. Conforming embedding is the identity case where this lower bound degenerates to
classical monotonicity; lossy extension gives a quantitative boundary of erosion through
the stability constant. Stability in the mass-weighted generalized form requires the dou-
ble constants of energy and weight jointly; this point remains fixed in the applicability
scope of the subsequent spectral gap preservation theorem.
The above interface rules constitute the logical connection between this chapter and
the sequel: the continuous elliptic problem provides the analytical background of the
spectral gap, the discrete constraint network provides a computable matrix encoding, the
classical min–max principle provides monotonicity, and conforming finite element error
theory provides the convergence order. Together they support the subsequent deriva-
tions concerning spectral gap preservation, second-order convergence, and preservation
of dynamic spectral gap positivity, without mistaking any encoding-dependent numerical
direction for an invariant of the continuous object.
3
Spectral Gap Preservation Theorem
3.1
Extension Operator, Norm Form, and Stability Constant
Let VH and Vh be discrete constraint networks of the same continuous object at two scales
H > h. Let AH and Ah be the corresponding symmetric positive definite constraint
matrices, defining respectively the coarse-level energy quadratic form
EH(v) = v⊤AHv,
Eh(w) = w⊤Ahw.
The standard Rayleigh quotient spectral gap is defined by
∆std(WH) = min
{︃v⊤AHv
v⊤v
: v ∈VH, v̸ = 0
}︃
,
∆std(Wh) = min
{︃w⊤Ahw
w⊤w
: w ∈Vh, w̸ = 0
}︃
.
If the mass-weighted generalized form is used, the spectral gap is given by
∆gen(Wh) = min
{︃w⊤Khw
w⊤Mhw : w̸ = 0
}︃
,
where Kh is the stiffness matrix and Mh is the mass matrix. The two are related through
the normalized Laplacian ˜Lh = M −1/2
h
KhM −1/2
h
. The spectral gap preservation theorem
of this chapter is stated in the standard Rayleigh quotient form; the interface for the
mass-weighted generalized form is explained in Section 3.5.
Consider a linear extension operator
P : VH →Vh.
9


<!-- page 10 -->

P is called a weight-preserving isometric extension if it satisfies two conditions.
First, Euclidean isometry: for all v ∈VH,
∥Pv∥= ∥v∥,
that is,
(Pv)⊤(Pv) = v⊤v.
Second, weight preservation: each column of P is the indicator vector of a unit basis
vector in Vh, and the supports of different columns are mutually disjoint. This condition
guarantees that the weights of the coarse-level nodes are carried completely to the fine
level, without copying, merging, or scaling.
From the weight preservation condition one can deduce P ⊤P = I, so P is injective.
Hence for any v̸ = 0, one has Pv̸ = 0.
Define the stability constant
c2
P = inf
{︃
v⊤AHv
(Pv)⊤Ah(Pv) : v ∈VH, v̸ = 0
}︃
.
Since AH is symmetric positive definite, Ah is symmetric positive definite, and P is
injective, the denominator is always positive. In a finite-dimensional space, the numerator
v⊤AHv is continuous and strictly positive on the unit sphere {v : v⊤v = 1}, so it attains a
positive minimum m; the denominator (Pv)⊤Ah(Pv) is continuous on the same sphere, so
it attains a maximum M; every nonzero vector has ratio at least m/M, so c2
P ≥m/M > 0.
This argument relies on finite dimension: in infinite-dimensional spaces the unit sphere
is not compact, and positive definiteness alone cannot guarantee that the infimum of
the ratio is positive; c2
P > 0 requires additional coercivity conditions. The direction of
this definition is: the infimum ratio of coarse-level energy relative to fine-level energy.
Equivalently, for all v̸ = 0,
v⊤AHv ≥c2
P · (Pv)⊤Ah(Pv).
If numerator and denominator are swapped, one obtains a lower bound of fine-level energy
relative to coarse-level energy, which cannot imply that the coarse-level spectral gap is
controlled by the fine-level spectral gap. The definition direction of the stability constant
must be consistent with the direction of the energy lower bound.
3.2
Spectral Gap Preservation Theorem
Theorem 1 (Spectral gap preservation). Let P : VH →Vh be a weight-preserving
isometric extension, let AH and Ah be symmetric positive definite, and let c2
P be defined
as in Section 3.1. Then
∆std(WH) ≥c2
P · ∆std(Wh).
Proof. Take any v ∈VH, v̸ = 0. By the definition of c2
P,
c2
P ≤
v⊤AHv
(Pv)⊤Ah(Pv).
Therefore
v⊤AHv ≥c2
P · (Pv)⊤Ah(Pv).
10


<!-- page 11 -->

By Euclidean isometry,
v⊤v = (Pv)⊤(Pv).
Hence
v⊤AHv
v⊤v
≥c2
P · (Pv)⊤Ah(Pv)
(Pv)⊤(Pv) .
Let
Rh(w) = w⊤Ahw
w⊤w .
Since P is injective, the set {Pv : v ∈VH, v̸ = 0} is a nonempty subset of Vh \ {0}, so
Rh(Pv) ≥inf{Rh(w) : w ∈Vh, w̸ = 0} = ∆std(Wh).
Therefore for every v̸ = 0,
v⊤AHv
v⊤v
≥c2
P · ∆std(Wh).
Taking the infimum over v, the left-hand side is ∆std(WH), and the right-hand side is
independent of v, so
∆std(WH) ≥c2
P · ∆std(Wh).
This completes the proof.
The condition checks are as follows.
First, the symmetric positive definiteness of AH and Ah cannot be omitted. If Ah
is only positive semidefinite, then there exists nonzero w with w⊤Ahw = 0, the fine-
level spectral gap may be zero, and spectral gap preservation degenerates to a zero lower
bound. If AH is positive semidefinite, the coarse-level spectral gap may also be zero.
Second, the injectivity of P cannot be omitted.
If P has a nonzero kernel, then
there exists v̸ = 0 with Pv = 0, the denominator in the definition of c2
P is zero, and
the stability constant has no finite meaning. The mutually disjoint column condition of
weight-preserving isometric extension guarantees P ⊤P = I, hence injectivity.
Third, Euclidean isometry cannot be omitted. If P is not an isometry, for example
P = εE, then (Pv)⊤(Pv) = ε2v⊤v, and the denominator replacement in the proof does
not hold. In this case the correct form requires the norm compression factor
s(P) = inf
{︃(Pv)⊤(Pv)
v⊤v
: v̸ = 0
}︃
,
and one obtains
∆std(WH) ≥c2
P · s(P) · ∆std(Wh).
When s(P) = 0, the lower bound degenerates to zero and the quantitative content of the
protection disappears.
Fourth, the definition direction of the stability constant cannot be reversed. If one
defines
˜c2
P = inf
{︃(Pv)⊤Ah(Pv)
v⊤AHv
: v̸ = 0
}︃
,
then one obtains a lower bound of fine-level energy relative to coarse-level energy:
(Pv)⊤Ah(Pv) ≥˜c2
P · v⊤AHv.
This can only imply that the fine-level spectral gap is not smaller than ˜c2
P times the coarse-
level spectral gap, which is opposite to the direction of the spectral gap preservation
11


<!-- page 12 -->

theorem. If one forcibly uses v⊤AHv ≥˜c2
P · (Pv)⊤Ah(Pv) in the proof, then unless ˜c2
P
has some special value, the first step does not hold.
Remark on the scope of application.
Theorem 1 is stated in the standard
Rayleigh quotient form. If the discrete spectral gap uses the mass-weighted generalized
form
∆gen(Wh) = min
{︃w⊤Khw
w⊤Mhw : w̸ = 0
}︃
,
then one cannot directly substitute the c2
P of the standard form. The generalized form
requires the joint stability of K and M.
If Mh is not a scalar identity matrix, then
isometry should be checked under the mass inner product:
(Pv)⊤Mh(Pv) = v⊤MHv.
Conforming embedding satisfies the double identities of energy and mass:
(Pv)⊤Kh(Pv) = v⊤KHv,
(Pv)⊤Mh(Pv) = v⊤MHv.
Therefore conforming embedding gives cP = 1 in the generalized form, and the theorem
degenerates to classical subspace monotonicity. For general lossy extension, the general-
ized form requires simultaneous control of energy compression and norm compression, i.e.
the product of c2
P and s(P). Section 3.5 gives the complete formulation of this interface.
3.3
Conforming Embedding and the Identity Case
Conforming embedding is a special case of P: the coarse mesh nodes are a subset of
the fine mesh nodes, and the coarse basis functions are reproduced exactly in the fine
space. In the standard Rayleigh quotient form, if Ah is the energy constraint matrix and
P preserves the energy quadratic form, then for all v ∈VH,
(Pv)⊤Ah(Pv) = v⊤AHv.
Hence
c2
P = inf
{︃
v⊤AHv
(Pv)⊤Ah(Pv) : v̸ = 0
}︃
= 1.
Theorem 1 gives
∆std(WH) ≥∆std(Wh).
Since the coarse-level space is embedded into the fine-level space through P, the infimum
of the fine-level Rayleigh quotient is not larger than the infimum of the coarse-level
subfamily, so the reverse inequality
∆std(Wh) ≤∆std(WH)
also holds. Combining the two gives
∆std(WH) ≥∆std(Wh).
This is the monotone decrease of the standard spectral gap during refinement: as the dis-
crete space expands, the candidate set of Rayleigh quotients expands, and the minimum
does not increase.
12


<!-- page 13 -->

In the mass-weighted generalized form, the identity property of conforming embedding
is supported by two identities:
(Pv)⊤Kh(Pv) = v⊤KHv,
(Pv)⊤Mh(Pv) = v⊤MHv.
Therefore the generalized Rayleigh quotient is exactly equal between coarse and fine
levels:
v⊤KHv
v⊤MHv = (Pv)⊤Kh(Pv)
(Pv)⊤Mh(Pv).
Taking the infimum over v, and using the embedding of P into the fine space, one obtains
monotonicity of the generalized spectral gap:
∆gen(WH) ≥∆gen(Wh).
Conforming embedding is therefore the identity case of the spectral gap preservation
theorem at cP = 1. It translates the geometric condition “conforming” into the arithmetic
fact that the stability constant equals 1.
It should be pointed out that conforming embedding is generally not an indicator-
column mutually disjoint extension under the Euclidean norm. Its isometry holds under
the mass inner product, not automatically under the Euclidean norm. Therefore, when
this chapter uses the standard form, the energy identity of conforming embedding corre-
sponds to cP = 1; when the mass-weighted generalized form is used, mass-inner-product
isometry must be used. The two statements cannot be mixed.
3.4
Quantitative Erosion of Lossy Extension
When P is not a conforming embedding, c2
P can be less than 1.
Theorem 1 gives a
quantitative lower bound for the coarse-level spectral gap:
∆std(WH) ≥c2
P · ∆std(Wh).
If ∆std(Wh) > 0, then the retention ratio of the coarse-level spectral gap relative to the
fine-level spectral gap is at least c2
P. In the case cP ≤1, one can define the spectral loss
budget
ηspec = 1 −c2
P.
Then
∆std(WH) ≥(1 −ηspec) · ∆std(Wh).
The spectral loss budget ηspec measures the degree to which coarse-level energy is com-
pressed relative to fine-level energy under weight-preserving isometric extension. It does
not describe an additional hidden channel, because the proof of the theorem involves only
one energy lower bound and one subspace infimum comparison.
If cP > 1, the above “loss” interpretation no longer applies; in this case the theorem
gives a lower bound for the gain of the coarse-level spectral gap relative to the fine-level
spectral gap. In general, the weight-preserving isometric extension and the scale choice
of the fine-level constraint matrix together determine whether cP is greater than, equal
to, or less than 1. Conforming embedding gives the benchmark cP = 1; lossy sampling
transport usually gives cP < 1.
13


<!-- page 14 -->

It must be carefully stated that the information-theoretic interpretation of ηspec is a
definitional correspondence within the framework, not an external information-theoretic
theorem. It converts “how much spectral information is lost by coarse graining” into
a computable generalized eigenvalue problem, but does not claim that this quantity is
quantitatively identical to external entropy, mutual information, or channel capacity.
3.5
Interface and Joint Stability of the Mass-Weighted Gener-
alized Form
The interface between the standard Rayleigh quotient form and the mass-weighted gen-
eralized form is as follows. Given mass matrices MH, Mh and stiffness matrices KH, Kh.
The generalized spectral gaps are
∆gen(WH) = min
{︃v⊤KHv
v⊤MHv : v̸ = 0
}︃
,
∆gen(Wh) = min
{︃w⊤Khw
w⊤Mhw : w̸ = 0
}︃
.
If Mh is a multiple of the scalar identity matrix, i.e. Mh = µhI, then
∆gen(Wh) = ∆std(Wh)
µh
,
where Ah = Kh. In this case the standard-form conclusion can be directly converted to
the generalized form. If Mh is not a scalar identity matrix, then direct conversion is not
possible.
The correct inequality for a general linear extension P : VH →Vh in the mass-weighted
generalized form requires two constants. Define
c2
P = inf
{︃
v⊤KHv
(Pv)⊤Kh(Pv) : v̸ = 0, Pv̸ = 0
}︃
,
s(P) = inf
{︃(Pv)⊤Mh(Pv)
v⊤MHv
: v̸ = 0
}︃
.
If P is isometric under the mass inner product, then s(P) = 1.
If P is not mass-
inner-product isometric, then s(P) measures the compression of norm or weight. By the
definition of c2
P,
v⊤KHv ≥c2
P · (Pv)⊤Kh(Pv).
Also, by the definition of s(P),
(Pv)⊤Mh(Pv) ≥s(P) · v⊤MHv.
Hence
v⊤KHv
v⊤MHv ≥c2
P · s(P) · (Pv)⊤Kh(Pv)
(Pv)⊤Mh(Pv).
Taking the infimum over v, the infimum of the right-hand subfamily is not smaller than
the infimum over the full space, so
∆gen(WH) ≥c2
P · s(P) · ∆gen(Wh).
14


<!-- page 15 -->

When s(P) = 1, this degenerates to spectral gap preservation in the generalized form.
Conforming embedding is the identity special case with s(P) = 1 and cP = 1, because
energy and mass are both preserved exactly.
This interface shows that the weight-preserving Euclidean isometry in the standard-
form theorem corresponds to mass-inner-product isometry in the mass-weighted gener-
alized form; if only the Euclidean norm is preserved but the mass inner product is not,
then the factor s(P) must be retained. Ignoring this factor causes dimensional imbalance
and makes the inequality fail for general lossy extension.
3.6
Conditional Boundaries and Counterexample Checks
This section lists the conditional boundaries of Theorem 1 and gives counterexample
checks.
First, the symmetric positive definiteness of AH and Ah cannot be omitted. If Ah is
only positive semidefinite, then there exists nonzero w with w⊤Ahw = 0, the fine-level
Rayleigh quotient infimum may be zero, ∆std(Wh) = 0, and spectral gap preservation
degenerates to a zero lower bound. If AH is positive semidefinite, the coarse-level spectral
gap may also be zero. Positive definiteness guarantees that the spectral gap is positive.
Second, the injectivity of P cannot be omitted. If P has a nonzero kernel, then there
exists v̸ = 0 with Pv = 0. In this case the denominator in the definition of c2
P is zero, and
the stability constant has no finite meaning. Even if the kernel is artificially ignored, the
information of kernel vectors is lost in the extension, and any lower bound depending only
on Pv cannot control the coarse-level energy. The mutually disjoint column condition of
weight-preserving isometric extension guarantees P ⊤P = I, hence injectivity; if mutual
disjointness is dropped and only column unitarity is retained, overlapping cases such as
pair mappings may occur, P ⊤P is not I, a kernel appears, and protection fails.
Third, Euclidean isometry cannot be omitted. If P is not an isometry, for example
P = εE, then (Pv)⊤(Pv) = ε2v⊤v. The denominator replacement in the theorem proof
does not hold. In this case the correct form requires introducing s(P):
∆std(WH) ≥c2
P · s(P) · ∆std(Wh),
where
s(P) = inf
{︃(Pv)⊤(Pv)
v⊤v
: v̸ = 0
}︃
.
When s(P) = 0, the lower bound degenerates to zero and the quantitative content of the
protection disappears.
Fourth, mixing the standard form and the generalized form cannot be omitted. If the
discrete spectral gap uses the mass-weighted generalized form, while the extension oper-
ator is isometric only under the Euclidean norm, then the proof of Theorem 1 cannot be
directly applied. The reason conforming embedding gives cP = 1 in the generalized form
is that it simultaneously preserves the double identities of stiffness and mass, not merely
the Euclidean norm. A general weight-preserving injection that is isometric only under
the Euclidean norm may destroy mass-inner-product isometry when the mass matrix is
non-scalar, and the joint stability constants of Section 3.5 must be used.
Fifth, the definition direction of the stability constant cannot be reversed. If one
defines
˜c2
P = inf
{︃(Pv)⊤Ah(Pv)
v⊤AHv
: v̸ = 0
}︃
,
15


<!-- page 16 -->

then one obtains a lower bound of fine-level energy relative to coarse-level energy:
(Pv)⊤Ah(Pv) ≥˜c2
P · v⊤AHv.
This can only imply that the fine-level spectral gap is not smaller than ˜c2
P times the coarse-
level spectral gap, which is opposite to the direction of the spectral gap preservation
theorem.
If one forcibly uses v⊤AHv ≥˜c2
P · (Pv)⊤Ah(Pv) in the proof, then unless
˜c2
P has some special value, the first step does not hold. The definition direction must be
consistent with the proof goal that “coarse-level energy is controlled by fine-level energy.”
Sixth, the assumption that the spectral gap is positive cannot be omitted. Theorem 1
gives lower-bound propagation: if ∆std(Wh) > 0, then ∆std(WH) ≥c2
P · ∆std(Wh) > 0. If
the fine-level spectral gap is already zero, then the theorem can only give ∆std(WH) ≥0,
and cannot guarantee that the coarse-level spectral gap is positive. Exclusion of spectral
gap closure in the dynamic case requires additional mechanisms and cannot be deduced
from this theorem alone.
The above conditions jointly delimit the scope of application of Theorem 1: symmet-
ric positive definite constraint matrices, weight-preserving isometric extension, standard
Rayleigh quotient form, and stability constant defined in the direction of coarse-level
energy relative to fine-level energy. The mass-weighted generalized form is also applica-
ble after satisfying mass-inner-product isometry or introducing the joint stability factor.
Conforming embedding is the identity case cP = 1; lossy extension is quantified jointly
by c2
P and s(P). Outside these conditions, the conclusion of the theorem may fail, and
the failure mode corresponds one-to-one with the conditions.
4
Second-Order Convergence Theorem
4.1
Problem Framework and Applicability Boundaries
This chapter studies the conforming bilinear element discretization of the negative Lapla-
cian −∆with homogeneous Dirichlet boundary conditions on the unit square Ω=
(0, 1) × (0, 1). The continuous first eigenvalue is
λ1 = 2π2,
with corresponding eigenfunction sin(πx) sin(πy). The discrete encoding uses a uniform
mesh with step size h = 1/(N + 1), N 2 interior points, and bilinear polynomial basis
functions on nodal degrees of freedom. The stiffness matrix is denoted by Kh, and the
mass matrix by Mh. The discrete spectral gap in this chapter uses the mass-weighted
generalized form:
∆(Wh) = min
{︃v⊤Khv
v⊤Mhv : v̸ = 0
}︃
.
Here ∆(Wh) is the mass-weighted generalized spectral gap, consistent with the second
formulation of the interface rules in Section 2.5; the spectral gap preservation theorem
of Chapter 3 is stated in the standard Rayleigh quotient form, and this chapter does
not directly cite that form. The conversion rules between the two forms are given in
16


<!-- page 17 -->

Sections 2.5 and 3.5. When the mass matrix is a multiple of the scalar identity matrix,
this generalized spectral gap degenerates to a scale conversion of the standard Rayleigh
quotient spectral gap; when the mass matrix is non-scalar, the mass-weighted form must
be retained. Chapter 3 has already given the interface rules between the standard and
generalized forms; this chapter does not repeat the derivation of that interface and uses
only its conclusion: the mass-weighted generalized spectral gap is given by the smallest
eigenvalue of the normalized Laplacian M −1/2
h
KhM −1/2
h
.
This chapter considers two mass encodings. The first is consistent-mass encoding,
with one-dimensional mass matrix
M1 = h
6tridiag(1, 4, 1).
The second is lumped-mass encoding, with one-dimensional mass matrix
M L
1 = hI.
The lumped-mass encoding is equivalent to the standard five-point difference stencil.
This chapter will prove that under the conditions of the unit square, uniform mesh,
and conforming bilinear elements, the discrete spectral gap has a closed-form spectral
expansion, and the error coefficient has an exact value. This conclusion relies on the
tensor-product structure of the rectangular domain and the uniform mesh, and cannot
be transferred unconditionally to general domains or general meshes. On general convex
domains, the second-order convergence order can be guaranteed by conforming finite
element eigenvalue error theory, but the exact error coefficient π4/6 is not an automatic
corollary for general domains.
4.2
Closed-Form Spectrum of the One-Dimensional Auxiliary
Problem
Let h = 1/(N + 1), and let the interior-point index be j = 1, . . . , N. Define the one-
dimensional stiffness matrix
T = tridiag(−1, 2, −1),
of order N. The one-dimensional consistent mass matrix is
M1 = h
6tridiag(1, 4, 1),
and the one-dimensional lumped mass matrix is
M L
1 = hI.
Let θp = pπh, p = 1, . . . , N. Define the vector
vp = (sin(θpj))j=1,...,N.
First compute the action of T on vp. For the j-th component,
(Tvp)j = −vp,j−1 + 2vp,j −vp,j+1.
17


<!-- page 18 -->

By the trigonometric identity
sin((j −1)θ) + sin((j + 1)θ) = 2 cos θ sin(jθ),
one obtains
(Tvp)j = (2 −2 cos θp) sin(θpj) = (2 −2 cos θp)vp,j.
Therefore
Tvp = (2 −2 cos θp)vp.
Next compute the action of M1 on vp. By the definition of M1,
(M1vp)j = h
6(vp,j−1 + 4vp,j + vp,j+1).
Using the trigonometric identity again,
vp,j−1 + vp,j+1 = 2 cos θpvp,j,
so
(M1vp)j = h
6(4 + 2 cos θp)vp,j.
Therefore
M1vp = h
6(4 + 2 cos θp)vp.
Since T and M1 are both symmetric matrices and vp is a common eigenvector of both,
the eigenvalues of the one-dimensional generalized eigenvalue problem
K1v = λM1v
can be read directly from the Rayleigh quotient. Here the one-dimensional stiffness matrix
is taken as
K1 = T/h.
Hence
K1vp = 1
h(2 −2 cos θp)vp.
Therefore the one-dimensional generalized eigenvalue for consistent-mass encoding is
µp(h) = (1/h)(2 −2 cos θp)
(h/6)(4 + 2 cos θp).
Simplify the denominator:
h
6(4 + 2 cos θp) = h
3(2 + cos θp).
Thus
µp(h) = 6
h2
1 −cos θp
2 + cos θp
.
For lumped-mass encoding, the one-dimensional mass matrix is M L
1 = hI, so
νp(h) = (1/h)(2 −2 cos θp)
h
= 2
h2(1 −cos θp).
This gives two one-dimensional closed-form spectra.
18


<!-- page 19 -->

4.3
Two-Dimensional Tensor-Product Spectrum
The two-dimensional stiffness and mass matrices are assembled from Kronecker products
of one-dimensional matrices. Under consistent-mass encoding,
K = kron(K1, M1) + kron(M1, K1),
M = kron(M1, M1).
Under lumped-mass encoding,
KL = kron(K1, M L
1 ) + kron(M L
1 , K1),
M L = kron(M L
1 , M L
1 ).
First handle consistent-mass encoding. Take the two-dimensional basis vector vp ⊗vq.
By the mixed-product property of the Kronecker product,
K(vp ⊗vq) = (K1vp) ⊗(M1vq) + (M1vp) ⊗(K1vq).
Using the one-dimensional eigenrelations,
K1vp = µpM1vp,
K1vq = µqM1vq,
one obtains
K(vp ⊗vq) = µp(M1vp) ⊗(M1vq) + µq(M1vp) ⊗(M1vq)
= (µp + µq)(M1vp) ⊗(M1vq) = (µp + µq)M(vp ⊗vq).
Therefore the two-dimensional generalized eigenvalue for consistent-mass encoding is
λpq = µp + µq,
with corresponding eigenvector vp ⊗vq.
The smallest positive eigenvalue is attained at p = q = 1, so
∆(Wh) = 2µ1(h).
For lumped-mass encoding, similarly,
λL
pq = νp + νq,
and the smallest positive eigenvalue is
∆L(Wh) = 2ν1(h).
This step is a strict identity and does not depend on Taylor expansion. It shows that
on the unit square and uniform mesh, the two-dimensional spectral problem decomposes
completely into a sum of one-dimensional spectral problems.
19


<!-- page 20 -->

4.4
Exact Second-Order Expansion and Error Coefficients
Now perform a Taylor expansion for θ = πh. First,
1 −cos θ = θ2
2 −θ4
24 + θ6
720 + O(θ8).
Second,
1
2 + cos θ = 1
3
(︃
1 + θ2
6 + θ4
72 +
θ6
2160 + O(θ8)
)︃
.
Here the coefficient of the θ6 term is 1/2160, which can be checked directly from the series
expansion of 1/(2 + cos θ) at θ = 0. Multiplying the two,
1 −cos θ
2 + cos θ = 1
3
(︃θ2
2 + θ4
24 + θ6
720 + O(θ8)
)︃
.
Thus
1 −cos θ
2 + cos θ = θ2
6 + θ4
72 +
θ6
2160 + O(θ8).
Substitute into the one-dimensional consistent-mass eigenvalue:
µ1(h) = 6
h2
(︃θ2
6 + θ4
72 +
θ6
2160 + O(θ8)
)︃
.
Compute term by term:
θ2
h2 = π2,
6
72
θ4
h2 = 1
12π4h2,
6
2160
θ6
h2 =
1
360π6h4.
Therefore
µ1(h) = π2 + π4
12h2 + π6
360h4 + O(h6).
The spectral gap for two-dimensional consistent-mass encoding is
∆(Wh) = 2µ1(h) = 2π2 + π4
6 h2 + π6
180h4 + O(h6).
For lumped-mass encoding, the one-dimensional eigenvalue is
ν1(h) = 2
h2(1 −cos θ).
Using the expansion of 1 −cos θ,
ν1(h) = 2
h2
(︃θ2
2 −θ4
24 + θ6
720 + O(θ8)
)︃
.
Compute term by term:
2
h2
θ2
2 = π2,
20


<!-- page 21 -->

2
h2
(︃
−θ4
24
)︃
= −π4
12h2,
2
h2
θ6
720 = π6
360h4.
Therefore
ν1(h) = π2 −π4
12h2 + π6
360h4 + O(h6).
The spectral gap for two-dimensional lumped-mass encoding is
∆L(Wh) = 2ν1(h) = 2π2 −π4
6 h2 + π6
180h4 + O(h6).
This yields the core conclusion of this chapter.
Theorem 2 (Exact coefficient form of second-order convergence). Let Wh
be the conforming bilinear element discrete encoding of −∆on the unit square, with
continuous first eigenvalue λ1 = 2π2. If consistent-mass encoding is used, then
∆(Wh) = 2π2 + π4
6 h2 + π6
180h4 + O(h6).
If lumped-mass encoding is used, then
∆(Wh) = 2π2 −π4
6 h2 + π6
180h4 + O(h6).
Therefore the error coefficient has the exact value
C = π4
6 ≈16.2348.
The sign of the error coefficient is determined by the mass encoding: consistent-mass
encoding gives +π4/6, and lumped-mass encoding gives −π4/6. Their absolute values
are the same, the convergence order is the same, and the continuous limit is the same.
It must be emphasized that directly computing (∆(Wh) −2π2)/h2 on a finite mesh
gives a reading that contains O(h2) higher-order corrections. For example, when N =
8, 16, 32, 64, the error-coefficient readings for consistent-mass encoding are approximately
16.3000, 16.2533, 16.2397, 16.2361. These readings are consistent with
π4
6 + π6
180h2
and tend to π4/6 as h tends to zero. Finite-mesh extrapolation values cannot replace the
analytical limit; the constant in the theorem statement should be the exact value π4/6.
4.5
Encoding-Dependent Direction of Approximation
Consistent-mass encoding gives
∆(Wh) = 2π2 + π4
6 h2 + O(h4),
so for sufficiently small h, ∆(Wh) > 2π2, and the discrete spectral gap approaches the
continuous first eigenvalue from above.
21


<!-- page 22 -->

Lumped-mass encoding gives
∆(Wh) = 2π2 −π4
6 h2 + O(h4),
so for sufficiently small h, ∆(Wh) < 2π2, and the discrete spectral gap approaches the
continuous first eigenvalue from below.
The h2 term coefficients of the two encodings are equal in magnitude and opposite
in sign, and the h4 term coefficients have the same sign, both +π6/180. Therefore the
direction of approximation is a property of the mass encoding, while the convergence
order and continuous limit are cross-encoding invariants. Specifically:
First, the stiffness matrix determines the approximation object. The two encodings
share the same stiffness structure, so the convergence limit is both 2π2, and the conver-
gence order is both second order.
Second, the mass matrix determines the direction of approximation. The consistent
mass matrix distributes weight to neighboring nodes, causing a reduction in the effective
mass of the lowest mode, raising the Rayleigh quotient overall, and contributing a positive
first-order correction; the lumped mass matrix does not distribute weight, and the error
comes entirely from the gradient term, contributing a negative first-order correction.
Third, the h4 order correction returns to the same sign, because this order term comes
from the coupling of the θ6/720 term in the 1 −cos θ expansion with the denominator
expansion, and the coupling direction of the two encodings at this order is the same.
This structural fact supports the encoding-invariant claim of this paper: any numerical
direction that depends on the choice of mass encoding is not claimed as an invariant of
the continuous object; what is stable across encodings is the convergence order, the
continuous limit, and spectral gap positivity.
The equivalence of lumped-mass encoding and the standard five-point difference sten-
cil can be checked directly. The two-dimensional lumped mass matrix is
M L = kron(hI, hI) = h2I.
The two-dimensional lumped stiffness matrix is
KL = kron(T/h, hI) + kron(hI, T/h) = kron(T, I) + kron(I, T).
Therefore the generalized eigenvalue problem
KLv = λM Lv
is equivalent to the standard eigenvalue problem
[kron(T, I) + kron(I, T)]v = λh2v.
Dividing both sides by h2, one obtains the standard five-point difference stencil
Ah = 1
h2[kron(T, I) + kron(I, T)].
Its smallest eigenvalue is
4(1 −cos(πh))
h2
= 2ν1(h).
This is consistent with the two-dimensional spectral gap of lumped-mass encoding. There-
fore the difference between “conforming bilinear element versus five-point difference” lies
entirely in the mass encoding, not in the stiffness structure.
22


<!-- page 23 -->

4.6
Verification Protocol and Algorithm Description
This section gives the cross-validation procedure between the closed-form spectrum and
numerical solution. This procedure does not rely on any external data source; it uses
only parameterized meshes and linear algebra computations.
First, take the parameterized mesh sequence N = 8, 16, 32, 64, corresponding to h =
1/(N + 1). Construct the one-dimensional matrix T = tridiag(−1, 2, −1), the consistent
mass matrix M1 = (h/6)tridiag(1, 4, 1), and the lumped mass matrix ML
1 = hI.
Second, assemble the two-dimensional matrices. Consistent-mass encoding:
K = kron(T/h, M1) + kron(M1, T/h),
M = kron(M1, M1).
Lumped-mass encoding:
KL = kron(T/h, hI) + kron(hI, T/h),
M L = kron(hI, hI).
Third, use a sparse generalized eigenvalue solver to compute the smallest positive eigen-
value of Kv = λMv. For consistent-mass encoding, one can directly check against the
closed-form formula 2µ1(h); for lumped-mass encoding, one can directly check against
the closed-form formula 2ν1(h). The deviation between the closed-form value and the
sparse solver value should be within machine precision.
Fourth, compute the error-coefficient reading
∆(Wh) −2π2
h2
.
Compare with the analytical expansion
π4
6 + π6
180h2.
The reading for consistent-mass encoding should tend to π4/6 from above; the reading
for lumped-mass encoding should tend to −π4/6 from below.
The ratio of adjacent
error coefficients for the two encodings should approach 4, corresponding to second-order
convergence.
Fifth, cross-validate the encoding equivalence. The generalized eigenvalue problem of
lumped-mass encoding should equal the eigenvalues of the standard five-point difference
stencil Ah item by item. One can directly compare on N = 7 and N = 31 to confirm the
equivalence relation between the mass encoding and the difference stencil.
This verification protocol involves only mesh assembly, Kronecker products, sparse
eigenvalue solution, and scalar comparison, and does not involve any external data source
or unpublished benchmark. All analytical conclusions are supported by the closed-form
derivations in Sections 4.2 to 4.4, and the numerical computation serves only for cross-
checking.
23


<!-- page 24 -->

4.7
Conditional Boundaries and Risk Statements
This section lists the conditional boundaries and potential risks of Theorem 2.
First, the rectangular domain and uniform mesh cannot be omitted. The closed-form
spectrum relies on the sine function being simultaneously a modal basis for the continuous
and discrete problems, and on the simultaneous diagonalizability of the one-dimensional
matrices T and M1. On general domains or nonuniform meshes, the O(h2) order can still
be guaranteed by Babuˇska–Osborn type error theory, but the exact coefficient π4/6 and
the h4 term π6/180 are not automatic corollaries.
Second, conforming bilinear elements cannot be omitted. Nonconforming elements,
mixed elements, or higher-order elements may change the structure of the stiffness and
mass matrices, and the coefficients and orders of the error expansion need separate anal-
ysis.
Third, the choice of mass encoding cannot be omitted. Consistent-mass encoding
and lumped-mass encoding give h2 term coefficients of opposite sign. If the direction of
approximation is mistaken for an invariant of the continuous object, cross-encoding com-
parison will fail. What is stable across encodings is the convergence order, the continuous
limit, and spectral gap positivity.
Fourth, the interface between the generalized spectral gap and the standard spectral
gap cannot be mixed. The ∆(Wh) of this chapter uses the mass-weighted generalized
form. When the mass matrix is a multiple of the scalar identity matrix, the generalized
spectral gap and the standard spectral gap differ only by a known scale factor; when the
mass matrix is non-scalar, the standard-form conclusion cannot be directly substituted.
The interface rules of Chapter 3 remain applicable here.
Fifth, finite-mesh extrapolation cannot replace the analytical limit. Numerical read-
ings contain higher-order correction terms, and their limiting behavior must be confirmed
by analytical expansion. The error coefficient in the theorem statement should use the
exact value π4/6, not an approximate value obtained by finite-mesh extrapolation.
Sixth, the existence of the h4 term relies on higher-order regularity and tensor-product
symmetry. On general domains, even if second-order convergence holds, the exact coef-
ficient of the fourth-order term may change, and even the form of the higher-order ex-
pansion may differ. Therefore the exact expansion of this chapter should be understood
as a strict conclusion under a specific geometry and specific encoding, not as a universal
theorem for general elliptic eigenvalue problems.
What is definitely established is: under the unit square, uniform mesh, conform-
ing bilinear elements, consistent-mass or lumped-mass encoding, the closed-form spec-
tral derivation is strictly valid, the exact error coefficient is ±π4/6, and the h4 term is
+π6/180. What remains to be verified is: higher-order expansions on general domains,
nonuniform meshes, nonconforming elements, or higher-order elements. The potential
risk is: mistaking the exact coefficient under a specific geometry for a universal constant
in the general case, or mistaking the encoding-dependent direction of approximation for
an invariant of the continuous object.
24


<!-- page 25 -->

5
Dynamic Stability Loss: Truncation Translation of
Navier–Stokes
5.1
Dynamic Constraint Network and Weighted Spectral Gap
Starting from the constraint network encoding of Chapter 2, discretize the velocity field
u(x, t) on a uniform mesh of step size h as a nodal value vector uh(t). The nodes carry
velocity components. The viscous principal part −ν∆is encoded as the Laplacian con-
straint Ah, whose diffusion semigroup e−νtAh preserves positivity under the weighted inner
product and does not destroy the spectral gap. The nonlinear convection term u · ∇u
is encoded as the leakage operator Ch(u). For a vector field w and a test vector z, the
leakage operator is defined by an antisymmetric scheme satisfying
(Ch(u)w, z)h = 1
2[(u · ∇hw, z)h −(u · ∇hz, w)h],
where ∇h is the central difference. A direct property is
(Ch(u)w, w)h = 0,
that is, the leakage is neutral with respect to total energy. It does not directly produce or
consume energy; it only transports energy among modes. The cross-scale coupling bound
is
|(Ch(u)w, z)h| ≤∥uh∥∞· ∥∇hw∥2 · ∥z∥2,
that is, the leakage rate is controlled by the maximum nodal velocity ∥uh∥∞.
The weight matrix is defined by
W(t) = diag(ua(t)2),
where ua(t) is the velocity component value at node a. The weighted spectral gap is
defined by
Λh(t) = min
{︃v⊤Ahv
v⊤W(t)v : v̸ = 0
}︃
.
Figure 1 gives a schematic view of the dynamic constraint network and the quantities
entering the weighted spectral gap.
uh(t) on mesh
Weight matrix W(t)
Weighted gap Λh(t)
Diffusion constraint Ah
Leakage operator Ch(u)
square
Rayleigh quotient
denominator
drives
transport across modes
Figure 1: Dynamic constraint-network view of the Navier–Stokes translation and the weighted
spectral gap.
25


<!-- page 26 -->

Its continuous counterpart is the weighted Poincar´e constant under the measure dµ =
∥u∥2dx, that is, the minimum rate of information transfer between coarse and fine scales.
For fixed h, Ah is positive definite, and the diagonal entries have a positive lower bound.
If ∥uh(t)∥∞is bounded, then for any v,
v⊤W(t)v =
∑︂
u2
av2
a ≤∥uh(t)∥2
∞v⊤v,
so
Λh(t) ≥
∆(Wh)
∥uh(t)∥2
∞
,
where ∆(Wh) is the standard spectral gap of Ah. Conversely, taking v = ea,
v⊤Ahv = (Ah)aa ≥c/h2,
v⊤W(t)v = u2
a,
so
Λh(t) ≤(Ah)aa
u2
a
.
If Λh(t) has a positive lower bound, then ∥uh(t)∥∞must be bounded. Therefore, for fixed
h, the preservation of a positive lower bound for the weighted spectral gap throughout the
process is equivalent to the boundedness of the maximum nodal velocity. This equivalence
is the interface for the subsequent two-dimensional and three-dimensional analyses.
Applicability boundary: the above equivalence relies on a positive lower bound for
the diagonal entries of Ah and on a fixed mesh. When the mesh is refined, ∆(Wh) and
the scale of Ah change with h, and recalibration is required. If the mass matrix uses a
non-scalar form, the weighted spectral gap and the standard spectral gap still need to be
related through the normalized Laplacian and cannot be mixed directly.
5.2
Two-Dimensional Case: Vorticity Maximum Principle and
Full-Process Preservation of Spectral Gap Positivity
The global regularity of the two-dimensional incompressible Navier–Stokes equations is
an established classical result. In truncation coordinates, the skeleton of its proof can be
translated item by item.
The two-dimensional vorticity is defined by
ω = ∂1u2 −∂2u1.
The vorticity equation satisfies
∂tω + u · ∇ω = ν∆ω.
Unlike the three-dimensional case, the two-dimensional vorticity equation contains no
vorticity stretching term ω · ∇u. The parabolic maximum principle gives
∥ω(t)∥∞≤∥ω(0)∥∞,
for all t ≥0. By the Biot–Savart law, the velocity field is determined by the vorticity.
The two-dimensional logarithmic inequality gives
∥∇u(t)∥∞≤C∥ω(t)∥∞(1 + log+ ∥∆u(t)∥2),
26


<!-- page 27 -->

where C is a constant related to ν and the domain. Combining with the energy estimate
d
dt∥u∥2 + 2ν∥∇u∥2 = 0,
the velocity norm decays monotonically, and higher norms are controlled by the vorticity
maximum. Therefore ∥u(t)∥∞and ∥∇u(t)∥∞are both uniformly controlled by the initial
data and ν.
Substituting into the interface estimate of Section 5.1:
Λh(t) ≥∆(Wh)
C(ν, u0) > 0,
for all h and all t ≥0. Translated into spectral language: the viscous term continuously
injects a spectral gap, and the nonlinear term is a subcritical perturbation of the spectral
gap under the two-dimensional scaling; its rate of injecting fine scales is absorbed by the
energy decay rate. The two-dimensional spectral gap maintains a positive lower bound
over all time and all scales.
Therefore, two-dimensional no-blowup is equivalent to two-dimensional no-truncation.
If the continuous solution is globally regular, then the positive lower bound of the weighted
spectral gap is preserved throughout; within a fixed-h encoding, collapse of the positive
lower bound of the spectral gap corresponds to unboundedness of the maximum nodal
velocity, and is connected to continuous singularity through standard regularity criteria.
This translation is a direct translation of a classical theorem, not a new result.
Conditional boundary: the two-dimensional vorticity maximum principle relies on the
absence of the stretching term and on appropriate boundary conditions. If the boundary
is not smooth or the external force is not bounded, the maximum principle may still hold,
but the constants need adjustment. When the domain is unbounded, additional decay
conditions are needed. The two-dimensional conclusion cannot be transferred directly to
three dimensions by dimension lifting.
5.3
Three-Dimensional Case: Vorticity Stretching and Super-
critical Leakage
The three-dimensional vorticity equation contains a stretching term:
∂tω + u · ∇ω −ν∆ω = ω · ∇u.
The energy identity is
d
dt∥u∥2 + 2ν∥∇u∥2 = 0.
The vorticity energy identity is
d
dt∥ω∥2 + 2ν∥∇ω∥2 = 2(ω · ∇u, ω) ≤2∥∇u∥∞∥ω∥2.
Energy-class control provides only
∫︂T
0
∥ω(t)∥2
2dt ≤E0/(2ν),
27


<!-- page 28 -->

that is, L2 space-time norm control. The three-dimensional Beale–Kato–Majda criterion
(Beale, Kato, and Majda 1984) states: the solution remains regular on [0, T] if and only
if
∫︂T
0
∥ω(t)∥∞dt < ∞.
(The original criterion gives an “if and only if” characterization for the breakdown of
smooth solutions of the three-dimensional Euler equations; the equivalent formulation for
Navier–Stokes regularity is a standard corollary, systematically stated in Temam (1984)
and Constantin and Foias (1988). This paper cites it as a standard corollary.)
Energy-class control is insufficient to bound ∥ω∥∞, because L2 control cannot be em-
bedded into L∞. By Biot–Savart, ∥∇u∥∞can be controlled by ∥ω∥∞up to a logarithmic
factor, so the amplification rate on the right-hand side of the vorticity estimate is of the
same order as the controlled quantity, and closure fails.
Scaling analysis gives the coordinate of difficulty. The typical magnitude of the con-
vection term is U 2/L, and the typical magnitude of the viscous term is νU/L2; their ratio
is the Reynolds number
Re = UL/ν.
The Kolmogorov dissipation scale is
ℓd ∼LRe−3/4,
and the number of active degrees of freedom is approximately
(L/ℓd)3 ∼Re9/4.
The energy budget provides only one unit of L2H1 norm control. With Re as the pa-
rameter, the budget is sublinear in the number of active degrees of freedom. This is
precisely the scaling meaning of supercriticality: the three-dimensional nonlinear term is
a supercritical perturbation of the spectral gap.
In truncation coordinates, the rate upper bound of fine-scale information injected by
the three-dimensional leakage operator Ch(u) at each level of coarse graining is controlled
by ∥u∥∞. By the interface of Section 5.1,
Λh(t) ≥∆(Wh)
∥u(t)∥2
∞
.
If ∥u(t)∥∞is unbounded, then this lower bound degenerates, and the positive lower
bound estimate of the weighted spectral gap cannot close. Spectral gap closure cannot
be excluded, but neither can singularity be asserted to occur from this. This section
gives a precise calibration of the root of the difficulty, not a proof or disproof of three-
dimensional regularity.
Conditional boundary: the Beale–Kato–Majda criterion is a strict theorem; the su-
percritical scaling analysis is a heuristic dimensional reading, not a theorem. The Kol-
mogorov scaling relies on statistical assumptions of turbulence and is used here only as
a scale description of the coordinate of difficulty, not as an analytical proof.
28


<!-- page 29 -->

5.4
Conditional Proposition and Two-Way Boundary
Proposition.
Let the encoding satisfy the specifications of Section 5.1.
If a three-
dimensional global strong solution exists, then Λh(t) maintains a positive lower bound
for all h and all t ∈[0, T]; conversely, if for some finite time the uniform positive lower
bound of the fixed-h weighted spectral gap collapses, then the maximum nodal velocity
at that time is unbounded, and this is a candidate time for continuous singularity.
Forward proof. Let u be a three-dimensional strong solution on [0, T]. The strong
solution is smooth on [0, T], so ∥u(t)∥∞is bounded. Denote
M = sup
t∈[0,T]
∥u(t)∥∞< ∞.
By the interface estimate of Section 5.1,
Λh(t) ≥∆(Wh)/M 2 > 0,
for all h and t ∈[0, T]. This completes the proof.
Reverse boundary. If the positive lower bound of the fixed-h weighted spectral gap
collapses, then by the equivalence of Section 5.1, ∥uh(t)∥∞is unbounded. Unbounded
nodal values are a discrete signal of unbounded L∞of the continuous solution. But to de-
duce continuous singularity from unbounded discrete nodal values requires a compactness
argument under mesh refinement and embedding theorems, to ensure that the discrete
unbounded signal does not disappear in the limit. This compactness argument lies be-
yond the scope of this chapter and is registered as open content. Rigorous treatment of
the reverse direction requires uniform estimates in refined function spaces and cannot be
completed solely from a fixed-mesh numerical signal.
Conditional boundary: the forward proof is a strict conclusion, relying on the existence
of a strong solution and L∞boundedness. The reverse direction is a reasonable conjecture
and an open node. The proposition does not claim that a three-dimensional global strong
solution exists, nor does it claim that spectral gap closure necessarily leads to singularity.
5.5
Open Node Registration and Dependency Relations
Three-dimensional Navier–Stokes regularity is registered in this paper as an open node,
of type “failure of spectral lower bound closure.”
Its precise coordinate is: a priori
preservation of a positive lower bound for the weighted spectral gap. Its encoding-internal
equivalent form is the a priori boundedness of u ∈L∞(Ω× [0, T]).
The dependency relations between the closed content within the framework and the
open node are as follows.
Theorem 1 spectral gap preservation: relies only on the min–max principle and linear
algebra, and does not touch the three-dimensional regularity open node.
Theorem 2 second-order convergence: relies only on tensor-product closed-form spec-
trum and Taylor expansion, and does not touch the open node.
Two-dimensional translation: relies on the two-dimensional vorticity maximum prin-
ciple and Biot–Savart estimates; it is a direct translation of a classical theorem and is
closed.
Proposition forward: relies on the definition of a strong solution and the one-line
estimate of Section 5.1; closed.
29


<!-- page 30 -->

Proposition reverse: relies on a compactness argument; open.
Three-dimensional calibration: relies on the energy identity, the Beale–Kato–Majda
criterion, and Kolmogorov scaling analysis; it only calibrates the coordinate of difficulty
and does not solve the open node.
Therefore, the open node floats precisely on the boundary of the framework. None
of the closed parts of the framework depend on it. This paper does not claim to solve
any part of the three-dimensional Navier–Stokes problem; it only gives the precise form
of the problem in truncation coordinates and a calibration of the root of the difficulty.
Risk statement: if fixed-mesh spectral gap closure is directly equated with continuous
singularity, the compactness argument is skipped, constituting a logical jump. If super-
critical scaling analysis is treated as a theorem, heuristics and strict proof are conflated.
If the two-dimensional conclusion is transferred directly to three dimensions by dimen-
sion lifting, the essential difference of the vorticity stretching term is ignored. The above
boundaries remain fixed in this chapter.
6
Open Boundaries and Honest Declarations
The task of this chapter is not to advance new mathematical conclusions, but to stratify
and calibrate the epistemological status of the various statements in the full text. This
calibration is itself a meta-level analysis; it introduces no new axioms or assumptions and
uses only the objects, theorems, and open nodes established in previous chapters. The
core of the distinction is: which statements belong to definitional conventions within the
framework, which belong to strict theorems, which belong to reasonable conjectures or
heuristic speculations, and which belong to conditional statements. Conflating the four
types leads to two kinds of errors: mistaking definitional conventions for external theo-
rems, or mistaking conditional statements for unconditional conclusions. The following
explains the boundary conditions and risks layer by layer.
6.1
Framework-Internal Status of Spectral Translation
This paper translates information loss in the coarse-graining process into the compres-
sion of the Rayleigh quotient in spectral coordinates. Specifically, the stability constant
c2
P measures the degree to which coarse-level energy is compressed relative to fine-level
energy, and the spectral loss budget ηspec = 1 −c2
P measures the proportion of this
compression. This translation is definitional within the framework of this paper: the
definitions of c2
P and ηspec, the derivation of Theorem 1, and the proof of the spectral gap
preservation inequality rely only on the Rayleigh quotient, linear algebra, and subspace
infimum comparison, and do not depend on any external information-theoretic theorem.
The boundary of this translation must be pointed out. The quantitative correspon-
dence between spectral gaps and external information measures—for example, equalities
or inequalities between the spectral loss budget and channel capacity, entropy, or mu-
tual information—is outside the scope of this paper. When this paper uses terms such
as “information conservation” and “information loss,” their meaning is limited to the
compression of the Rayleigh quotient in spectral coordinates, and it does not claim quan-
30


<!-- page 31 -->

titative identity between these quantities and external information-theoretic quantities.
Before that correspondence is independently established, the spectral statements of this
paper are valid only within the encoding: given coarse and fine encodings and an exten-
sion operator, Theorem 1 gives a lower bound for the coarse-level spectral gap jointly
controlled by the fine-level spectral gap and the stability constant; this lower bound does
not automatically translate into a bound on any external information-theoretic quantity.
Risk statement: if the definitional correspondence within the framework is mistaken
for an external theorem, the universality of the conclusions of this paper will be over-
estimated. If ηspec is directly equated with some physical information loss, the step of
establishing the correspondence is skipped. The above boundaries remain fixed through-
out the paper.
6.2
Conditional Status of the Regularity Proposition
The conditional proposition of Section 5.4 is given with a conditional depth declaration:
if a three-dimensional global strong solution exists, then the weighted spectral gap main-
tains a positive lower bound for all h and all t; conversely, if the uniform positive lower
bound of the fixed-h weighted spectral gap collapses, then the maximum nodal velocity
at that time is unbounded, and this is a candidate time for continuous singularity.
The forward direction is a strict conclusion: let u be a three-dimensional strong
solution on [0, T]. Then ∥u(t)∥∞is bounded on [0, T], and by the interface estimate of
Section 5.1, Λh(t) ≥∆(Wh)/∥u(t)∥2
∞> 0. This proof relies only on the definition of a
strong solution and a one-line estimate.
The reverse direction is open content: if the positive lower bound of the fixed-h
weighted spectral gap collapses, then the maximum nodal velocity is unbounded. To de-
duce continuous singularity from unbounded discrete nodal values requires a compactness
argument under mesh refinement and embedding theorems, to ensure that the discrete
unbounded signal does not disappear in the limit. This compactness argument lies be-
yond the scope of this paper and is registered as an open node. Rigorous treatment of
the reverse direction requires uniform estimates in refined function spaces and cannot be
completed solely from a fixed-mesh numerical signal.
The precise location of the conditional boundary: the constant lower bound of the
forward direction relies on the boundedness of ∥u(t)∥∞, and the boundedness of ∥u(t)∥∞
is guaranteed by the existence of a strong solution. If only the existence of an energy-class
weak solution is assumed, then ∥u(t)∥∞may not be bounded, and the forward estimate
fails. The compactness argument on which the reverse direction relies requires uniform
L∞estimates along a mesh-refinement sequence and embedding theorems, and belongs
to the core difficulty of three-dimensional regularity theory.
This paper does not claim to solve any part of the three-dimensional Navier–Stokes
problem. Its contribution to this problem is limited to the precise form in truncation
coordinates and the calibration of the root of the difficulty: the three-dimensional non-
linear term is a supercritical perturbation of the spectral gap; a priori preservation of a
positive lower bound for the weighted spectral gap is equivalent to a priori boundedness
of u ∈L∞(Ω× [0, T]), and the proof of this a priori boundedness is precisely the open
difficulty of the three-dimensional regularity problem.
Risk statement: if the conditional proposition is treated as an unconditional con-
clusion, one will mistakenly think that this paper has proved some new case of three-
31


<!-- page 32 -->

dimensional regularity. If fixed-mesh spectral gap closure is directly equated with contin-
uous singularity, the compactness argument is skipped. If the provability of the forward
direction is mistaken for the provability of the reverse direction, the conditional asymme-
try of the two directions is ignored.
6.3
Encoding Dependence of Numerical Values
The mechanism analysis of Chapter 4 and Appendix E establishes a structural fact:
the specific numerical value of the discrete spectral gap depends on the choice of mass
encoding. Consistent-mass encoding gives
∆(Wh) = 2π2 + π4
6 h2 + π6
180h4 + O(h6),
and lumped-mass encoding gives
∆(Wh) = 2π2 −π4
6 h2 + π6
180h4 + O(h6).
The h2 term coefficients of the two encodings are equal in magnitude and opposite
in sign, and the h4 term coefficients have the same sign.
Therefore, the direction of
approximation—from above or from below—is a property of the mass encoding, while
the convergence order, continuous limit, and spectral gap positivity are cross-encoding
invariants.
This fact imposes the following constraints on the numerical claims of this paper.
First, any numerical direction that depends on the choice of mass encoding is not
claimed as an invariant of the continuous object. Whether the discrete spectral gap is
larger or smaller than the continuous first eigenvalue is a property of the encoding, not a
property of the continuous first eigenvalue. In cross-encoding comparison, the direction
of approximation cannot be used as a basis for judging the superiority or correctness of
an encoding.
Second, what is stable across encodings is the convergence order, the continuous limit,
and positivity. The two encodings share the same stiffness structure, so the convergence
limit is both 2π2, and the convergence order is both second order. The same sign of the h4
term coefficient shows that the sign structure of the higher-order correction has partial
stability at the mass-encoding level, but this stability is a specific conclusion under a
uniform mesh and tensor-product structure and cannot be transferred unconditionally to
general domains or general meshes.
Third, numerical readings contain higher-order correction terms, and finite-mesh ex-
trapolation cannot replace the analytical limit.
The error coefficient in the theorem
statement uses the exact value π4/6 given by the analytical expansion, not an extrap-
olated value obtained by directly computing (∆(Wh) −2π2)/h2 on a finite mesh. The
latter tends to the former as h tends to zero, but is not itself the constant in the theorem.
Fourth, the scope of the encoding-invariant claim is limited to the encoding fam-
ily considered in this paper: unit square, uniform mesh, conforming bilinear elements,
consistent-mass or lumped-mass encoding.
Nonconforming elements, mixed elements,
higher-order elements, or nonuniform meshes may change the coefficients and orders of
the error expansion, and their encoding invariants need separate analysis.
32


<!-- page 33 -->

Risk statement: if the encoding-dependent numerical direction is mistaken for an
invariant of the continuous object, cross-encoding comparison will fail. If the exact coef-
ficient under a specific geometry is mistaken for a universal constant in the general case,
the scope of the conclusion will be overestimated. If a finite-mesh extrapolation value is
treated as the analytical limit, a non-exact constant will be introduced into the theorem
statement.
6.4
Corroborative Status of External Facts
External facts cited in this paper include: the min–max principle and eigenvalue varia-
tional theory, conforming finite element eigenvalue error theory, the global regularity the-
orem for the two-dimensional incompressible Navier–Stokes equations, the Beale–Kato–
Majda criterion, Kolmogorov dissipation-scale scaling analysis, and the official statement
of the three-dimensional Navier–Stokes regularity problem. The use of these external facts
in this paper is limited to corroboration and assembly; their content is not modified, and
no new contribution to them is claimed.
Specifically:
The min–max principle is used to establish the variational characterization of con-
tinuous and discrete spectral gaps and monotonicity under conforming subspace nesting.
This principle is a standard analytical tool, and this paper uses only its basic form.
Conforming finite element eigenvalue error theory is used to guarantee the second-
order convergence order on general convex domains.
This paper gives an elementary
derivation of the exact error coefficient on the unit square and uniform mesh, but second-
order convergence on general domains still relies on that error theory.
The two-dimensional global regularity theorem is used to establish full-process preser-
vation of the positive lower bound of the weighted spectral gap in the two-dimensional
case. This translation is a direct translation of a classical theorem and does not constitute
a new result.
The Beale–Kato–Majda criterion is used to calibrate the location of the failure of
three-dimensional vorticity control to close. This criterion is a strict theorem, and this
paper uses it only as a coordinate reference for the three-dimensional difficulty.
Kolmogorov dissipation-scale scaling analysis is used to give the scaling reading of
supercriticality.
This analysis is heuristic dimensional analysis, not a theorem.
This
paper explicitly marks its status as a scale description of the coordinate of difficulty, not
as an analytical proof.
The official statement of the three-dimensional Navier–Stokes regularity problem is
used to confirm the boundary of the open node. This paper does not claim to solve any
part of the problem.
Risk statement: if the corroborative use of external facts is mistaken for an indepen-
dent contribution of this paper, the boundary between literature and original work will
be blurred. If heuristic scaling analysis is treated as a theorem, speculation and strict
proof will be conflated. If a direct translation of a classical theorem is treated as a new
result, the novelty of this paper will be overestimated.
33


<!-- page 34 -->

6.5
Dependency Relations and Boundary Closure
Combining the above four layers, the epistemological structure of this paper can be
summarized by the following dependency relations.
Theorem 1 spectral gap preservation: relies on the min–max principle, linear alge-
bra, and the definition direction of the stability constant. It does not touch the three-
dimensional regularity open node.
Theorem 2 second-order convergence: relies on tensor-product closed-form spectrum
and Taylor expansion. It does not touch the open node.
Two-dimensional translation: relies on the two-dimensional vorticity maximum prin-
ciple and Biot–Savart estimates. It is a direct translation of a classical theorem and is
closed.
Conditional proposition forward: relies on the definition of a strong solution and the
interface estimate of Section 5.1. Closed.
Conditional proposition reverse: relies on a compactness argument under mesh refine-
ment. Open.
Three-dimensional calibration: relies on the energy identity, the Beale–Kato–Majda
criterion, and Kolmogorov scaling analysis. It only calibrates the coordinate of difficulty
and does not solve the open node.
Framework-internal status of spectral translation: definitional convention, not depen-
dent on external information-theoretic theorems.
Encoding dependence of numerical values: determined by the matrix structure of the
mass encoding, not dependent on the open node.
This yields the boundary closure statement of this paper: all closed content within
the framework—Theorem 1, Theorem 2, the two-dimensional translation, the forward
direction of the conditional proposition, the definitional framework of spectral translation,
and the structural analysis of encoding dependence—has a dependency chain that does
not contain the three-dimensional regularity open node. The open node floats precisely
on the boundary of the framework, and its encoding-internal equivalent form is the a
priori boundedness of u ∈L∞(Ω× [0, T]). None of the closed parts of the framework
depend on this node, and solving the node would not change the truth values of the closed
parts of the framework.
Risk statement: if the closure of dependency relations is mistaken for a solution of the
open node, the boundary set by this paper is crossed. If the boundary closure statement is
treated as an indirect contribution to the three-dimensional regularity problem, the scope
of this paper is overestimated. The boundary statement of this paper is an epistemological
calibration, not a mathematical advance.
6.6
Cautious Assessment of This Chapter
This chapter introduces no new mathematical conclusions; it only stratifies the epistemo-
logical status of the statements in the full text. The judgments that definitely hold are:
spectral translation is definitional within the framework; Theorem 1 and Theorem 2 are
strict results; the two-dimensional translation is a direct translation of a classical theo-
rem; the forward direction of the conditional proposition is a strict conclusion; encoding
dependence is determined by matrix structure; and the use of external facts is limited to
corroboration.
34


<!-- page 35 -->

What remains to be verified is: the quantitative correspondence between the spectral
loss budget within the framework and external information-theoretic quantities; the com-
pactness argument for the reverse direction of the conditional proposition; higher-order
error expansions on general domains and general meshes; and the encoding-invariant
structure of nonconforming and higher-order elements.
The potential defects are: if definitional conventions are mistaken for external theo-
rems, if conditional statements are mistaken for unconditional conclusions, if encoding-
dependent numerical directions are mistaken for invariants of the continuous object, or
if heuristic scaling analysis is mistaken for strict proof, then the boundary calibration of
this chapter will fail. The task of this chapter is precisely to prevent these conflations
and to maintain consistency of boundaries throughout the full text.
7
Ladder Positioning: Transfer of the Three Ques-
tions of Truncation from the Algebraic Level to
the Operator Level
7.1
The Three-Layer Structure of the Ladder
The ladder of truncation advances through three levels.
The first level answers why
truncation necessarily exists: this is the conclusion of the meta-framework layer of the
series—two arithmetic constraints, information conservation and computability, exclude
a world without truncation; the unified criterion and its development are given in the pre-
vious work of the series (Zhou and Zhou 2026a) (this paper cites it without reproving it).
If there were no truncation, the unconditional conduction of microscopic degrees of free-
dom to all scales would make any level, any system, and any space-time structure unable
to exist stably, and all objects would degenerate into infinitely amplified failure forms.
Truncation is therefore not an added technical convenience, but the existential premise for
structure to be layered. The second level gives the finite-dimensional paradigm of trunca-
tion events: the Cayley–Dickson algebra sequence encounters a discrete loss of divisibility
at the sedenions; the spectral gap (the injection gap of a finite-dimensional constraint
network, defined in the previous work of the series) jumps from positive to zero; the Hur-
witz blockade (Hurwitz 1898) makes this jump the only possible transition form within
the finite-dimensional paradigm layer; and the symmetry residue condensing at the jump
point is anchored by the exceptional Lie group G2 (Baez 2002). Both are theorems of the
finite-dimensional paradigm layer of the series, and their complete statements and proofs
are given in Zhou and Zhou (2026b) (this paper cites them without reproving them).
The third level is this paper: the object of truncation changes from finite-dimensional
algebras to infinite-dimensional differential operators, and truncation no longer appears
in the form of axiom mutation, but in the form of spectral gap preservation and spectral
gap closure.
35


<!-- page 36 -->

7.2
Correspondence of the Three-Question Framework in This
Paper
The diagnosability of a truncation event relies on three questions: signature, mechanism,
and residue. In the finite-dimensional paradigm, the signature is that the injection gap
of the constraint network jumps from positive to zero; the mechanism is the Hurwitz
blockade—there is no interpolation family within the ladder, and the jump is the only
possible transition form; the residue is the G2 rigidity condensing at the truncation point.
The three layers of results in this paper exactly undertake the corresponding forms of the
three questions at the operator level.
The signature branch is undertaken by the spectral gap preservation theorem and
the second-order convergence theorem. The erosion of the spectrum by coarse graining
is compressed into a single geometric constant c2
P; conforming embedding makes this
constant identically equal to 1, and the theorem degenerates to classical monotonicity;
the erosion of lossy extension is quantitatively characterized by the product of c2
P and
s(P).
A truncation event is signed by a jump in the finite-dimensional case, and in
the infinite-dimensional case is signed by the tightness of the spectral gap preservation
inequality: whether the erosion constant degenerates to zero plays the role of the jump.
The mechanism branch is undertaken by the Navier–Stokes translation. The finite-
dimensional mechanism is algebraic blockade; the infinite-dimensional mechanism is scal-
ing blockade—the three-dimensional convection term is a supercritical perturbation of the
spectral gap, the energy budget is sublinear in the number of active degrees of freedom,
and the failure of closure of the spectral lower bound estimate lies at the arithmetic center
of the open difficulty of the problem. The two-dimensional case gives a benign contrast:
the absence of the stretching term makes the leakage a subcritical perturbation, spectral
gap positivity is preserved throughout, and no blowup is equivalent to no truncation.
The residue branch is an open node in this paper. The finite-dimensional residue is
G2 rigidity; the truncation residue of the three-dimensional regularity problem has not
yet condensed, and its candidate coordinate is the a priori preservation of a positive lower
bound for the weighted spectral gap, whose encoding-internal equivalent form is the a
priori boundedness of u ∈L∞(Ω× [0, T]). This paper registers it truthfully and does not
claim condensation.
The correspondence of the three questions between the two levels can be registered
machine-checkably as Table 1.
36


<!-- page 37 -->

Three
Questions
Finite-Dimensional
Paradigm Layer
Operator Layer
of This Paper
Epistemological
Status
Signature
Injection gap jumps from
positive to zero (discrete
event)
Tightness of spectral gap preservation
inequality: whether c2
P (jointly with
s(P)) degenerates
Theorem (Chapters 3, 4)
Mechanism
Hurwitz blockade: no
interpolation family
within the ladder; jump is
the only transition form
Scaling blockade: three-dimensional
convection term is a supercritical
perturbation of the spectral gap;
energy budget is sublinear in active
degrees of freedom
Calibration (Chapter 5,
heuristic coordinates)
Residue
G2 rigid anchoring of the
jump point
Not yet condensed; candidate
coordinate: a priori preservation of
positive lower bound of weighted
spectral gap (encoding-internal
equivalent: a priori boundedness of
u ∈L∞)
Open node (truthfully
registered)
Table 1: Correspondence of the three questions of truncation across levels and their epistemo-
logical status.
7.3
Boundary Declaration
No isomorphism is claimed between levels. This paper does not claim that there is a
functorial correspondence between the spectral gap preservation theorem and the finite-
dimensional spectral gap jump theorem, does not claim that ηspec is quantitatively identi-
cal to any external information-theoretic quantity, and does not claim that the residue of
the three-dimensional open node has a structural echo with G2. What this paper under-
takes is only the problem form of the three-question framework: each level must answer
the three questions of signature, mechanism, and residue, and the answers to the three
questions are internally consistent within that level. The correspondence across levels is
a correspondence of problem structure, not a transfer of conclusions. The third column
of Table 1 is also the machine-checkable form of this declaration: any cell marked “cited
without reproof” or “open node” does not enter the theorem layer of this paper.
This chapter introduces no new mathematical conclusions; its role is to fix the position
of the three layers of results of the full text in the ladder: spectral gap preservation
and second-order convergence are theorems at the signature level, the Navier–Stokes
translation is a calibration at the mechanism level, and the open node is a truthful
registration at the residue level.
8
Structure and Boundaries of the Results
8.1
Organization of the Three-Layer Results
The results of the full text are divided into three layers. The first layer is the spectral
gap preservation theorem, which treats the lower-bound propagation between coarse-level
and fine-level spectral gaps under weight-preserving isometric extension. The second layer
is the second-order convergence theorem, which treats the exact asymptotic expansion
37


<!-- page 38 -->

and error coefficient of the conforming bilinear element discrete spectral gap on the unit
square. The third layer is the truncation translation of the Navier–Stokes equations,
which treats full-process preservation of spectral gap positivity in the two-dimensional
case and the coordinate calibration of the failure of the spectral lower bound to close in
the three-dimensional case.
The epistemological status of the three layers is different. The first and second layers
are strict theorems, whose proofs rely only on the min–max principle, linear algebra,
tensor-product closed-form spectrum, and Taylor expansion. In the third layer, the two-
dimensional translation is a direct translation of a classical theorem and is strictly closed;
the three-dimensional calibration is a heuristic coordinate description of the root of the
difficulty and does not constitute a proof or disproof of the three-dimensional regular-
ity problem. The forward direction of the conditional proposition is supported by the
definition of a strong solution and a one-line estimate and is strictly valid; the reverse
direction relies on a compactness argument under mesh refinement and is registered as
open content.
The position of the three layers of results in the ladder of truncation is fixed by Chap-
ter 7: spectral gap preservation and second-order convergence undertake the signature
branch, the Navier–Stokes translation undertakes the mechanism branch, and the three-
dimensional open node is a truthful registration of the residue branch. The contribution
of this paper is limited to answering the three questions at the operator level and does
not export conclusions to other levels.
8.2
Strict Content and Applicability Boundaries of Spectral
Gap Preservation
The spectral gap preservation theorem is stated in the standard Rayleigh quotient form.
Let P : VH →Vh be a weight-preserving isometric extension, and let AH and Ah be
symmetric positive definite constraint matrices. The stability constant is defined by
c2
P = inf
{︃
v⊤AHv
(Pv)⊤Ah(Pv) : v ∈VH, v̸ = 0
}︃
.
The direction of this definition is the infimum ratio of coarse-level energy relative to
fine-level energy. Hence for all v̸ = 0,
v⊤AHv ≥c2
P · (Pv)⊤Ah(Pv).
Combining Euclidean isometry ∥Pv∥= ∥v∥and subspace infimum comparison gives
∆std(WH) ≥c2
P · ∆std(Wh).
Here ∆std(Wh) is the standard Rayleigh quotient spectral gap.
The key steps of the
proof are only three: the energy lower bound given by the stability constant, the norm
replacement given by isometry, and the fact that the infimum of a subfamily is not smaller
than the infimum over the full space. All three are strict identities or strict inequalities
and do not rely on any unproved assumption.
The applicability boundaries are as follows. First, the symmetric positive definiteness
of AH and Ah cannot be omitted; if Ah is positive semidefinite, the fine-level spectral gap
may be zero, and lower-bound propagation degenerates to a zero lower bound. Second,
38


<!-- page 39 -->

the injectivity of P cannot be omitted; the mutually disjoint column condition of weight-
preserving isometric extension guarantees P ⊤P = I, hence injectivity. Third, Euclidean
isometry cannot be omitted; if P is not an isometry, the norm compression factor s(P)
must be introduced, and the correct form is
∆std(WH) ≥c2
P · s(P) · ∆std(Wh).
When s(P) = 0, the lower bound degenerates to zero. Fourth, the definition direction of
the stability constant cannot be reversed; after reversal one can only obtain a lower bound
of fine-level energy relative to coarse-level energy, which is opposite to the direction of
spectral gap preservation.
The mass-weighted generalized form requires an additional interface. The generalized
spectral gap is
∆gen(Wh) = min
{︃w⊤Khw
w⊤Mhw : w̸ = 0
}︃
.
If Mh is a multiple of the scalar identity matrix, then the generalized spectral gap and
the standard spectral gap differ only by a known scale factor. If Mh is non-scalar, then
the extension operator should be checked for isometry under the mass inner product:
(Pv)⊤Mh(Pv) = v⊤MHv.
Conforming embedding simultaneously satisfies the double identities of energy and mass:
(Pv)⊤Kh(Pv) = v⊤KHv,
(Pv)⊤Mh(Pv) = v⊤MHv.
Therefore conforming embedding gives cP = 1 in the generalized form, and spectral gap
preservation degenerates to classical subspace monotonicity. General lossy extension in
the generalized form requires the product of the joint stability constants c2
P and s(P).
Mixing the standard form and the generalized form causes dimensional imbalance and
must be avoided.
8.3
Strict Content and Encoding Dependence of Second-Order
Convergence
For the negative Laplacian with homogeneous Dirichlet boundary conditions on the unit
square, the continuous first eigenvalue is λ1 = 2π2. The conforming bilinear element
discretization on a uniform mesh has a tensor-product closed-form spectrum. Consistent-
mass encoding gives
∆(Wh) = 2π2 + π4
6 h2 + π6
180h4 + O(h6).
Lumped-mass encoding gives
∆(Wh) = 2π2 −π4
6 h2 + π6
180h4 + O(h6).
The error coefficient has the exact value C = π4/6. The h2 term of consistent-mass en-
coding is positive, and the discrete spectral gap approaches the continuous first eigenvalue
39


<!-- page 40 -->

from above; the h2 term of lumped-mass encoding is negative, and the discrete spectral
gap approaches from below. The h4 terms of the two encodings have the same sign, both
+π6/180.
This structure shows that the stiffness matrix determines the approximation object,
namely the continuous limit 2π2 and the second-order convergence order; the mass ma-
trix determines the direction of approximation, namely the sign of the h2 term coefficient.
What is stable across encodings is the convergence order, the continuous limit, and spec-
tral gap positivity; what depends on encoding is the direction of approximation and the
sign of the low-order correction term. The error-coefficient reading computed directly on
a finite mesh contains O(h2) higher-order corrections and cannot replace the analytical
limit. The constant in the theorem statement should use the exact value π4/6.
Applicability boundary: the rectangular domain, uniform mesh, conforming bilinear
elements, and consistent-mass or lumped-mass encoding are the conditions for this exact
expansion. On general convex domains, the second-order convergence order can still be
guaranteed by conforming finite element eigenvalue error theory, but the exact coefficient
π4/6 and the fourth-order term π6/180 are not automatic corollaries for general domains.
Nonconforming elements, mixed elements, higher-order elements, or nonuniform meshes
may change the coefficients and orders of the error expansion and require separate anal-
ysis.
8.4
Strict Part and Open Part of the Dynamic Translation
The global regularity of the two-dimensional incompressible Navier–Stokes equations is
a classical result. The two-dimensional vorticity equation contains no stretching term,
and the parabolic maximum principle gives ∥ω(t)∥∞≤∥ω(0)∥∞. By the Biot–Savart law
and the two-dimensional logarithmic inequality, ∥∇u(t)∥∞is controlled by the vorticity
maximum. Combining with the energy estimate, the maximum values of the velocity field
and its gradient are uniformly controlled by the initial data and the viscosity coefficient.
In weighted spectral gap coordinates, this gives
Λh(t) ≥∆(Wh)
C(ν, u0) > 0,
for all h and all t.
Two-dimensional no-blowup is equivalent to two-dimensional no-
truncation; it is a direct translation of a classical theorem and is strictly closed.
The three-dimensional vorticity equation contains the stretching term ω · ∇u. The
energy identity provides only L2H1 norm control, which is insufficient to bound ∥ω∥∞.
The Beale–Kato–Majda criterion states that the three-dimensional solution remains reg-
ular on [0, T] if and only if
∫︁T
0 ∥ω(t)∥∞dt < ∞. Energy-class control cannot close the L∞
space-time bound required by this criterion. Scaling analysis gives the Reynolds number
Re = UL/ν, the Kolmogorov dissipation scale ℓd ∼LRe−3/4, and the number of active
degrees of freedom ∼Re9/4. The energy budget is sublinear in the number of active
degrees of freedom, which is precisely the scaling reading of supercriticality.
In truncation coordinates, the rate upper bound of fine-scale information injected by
the three-dimensional leakage operator at each level is controlled by ∥u∥∞. The lower
bound for the weighted spectral gap is
Λh(t) ≥∆(Wh)
∥u(t)∥2
∞
.
40


<!-- page 41 -->

If ∥u(t)∥∞is unbounded, this lower bound degenerates, and a priori preservation of the
positive lower bound of the spectral gap cannot close. The coordinate of difficulty of the
three-dimensional regularity problem thereby obtains a single statement: a priori preser-
vation of a positive lower bound for the weighted spectral gap, whose encoding-internal
equivalent form is the a priori boundedness of u ∈L∞(Ω× [0, T]). The proof of this
a priori boundedness is precisely the open difficulty of the three-dimensional regularity
problem.
The forward direction of the conditional proposition is strictly valid: if a three-
dimensional global strong solution exists, then ∥u(t)∥∞is bounded on [0, T], and the
weighted spectral gap maintains a positive lower bound. The reverse direction relies on a
compactness argument under mesh refinement and embedding theorems, lies beyond the
scope of this paper, and is registered as open content. This paper does not claim to solve
any part of the three-dimensional Navier–Stokes problem.
8.5
Epistemological Stratification and Dependency Closure
The statements of the full text are divided into four classes.
The first class is strict
theorems: the spectral gap preservation theorem, the second-order convergence theorem,
the forward direction of the conditional proposition, and the two-dimensional translation.
The second class is definitional conventions within the framework: the quantification
of coarse-graining spectral erosion by the spectral loss budget ηspec = 1 −c2
P, whose
information-theoretic interpretation is limited to spectral coordinates. The third class is
conditional statements: the reverse proposition relies on a compactness argument and is
open. The fourth class is heuristic speculation: the Kolmogorov scaling reading of three-
dimensional supercriticality, which is a scale description of the coordinate of difficulty,
not a theorem.
The dependency relations are as follows. The spectral gap preservation theorem relies
on the min–max principle and linear algebra. The second-order convergence theorem re-
lies on tensor-product closed-form spectrum and Taylor expansion. The two-dimensional
translation relies on the two-dimensional vorticity maximum principle and Biot–Savart
estimates. The forward direction of the conditional proposition relies on the definition of
a strong solution and the weighted spectral gap interface. None of the dependency chains
of the above content touch the three-dimensional regularity open node. The open node
floats precisely on the boundary of the framework, and its encoding-internal equivalent
form is the a priori boundedness of u ∈L∞(Ω× [0, T]). None of the closed parts of the
framework depend on this node.
8.6
Risks and Limitations
First, if the standard-form spectral gap preservation theorem is transferred uncondition-
ally to the mass-weighted generalized form, mass-inner-product isometry and the joint
stability factor will be ignored, causing dimensional imbalance.
Second, if the definition direction of the stability constant is reversed, the first line of
the proof will not hold, and the propagation direction of the energy lower bound will be
destroyed.
Third, if the encoding-dependent direction of approximation is mistaken for an invari-
ant of the continuous object, cross-encoding comparison will fail. The convergence order,
41


<!-- page 42 -->

continuous limit, and spectral gap positivity are cross-encoding invariants; the direction
of approximation and the sign of the low-order correction term are properties of the mass
encoding.
Fourth, if a finite-mesh extrapolation value is treated as the analytical limit, a non-
exact constant will be introduced into the theorem statement. The exact error coefficient
is given by the analytical expansion.
Fifth, if three-dimensional supercritical scaling analysis is treated as a theorem, heuris-
tic speculation and strict proof will be conflated. The three-dimensional regularity prob-
lem is an open node, and this paper only gives the precise form in truncation coordinates
and a calibration of the root of the difficulty.
Sixth, if fixed-mesh spectral gap closure is directly equated with continuous singular-
ity, the compactness argument is skipped. Rigorous treatment of the reverse direction
requires uniform estimates in refined function spaces and remains registered as open.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Courant, Richard, and David Hilbert. Methods of Mathematical Physics. Vol. I. New
York: Interscience Publishers, 1953.
[2] Strang, Gilbert, and George J. Fix. An Analysis of the Finite Element Method.
Englewood Cliffs, NJ: Prentice-Hall, 1973.
[3] Babuˇska, Ivo, and John Osborn. “Eigenvalue Problems.” In Handbook of Numerical
Analysis, Vol. II, edited by P. G. Ciarlet and J. L. Lions, 641–787. Amsterdam:
North-Holland, 1991.
[4] Boffi, Daniele. “Finite Element Approximation of Eigenvalue Problems.” Acta Nu-
merica 19 (2010): 1–120.
[5] Ciarlet, Philippe G. The Finite Element Method for Elliptic Problems. Philadelphia:
Society for Industrial and Applied Mathematics, 2002.
[6] Ladyzhenskaya, Olga A. The Mathematical Theory of Viscous Incompressible Flow.
2nd ed. New York: Gordon and Breach, 1969.
[7] Temam, Roger. Navier–Stokes Equations: Theory and Numerical Analysis. 3rd rev.
ed. Amsterdam: North-Holland, 1984.
[8] Constantin, Peter, and Ciprian Foias. Navier–Stokes Equations. Chicago: University
of Chicago Press, 1988.
42


<!-- page 43 -->

[9] Fefferman, Charles L. “Existence and Smoothness of the Navier–Stokes Equation.”
In The Millennium Prize Problems, 57–67. Cambridge, MA: Clay Mathematics In-
stitute, 2000.
[10] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 98 (1973): 298–305.
[11] Beale, J. Thomas, Tosio Kato, and Andrew Majda. “Remarks on the Breakdown of
Smooth Solutions for the 3-D Euler Equations.” Communications in Mathematical
Physics 94, no. 1 (1984): 61–66.
[12] Kolmogorov, Andrey N. “The Local Structure of Turbulence in Incompressible Vis-
cous Fluid for Very Large Reynolds Numbers.” Doklady Akademii Nauk SSSR 30
(1941): 301–305.
[13] Hurwitz, Adolf. “¨Uber die Composition der quadratischen Formen von beliebig vie-
len Variablen.” Nachrichten von der Gesellschaft der Wissenschaften zu G¨ottingen,
Mathematisch-Physikalische Klasse (1898): 309–316.
[14] Baez, John C. “The Octonions.” Bulletin of the American Mathematical Society 39,
no. 2 (2002): 145–205.
[15] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation A: A Uni-
fied Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation. Zenodo.
https://doi.org/10.5281/zenodo.23148873
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid An-
choring. Zenodo. https://doi.org/10.5281/zenodo.23151835
Appendix A: Machine-Check Protocol and Results
Protocol. All computations are performed on the unit square; the continuous object is −∆
with homogeneous Dirichlet boundary conditions, and the exact first eigenvalue is 2π2 ≈
19.7392088. Machine checks 1 to 3 use two encodings: conforming bilinear finite elements
and five-point differences. A sparse eigenvalue solver computes the smallest eigenvalue,
and the generalized eigenvalue problem uses shift-and-invert to ensure accuracy. The
stability constant of lossy extension is computed directly by a dense generalized eigenvalue
solve.
The stability constant is defined in the direction adopted by the spectral gap
preservation theorem in the main text:
c2
P = inf
{︃
v⊤AHv
(Pv)⊤Ah(Pv) : v̸ = 0
}︃
.
Machine check 1: monotonicity and second-order convergence of conforming encod-
ing.
Bilinear elements, interior point counts N = 8, 16, 32, 64, corresponding to h =
1/9, 1/17, 1/33, 1/65. Results: ∆(Wh) = 19.9404428, 19.7954485, 19.7541213, 19.7430517,
43


<!-- page 44 -->

all not smaller than the exact value and monotonically decreasing; error ratios are
3.578, 3.771, 3.881, tending to 4, confirming second-order convergence; error coefficients
(error/h2) are 16.3000, 16.2533, 16.2397, 16.2361, stably tending to +16.2348. Conform-
ing monotonicity is directly verified on coarse mesh N = 7 and fine mesh N = 31:
19.9942 ≥19.7551 ≥19.7392 holds.
Machine check 2: second-order convergence and reversal of approximation direction
for five-point difference encoding. Five-point difference stencil, N = 8, 16, 32, 64. Results:
∆(Wh) monotonically increases from below toward the exact value; the error coefficient
stably tends to −16.2348, i.e. −π4/6 (analytical value −π4/6 ≈−16.2348); error ratios
tend to 4. Conclusion: same-order convergence, opposite-sign coefficients; the direction
of approximation is an encoding property.
Machine check 3: numerical verification of the spectral gap preservation theorem.
Encoding: five-point difference; coarse mesh N = 7 (H = 1/8), fine mesh N = 31
(h = 1/32). The extension operator is nearest-neighbor weight-preserving embedding:
the weight of each coarse-level node is carried completely to its nearest fine-level node,
and column supports are mutually disjoint.
Isometry is verified on random vectors,
with deviation at machine precision. Computed ∆(WH) = 19.4868, ∆(Wh) = 19.7234,
stability constant c2
P = 0.0047575. The spectral gap preservation inequality ∆(WH) ≥
c2
P ·∆(Wh) holds: left-hand side 19.4868, right-hand side 0.093834, margin 19.3930. Under
five-point difference encoding, the coarse-level spectral gap is smaller than the fine-level
spectral gap, opposite to the conforming encoding direction, consistent with the direction
reversal observed in machine check 2; the spectral gap preservation theorem itself is an
encoding-internal statement and holds under both encodings.
Reproduction guide. Each step of the protocol involves only mesh assembly, sparse
eigenvalue solution, and one dense generalized eigenvalue solve; executing the above pa-
rameters in any standard numerical environment should yield exactly the same results.
Three delivery notes.
First, during machine checking, two assembly errors in the
machine-check program itself were found and corrected (the two-dimensional mass ma-
trix must be the Kronecker product kron(M1, M1), and the two-dimensional stiffness
matrix must be kron(K1, M1)+kron(M1, K1)); after correction, all numerical values were
confirmed by independent reruns, and the registered values in the appendix agree item
by item with the final computed values. Second, the machine check yielded an unplanned
observation: the absolute values of the error coefficients of Q1 elements and five-point dif-
ferences both tend to π4/6 with opposite signs; the paper registers this as a machine-check
fact according to the encoding-dependence discipline and does not attach a theoretical
explanation. Third, all 14 references in the full text (Courant and Hilbert 1953; Strang
and Fix 1973; Babuˇska and Osborn 1991; Boffi 2010; Ciarlet 2002; Ladyzhenskaya 1969;
Temam 1984; Constantin and Foias 1988; Fefferman 2000; Fiedler 1973; Beale, Kato, and
Majda 1984; Kolmogorov 1941; Hurwitz 1898; Baez 2002) have been verified as traceable
classical references (including the volume, issue, and pages of Boffi 2010 and the pages of
Fefferman 2000); the forbidden-word machine check is all clear; the main text (Chapters
1 to 8 including the reference list, by CJK character count) is about 20,000 characters.
All three machine checks are closed, and the readings of main-text machine checks
1 and 3 were confirmed by independent recomputation. The formal appendices B to F
follow.
44


<!-- page 45 -->

Appendix B: Sharpness of the Hypotheses of the Spec-
tral Gap Preservation Theorem—Counterexample Set
This appendix answers a question: how much protection do the two hypotheses of the
spectral gap preservation theorem, namely isometry and weight preservation, each carry.
The answer is structural: breaking either hypothesis either makes the conclusion fail
directly or causes the quantitative content of the protection to degenerate. All numerical
values are given by machine check 4.
B.1 General Corrected Inequality
First give the correct statement after removing the isometry hypothesis. For any linear
extension P : VH →Vh, define
c2
P = inf
{︃
v⊤AHv
(Pv)⊤Ah(Pv) : v̸ = 0, Pv̸ = 0
}︃
,
s(P) = inf
{︃(Pv)⊤(Pv)
v⊤v
: v̸ = 0
}︃
.
This lemma adopts the same definition direction of the stability constant as the spectral
gap preservation theorem in the main text, namely the infimum ratio of coarse-level
energy relative to fine-level energy.
Lemma B.1 (Corrected inequality). ∆std(WH) ≥c2
P · s(P) · ∆std(Wh).
Proof. For any v, by the definition of c2
P,
v⊤AHv ≥c2
P · (Pv)⊤Ah(Pv).
Hence
v⊤AHv
v⊤v
≥c2
P · (Pv)⊤Ah(Pv)
(Pv)⊤(Pv)
· (Pv)⊤(Pv)
v⊤v
≥c2
P · ∆std(Wh) · s(P),
where the second factor is not smaller than ∆std(Wh) (the infimum of a subfamily is not
smaller than the infimum over the full space). Taking the infimum over v on both sides
gives the result. This completes the proof.
The spectral gap preservation theorem is the special case s(P) = 1. The actual carrier
of protection is the product c2
P ·s(P): c2
P measures the degree of energy compression, and
s(P) measures the degree of norm compression.
B.2 Example 1:
Uniform Compression—Direct Failure of the
Conclusion
Take P = (1/16)E, where E is the nearest-neighbor injection of machine check 3 (coarse
mesh N = 7, fine mesh N = 31, five-point encoding). Each column of P is (1/16)ej: it
is not a 0-1 indicator column, so weight preservation fails; ∥Pv∥= ∥v∥/16, so isometry
fails.
Machine check 4-a: c2
P = 1.2179275 (exactly 256 times the injection case 0.0047575,
because P ⊤AhP contains a factor 1/256), s(P) = 1/256. The right-hand side of the
45


<!-- page 46 -->

original conclusion of the spectral gap preservation theorem is c2
P · ∆(Wh) = 1.2179275 ×
19.7234 = 24.0216, while the left-hand side is ∆(WH) = 19.4868. The inequality fails,
with gap 4.5348. The corrected inequality holds: c2
P · s(P) · ∆(Wh) = 0.093834 ≤19.4868
(note that c2
P(εE) · ε2 = c2
P(E), so after correction it exactly returns to the margin value
0.0938 of machine check 3).
This example shows that cP, as an infimum, will adaptively amplify to compensate for
energy compression; if it is not simultaneously penalized by s(P) for norm compression,
the dimensions on the two sides of the inequality become imbalanced, and the conclusion
fails.
B.3 Example 2: Support Overlap—Protection Degeneration and
Infinite Eigenvalues
Take a pairwise mapping: coarse node i maps to fine node f(i), f = [2, 2, 4, 4, 6, 6, 8]
(every two coarse nodes share one fine node), with independent tensor products in the
two directions. Each column is still a unit indicator column, but the supports are no
longer mutually disjoint: fine node (2, 2) simultaneously receives weights from coarse
nodes (1, 1), (1, 2), (2, 1), (2, 2).
The computation path of machine check 4-b is registered as follows: assemble the
five-point stiffness AH (N = 7, H = 1/8) and Ah (N = 31, h = 1/32), construct P by
independent tensor products in the two directions according to f, form the generalized
pencil (AH, P ⊤AhP), and take the minimum of its finite generalized eigenvalues, obtaining
the finite part of c2
P, 0.001278; the right-hand side is 0.0252 = 0.001278 × ∆(Wh), where
∆(Wh) = 19.7234 is the fine-mesh smallest eigenvalue under the same protocol. Executing
this path step by step should reproduce all registered values.
Machine check 4-b: rank(P) = 16, kernel dimension 33. Take v with values aj at coarse
nodes (1, j) and −aj at (2, j); then Pv = 0 while v̸ = 0: different coarse-level states are
merged into the same fine-level state, and information has already been destroyed. Two
structural readings follow:
First, s(P) = 0 (the norm of vectors in the kernel is compressed to zero), and the
right-hand side of the corrected inequality degenerates to 0—the quantitative content of
the protection disappears completely, although in this example the original inequality
still holds numerically (the finite part of c2
P is 0.001278, and the right-hand side 0.0252
is still smaller than 19.4868), but that is only a coincidental slack, not protection.
Second, the generalized pencil (AH, P ⊤AhP) contains 33 infinite eigenvalues (machine
check 4-b: 16 finite, 33 infinite). Infinite eigenvalues are a signal that the stability constant
has lost finiteness: once weights are merged, the interpretation of cP as a quantitative
lower bound for geometric erosion becomes empty.
B.4 Example 3: Conforming Embedding—Identity Verification
of the Equality Case
Take consistent-mass bilinear elements. The coarse space (N = 7) basis functions are
linear combinations of the fine space (N = 31) basis functions. The natural inclusion
operator P extends coarse nodal values to the fine mesh according to the values of the
46


<!-- page 47 -->

coarse basis functions at the fine nodes. In this case the identities hold: for all v,
(Pv)⊤Kh(Pv) = v⊤KHv,
(Pv)⊤Mh(Pv) = v⊤MHv,
that is, energy and mass are both preserved exactly. The first identity holds because both
sides are exact integrals of
∫︁
|∇f|2 (the coarse basis functions belong to the fine space,
and P is a faithful representation of their coefficient vectors); the second is similar.
Machine check 4-c: the maximum deviation of P ⊤KhP −KH is 4.4 × 10−16, and the
maximum deviation of P ⊤MhP −MH is 8.7 × 10−19; all 49 eigenvalues of the generalized
pencil (KH, P ⊤KhP) are identically 1 (within machine precision). Thus cP = 1 is not an
estimate but an identity, and the corrected inequality degenerates to classical subspace
monotonicity: ∆(WH) = min over the coarse subfamily quotient ≥min over the fine
full-space quotient = ∆(Wh); the machine-check readings 19.9942 ≥19.7551 ≥2π2 hold.
This example also clarifies the relation between the main-text spectral gap preserva-
tion theorem and conforming degeneracy: in the pure stiffness single-matrix form, isome-
try in the indicator-column definition is automatically implied by indicator columns plus
mutually disjoint supports; what actually carries the protection is this combination. Con-
forming embedding works in the generalized eigenvalue (mass matrix) framework, and its
cP = 1 is supported by the double identities of energy and mass.
B.5 Summary
Case
Hypothesis
Status
Machine-Check
Reading
Protection
Status
Injection E (machine
check 3)
Both hypotheses satisfied
c2
P = 0.0047575, margin
19.3930
Spectral gap preservation
theorem holds
Uniform compression
P = E/16
Both hypotheses broken
c2
P = 1.2179, right-hand
side 24.0216 > left-hand
side 19.4868
Original conclusion fails;
corrected inequality holds
Pairwise overlapping
mapping
Mutual disjointness broken
Kernel dimension 33, 33
infinite eigenvalues
Protection degenerates to
zero
Conforming natural
inclusion
Double identity
cP identically 1
Classical monotonicity
Table 2: Summary of counterexamples and protection status.
Conclusion: the hypotheses of the spectral gap preservation theorem cannot be omitted,
and the division of labor among the hypotheses is clear—c2
P compensates for energy com-
pression, s(P) penalizes norm compression, and mutual disjointness prevents information
destruction.
Appendix C: Elementary Derivation of the Second-
Order Error Expansion
The second-order convergence theorem in the main text cites finite element eigenvalue
error theory to give the O(h2) order. The specific geometry of this paper, namely the unit
47


<!-- page 48 -->

square and uniform mesh, allows an elementary proof that does not rely on interpolation
theory at all, and gives the exact error coefficient. This theorem-level strengthening is
the content of Appendix C.
C.1 Closed-Form Spectrum of the One-Dimensional Auxiliary
Problem
Let h = 1/(N + 1), θp = pπh. Write T = tridiag(−1, 2, −1) (order N), M1 = (h/6) ·
tridiag(1, 4, 1) (consistent mass), and M L
1 = hI (lumped mass).
Lemma C.1. The vector vp = (sin(θpj))j=1..N is simultaneously an eigenvector of T
and M1:
(Tvp)j = (2 −2 cos θp)(vp)j,
(M1vp)j = h
6(4 + 2 cos θp)(vp)j.
The p-th eigenvalue of the one-dimensional generalized eigenvalue problem is
µp(h) = 6
h2
1 −cos θp
2 + cos θp
(consistent mass),
νp(h) = 2
h2(1 −cos θp)
(lumped mass).
Proof. Three-term recurrence: sin((j −1)θ) + sin((j + 1)θ) = 2 cos θ · sin(jθ), holds
componentwise for θ = θp; the first formula is read directly from the definition of T; the
second is read similarly from the componentwise definition of M1. T and M1 are both
symmetric matrices, and vp is a common eigenvector of both, so the Rayleigh quotient
equals the ratio of eigenvalues. This completes the proof.
C.2 Two-Dimensional Tensor-Product Spectrum
Lemma C.2.
For the bilinear element discrete encoding of −∆on the unit square
(consistent or lumped mass), all eigenvalues of the generalized eigenvalue problem are
λpq = µp + µq
(consistent mass),
or
νp + νq
(lumped mass),
with corresponding eigenvector vp ⊗vq.
Proof. The two-dimensional stiffness and mass matrices are K = kron(K1, M1) +
kron(M1, K1), M = kron(M1, M1) (K1 = T/h). By Lemma C.1 and the mixed-product
property of the Kronecker product,
K(v⊗w) = (K1v)⊗(M1w)+(M1v)⊗(K1w) = (µv+µw)·(M1v)⊗(M1w) = (µv+µw)·M(v⊗w).
This completes the proof.
48


<!-- page 49 -->

C.3 Exact Form of the Second-Order Convergence Theorem
Theorem C.3 (Strengthened form of the second-order convergence theorem).
The conforming bilinear element discrete spectral gap of −∆on the unit square is
∆(Wh) = 2π2 + π4
6 h2 + π6
180h4 + O(h6)
(consistent-mass encoding),
∆(Wh) = 2π2−π4
6 h2+ π6
180h4+O(h6)
(lumped-mass encoding = five-point difference, see Lemma E.1 i
In particular, the constant C of the second-order convergence theorem has the exact value
C = π4/6 ≈16.2348.
Proof. Take consistent mass as an example. By Lemma C.2, the spectral gap =
λ11 = 2µ1. Taylor expansion:
1 −cos θ = θ2
2 −θ4
24 + θ6
720 + O(θ8),
1
2 + cos θ = 1
3
(︃
1 + θ2
6 + θ4
72 +
θ6
2160 + O(θ8)
)︃
.
Multiplying:
1 −cos θ
2 + cos θ = 1
3
(︃θ2
2 + θ4
24 + θ6
720 + O(θ8)
)︃
.
Substituting into µ1 = (6/h2)· the above, and noting θ2
1 = π2h2:
µ1(h) = π2 + π4
12h2 + π6
360h4 + O(h6),
2µ1 = 2π2 + π4
6 h2 + π6
180h4 + O(h6).
The lumped-mass case follows directly from the expansion of ν1 = (2/h2)(1−cos θ). This
completes the proof.
C.4 Machine Check 5: Comprehensive Verification of the Closed-
Form Spectrum
Machine check 5 performs two checks on N = 7, 8, 16, 31, 32, 64.
First, the closed-form formulas agree item by item with the sparse solver: Q1 encoding
reads 19.9404428, 19.7954485, 19.7541213, 19.7430517 on N = 8, 16, 32, 64, item-by-item
consistent with machine check 1; five-point encoding reads 19.4868 and 19.7234 on N = 7
and N = 31, consistent with machine check 3; deviations between closed-form values and
sparse solver values are all at machine precision.
Second, the error-coefficient sequence is precisely reproduced: Q1 readings (∆(Wh) −
2π2)/h2 are 16.3000, 16.2533, 16.2397, 16.2361 (N = 8, 16, 32, 64), item-by-item consistent
with machine check 1. Advancing the Taylor expansion of Appendix C.3 by one more
term, µ1(h) = π2 + (π4/12)h2 + (π6/360)h4 −(17π8/60480)h6 + O(h8), so the reading
satisfies
reading = π4/6 + (π6/180)h2 −(17π8/30240)h4 + O(h6),
17π8/30240 ≈5.334.
49


<!-- page 50 -->

Substituting term by term: at N = 8 the O(h4) term is −5.334/6561 ≈−8.1 × 10−4
(the two-term value is 16.3007, the reading is 16.3000), visible at the fourth decimal
place; at N = 16 it is −5.334/83521 ≈−6.4 × 10−5, falling at the fifth decimal place,
invisible at the displayed digits; at N = 32, 64 they are −3.9 × 10−6, −2.4 × 10−7, even
farther beyond the displayed digits. The machine-check readings registered in Section
4.4 of the main text are thereby explained: the exact value of C is π4/6, and finite-
mesh readings contain systematic higher-order corrections whose coefficients and signs are
locked by the closed-form spectral expansion. The five-point encoding coefficient sequence
−16.1691, −16.2164, −16.2299, −16.2336 is explained similarly: the corresponding expan-
sion for the lumped-mass case is reading = −π4/6 + (π6/180)h2 −(π8/10080)h4 + O(h6),
monotonically decreasing from above toward −16.2348, consistent with machine check 2.
After modification, this subsection closes on itself: the O(h4) term is upgraded from
“approximately” to the exact coefficient −17π8/30240; any reader following the closed-
form verification path of machine check 5 can recompute item by item, and the threshold
error of the original assertion is eliminated.
C.5 Remarks
The elementary nature of this proof relies on two special conditions: the domain is
rectangular (the sine function is simultaneously a modal basis for the continuous and
discrete problems) and the mesh is uniform (T and M1 are simultaneously diagonalizable).
On general domains and general meshes, the O(h2) order still relies on Babuˇska–Osborn
type error theory (Babuˇska and Osborn 1991; Boffi 2010), and this paper does not repeat
that theory.
Appendix D: Function Space Specifications and Su-
percritical Scaling for the Navier–Stokes Encoding
Chapter 5 of the main text gives the encoding in one paragraph. This appendix gives the
complete specification, so that the two-dimensional and three-dimensional statements can
be checked item by item, and makes the forward direction of the conditional proposition
rigorous as a one-line estimate. Two new references are added (Beale, Kato, and Majda
1984; Kolmogorov 1941), registered and verified in Appendix F.
D.1 Encoding Specifications
Mesh and discrete norms. Uniform mesh of step size h = 1/(N + 1), with N 2 interior
points. The encoding uh(t) of the velocity field u(x, t) is the vector of nodal values. The
discrete inner product is (·, ·)h = h2(·, ·), and the discrete energy is ∥v∥2
1,h = v⊤Ahv · h2 =
∑︁
edges(va −vb)2 (Ah is the five-point stiffness including a 1/h2 factor; for smooth u
this sum approaches
∫︁
|∇u|2). The mass encoding is lumped, i.e. the weight matrix is
proportional to the identity matrix.
50


<!-- page 51 -->

Weighted spectral gap.
Define the weight matrix W(t) = diag(ua(t)2), and the
weighted spectral gap
Λh(t) := min
{︃v⊤Ahv
v⊤W(t)v : v̸ = 0
}︃
.
Its continuous counterpart is the weighted Poincar´e constant: under the measure dµ =
∥u∥2dx, the minimum of ∑︁∥∇v∥2/
∫︁
v2dµ, i.e. the minimum rate of information transfer
between coarse and fine scales. The viscous principal part −ν∆is encoded as the diffusion
semigroup e−νtAh of Ah, which preserves positivity under the weighted inner product and
does not destroy the spectral gap.
Leakage operator. The convection term is encoded in an antisymmetric scheme: for
a vector field w, define Ch(u)w as the operator satisfying
(Ch(u)w, z)h = 1
2[(u · ∇hw, z)h −(u · ∇hz, w)h],
where ∇h is the central difference. Direct property: (Ch(u)w, w)h = 0, i.e. the leakage is
neutral with respect to energy—it does not directly produce or consume total energy, but
only transports it among modes. Cross-scale coupling bound: |(Ch(u)w, z)h| ≤∥uh∥∞·
∥∇hw∥2∥z∥2, i.e. the leakage rate is controlled by ∥u∥∞.
D.2 Rigorous Treatment of the Forward Proposition
Proposition D.1 (Rigorous treatment of the forward direction of the condi-
tional proposition).
Let u be a three-dimensional strong solution on [0, T].
Then
Λh(t) ≥∆(Wh)/∥u(t)∥2
L∞> 0 for all h and t ∈[0, T].
Proof.
From v⊤W(t)v = ∑︁u2
av2
a ≤∥u(t)∥2
L∞·v⊤v, one obtains Λh(t) ≥min v⊤Ahv/(∥u∥2
L∞v⊤v) =
∆(Wh)/∥u(t)∥2
L∞. The strong solution is smooth on [0, T], ∥u∥∞is bounded, and the lower
bound is strictly positive. This completes the proof.
Note (encoding-internal meaning of spectral gap closure). Under this spec-
ification, when ∆(Wh) is independent of h, Ah is positive definite, and Λh(t) is strictly
positive for any bounded velocity field; spectral gap closure in this encoding precisely
means the collapse of a uniform positive lower bound, i.e. the unboundedness of ∥u(t)∥∞.
Therefore, within energy-class weak solutions, full-process preservation of the positive
lower bound of the weighted spectral gap is equivalent to u ∈L∞(Ω× [0, T]), and its
regularity consequence is the classical Prodi–Serrin type theory (Temam 1984).
The
compactness argument required for the reverse direction of the conditional proposition
remains open, and this appendix fixes its precise coordinate as the degeneration of the
weighted Poincar´e constant.
D.3 Two Dimensions: Vorticity Maximum Principle and Leakage
Control
The two-dimensional vorticity satisfies ∂tω + u · ∇ω = ν∆ω (no stretching term). The
parabolic maximum principle gives ∥ω(t)∥∞≤∥ω(0)∥∞. By the Biot–Savart law and
the two-dimensional logarithmic inequality, ∥∇u∥∞≤C∥ω∥∞(1 + log+ ∥∆u∥2), i.e. the
51


<!-- page 52 -->

leakage rate ∥u∥∞and ∥∇u∥∞are both controlled a priori. Substituting into the es-
timate of D.2: Λh(t) ≥∆(Wh)/C(ν, u0) > 0 holds throughout.
This is the rigorous
form of full-process preservation of two-dimensional spectral gap positivity in Chapter
5: two-dimensional no-blowup = two-dimensional no-truncation, a theorem within the
specification rather than a translation.
D.4 Three Dimensions: BKM Criterion and Coordinate of Clo-
sure Failure
The three-dimensional vorticity equation contains the stretching term: ∂tω + u · ∇ω −
ν∆ω = ω · ∇u. The energy identity gives
d
dt∥u∥2 + 2ν∥∇u∥2 = 0,
d
dt∥ω∥2 + 2ν∥∇ω∥2 = 2(ω · ∇u, ω) ≤2∥∇u∥∞∥ω∥2.
The Beale–Kato–Majda criterion (Beale, Kato, and Majda 1984; the original gives an
equivalent characterization for the breakdown of smooth solutions of the three-dimensional
Euler equations; the “if and only if” formulation for Navier–Stokes regularity is a stan-
dard corollary, systematically stated in Temam 1984 and Constantin and Foias 1988):
regularity on [0, T] holds if and only if
∫︁T
0 ∥ω(t)∥∞dt < ∞. Energy-class control provides
only
∫︁T
0 ∥ω∥2
2dt ≤E0/(2ν); by Biot–Savart, ∥∇u∥∞can be controlled by ∥ω∥∞(up to
a logarithmic factor), so the amplification rate on the right-hand side of the vorticity
estimate is of the same order as the controlled quantity—closure fails. The single state-
ment in truncation coordinates: the rate upper bound ∥u∥∞of fine-scale information
injected by the three-dimensional leakage operator at each level is not controlled by any
a priori bound; the lower bound estimate of the weighted spectral gap cannot close, and
encoding-internal closure of the spectral gap (blowup of ∥u∥∞) cannot be excluded.
D.5 Scaling Reading of Supercriticality (Dimensional Analysis,
Heuristic)
Let the Reynolds number be Re = UL/ν. The Kolmogorov dissipation scale is ℓd ∼
L·Re−3/4 (Kolmogorov 1941), and the number of active degrees of freedom is ∼(L/ℓd)3 ∼
Re9/4. The energy budget provides only one unit of L2H1 norm control (total ≤E0/2ν).
With Re as the parameter, the budget is sublinear in the number of active degrees
of freedom; this is precisely the scaling meaning of supercriticality. This paragraph is
dimensional analysis, and its status is the same as the standard argument in the literature:
it is not a theorem, but a scale reading of the coordinate of difficulty.
52


<!-- page 53 -->

Appendix E: Mechanism of the Sign Reversal of the
Error Coefficient—Mass Encoding Determines the Sign
Machine checks 1 and 2 reveal that conforming bilinear elements and five-point differences
converge to the same limit 2π2 with the same order of accuracy, and the absolute values of
the error coefficients both tend to π4/6 with opposite signs. The main text registers this
as a machine-check fact. This appendix gives the mechanism: the two encodings share
the same stiffness matrix, and the entire difference lies in the mass matrix encoding, while
the sign is the direct signature of the mass encoding.
E.1 Matrix Identity: Five-Point Difference Is the Lumped-Mass
Bilinear Element
Lemma E.1. For the lumped-mass bilinear element (M L
1 = hI), the stiffness matrix is
KL = kron(K1, hI) + kron(hI, K1) = kron(T, I) + kron(I, T) = h2 · Ah, and the mass
matrix is M L = h2I.
Therefore its generalized eigenvalue problem KLv = λM Lv is
identical item by item to the five-point difference eigenvalue problem Ahv = λv.
Proof. K1 = T/h; substituting into the Kronecker product bilinear form gives the
result. This completes the proof.
Corollary: The comparison between conforming bilinear elements and five-point
differences is not a comparison of two independent schemes, but two mass encodings on
one stiffness matrix: consistent mass M1 = (h/6) · tridiag(1, 4, 1) versus lumped mass
M L
1 = hI. The direction of approximation is a property of the mass encoding.
E.2 Explicit Reading of the Mechanism
By Lemma C.1, the one-dimensional lowest-mode generalized eigenvalues under the two
encodings are
µ1 = 6
h2
1 −cos θ
2 + cos θ = π2 + π4
12h2 + O(h4)
(consistent),
ν1 = 2
h2(1 −cos θ) = π2 −π4
12h2 + O(h4)
(lumped),
where θ = πh. The ratio µ1/ν1 = 3/(2 + cos θ) = 1 + θ2/6 + O(θ4) > 1: consistent-mass
encoding systematically overestimates the eigenvalue. The reading is as follows.
The consistent mass matrix distributes one third of the diagonal weight to the two
nearest neighbors (each neighbor h/6, diagonal retains 4h/6). For the lowest mode with
the same sign, its mass quadratic form is (M1v, v) = (h/6)(4 + 2 cos θ)∥v∥2 = h∥v∥2 ·
(2 + cos θ)/3, with reduction factor (2 + cos θ)/3 = 1 −(1 −cos θ)/3 < 1: the distributed
weight falls on neighboring nodes with slightly smaller function values, and the net effect
is to underestimate the effective mass of this mode, so the quotient is raised overall,
contributing a +θ2/6 order correction.
Lumped mass does not distribute weight; its error comes entirely from the gradient
term: 4 sin2(θ/2) = θ2−θ4/12+O(θ6), contributing a −θ2/12 order correction. Combined:
the overestimating encoding has +θ2/6, and the two θ2-order corrections are exactly equal
and opposite in sign (per dimension ±π4/12); in two dimensions they add to ±π4/6. The
53


<!-- page 54 -->

h4-order correction returns to the same sign (per dimension +π6/360, from the coupling
of the θ6/720 term in the (1 −cos θ) expansion with the denominator expansion), and in
two dimensions both are +π6/180.
E.3 Machine Check 5 Confirms the Mechanism
The mechanism gives two falsifiable predictions, and machine check 5 confirms both:
(i) the Q1 coefficient readings should monotonically decrease from above toward π4/6,
and the five-point readings should monotonically decrease from above toward −π4/6—
measured 16.3000 →16.2533 →16.2397 →16.2361 and −16.1691 →−16.2164 →
−16.2299 →−16.2336, both sequences monotone with correct limits; (ii) the h4 cor-
rections of the two encodings have the same sign, so the convergence rates of the two
sequences to their limits are of the same order—measured ratio of adjacent differences is
about 4, consistent.
E.4 Conclusion
The mechanism of the sign reversal is: the stiffness matrix determines the approximation
object (same limit 2π2, same convergence order), and the mass matrix determines the
direction of approximation (the encoding of effective mass adds a positive or negative
first-order correction to the quotient). This provides mechanism-level support for the
encoding-invariant claim of the main text: invariants (limit, order) are carried by stiffness,
and encoding properties (direction, sign of correction terms) are carried by mass; the two
are completely separated at the matrix level, a clean structure specific to the uniform-
mesh case.
Appendix F: Dependency Checklist for Open Nodes
F.1 Dependency Table
“None of the closed parts of the framework depend on the open node” is a statement
that can be checked line by line. The following table gives the item-by-item verification
results (external input numbers correspond to the main-text references; new appendix
references are Beale, Kato, and Majda 1984 and Kolmogorov 1941).
54


<!-- page 55 -->

Item
External
Input
Touches the Three-Dimensional
Regularity Open Node?
Spectral gap preservation
theorem
Min–max principle (Courant and Hilbert
1953), linear algebra
No
Lemma B.1 and the three
examples of Appendix B
Linear algebra, generalized eigenvalue
computation
No
Second-order convergence
theorem / Theorem C.3
Lemmas C.1–C.2 (proved here), Taylor
expansion
No
Machine checks 1 to 5
Linear algebra, sparse and dense eigenvalue
solves
No
Two-dimensional
translation
Ladyzhenskaya theorem (Ladyzhenskaya
1969), vorticity maximum principle, Appendix
D.3
No
Forward direction of
conditional proposition
Definition of strong solution, specification of
Appendix D.1, one-line estimate (Appendix
D.2)
No
Reverse direction of
conditional proposition
Open content (no external theorem used)
Yes (registered open)
Three-dimensional
calibration
Energy identity (Temam 1984; Constantin and
Foias 1988), BKM criterion (Beale, Kato, and
Majda 1984), Kolmogorov scaling
(Kolmogorov 1941) (dimensional analysis)
No (only calibrates, does not solve)
Mechanism of Appendix E
Lemma E.1 (proved here), Lemma C.1
No
Table 3: Dependency checklist for open nodes.
F.2 Verification Record of New References
Two new references are added in the appendix, both verified as traceable: Beale, Kato,
and Majda (1984), Communications in Mathematical Physics, 94(1), 61–66 (breakdown
criterion for smooth solutions of the three-dimensional Euler equations; used in D.4).
Kolmogorov (1941), Doklady Akademii Nauk SSSR, 30, 301–305 (original source of the
dissipation-scale Re−3/4 scaling for locally isotropic turbulence; used in D.5 and marked
as dimensional analysis). The main-text reference list must be supplemented with these
two items, numbered consecutively after the original list.
F.3 Precise Floating Position of the Open Node
Combining the whole paper: the coordinate of the three-dimensional regularity open
node in the framework is “a priori preservation of a positive lower bound for the weighted
spectral gap,” whose encoding-internal equivalent form is the a priori boundedness of u ∈
L∞(Ω×[0, T]) (note in Appendix D.2). The dependency chains of all closed content within
the framework (spectral gap preservation theorem, second-order convergence theorem /
Theorem C.3, machine checks 1 to 5, two-dimensional translation, forward direction of
the conditional proposition) do not contain this node; the compactness argument required
for the reverse direction remains registered as open, consistent with Chapter 5 of the main
text.
55
