

<!-- page 1 -->

The Ladder of Truncation M: Conditional
Bidirectional Theorem for Spectral Gap Closure and
Singularity Formation—Characteristic Transport
Network Criterion for the Burgers Equation
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 8, 2026
Abstract
This paper studies the correspondence between the spectral gap and singularity
formation on a ground where singularities are completely solvable: the inviscid and
viscous Burgers equations. Part I constructs a characteristic transport network for
the inviscid Burgers equation: the nodes are a uniform cell partition of Lagrangian
labels; the elongation of a cell under the characteristic map is the edge weight;
the algebraic connectivity of the cycle-graph Laplacian is the spectral gap. Main
Theorem 1: for C2 periodic initial data with negative minimum derivative, the
spectral gap satisfies a universal squeezing; the lower bound is the minimum edge
weight times the uniform cycle spectral gap, and the upper bound is an explicit
arc-tangent bound; the minimum edge weight is explicitly expressed by the integral
mean value theorem and contains the shock time. It follows that the two endpoints
of the spectral-gap squeezing window compress synchronously as the linear main
term of the minimum edge weight vanishes. Within a fixed encoding, the spectral
gap does not cross zero at the shock time, but retains a positive plateau; spectral-
gap closure is completed in the form of failure of the definition of the spectral
object—the cell containing the shock point folds back, the edge weight changes
sign, and the Laplacian loses positive semidefiniteness—and the failure time tN
has an explicit expression and tN tends to the shock time.
“The spectral gap
tends to zero” holds only in the continuous-limit reading (N tending to infinity);
the two limit paths do not commute, and the bidirectional relation holds in this
conditional form. Chapter 8 gives the two-layer reading. After the failure time,
the solution itself remains bounded; the singularity is purely a singularity of the
transport structure. The upper-bound endpoint exponent is 1/2 under an additional
C3 nondegeneracy assumption. Part II treats the viscous Burgers equation: via the
Cole–Hopf transformation, the maximum principle for the heat equation, and a
weighted Poincar´e inequality, the spectral gap has a uniform positive lower bound
independent of all time; global regularity holds if and only if the spectral gap has
a uniform positive lower bound, and the reverse direction is a direct corollary of
classical global regularity.
Two numerical verification protocols check all finite-
dimensional numerical readings. The exact asymptotic scaling, the source of the
plateau term, and cross-encoding invariants are registered as open problems.
1


<!-- page 2 -->

Keywords: Truncation; spectral gap; Burgers equation; shock; method of characteris-
tics; Cole–Hopf transformation; weighted graph Laplacian.
1
Introduction
1.1
Position of the Problem
The spectral gap of a hierarchical system is the minimum rate of information transfer
between coarse and fine scales; a singularity is the event that small-scale structure is no
longer carried by coarse scales. The precise relation between the two is a direct translation
of regularity theory in elliptic and parabolic problems, whereas in nonlinear transport
problems in which singularities may appear, it could previously only be registered as a
conditional proposition: if a strong solution exists, then the spectral gap remains positive
throughout; conversely, closure of the spectral gap implies singularity formation.
Its
rigorous reverse direction requires compactness arguments, which are beyond reach.
The judgment of this paper is: the bidirectional relation between the spectral gap
and singularity formation cannot be forced in systems where singularity theory is incom-
plete, but it can be completely established on systems where singularities are completely
solvable. The Burgers equation is exactly such a system. In the inviscid case, the shock
time is explicitly given by the initial derivative; in the viscous case, after Cole–Hopf lin-
earization the equation is globally regular. On this ground, spectral-gap squeezing, the
explicit form of the minimum edge weight, the occurrence time of the closure event, and
the behavior after crossing can all be explicitly expressed. It should be stated in advance
that the spectral gap is an encoding-dependent spectral object; “closure” is completed
within a fixed encoding in the form of failure of the definition of the spectral object;
“the spectral gap tends to zero” is a continuous-limit reading; the two limit paths do not
commute, and the bidirectional relation holds in this conditional form. Chapter 8 deals
specifically with this two-layer structure.
1.2
Relation to Existing Work and Discipline
This paper is the M paper of the spectral-gap mainline of the Ladder of Truncation series.
Among previous works of the series, Paper C (Zhou and Zhou, 2026) established spectral-
gap preservation and regularity boundaries for discretizations of elliptic operators, and
Paper J (Zhou and Zhou, 2026) registered the coordinate of injectivity failure at the
budget crossing; this paper gives, on a ground where singularities are completely solv-
able, a judgment sample for spectral diagnosis: under which readings the correspondence
between the spectral gap and singularity formation holds, and in what form it fails. The
conceptual motivation of the series—the spectral gap as the rate of information transfer
between hierarchies—is re-established self-containedly with rigorous definitions in this
paper; the main text does not depend on conclusions of previous works.
All external inputs of this paper are classical results: the method of characteristics,
the shock-time formula, the Cole–Hopf transformation, the maximum principle for the
heat equation, the weighted Poincar´e inequality, and the variational characterization of
2


<!-- page 3 -->

graph Laplacian eigenvalues. These are facts already established in the literature; their
use here is limited to statement and assembly.
The new content of this paper has three items: the definition of the spectral object
called the characteristic transport network; the complete assembly of the squeezing win-
dow, the explicit form of the minimum edge weight, and the closure failure time; and the
construction of the viscous uniform lower bound. There are three disciplines: epistemic
stratification, with classical theorems, this paper’s theorems, and numerical evidence
stated in layers; numerical reproducibility, with two verification protocols listed step by
step; and restrained claims, with the Navier–Stokes equations outside the scope of this
paper and no new estimates for them provided.
1.3
Structure of the Paper
Chapter 2 establishes the characteristic construction for the inviscid Burgers equation,
including the shock time, the characteristic map, the smooth-solution formula, and the
local structure of minima. Chapter 3 defines the characteristic transport network and
the spectral gap, and gives weight conservation, the combinatorial Laplacian, and the
variational characterization. Chapter 4 states and proves Main Theorem 1: the squeezing
theorem in the inviscid case, including the two ends of squeezing, the explicit form of the
minimum edge weight, the positive plateau of the spectral gap at the shock time, and
the definition failure after crossing. Chapter 5 states and proves Main Theorem 2: the
uniform positive lower bound in the viscous case.
Chapter 6 synthesizes the phase-
diagram reading. Chapter 7 delimits open boundaries and honest statements. Chapter
8 gives the two-layer reading: the analysis of the limit order for fixed encoding and the
continuous limit, and the conditional form of the bidirectional relation. Chapter 9 gives
the conclusions. Appendix A registers two numerical verification protocols and readings,
Appendix B gives formal details of the characteristic transport network construction,
Appendix C gives the explicit computation of the rate window, and Appendix E registers
precise formulations of open problems. The derivation of the weighted inequality in the
viscous case is given in Section 5.1.5 of the main text.
2
Preliminaries: Characteristic Construction for the
Inviscid Burgers Equation
Consider the inviscid Burgers equation on the periodic circle T = R/2πZ
ut + uux = 0,
where t ≥0, x ∈T, and u = u(x, t) is the velocity field. The meaning of this equation
is: the partial derivative of velocity with respect to time, plus the product of velocity and
the partial derivative of velocity with respect to spatial position, equals zero. This paper
only uses the classical characteristic construction of this equation under periodic initial
data, and explicitly distinguishes its smooth existence interval from the formal boundary
after crossing the shock time.
3


<!-- page 4 -->

2.1
Initial Conditions and Shock Time
Let the initial data be
u(·, 0) = u0 ∈C2(T)
a periodic, nonconstant function. Since u0 is periodic and differentiable, the circular
integral of its derivative u′
0 is zero:
∫︂
T
u′
0(ξ) dξ = 0.
Therefore, if min u′
0 ≥0, then necessarily u′
0 ≡0, so that u0 is constant, contradicting
the nonconstant assumption. Hence a nonconstant periodic initial value automatically
satisfies
min u′
0 < 0.
Write
γ = −min
ξ∈T u′
0(ξ) > 0,
and define the shock time
t∗= 1/γ.
If only the characteristic construction and the first shock time are discussed, the
smoothness of the initial data can be weakened to C1; later, when the remainder control
of the edge-weight expansion and the explicit form of the minimum edge weight are
involved, the C2 condition enters; if the parabolic scale near the minimum point is further
discussed, then C3 and nondegeneracy of the third derivative are needed.
The main
relation of Main Theorem 1 in this paper depends only on C2 and γ > 0, and does not
depend on higher-order nondegeneracy.
2.2
Characteristics and Characteristic Map
During the existence of the classical smooth solution, define along characteristics
dX
dt = u(X(t), t),
X(0) = ξ.
Along this characteristic,
d
dtu(X(t), t) = ut + ux
dX
dt = ut + uux = 0,
so the velocity is conserved along characteristics:
u(X(t), t) = u0(ξ).
Thus the characteristic satisfies
dX
dt = u0(ξ),
4


<!-- page 5 -->

and integration gives
X(t) = ξ + tu0(ξ).
Therefore define the characteristic map
X(ξ, t) = ξ + tu0(ξ).
Since u0 is 2π-periodic,
X(ξ + 2π, t) = ξ + 2π + tu0(ξ) = X(ξ, t) + 2π,
so X is well defined on the circle and lifts to a strictly increasing map on the real line.
Differentiating with respect to ξ, we obtain
Xξ(ξ, t) = 1 + tu′
0(ξ).
When 0 ≤t < t∗,
u′
0(ξ) ≥−γ,
hence
Xξ(ξ, t) ≥1 −γt > 0.
Therefore X(·, t) is strictly increasing and is a diffeomorphism of the circle. Its inverse
is denoted by
ξ = ξ(x, t).
Since Xξ is continuous and positive, the inverse map ξ(x, t) exists and is C1.
2.3
Smooth Solution Formula and Verification of the Equation
On 0 ≤t < t∗, define
u(x, t) = u0(ξ(x, t)).
We verify that it satisfies the inviscid Burgers equation.
From x = X(ξ, t), differentiating with respect to time t:
0 = Xt + Xξξt = u0(ξ) + Xξξt,
so
ξt = −u0(ξ)/Xξ.
Differentiating with respect to space x:
1 = Xξξx,
so
ξx = 1/Xξ.
5


<!-- page 6 -->

Then
ut = u′
0(ξ)ξt = −u0(ξ)u′
0(ξ)/Xξ,
ux = u′
0(ξ)ξx = u′
0(ξ)/Xξ.
Therefore
ut + uux = −u0(ξ)u′
0(ξ)/Xξ + u0(ξ)u′
0(ξ)/Xξ = 0.
Thus the above u(x, t) is indeed a classical solution of the inviscid Burgers equation
on [0, t∗).
At the same time, from u(x, t) = u0(ξ(x, t)), we immediately obtain uniform bound-
edness:
∥u(x, t)∥≤∥u0∥∞.
This means that before shock formation, the solution itself remains bounded, and
the growth of the spatial derivative is not accompanied by divergence of the velocity
amplitude.
2.4
First Shock Time and Derivative Blow-up
Let ¯ξ be a minimum point of u′
0, i.e.
u′
0(¯ξ) = −γ.
Then under the characteristic map,
Xξ(¯ξ, t) = 1 + tu′
0(¯ξ) = 1 −γt.
When t < t∗, Xξ(¯ξ, t) > 0; when t = t∗,
Xξ(¯ξ, t∗) = 0.
Therefore t∗is the first time at which the characteristic map loses strict monotonicity,
and also the first time at which the classical characteristic construction cannot give a
diffeomorphism of the circle.
When t < t∗, along the corresponding characteristic,
ux(X(¯ξ, t), t) =
u′
0(¯ξ)
Xξ(¯ξ, t) =
−γ
1 −γt.
As t →t−
∗,
1 −γt →0+,
so
ux(X(¯ξ, t), t) →−∞.
At the same time,
6


<!-- page 7 -->

u(X(¯ξ, t), t) = u0(¯ξ)
remains finite. Therefore the first shock manifests as divergence of the spatial deriva-
tive, not divergence of the velocity amplitude. This fact is the preparatory basis for
connecting singularity formation with changes in the transport structure later.
2.5
Local Structure of the Minimum Point and Higher-Order
Nondegeneracy Condition
Since ¯ξ is a minimum point of u′
0, if u0 ∈C2, then
u′′
0(¯ξ) = 0.
Therefore u′′
0(¯ξ) cannot be taken as a nonzero parameter controlling the local curva-
ture. With only C2, one can only obtain
u′
0(ξ) = −γ + o(|ξ −¯ξ|),
and one cannot guarantee the existence of a nonzero quadratic term near the minimum
point.
If one further assumes u0 ∈C3 and
u′′′
0 (¯ξ) > 0,
then Taylor expansion gives
u′
0(ξ) = −γ + 1
2u′′′
0 (¯ξ)(ξ −¯ξ)2 + o((ξ −¯ξ)2).
In this case the local parabolic scale near the minimum point is controlled by u′′′
0 (¯ξ).
If u′′′
0 (¯ξ) = 0, the local structure may be flatter, and higher-order derivatives or non-
polynomial flatness information are needed.
Therefore, the main relation of Main Theorem 1 in this paper uses only the C2 con-
dition and γ > 0; if a square-root-type upper bound is needed in the subsequent end-
point analysis of the rate window, then the additional nondegeneracy conditions C3 and
u′′′
0 (¯ξ) > 0 must be introduced. Without this condition, the parabolic cluster scale and
the endpoint exponent cannot be guaranteed unconditionally.
2.6
Formal Boundary After Crossing the Shock Time
When t > t∗, near ¯ξ,
1 + tu′
0(¯ξ) = 1 −γt < 0.
Thus Xξ changes sign in a neighborhood of ¯ξ, the characteristic map is no longer
strictly increasing, characteristics cross, and the classical characteristic construction no
longer gives a single-valued smooth solution. At this time the solution as a weak solution
still remains bounded, and its range is still controlled by the range of the initial data,
but the spatial derivative is no longer a continuous function in the classical sense.
7


<!-- page 8 -->

Later, when t < t∗, the characteristic transport network is described by positive edge
weights; after time crosses t∗, the elongation of the cell containing ¯ξ changes sign, and
this sign change is used to describe the loss of positive semidefiniteness of the Laplacian.
This sign change is a formal reading of the transport structure, and is not interpreted as
a single-valued spectrum of the classical smooth solution. Such a distinction keeps the
logical boundary between the classical characteristic construction of the inviscid Burgers
equation and the subsequent spectral diagnosis consistent.
3
Characteristic Transport Network and Spectral Gap
This chapter introduces a discrete spectral object on the basis of the characteristic con-
struction for the inviscid Burgers equation: the characteristic transport network. This
network takes the uniform cells of label space as nodes, the elongation of a cell under
the characteristic map as edge weight, and the second eigenvalue of the combinatorial
Laplacian of the weighted cycle graph as the spectral gap.
The following definitions
and variational characterization are carried out within the smooth existence interval
0 ≤t < t∗; after time crosses the shock time, edge weights may change sign, the combi-
natorial Laplacian no longer remains positive semidefinite, and the spectral gap definition
of this chapter no longer applies directly.
3.1
Partition and Node Set
Fix an integer N ≥2. Take label space to be the periodic circle
T = R/2πZ.
Make a uniform N-cell partition of T. The cell width is
h = 2π/N.
The j-th cell is
Ij = [jh, (j + 1)h],
j = 0, 1, . . . , N −1,
with indices understood modulo N, so the right endpoint of IN−1 coincides with the
left endpoint of I0. This is a center-point grid: the center of cell Ij is located at (j+1/2)h,
and the distance from any label coordinate to the nearest cell center does not exceed h/2.
Take each cell Ij as a node, and denote the node set by
VN = {0, 1, . . . , N −1}.
Connect node j with node j + 1, indices modulo N, so that all nodes join end to end
into a cycle. This cycle is denoted by CN, and is called the underlying uniform cycle.
N ≥2 guarantees that the cycle graph has two or more nodes and at least one edge, so
that the discussion of the second eigenvalue is defined; when N = 1, the cycle degenerates
to a single-node self-loop, the spectral gap definition does not apply, and this is outside
the scope of this paper.
8


<!-- page 9 -->

Figure 1 summarizes the encoding: label-space cells become nodes, and the elongations
under the characteristic map become edge weights.
Label space T partitioned into cells Ij
I0
I1
I2
I3
I4
I5
Uniform width h = 2π/N
Characteristic map X(ξ, t) = ξ + tu0(ξ)
0
1
2
3
4
5
Weighted cycle graph CN
Legend. Blue segments: edges between neighboring cells. Red segment: the minimum edge
weight m(t) = minj wj(t). Each edge weight is the transported cell length wj(t) = X((j +
1)h, t) −X(jh, t).
Figure 1: Schematic of the characteristic transport network encoding.
Notation conventions. The symbols in this paper are used as defined at the begin-
ning of each chapter: λ2 refers specifically to the second eigenvalue of the combinatorial
Laplacian of the inviscid characteristic transport network (Chapters 3 and 4); λ refers
specifically to the first positive eigenvalue of the viscous weighted Laplacian (from Chap-
ter 5 onward); φ from Chapter 5 onward refers specifically to the Cole–Hopf potential
function; ν is the viscosity coefficient, identically zero in Chapters 3 and 4, and positive
from Chapter 5 onward; w in the inviscid part denotes edge weight, and in the viscous
part denotes the weight φ2, with the definitions stated at the beginning of the respective
chapters; m(t) is the inviscid minimum edge weight; h is the cell width.
3.2
Lift of the Characteristic Map and Edge Weights
On 0 ≤t < t∗, the smooth solution of the inviscid Burgers equation is given by the
characteristic map. For a label ξ ∈T, the characteristic map is
X(ξ, t) = ξ + tu0(ξ).
Since u0 is 2π-periodic,
X(ξ + 2π, t) = ξ + 2π + tu0(ξ) = X(ξ, t) + 2π,
so X is well defined on the circle. To compute the elongation of a cell, take the lift
on the real line
˜X(ξ, t) = ξ + tu0(ξ),
which satisfies
˜X(ξ + 2π, t) = ˜X(ξ, t) + 2π.
9


<!-- page 10 -->

This lift is continuous and uniquely determined up to an additive integer constant;
the incremental reading of elongation is independent of the added constant.
Define the edge weight of the j-th edge as
wj(t) = ˜X((j + 1)h, t) −˜X(jh, t).
When 0 ≤t < t∗,
˜Xξ(ξ, t) = 1 + tu′
0(ξ) ≥1 −γt > 0,
where
γ = −min
ξ∈T u′
0(ξ) > 0,
t∗= 1/γ.
Therefore ˜X(·, t) is strictly increasing on the real line, so for every j,
wj(t) > 0.
If the image of a cell crosses an angle zero on the circle, i.e. if the value of ˜X crosses an
integer multiple of 2π, then the wj(t) computed from the lifted increment automatically
equals the sum of the two directed elongations of that cell on the circle. No additional
repair is needed here: because ˜X is a continuous lift and is strictly increasing, the two
arc lengths crossing the cut point merge into the same increment in lifted coordinates.
All edge weights constitute a positive weight function
w(t) = (w0(t), w1(t), . . . , wN−1(t)).
The weighted cycle graph
GN(t) = (VN, EN, w(t))
is called the characteristic transport network at time t, where
EN = {{j, j + 1} : j = 0, 1, . . . , N −1}.
3.3
Weight Conservation
For any 0 ≤t < t∗, the sum of edge weights satisfies
N−1
∑︂
j=0
wj(t) =
N−1
∑︂
j=0
[ ˜X((j+1)h, t)−˜X(jh, t)] = ˜X(Nh, t)−˜X(0, t) = ˜X(2π, t)−˜X(0, t) = 2π.
Therefore the total weight is identically equal to the circumference 2π.
This fact
is independent of t, as long as the smooth existence interval holds. It shows that the
edge weights in the characteristic transport network are not arbitrary weights, but a
redistribution of the total mass of the circle: the elongation of each cell represents, at the
discrete level, the directed length carried by that label cell under the characteristic map.
In the subsequent discussion, edge weights can be read as follows: edge weight is
the discrete registration of cell mass in the characteristic transport network, and total
10


<!-- page 11 -->

weight is conserved; the spectral gap describes the minimum rate at which zero-mean
perturbations are suppressed when these masses are transferred between adjacent nodes
on the cycle. This reading is structural, and does not interpret the spectral gap as a
diagnostic quantity of the velocity amplitude itself.
3.4
Combinatorial Laplacian
For any real-valued function
f : VN →R,
f = (f0, f1, . . . , fN−1),
define the combinatorial Laplacian quadratic form of the weighted cycle graph as
⟨f, L(t)f⟩=
N−1
∑︂
j=0
wj(t)(fj+1 −fj)2,
with indices modulo N, i.e. fN = f0.
The corresponding matrix L(t) is an N × N symmetric matrix, with entries
Ljj(t) = wj−1(t) + wj(t),
Lj,j+1(t) = −wj(t),
Lj,j−1(t) = −wj−1(t),
and all other entries zero.
Since all wj(t) > 0 when 0 ≤t < t∗, the weighted cycle graph GN(t) is connected.
Therefore L(t) has the following standard properties:
First, L(t) is symmetric and positive semidefinite;
Second, the zero eigenvalue of L(t) is simple, corresponding to the constant vector;
Third, the smallest eigenvalue of L(t) is 0, and the second smallest eigenvalue is
strictly positive.
Arrange the eigenvalues of L(t) in nondecreasing order:
0 = λ1(t) < λ2(t) ≤λ3(t) ≤· · · ≤λN(t).
The second smallest eigenvalue λ2(t) is called the spectral gap at time t. It equals the
algebraic connectivity of the weighted cycle graph GN(t).
3.5
Variational Characterization of the Spectral Gap
The spectral gap λ2(t) has the following variational characterization:
λ2(t) = min
{︄∑︁N−1
j=0 wj(t)(fj+1 −fj)2
∑︁N−1
j=0 f 2
j
: f ∈RN,
N−1
∑︂
j=0
fj = 0, f̸ = 0
}︄
.
Here the numerator is the Laplacian quadratic form, the denominator is the square
of the Euclidean norm, and the zero-mean condition excludes the constant vector.
The proof is as follows.
Since L(t) is symmetric, there exists an orthonormal set of eigenvectors
11


<!-- page 12 -->

φ0, φ1, . . . , φN−1,
corresponding to eigenvalues
0 = λ1(t) < λ2(t) ≤· · · ≤λN(t).
The graph is connected and the weights are positive, so the zero eigenvalue is simple,
and the constant vector spans the null space. Take
φ0 = (1, 1, . . . , 1)/
√
N.
Any zero-mean vector f satisfies
N−1
∑︂
j=0
fj = 0,
so f is orthogonal to φ0. Therefore f can be expanded as
f =
N
∑︂
k=2
ckφk.
Substituting into the Rayleigh quotient gives
⟨f, L(t)f⟩
⟨f, f⟩
=
∑︁N
k=2 λk(t)c2
k
∑︁N
k=2 c2
k
≥λ2(t).
Equality is attained when f is a multiple of φ2. Therefore the above minimum is
exactly λ2(t).
This characterization shows that the spectral gap is the minimum of the ratio of the
sum of squared differences between adjacent nodes on the weighted cycle graph to the
sum of squares of the zero-mean perturbation itself. It is completely determined by the
edge weights w(t) and the cycle graph structure.
3.6
Uniform Cycle Benchmark
When all edge weights are equal, i.e.
wj(t) ≡1,
j = 0, 1, . . . , N −1,
the characteristic transport network degenerates to the underlying uniform cycle CN.
In this case the combinatorial Laplacian L is a circulant matrix, whose eigenvectors are
the Fourier modes
f (k)
j
= exp(i2πkj/N),
k = 0, 1, . . . , N −1,
with corresponding eigenvalues
µk = 2(1 −cos(2πk/N)).
The smallest eigenvalue is µ0 = 0 when k = 0, corresponding to the constant vector.
The second smallest eigenvalue is, when k = 1,
12


<!-- page 13 -->

λ2(CN) = 2(1 −cos(2π/N)).
When N is large,
λ2(CN) = (2π/N)2 + O(N −4).
This uniform cycle spectral gap serves as a comparison benchmark in the subsequent
discussion: the spectral gap under nonuniform edge weights has a lower bound controlled
by the minimum edge weight, whose precise form is given in the next chapter.
3.7
Applicability Conditions and Boundaries
The spectral gap definition of this chapter depends on the following conditions.
First, time lies in the smooth existence interval:
0 ≤t < t∗.
At this time ˜X(·, t) is strictly increasing, all edge weights are positive, the weighted
cycle graph is connected, the combinatorial Laplacian is positive semidefinite, and the
zero eigenvalue is simple.
Second, N is a fixed positive integer. The cell partition is a uniform partition of label
space. The spectral gap λ2(t) depends on N and the partition method, which is the
direct source of the subsequent encoding dependence; different discretizations change the
specific constants and spectral gap readings, but do not change the fact that the second
eigenvalue of the combinatorial Laplacian on a positively weighted connected graph equals
the algebraic connectivity.
Third, the variational characterization requires the zero-mean condition. If a zero edge
weight appears in the weights, the graph may lose connectivity, the dimension of the null
space increases, and the second eigenvalue is no longer given by the above minimum
Rayleigh quotient on the zero-mean subspace. If a negative edge weight appears, the
quadratic form is no longer positive semidefinite, and the definition of the spectral gap as
the “second smallest nonnegative eigenvalue” fails. Neither case belongs to the smooth
existence interval of this chapter.
Fourth, total weight conservation ∑︁wj(t) = 2π holds only when t < t∗and edge
weights are defined by lifted increments. It does not depend on the specific shape of the
initial data, but only on the lift property of ˜X and the periodicity of u0.
Therefore, what this chapter establishes is a spectral object on a positively weighted
connected cycle graph: the characteristic transport network and its spectral gap. Its defi-
nition, weight conservation, and variational characterization are all rigorously established
elementary facts. Subsequent chapters will discuss the minimum edge weight, squeezing
inequalities, conditional bidirectional readings, and closure events on this basis; this chap-
ter does not use those conclusions in advance, nor does it interpret the spectral gap as a
quantity beyond the transport structure.
13


<!-- page 14 -->

4
Main Theorem 1: Squeezing Theorem and Failure
Form of Closure in the Inviscid Case
4.1
Statement
Let T = R/2πZ be the periodic circle. The initial data u0 ∈C2(T) is periodic and
nonconstant. By Chapter 2, a nonconstant periodic initial value satisfies
min u′
0 < 0.
Write
γ = −min u′
0 > 0,
and define the shock time
t∗= 1/γ.
Fix an integer N ≥2, and let
h = 2π/N.
On the time interval 0 ≤t < t∗, the characteristic transport network GN(t) defined
in Chapter 3 has positive edge weights
wj(t) > 0,
and total weight conservation:
∑︂
wj(t) = 2π.
Denote the minimum edge weight by
m(t) = min
j
wj(t).
Denote by λ2(t) the second eigenvalue of the combinatorial Laplacian of GN(t), i.e.
the spectral gap. Denote the spectral gap of the uniform cycle CN by
λ2(CN) = 2(1 −cos(2π/N)).
For any arc A consisting of k consecutive cells, 1 ≤k ≤N −1, let its two boundary
edge weights be wa and wb, and define the cut quotient
Q(A) = N(wa + wb)
k(N −k) ,
and let
B(t) = min
A Q(A).
Then the following four items hold.
First, squeezing. For all 0 ≤t < t∗,
14


<!-- page 15 -->

m(t)λ2(CN) ≤λ2(t) ≤B(t).
Second, explicit form of the minimum edge weight. There exists a remainder R(t)
such that
m(t) = h(1 −γt) + R(t),
and for all 0 ≤t < t∗,
|R(t)| ≤3
2∥u′′
0∥∞th2.
Third, closure event and failure time. Within a fixed encoding, the spectral gap does
not cross zero at t∗: ˜X(·, t∗) is still strictly increasing—its derivative 1+t∗u′
0(ξ) is nonneg-
ative, and when the minimum point is isolated the zeros are isolated (the degenerate case
is registered in 4.2.4)—so all edge weights are strictly positive at t∗, λ2(t∗) > 0, and λ2(t)
has a positive lower bound on [0, t∗]. The exact meaning of spectral gap closure is failure
of the definition of the spectral object, and the failure time has an explicit expression
and converges to the shock time. Direct calculation for initial data one: the edge weights
can be integrated into closed form
wj(t) = h −t[sin((j + 1)h) −sin(jh)] = h −2t sin(h/2) cos((j + 1/2)h),
and the earliest sign-changing cells among all edge weights are the two cells with
midpoint ±h/2, with sign-change time
tN =
h
sin h =
2π/N
sin(2π/N) = 1 + (2π/N)2
6
+ O(N −4),
(tN ≈1.00161 when N = 64). Under general C2 initial data, the edge weight of the
cell containing the minimum edge weight is written by the integral mean value theorem
as h(1 + tu′
0(ξ∗)), where ξ∗is the midpoint of that cell; u′
0(ξ∗) > −γ guarantees that its
sign-change time −1/u′
0(ξ∗) > t∗, and the distance from the midpoint to the minimum
point does not exceed 3h/2, u′
0(ξ∗) →−γ (h →0), so the sign-change time converges
to t∗. The average edge weights of the remaining cells are no lower than that of the
minimum cell, and their sign-change times are no earlier than the above time, so the time
sequence of closure events is represented by tN, and tN →t∗(N →∞).
Fourth, behavior after crossing. When t crosses tN and continues to increase until
adjacent cells also change sign, the edge weights of the cell containing the minimum point
and its adjacent cells become negative, negative values appear in the diagonal entries of
the combinatorial Laplacian, positive semidefiniteness is lost, and the definition of the
spectral gap as a nonnegative eigenvalue fails. At the same time the solution itself remains
bounded:
∥u(x, t)∥≤∥u0∥∞.
The singularity manifests as a singularity of the transport structure, not as divergence
of the velocity amplitude.
Remark. If “spectral gap closure” is literally translated as “λ2 vanishes at some time”,
then within a fixed encoding this reading does not occur (the third item gives the positive
plateau and the explicit failure time); “the spectral gap tends to zero” holds only in the
15


<!-- page 16 -->

continuous-limit reading (N →∞), and in that reading the limiting spectral gap is
identically zero on the entire smooth interval. Neither literal reading holds or is needed:
the form in which the bidirectional relation holds is given in Chapter 8 as a conditional
equivalence between the failure time and the singularity time, and this paper adopts that
form.
4.2
Proof
4.2.1
Squeezing Lower Bound
Take any zero-mean real vector f̸ = 0. By the definition of edge weights and the minimum
edge weight,
∑︂
wj(t)(fj+1 −fj)2 ≥m(t)
∑︂
(fj+1 −fj)2.
By the variational characterization of the uniform cycle spectral gap,
∑︂
(fj+1 −fj)2 ≥λ2(CN)
∑︂
f 2
j .
Combining and taking the minimum over zero-mean f, we obtain
λ2(t) ≥m(t)λ2(CN).
4.2.2
Squeezing Upper Bound and Arc-Cut Bound
Take a consecutive k-cell arc A, and take the test vector f equal to N −k on A and −k
on the complementary arc. This vector is zero-mean, the denominator is
∑︂
f 2
j = k(N −k)N,
and the numerator receives contributions only from the two boundary edges, with
difference N, so the quotient is
Q(A) = N(wa + wb)
k(N −k) .
By the variational characterization, λ2(t) ≤Q(A) for every arc, and taking the mini-
mum gives
λ2(t) ≤B(t).
4.2.3
Explicit Form of the Minimum Edge Weight
wj(t) =
∫︂
Ij
(1 + tu′
0) = h(1 + tu′
0(ξ∗j)),
where ξ∗j ∈Ij is given by the integral mean value theorem. Let ¯ξ be a minimum point
of u′
0, and take the cell containing ¯ξ, whose midpoint ξ∗satisfies
|ξ∗−¯ξ| ≤3h/2,
so
16


<!-- page 17 -->

|u′
0(ξ∗) −u′
0(¯ξ)| ≤3
2∥u′′
0∥∞h,
and the edge weight of this cell is
h(1 −γt) + R(t),
|R(t)| ≤3
2∥u′′
0∥∞th2.
The edge weights of the remaining cells are no smaller than h(1 −γt). The minimum
edge weight is controlled by the cell containing ¯ξ, so the second item holds.
4.2.4
Positive Lower Bound for the Spectral Gap and the Encoding-Internal
Criterion for Failure
First, extension of the lower bound. For 0 ≤t < t∗, λ2(t) ≥m(t)λ2(CN) has been proved.
At t = t∗,
˜Xξ(ξ, t∗) = 1 + t∗u′
0(ξ) ≥0,
with equality only on the set of minimum points of u′
0. Assume the minimum point
is isolated (all examples in this paper satisfy this; the degenerate case where the min-
imum point is attained on an interval of positive length is registered in 8.3).
˜X(·, t∗)
is continuous, has nonnegative derivative, and has isolated zeros, so it is still strictly
increasing, each cell elongation is strictly positive, the graph is connected, the spectral
gap variational characterization applies, and
λ2(t∗) ≥m(t∗)λ2(CN) > 0.
By continuity, λ2(t) has a positive lower bound on [0, t∗].
Second, upper bound from a modified concentrated test vector. Take an endpoint
node j of the cell containing the minimum edge weight. Its two incident edges (j −1, j)
and (j, j + 1) both connect nodes with different values, with differences
N
N −1.
The numerator is
(wj−1(t) + wj(t))
(︃
N
N −1
)︃2
,
the denominator is N/(N −1), and the quotient is
(wj−1(t) + wj(t))
N
N −1.
By the variational characterization,
λ2(t) ≤(wj−1(t) + wj(t))
N
N −1.
As t →t∗, the right-hand side tends to
17


<!-- page 18 -->

2m(t∗)
N
N −1 > 0
(about 3.2 × 10−4 for initial data one, see the limit readings in Appendix C.5 and
A.1.2). This upper bound together with the lower bound sandwiches a positive plateau,
and does not provide a channel for “λ2 →0”.
Third, channel closed. Within a fixed N encoding,
0 < m(t)λ2(CN) ≤λ2(t) ≤(wj−1(t) + wj(t))
N
N −1
holds for 0 ≤t ≤t∗, and both ends tend to positive numbers as t →t∗. Therefore
“λ2(t) →0 if and only if t →t∗” does not hold in this encoding: the reverse direction
is false, and the forward premise “λ2(tn) →0” never occurs. Spectral gap closure is
completed in the form of definition failure by the third item, and the explicit expression
and convergence of the failure time are given in 4.2.5 and Chapter 8.
4.2.5
Explicit Expression and Convergence of the Failure Time
The edge weight of the cell containing the minimum edge weight is
h(1 + tu′
0(ξ∗)),
where ξ∗is the midpoint, and the sign-change time is
tN = −1/u′
0(ξ∗) > t∗.
For initial data one u0 = −sin ξ: direct integration gives
wj(t) = h −2t sin(h/2) cos((j + 1/2)h),
and the earliest sign-changing cell has midpoint ±h/2, so
tN =
h
sin h =
2π/N
sin(2π/N) →1 = t∗
(N →∞).
Under general C2 initial data, |ξ∗−¯ξ| ≤3h/2, u′
0(ξ∗) →−γ, so tN →t∗. When t
crosses tN and continues to increase, the negative-weight region expands to adjacent cells
(for initial data one the sign-change time of the adjacent cell is
h
2 sin(h/2) cos(3h/2),
strictly later than tN), and the corresponding diagonal entry
Ljj = wj−1 + wj
is negative at the negative-weight node, L(t) is no longer positive semidefinite, and the
spectral gap definition fails. On the other hand, velocity is conserved along characteristics,
and after crossing t∗the weak solution still satisfies
∥u(x, t)∥= ∥u0(ξ)∥≤∥u0∥∞.
The singularity is purely a singularity of the transport structure.
18


<!-- page 19 -->

4.3
Rate Window and Endpoint Exponent
On 0 ≤t < t∗, the squeezing lower bound gives a linear decay lower bound
m(t)λ2(CN) = [h(1 −γt) + O(h2)]λ2(CN),
with endpoint exponent 1. The upper-bound endpoint exponent requires additional
local structure: with only C2, u′′
0(¯ξ) = 0 always holds, u′
0 can be arbitrarily flat near ¯ξ,
and the parabolic cluster scale is not guaranteed. If u0 ∈C3 and u′′′
0 (¯ξ) > 0, write
κ2 = u′′′
0 (¯ξ),
then Taylor expansion shows that low-weight cells form a cluster, the cluster radius
contracts as √1 −γt, and taking the cluster boundary edge weights wa ≈wb ≈2h(1−γt)
and substituting into the cut quotient gives
B(t) ≈2
√
2 κh2√︁
t(1 −γt),
with endpoint exponent 1/2. The general C2 case only asserts the squeezing window
itself. The exact asymptotics is an open problem: logarithmic fitting gives an effective
exponent of about 0.14, and a plateau-power-law mixed fit
λ2 ≈1.82 × 10−4 + 8.74 × 10−4(1 −t)0.342
has smaller residual (Appendix A.1.3). The two ends of the window are respectively
linear in (1−γt) and √1 −γt in the interval where 1−γt is larger than the order h∥u′′
0∥∞t
(in the specific example, order h2); below the crossover order, the two ends are stopped by
the discrete lower bound (Appendices C.4, C.5 and Chapter 8). The window readings do
not affect the three main contents of this theorem: squeezing, explicit form, and definition
failure.
4.4
Applicability Boundaries and Risk Statements
First, the three items of squeezing, explicit form, and failure time depend only on the
C2 condition and γ > 0, with the minimum point isolated (degenerate case in 8.3). The
endpoint exponent is not a necessary condition for these three items.
Second, the square-root upper bound of the arc-cut family requires u0 ∈C3 and
u′′′
0 (¯ξ) > 0; the degenerate case is not included in the endpoint rate assertion.
Third, fixed N leads to discrete effects: the crossover of the main term h(1 −γt) and
the remainder 3
2∥u′′
0∥∞th2 occurs when 1 −γt is of order h∥u′′
0∥∞t (general C2; in the
specific example the remainder is actually O(h3), and the crossover is of order h2). Below
the crossover order, the continuous parabolic scale gives way to the discrete lower bound,
and the two ends of the window stop at a plateau (for initial data one the numerical
limits are λ2 →2.14 × 10−4, B →3.2 × 10−4).
Fourth, loss of positive semidefiniteness occurs after the edge weights actually change
sign, and the time tN > t∗is explicitly given, tN →t∗. The complete form of spectral
gap closure: when t < t∗, the spectral gap is squeezed in an explicit window; at t∗, the
discrete minimum cell retains a positive lower bound; at tN, the spectral object definition
fails due to edge-weight sign change.
19


<!-- page 20 -->

Fifth, all conclusions are limited to the characteristic transport network encoding of
the inviscid Burgers equation. Using other discretizations changes the specific constants
and spectral gap readings; the structural candidate across encodings is that the two ends
of squeezing are simultaneously linear in the minimum transport scale and the failure
time corresponds, and its rigorous formulation belongs to subsequent open problems.
5
Main Theorem 2: Uniform Positive Lower Bound
in the Viscous Case
5.1
Statement and Proof
5.1.1
Theorem Statement
Theorem 2. Let the viscosity coefficient be ν > 0, and let the initial data u0 be a smooth
periodic function. After the Cole–Hopf transformation, let the potential function φ satisfy
u = −2ν φx
φ ,
then φ satisfies the heat equation
φt = νφxx,
with initial data
φ(x, 0) = exp
(︃
−U0(x)
2ν
)︃
,
where U0 is a periodic primitive of u0. Therefore φ is globally positive and smooth,
and the velocity u is a global smooth solution of the viscous Burgers equation.
On the circle T = R/2πZ, define the weighted Laplacian operator
Ltf = −(φ2f ′)′,
with periodic boundary conditions. This operator is self-adjoint and positive semidef-
inite, and the constant functions span the zero eigenspace.
Denote its first positive
eigenvalue by λ(t), called the spectral gap in the viscous case. Then for all t ≥0,
λ(t) ≥k2
1wmin(0) > 0,
where
k1 = 1
is the lowest nonzero wavenumber on the circle, and
wmin(t) = min
x∈T φ(x, t)2,
and
20


<!-- page 21 -->

wmin(0) = min
x∈T φ(x, 0)2 > 0.
Therefore the spectral gap in the viscous case has a uniform positive lower bound.
The reverse direction, namely “if the spectral gap has a uniform positive lower bound,
then global regularity”, is a direct corollary of classical global regularity for the Burg-
ers equation with ν > 0. The contribution of this paper is the forward lower-bound
construction and the assembly of the spectral diagnostic quantity.
5.1.2
Cole–Hopf Transformation and Positivity of the Potential
The viscous Burgers equation is written as
ut + uux = νuxx.
Let
u = −2ν φx
φ .
Direct calculation gives:
ux = −2ν
(︄
φxx
φ −
(︃φx
φ
)︃2)︄
,
ut = −2ν
(︃φxt
φ −φxφt
φ2
)︃
.
Substituting into the equation and using φt = νφxx, we obtain
φt = νφxx.
Therefore the potential function satisfies the periodic heat equation. The solution of
the heat equation on the circle is given by convolution with the heat kernel:
φ(x, t) =
∫︂
T
pt(x −y)φ(y, 0) dy,
where pt is the periodic heat kernel. Since φ(y, 0) > 0 and pt > 0, the integral average
is positive, so φ(x, t) > 0 for all x and t ≥0. Since the initial data are smooth and the
heat kernel is smooth, φ is globally smooth, and hence
u = −2ν φx
φ
is globally smooth.
5.1.3
Maximum Principle for the Heat Equation
For the periodic heat equation φt = νφxx, the maximum principle gives:
The minimum does not decrease: minx φ(x, t) is nondecreasing in t;
The maximum does not increase: maxx φ(x, t) is nonincreasing in t.
The proof is as follows. For any 0 ≤t1 < t2,
21


<!-- page 22 -->

φ(x, t2) =
∫︂
T
pt2−t1(x −y)φ(y, t1) dy.
Since pt2−t1 ≥0 and
∫︂
T
pt2−t1(x −y) dy = 1,
the right-hand side is a weighted average of φ(·, t1). Therefore
φ(x, t2) ≥min
y
φ(y, t1).
Taking the minimum over x gives
min
x φ(x, t2) ≥min
x φ(x, t1).
Similarly,
φ(x, t2) ≤max
y
φ(y, t1),
and taking the maximum gives
max
x
φ(x, t2) ≤max
x
φ(x, t1).
Therefore φmin(t) = minx φ(x, t) is nondecreasing, and φmax(t) = maxx φ(x, t) is non-
increasing. Since φ is positive, the weight
w(x, t) = φ(x, t)2
satisfies
wmin(t) = min
x w(x, t) = (min
x φ(x, t))2 = φmin(t)2.
Thus wmin(t) is nondecreasing in t, and
wmin(t) ≥wmin(0) > 0.
5.1.4
Weighted Laplacian and Variational Characterization of the Spectral
Gap
The weighted Laplacian
Ltf = −(φ2f ′)′
has Rayleigh quotient
Rt(f) =
∫︁
T φ2(f ′)2 dx
∫︁
T f 2 dx
.
The spectral gap λ(t) is the minimum of Rt over zero-mean periodic functions:
λ(t) = min
{︃
Rt(f) : f ∈H1(T),
∫︂
T
f dx = 0, f̸ = 0
}︃
.
22


<!-- page 23 -->

Since φ2 > 0, Lt is self-adjoint and positive semidefinite, the zero eigenspace is spanned
by constant functions, and the first positive eigenvalue is the above minimum.
5.1.5
Weighted Poincar´e Inequality and Uniform Positive Lower Bound
For any periodic zero-mean function f, there is the standard Poincar´e inequality:
∫︂
T
(f ′)2 dx ≥k2
1
∫︂
T
f 2 dx,
where k1 = 1 is the lowest nonzero wavenumber on the circle.
From w(x, t) = φ(x, t)2 ≥wmin(t), we obtain
∫︂
T
φ2(f ′)2 dx ≥wmin(t)
∫︂
T
(f ′)2 dx ≥wmin(t)k2
1
∫︂
T
f 2 dx.
Therefore for all zero-mean f,
Rt(f) ≥k2
1wmin(t).
Taking the minimum gives
λ(t) ≥k2
1wmin(t).
Again by 5.1.3, wmin(t) ≥wmin(0), so
λ(t) ≥k2
1wmin(0).
Since φ(x, 0) is continuous and strictly positive on the compact circle, wmin(0) > 0.
Hence
λ(t) ≥k2
1wmin(0) > 0
for all t ≥0. This lower bound is independent of time and constitutes the uniform
positive lower bound in the viscous case.
5.1.6
Relation to Global Regularity
When ν > 0, the Cole–Hopf transformation has already linearized the viscous Burgers
equation into the heat equation, and the heat equation has a global smooth solution
under smooth periodic initial data. Therefore global regularity itself does not depend on
the spectral gap lower bound. The spectral gap lower bound is a reading at another level:
it shows that the first positive eigenvalue of the weighted Laplacian is always controlled
from below by a positive number locked by the initial data.
The reverse direction “global regularity ⇐= spectral gap has a lower bound” is trivial
when ν > 0, because global regularity holds unconditionally. The forward construction
of this paper gives the explicit, time-independent lower bound
λ(t) ≥k2
1wmin(0).
23


<!-- page 24 -->

5.2
Numerical Verification and Degeneration as ν Tends to Zero
5.2.1
Simulation Protocol
Take the periodic circle length L = 2π, viscosity coefficient ν = 0.1, initial data
u0(x) = −sin x.
Take the potential initial data
φ(x, 0) = exp
(︂
−cos x
2ν
)︂
= exp(−5 cos x).
Perform a Fourier transform on a 4096 grid, and let the k-th Fourier mode be exactly
damped by
exp(−νk2t).
This is a semi-analytical solution of the heat equation and introduces no time-discretization
error. Inverse transform gives φ(x, t).
Compute the following quantities:
φmin(t) = min
x φ(x, t),
φmax(t) = max
x
φ(x, t),
wmin(t) = φmin(t)2,
and the weighted Laplacian spectral gap λ(t). The spectral gap is constructed as a
dense Hermitian matrix in the truncated Fourier basis |k| ≤K, and the smallest positive
eigenvalue is taken. Convergence checks use K = 150, 300, 512, with readings agreeing
to the fourth significant digit; the grid uses 1024, 4096, 8192, with readings completely
agreeing.
5.2.2
Readings
The complete readings at eight times are as follows. In the table, φmin is the minimum
of the potential, φmax is the maximum, wmin = φ2
min, and λ is the spectral gap.
t = 0: φmin = 6.738×10−3, φmax = 1.484×102, wmin = 4.540×10−5, λ = 7.045×10−4,
λ ≥wmin holds.
t = 0.5: φmin = 9.324×10−3, φmax = 1.215×102, wmin = 8.693×10−5, λ = 2.070×10−3,
λ ≥wmin holds.
t = 1: φmin = 1.644×10−2, φmax = 1.056×102, wmin = 2.704×10−4, λ = 9.674×10−3,
λ ≥wmin holds.
t = 2: φmin = 9.582 × 10−2, φmax = 8.668 × 101, wmin = 9.181 × 10−3, λ = 0.3521,
λ ≥wmin holds.
t = 5: φmin = 2.231, φmax = 6.173 × 101, wmin = 4.979, λ = 62.65, λ ≥wmin holds.
t = 10: φmin = 9.973, φmax = 4.579 × 101, wmin = 9.947 × 101, λ = 405.9, λ ≥wmin
holds.
t = 20: φmin = 20.66, φmax = 3.384 × 101, wmin = 4.270 × 102, λ = 694.9, λ ≥wmin
holds.
t = 50: φmin = 26.91, φmax = 27.57, wmin = 7.241 × 102, λ = 741.9, λ ≥wmin holds.
24


<!-- page 25 -->

Three readings.
First, the maximum principle holds pointwise: φmin is nondecreasing, increasing from
6.738 × 10−3 to 26.91; φmax is nonincreasing, decreasing from 1.484 × 102 to 27.57.
Second, the spectral gap increases monotonically to near the steady value. At t = 50,
λ = 741.9. The circular average of the steady potential is I0(5) = 27.2399, and the steady
limiting spectral gap is I0(5)2 = 742.0106; the distance of the reading at t = 50 from the
steady value is 0.12.
Third, exchange rates between the measured value and the two lower bounds. For
the instantaneous weight wmin(t), the ratio λ(t)/wmin(t) rises from 15.5 at t = 0 to 23.8
at t = 0.5, then decreases monotonically to 1.02 at the steady state; the limit of this
ratio tending to 1 is read as a quantitative registration of the weighted Poincar´e constant
contracting with the entropy process, and the middle-stage rise is registered as a reading
fact, without asserting monotonicity. For the initial-data-locked uniform lower bound
k2
1wmin(0) = e−10 ≈4.54 × 10−5, the measured value at t = 0 is 15.5 times it, at t = 0.5
is 45.6 times it, and the steady limit 742.01 differs from it by about 2.5%. The uniform
lower bound holds throughout, but is not sharp; moreover, the exchange rate with respect
to the uniform lower bound diverges as t increases, which is precisely the numerical form
of the “non-sharpness” mentioned in 5.3.
5.2.3
Degeneration as ν Tends to Zero
For the initial data u0 = −sin x, the potential initial data are
φ(x, 0) = exp
(︂
−cos x
2ν
)︂
.
Its minimum is
φmin(0) = exp
(︃
−1
2ν
)︃
,
so
wmin(0) = exp
(︃
−1
ν
)︃
.
The uniform positive lower bound
λ(t) ≥k2
1wmin(0) = exp
(︃
−1
ν
)︃
degenerates super-exponentially to zero as ν →0.
When ν = 0, the Cole–Hopf
potential no longer exists, and the inviscid case has spectral gap closure at the shock
time t∗. Therefore, within the encoding of this paper, ν > 0 gives a uniform positive
lower bound, and the inviscid case ν = 0 closes at t∗; the two are compatible in the limit
ν →0. The role of viscosity here can be read as a switch from spectral closure to a
spectral positive lower bound; the quantitative critical scaling of the switch is not within
the conclusions of this chapter.
25


<!-- page 26 -->

5.3
Applicability Boundaries and Risk Statements
First, the lower bound in this chapter is robust but not sharp. It uses only the minimum
of the weight and the circular Poincar´e inequality, so it holds for all ν > 0 and all smooth
periodic initial data, but it does not characterize the exact constant of the steady limit.
Second, the definition of the spectral gap λ(t) depends on the continuous weighted
Laplacian Ltf = −(φ2f ′)′. The truncated Fourier basis in the numerical verification is
used only for finite-dimensional approximation, and the readings stabilize to the fourth
significant digit after K ≥150.
Third, the maximum principle gives that φmin is nondecreasing and φmax is nonin-
creasing, so wmin(t) is nondecreasing. The uniform positive lower bound λ(t) ≥k2
1wmin(0)
comes from this monotonicity and the Poincar´e inequality, and does not depend on the
monotonicity of the spectral gap itself.
Fourth, the degeneration as ν →0 only shows that the naive lower bound tends
to zero and is compatible with inviscid spectral gap closure. The critical scaling, the
exchange-rate function, and the exact spectral constant of the steady limit belong to a
finer characterization and are not within the scope of this chapter.
Fifth, the reverse direction “global regularity ⇐= spectral gap has a lower bound”
is a direct corollary of classical global regularity when ν > 0, and this chapter does not
present it as a new theorem. The contribution of this chapter is the forward lower-bound
construction: under the positivity of the Cole–Hopf potential, the maximum principle,
and the weighted Poincar´e inequality, the spectral gap is uniformly controlled by a positive
number locked by the initial data.
6
Phase Diagram Reading
6.1
Composition of the Phase Diagram
Chapters 4 and 5 give the main theorems for the inviscid and viscous cases, respectively.
Together they form a phase diagram. This phase diagram has two basic coordinates: the
position of time relative to the shock time, and the state of the spectral gap. The inviscid
case corresponds to viscosity coefficient ν = 0, and the viscous case corresponds to ν > 0.
All assertions of the phase diagram hold within the solvable singularity ground of the
Burgers equation, and do not extend to the Navier–Stokes equations.
The inviscid side uses the characteristic transport network of Chapter 3. For a fixed
integer N ≥2, the cell width is h = 2π/N. On 0 ≤t < t∗, the edge weights wj(t) are
all positive, and total weight is conserved: ∑︁wj(t) = 2π. The spectral gap λ2(t) is the
second eigenvalue of the combinatorial Laplacian of the weighted cycle graph. Chapter 4
proves:
m(t)λ2(CN) ≤λ2(t) ≤B(t),
m(t) = h(1 −γt) + R(t),
|R(t)| ≤3
2∥u′′
0∥∞th2,
26


<!-- page 27 -->

and the spectral gap retains a positive plateau at t∗, while closure is completed in the
form of failure of the spectral object definition at time tN, with tN = −1/u′
0(ξ∗) explicitly
given, tN > t∗, and tN →t∗(N →∞).
The viscous side uses the Cole–Hopf transformation and weighted Laplacian of Chap-
ter 5. When ν > 0, the potential function φ satisfies the periodic heat equation and
is globally positive and smooth.
The maximum principle gives that φmin(t) is non-
decreasing and φmax(t) is nonincreasing, so wmin(t) = φmin(t)2 is nondecreasing and
wmin(t) ≥wmin(0) > 0. The circular Poincar´e inequality gives
λ(t) ≥k2
1wmin(t) ≥k2
1wmin(0) > 0.
Thus when ν > 0, the spectral gap is uniformly controlled from below by a posi-
tive number locked by the initial data. The reverse direction, namely “if the spectral
gap has a uniform positive lower bound then global regularity”, is a direct corollary of
classical global regularity for the Burgers equation with ν > 0; the forward lower-bound
construction is the core reading on the viscous side.
6.2
Phase Diagram Reading on the Inviscid Side
The inviscid side is divided into three intervals. Figure 2 gives a compact picture of the
three time regimes and the squeezing window.
time t
spectral quantity
t∗
tN
B(t)
m(t) λ2(CN)
positive plateau of λ2(t)
definition fails
smooth: 0 ≤t < t∗
near shock: t →t∗−
after failure: t > tN
Legend. Blue curve: explicit upper bound B(t) from the squeezing theorem. Green curve:
explicit lower bound m(t) λ2(CN). Red segment: the observed positive plateau of λ2(t) at
t = t∗for fixed N. Dashed lines: the shock time t∗and the later failure time tN where an
edge weight changes sign and the discrete spectral object is no longer defined.
Figure 2: Schematic inviscid phase-diagram reading: squeezing window, shock time, positive
plateau, and later definition failure.
First, the smooth existence interval 0 ≤t < t∗. The characteristic map is strictly
increasing, all edge weights are positive, the network is connected, the combinatorial
Laplacian is positive semidefinite, and the spectral gap is positive and squeezed within
27


<!-- page 28 -->

an explicit window. The minimum edge weight m(t) is controlled by the cell containing
the minimum point of u′
0, compresses linearly with 1 −γt, and carries a C2 remainder.
Second, near the shock time t →t∗−. The two ends of the squeezing window compress
with 1−γt, but when 1−γt falls below the order h∥u′′
0∥∞t (in the specific example, order
h2), they are stopped by the discrete lower bound: λ2(t) tends to a positive plateau
(for initial data one the numerical limit is 2.14 × 10−4, see the plateau extrapolation
registration at the end of Appendix A.1.3; the measured reading at the last point t =
0.9999 is 2.204 × 10−4, already in the plateau region), and the upper end of the window
B(t) tends to 3.2 × 10−4. The spectral gap does not cross zero at t∗; t∗is the time when
the classical characteristic construction loses the circle diffeomorphism and the spatial
derivative blows up, while the failure of the spectral object is completed at the later
time tN: the edge weight of the cell containing ¯ξ changes sign, and the combinatorial
Laplacian loses positive semidefiniteness. tN is explicitly given and tN →t∗. Singularity
formation (t∗) and spectral object failure (tN) are two readings of the same structural
event in classical solution theory and in the discrete spectral object, and the difference
tN −t∗is of order O(h2) (for initial data one, (2π/N)2/6) and disappears as the partition
is refined.
Third, after crossing the failure time t > tN. Edge-weight sign change makes the
diagonal entries negative, and the spectral gap definition fails; the solution itself is still
given by the characteristic construction, ∥u(x, t)∥≤∥u0∥∞. The singularity is purely a
singularity of the transport structure.
6.3
Phase Diagram Reading on the Viscous Side
There is no shock formation on the viscous side. When ν > 0, the Cole–Hopf transforma-
tion linearizes the viscous Burgers equation into the heat equation, and the heat equation
has a global smooth solution under smooth periodic initial data. The basic reading on
the viscous side of the phase diagram is: global regularity holds, and the spectral gap
λ(t) has a uniform positive lower bound. This lower bound is given in two steps by the
monotonicity of the minimum weight and the weighted Poincar´e inequality, and is robust
but not sharp (5.3). As ν →0, for initial data u0 = −sin x, wmin(0) = exp(−1/ν) de-
generates super-exponentially to zero, compatible with the inviscid side at t∗. Viscosity
can be read as a switch from spectral closure to a spectral positive lower bound; the
quantitative critical scaling of the switch is an open problem.
6.4
Precise Meaning of Closure
“Spectral gap closure” in the inviscid phase diagram must be understood according to
the third item of the main statement of Chapter 4: it is not that λ2 crosses zero at t∗in a
fixed N discrete encoding—λ2(t∗) > 0, and the discrete minimum cell retains a positive
lower bound at t∗(for initial data one, m(t∗) = t∗h3/6 + O(h5)). Closure is failure of
the definition of the spectral object: edge weights change sign, positive semidefiniteness
is lost, and this occurs at the explicit time tN, with tN →t∗. In other words, the literal
form “spectral gap closure if and only if singularity formation” does not occur in a fixed
encoding (the premise “λ2 →0” never occurs), and degenerates to identically zero in the
continuous-limit reading; the form in which this correspondence holds is the conditional
28


<!-- page 29 -->

equivalence of Chapter 8: the limit of the failure time sequence is exactly the singularity
time.
6.5
Two Conditional Equivalences
The two main assertions of the phase diagram are stated as conditional equivalences, and
their respective conditions are explicitly registered in their chapters.
Inviscid side: singularity formation if and only if the spectral object fails. Precise
form: the failure time tN of the fixed encoding sequence satisfies tN →t∗(N →∞);
conversely, any time τN at which the edge weight of the cell containing ¯ξ changes sign
satisfies
τN = −1/u′
0(ξ∗N) →1/γ = t∗.
This equivalence holds within C2 periodic initial data, negative minimum derivative,
and the characteristic transport network encoding, and does not depend on the endpoint
exponent.
Viscous side: global regularity if and only if the spectral gap has a uniform positive
lower bound. The forward direction is given by the positivity of the Cole–Hopf potential,
the maximum principle, and the weighted Poincar´e inequality; the reverse direction is a
direct corollary of classical global regularity when ν > 0. The substantive contribution is
the forward explicit lower-bound construction.
The two equivalences together form a complete phase diagram on the Burgers ground:
on the inviscid side, spectral object failure and singularity formation synchronize at the
same structural event; on the viscous side, the uniform positive lower bound of the spectral
gap and global regularity synchronize.
6.6
Positioning of the Demonstrative Closed Loop
This phase diagram completes a demonstrative closed loop of the truncation program on
the Burgers ground: the spectral diagnostic protocol gives explicit squeezing, an explicit
failure time, and a conditional bidirectional reading on a solvable singularity ground.
No literature exclusivity is claimed here, nor is any new estimate for the Navier–Stokes
equations claimed. The Burgers equation is one of the few solvable grounds in singularity
theory, and the correspondence between the spectral gap and singularities can be made
completely explicit there; in systems where singularity theory is incomplete, the same
kind of relation can only be registered conditionally.
This positioning is consistent with the open boundaries of Chapter 7.
Encoding
dependence, rate openness, non-sharpness of the viscous lower bound, the critical scaling
as ν →0, and cross-encoding invariants all belong to the boundaries explicitly retained
by the current phase diagram.
6.7
Overview of the Numerical Verification Procedure
The role of the numerical protocol is to check finite-dimensional readings, not to carry
limit propositions.
If one needs to reproduce the phase-diagram readings in a finite-
dimensional environment, the following procedure can be used.
29


<!-- page 30 -->

Inviscid side: take periodic initial data u0, and construct the characteristic map
˜X(ξ, t) = ξ + tu0(ξ). Compute edge weights according to a uniform N-cell partition,
assemble the combinatorial Laplacian matrix of the weighted cycle graph, and take the
second eigenvalue λ2(t) by dense eigendecomposition. Compute m(t), λ2(CN), the lower
bound, and the arc-cut bound B(t) at multiple time points, and verify the squeezing
inequality. Perform logarithmic fitting of λ2(t) against 1 −γt, and compare the residuals
of pure power-law and plateau-power-law mixed fits. This fitting is used only to observe
finite-dimensional effective scaling; closure events and limit propositions are carried by
the proof in Chapter 4 and the two-layer reading in Chapter 8, and are not checked by
numerical fitting.
Viscous side: take ν > 0 and periodic initial data u0, and construct the potential
initial data φ(x, 0) = exp(−U0(x)/(2ν)). In the Fourier basis, damp each mode exactly
by exp(−νk2t) to obtain the semi-analytical solution φ(x, t). Compute φmin(t), φmax(t),
wmin(t). In the truncated Fourier basis |k| ≤K, construct the weighted Laplacian matrix
and take the smallest positive eigenvalue λ(t). Check λ(t) ≥k2
1wmin(t) ≥k2
1wmin(0).
Increase K and the grid number to confirm that the readings stabilize. This procedure
does not depend on public data sets and belongs to parameterized simulation verification.
6.8
Applicability Boundaries and Risk Statements
First, the phase diagram holds only for the Burgers equation. The inviscid side depends on
the characteristic construction and the explicit expression of the shock time; the viscous
side depends on the Cole–Hopf transformation and the maximum principle for the heat
equation. Neither provides new estimates for the Navier–Stokes equations.
Second, the inviscid spectral gap definition depends on characteristic cells and the
cycle graph encoding. Using an Eulerian grid, a Fourier-mode coupling graph, or another
discretization changes the specific constants, spectral gap readings, and rate window.
The structural candidate is that the two ends of squeezing are simultaneously linear in
the minimum transport scale and the failure time corresponds; its rigorous formulation
is not within the conclusions of this chapter.
Third, the endpoint exponent of the rate window requires additional local structural
assumptions. The general C2 case can only assert the squeezing window and the failure
time; C3 nondegeneracy gives a square-root-type upper bound. Degenerate cases are
analyzed separately.
Fourth, discrete effects at fixed N are significant near t∗. The crossover of the main
term and the remainder occurs when 1 −γt is of order h∥u′′
0∥∞t (in the specific example,
order h2); below the crossover order, the continuous parabolic scale gives way to the
discrete lower bound, and λ2 and B stop at a positive plateau.
Fifth, the viscous lower bound is robust but not sharp. λ(t) ≥k2
1wmin(0) gives a time-
independent positive lower bound, but does not characterize the exact spectral constant
of the steady limit, nor does it give the exact exchange rate between the naive lower
bound and the measured constant.
Sixth, the equivalence assertions in the phase diagram hold within their respective
encodings and assumptions. The conditional equivalence on the inviscid side holds within
C2 periodic initial data, negative minimum derivative, and the characteristic transport
network encoding; the regularity and uniform positive lower bound on the viscous side
hold under ν > 0 and smooth periodic initial data. Beyond these conditions, the phase-
30


<!-- page 31 -->

diagram readings need to be re-argued.
7
Open Boundaries and Honest Statements
This chapter delimits the scope of application of the conclusions of the whole paper,
the unresolved problems, and the boundaries that cannot be crossed. All boundaries
correspond one-to-one with the assumptions, proofs, and numerical verification protocols
of the preceding theorems.
7.1
Navier–Stokes Boundary
All conclusions of this paper are limited to the Burgers equation.
The inviscid side
depends on the characteristic map X(ξ, t) = ξ + tu0(ξ) and the explicit expression
of the shock time t∗= 1/γ; the viscous side depends on the Cole–Hopf transforma-
tion u = −2νφx/φ and the maximum principle for the heat equation.
These struc-
tures have no counterpart in the Navier–Stokes equations. This paper does not provide
any new estimate for the Navier–Stokes equations. The direct spectral-gap translation
of two-dimensional regularity and the failure of spectral lower-bound closure for three-
dimensional supercriticality belong to another class of problems and are outside the scope
of this paper. The Burgers equation is a solvable demonstrative ground in singularity
theory, not an approach to the Navier–Stokes equations.
7.2
Encoding Dependence Boundary
The definition of the inviscid spectral gap λ2(t) depends on the uniform N-cell partition
of label space and the cycle graph CN. Using an Eulerian grid, a Fourier-mode cou-
pling graph, or another discretization changes the edge weights, spectral gap constants,
squeezing constants, and rate window. The structural candidate across encodings is the
conditional form of the bidirectional logical structure: the correspondence between the
spectral object failure time and the singularity time, and “the two ends of squeezing are
simultaneously linear in the minimum transport scale”. The current rigorous formulation
requires establishing a coarse-graining map between the characteristic encoding and the
candidate encoding that preserves the minimum edge weight and cluster structure. This
paper does not claim that cross-encoding constants are invariant. The N-scan shows that
λ2 varies with N, and the constants are not invariants.
7.3
Rate Openness
The exact asymptotics of the inviscid side as t tends to t∗is unproved. Squeezing gives
the lower bound m(t)λ2(CN), with endpoint exponent 1. The upper-bound arc-cut fam-
ily gives a square-root-type endpoint exponent under an additional local nondegeneracy
assumption: u0 ∈C3 and u′′′
0 (¯ξ) > 0. With only C2, u′′
0(¯ξ) = 0 always holds, the neigh-
borhood of the minimum point can be arbitrarily flat, and the parabolic cluster scale is
31


<!-- page 32 -->

not guaranteed. In this case one only asserts the squeezing window itself and the con-
ditional bidirectional relation, and does not guarantee the specific endpoint exponent.
The effective scaling of numerical fitting lies between linear and square root, and the
plateau-power-law mixed residual is smaller, but this is a finite-dimensional observation.
Open problems include: whether the source of the plateau term is the h3 lower bound of
the discrete minimum cell or a continuous structure; whether the exponent universality
depends only on the local third-order nondegenerate quantity at the shock point; and
the cluster scale and window endpoint exponent in the degenerate case u′′′
0 (¯ξ) = 0 need
separate analysis.
7.4
Numerical Verification Boundary
The numerical verification of this paper is divided into two groups. Inviscid protocol: take
periodic initial data, construct the characteristic map, compute edge weights according
to uniform N cells, assemble the combinatorial Laplacian of the weighted cycle graph,
and take the second eigenvalue by dense eigendecomposition; compute the minimum edge
weight, uniform cycle spectral gap, lower bound, and arc-cut bound. Viscous protocol:
take ν > 0 and periodic initial data, construct the Cole–Hopf potential initial data, damp
each mode exactly by exp(−νk2t) in the Fourier basis to obtain a semi-analytical solution;
compute φmin, φmax, wmin, construct the weighted Laplacian matrix in the truncated
Fourier basis |k| ≤K, and take the smallest positive eigenvalue. Both groups are finite-
dimensional exact computations with no statistical error. The verification covers finite
N, finite time, and finite K, and does not replace proof. Monte Carlo-type checks are
not used here.
7.5
Status of Classical Facts
The external inputs of this paper are classical results: the method of characteristics,
the shock-time formula, the Cole–Hopf transformation, the maximum principle for the
heat equation, the circular Poincar´e inequality, and the Cheeger/Fiedler spectral graph
inequalities. These are all established facts, and their use in this paper is limited to
statement and assembly. The new content of this paper is: the definition of the spectral
object called the characteristic transport network; the inviscid conditional bidirectional
main relation and its explicit squeezing; and the viscous uniform positive lower-bound
construction. The status of classical facts is not changed by their use in this paper.
7.6
Non-sharpness of the Viscous Lower Bound and ν Tending
to Zero
The viscous spectral gap lower bound λ(t) ≥k2
1wmin(0) is robust but not sharp.
It
uses only the minimum of the weight and the lowest nonzero wavenumber on the circle,
holds for all ν > 0 and smooth periodic initial data, but does not characterize the exact
spectral constant of the steady limit, nor does it give the exact exchange rate between
the naive lower bound and the measured constant. As ν tends to zero, for initial data
u0 = −sin x, wmin(0) = exp(−1/ν) degenerates super-exponentially to zero, compatible
with the inviscid case at t∗where the spectral gap closes. Viscosity can be read as a
32


<!-- page 33 -->

switch from spectral closure to a spectral positive lower bound; the quantitative critical
scaling of the switch is an open problem.
7.7
Cross-Encoding Invariants
The conditional bidirectional logical structure holds within the characteristic cell encod-
ing. The cross-encoding invariant candidate is “the two ends of squeezing are simulta-
neously linear in the minimum transport scale” and the correspondence of failure times,
rather than specific constants. The rigorous path is to establish a coarse-graining map
between the characteristic encoding and the candidate encoding that preserves the min-
imum edge weight and cluster structure, and to prove that the bidirectional criterion is
preserved under the map. At present it is not claimed that this map has been established.
7.8
Risks and Limitations
First, all conditional equivalences hold within their respective assumptions: the inviscid
side requires C2 periodic, nonconstant, negative minimum derivative, and a fixed N
characteristic transport network encoding; the viscous side requires ν > 0 and smooth
periodic initial data.
Second, after the inviscid side crosses t∗, the definition of the
spectral gap as a nonnegative eigenvalue fails, and closure is completed in the form
of loss of positive semidefiniteness, not as λ2 exactly crossing zero at t∗in a fixed N
discrete encoding. Third, the endpoint exponent of the rate window depends on additional
nondegeneracy assumptions, and the general C2 case only guarantees the conditional
bidirectional relation. Fourth, there is a gap between the viscous lower bound and the
exact constant of the steady limit. Fifth, this paper does not provide new estimates
for the Navier–Stokes equations. The above boundaries are consistent with the claimed
scope of the preceding theorems.
8
Two-Layer Reading: Fixed Encoding and Contin-
uous Limit
8.1
Two Limit Paths
The spectral gap λ2(t) of the characteristic transport network depends simultaneously on
time and on the partition number N. The singularity time t∗is given by the continuous
theory, and the spectral object is given by the discrete encoding. Any statement connect-
ing “spectral gap closure” with “singularity formation” involves two limits: t →t∗and
N →∞. The core fact of this chapter is that these two limit paths do not commute, and
the content in each reading is different: the fixed encoding gives the failure event and the
explicit time, while the continuous limit gives the vanishing scaling of the spectral gap.
The bidirectional relation holds only after the two readings are arranged in layers.
33


<!-- page 34 -->

8.2
Continuous-Limit Reading: Vanishing of the Spectral Gap
Fix t < t∗, and let N →∞. The squeezing lower bound gives
λN
2 (t) ≥m(t)λ2(CN) = (2π)3(1 −γt)
N 3
(1 + o(1)).
On the other hand, take the single-cell arc A containing ¯ξ. Its two boundary edge
weights do not exceed
wmax(t) ≤h(1 + t∥u′
0∥∞),
so
λN
2 (t) ≤Q(A) = N(wa + wb)
N −1
= Ot(N −1).
Therefore for every fixed t < t∗, λN
2 (t) →0. The limiting spectral gap is identically
zero on the entire smooth interval: the singularity time t∗does not appear in the limiting
spectral object in the form “the spectral gap vanishes at some time”, because the spectral
gap is zero everywhere. The continuous limit alone provides no discriminative power; all
discriminative power of “closure” comes from the discrete structure. The numerical N-
scan (Appendix A.1.2) shows that the actual scaling in the window is N −3 (adjacent ratio
about 8), between the provable lower bound and the provable upper bound; its rigorous
formulation is registered together with E.1 and E.3.
8.3
Fixed-Encoding Reading: Positive Plateau and Failure Event
Fix N, and let t →t∗. By the third item of Main Theorem 1 and 4.2.4: ˜X(·, t∗) is still
strictly increasing (when the minimum point is isolated), all edge weights are strictly
positive,
0 < m(t)λ2(CN) ≤λ2(t) ≤(wj−1(t) + wj(t))
N
N −1,
and λ2(t) tends to a positive limit (for initial data one the numerical limit is λ2(t∗) =
2.14×10−4, m(t∗) = t∗h3/6+O(h5)), and the two ends of the window stop simultaneously
below the crossover order. The spectral gap is positive throughout, and “λ2 →0” does
not occur in this encoding.
Spectral gap closure is completed as a definition-failure event: the edge weight of the
cell containing ¯ξ changes sign at tN = −1/u′
0(ξ∗), tN > t∗, tN →t∗. Degenerate case
registration: if the minimum point of u′
0 is attained on an interval of positive length, then
at t∗a zero-weight edge appears first, the graph loses connectivity, and closure occurs in
the form of loss of connectivity; this case belongs to the same family of “failure of the
spectral object definition”, and for any partition its failure time still converges to t∗.
8.4
Conditional Form of the Bidirectional Theorem
Combining the two readings: the two literal readings of “λ2 →0 if and only if t →t∗”
are—within a fixed encoding, the reverse direction is false and the forward premise never
occurs; within the continuous limit, both directions degenerate to identically zero. The
34


<!-- page 35 -->

literal form cannot be salvaged and need not be: the form in which the bidirectional
relation holds is the correspondence between the failure time and the singularity time.
Conditional equivalence (the final form adopted in this paper). Let tN be the failure
time of the spectral object of the characteristic transport network (the time at which the
first edge weight of the cell containing ¯ξ changes sign). Then:
Forward.
The singularity time is t∗, and tN →t∗(N →∞), with convergence
rate determined by the local structure of u′
0 near ¯ξ (for initial data one, tN −t∗=
(2π/N)2/6 + O(N −4); in the general nondegenerate case, O(h2)).
Reverse. If the failure time τN of the encoding sequence satisfies τN →τ, then τ = t∗.
Proof idea: edge-weight sign change requires 1 + τNu′
0(ξ∗N) = 0 and that this cell is the
first to change sign, so u′
0(ξ∗N) is the minimum of u′
0 on the midpoint sampling grid of
the partition, ξ∗N is within 2h of the set of minimum points of u′
0, u′
0(ξ∗N) →−γ, and
hence τN →1/γ = t∗.
This equivalence holds within C2 periodic initial data, negative minimum derivative,
and the characteristic transport network encoding, and does not depend on the endpoint
exponent or third-order nondegeneracy.
It is a substantive bidirectional reading: all
discriminative power on the inviscid side is carried by “the failure time is explicit and
converges to the singularity time”.
8.5
Plateau as a Necessary Structure
The positive plateau of the fixed encoding is not an exception to the theorem, but a
necessary component of it: the spectral object remains positive definite at the singularity
time, and completes closure at tN by definition failure; the two facts together rewrite
“the spectral gap” from an asymptotic quantity of the continuous theory into an event
quantity of the discrete encoding. The numerical plateau c0 ≈1.8×10−4 (plateau-power-
law mixed fit in Appendix A.1.3) and the rate conjecture of E.1 are direct evidence that
“the fixed-encoding spectral gap does not vanish at the shock”.
Open problems are reformulated with the two-layer reading. First, the plateau limit:
the behavior of c0(N) := limt→t−
∗λN
2 (t) as N varies, whether it satisfies a scaling other
than c0(N) ∼C/N 3, and its connection with the cluster structure. Second, the crossover
scaling: whether there is a universal transition function within the crossover order at
which the two ends of the window are stopped by the discrete lower bound (h∥u′′
0∥∞t, in
the specific example h2). Third, the image of the failure event in the continuous limit:
whether there is a limiting object with the convergence of tN as its backbone, so that
“closure” obtains an encoding-independent event definition in the continuous theory. All
three are registered and do not affect the main theorems.
9
Conclusion
This paper establishes the correspondence between the spectral gap and singularity forma-
tion on the completely solvable singularity ground of the Burgers equation. The relation
is divided into inviscid and viscous sides, with an additional layer of limit-order analysis
running through both sides.
35


<!-- page 36 -->

9.1
Main Relation on the Inviscid Side
Let the periodic initial data u0 belong to C2, be nonconstant, and have negative minimum
derivative. Write
γ = −min u′
0 > 0,
and let the shock time be t∗= 1/γ.
Fix an integer N ≥2, and construct the
characteristic transport network according to Chapter 3. On 0 ≤t ≤t∗, the spectral gap
λ2(t) satisfies the explicit squeezing
m(t)λ2(CN) ≤λ2(t) ≤B(t),
the minimum edge weight satisfies
m(t) = h(1 −γt) + O(h2),
and λ2(t) has a positive lower bound on [0, t∗], with λ2(t∗) > 0. Spectral gap closure
is completed in the form of failure of the spectral object definition: the cell containing
the shock point folds back at the explicit time
tN = −1/u′
0(ξ∗),
the edge weight changes sign, the combinatorial Laplacian loses positive semidefinite-
ness, tN > t∗, and tN →t∗. After crossing the failure time, the solution itself remains
bounded,
∥u(x, t)∥≤∥u0∥∞,
and the singularity is purely a singularity of the transport structure.
9.2
Applicability Boundary of the Endpoint Exponent
The endpoint exponent of the squeezing lower bound is 1. The square-root-type endpoint
exponent of the upper bound requires the nondegeneracy assumptions C3 and u′′′
0 (¯ξ) > 0;
the general C2 case only asserts the squeezing window and the failure time. The exact
asymptotics is an open problem and does not affect the main relation.
9.3
Uniform Positive Lower Bound on the Viscous Side
Let ν > 0, and let the initial data be smooth and periodic. After the Cole–Hopf transfor-
mation, the potential function φ is globally positive and smooth; the maximum principle
gives that wmin(t) is nondecreasing, and the weighted Poincar´e inequality gives
λ(t) ≥k2
1wmin(t) ≥k2
1wmin(0) > 0.
The reverse direction is directly given by classical global regularity.
As ν →0,
wmin(0) = exp(−1/ν) degenerates super-exponentially, compatible with the inviscid side
structure.
36


<!-- page 37 -->

9.4
Two-Layer Reading and Conditional Equivalence
The two limit paths t →t∗and N →∞do not commute: in the continuous limit the
spectral gap is identically zero on the entire smooth interval, while in the fixed encoding
the spectral gap retains a positive plateau and completes closure by definition failure
at tN. The bidirectional relation holds in conditional form: the limit of the spectral
object failure time sequence is exactly the singularity time, and the reverse direction
is guaranteed by the convergence of the midpoint of the first sign-changing cell to the
set of minimum points (Chapter 8).
This is the final formulation of this paper: the
precise meaning in which “bidirectional correspondence between spectral gap closure and
singularity formation” holds on the Burgers ground.
9.5
Risks and Limitations
First, the inviscid main relation requires C2 periodic initial data, negative minimum
derivative, and the characteristic transport network encoding; the usual case of an isolated
minimum point holds, and the degenerate form of an interval-type minimum point closes
by loss of connectivity, registered in 8.3. Second, the endpoint exponent depends on the
additional C3 nondegeneracy assumption. Third, discrete effects at fixed N are significant
near t∗, with crossover order h∥u′′
0∥∞t (in the specific example, h2). Fourth, the viscous
lower bound is not sharp, and there is a gap between it and the exact constant of the
steady limit. Fifth, all conclusions are limited to the Burgers equation; the Navier–Stokes
equations are outside the scope of this paper.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Burgers, J. M. “A Mathematical Model Illustrating the Theory of Turbulence.” In
Advances in Applied Mechanics, edited by R. von Mises and T. von K´arm´an, 171–
199. Vol. 1. New York: Elsevier, 1948.
[2] Hopf, Eberhard. “The Partial Differential Equation ut + uux = µuxx.” Communica-
tions on Pure and Applied Mathematics 3, no. 3 (1950): 201–230.
[3] Cole, Julian D. “On a Quasi-Linear Parabolic Equation Occurring in Aerodynamics.”
Quarterly of Applied Mathematics 9, no. 3 (1951): 225–236.
[4] Lax, Peter D. “Hyperbolic Systems of Conservation Laws II.” Communications on
Pure and Applied Mathematics 10, no. 4 (1957): 537–566.
37


<!-- page 38 -->

[5] Lax, Peter D. Hyperbolic Systems of Conservation Laws and the Mathematical The-
ory of Shock Waves. SIAM Regional Conference Series in Applied Mathematics, no.
11. Philadelphia: SIAM, 1973.
[6] Courant, Richard, and David Hilbert. Methods of Mathematical Physics. Vol. 1. New
York: Interscience, 1953.
[7] Cheeger, Jeff. “A Lower Bound for the Smallest Eigenvalue of the Laplacian.” In
Problems in Analysis, edited by R. C. Gunning, 195–199. Princeton: Princeton
University Press, 1970.
[8] Fiedler, Miroslav. “Algebraic Connectivity of Graphs.” Czechoslovak Mathematical
Journal 23, no. 2 (1973): 298–305.
[9] Chung, Fan R. K. Spectral Graph Theory. CBMS Regional Conference Series in
Mathematics, no. 92. Providence, RI: AMS, 1997.
[10] Strang, Gilbert, and George J. Fix. An Analysis of the Finite Element Method.
Englewood Cliffs, NJ: Prentice-Hall, 1973.
[11] Whitham, G. B. Linear and Nonlinear Waves. New York: Wiley-Interscience, 1974.
[12] Evans, Lawrence C. Partial Differential Equations. 2nd ed. Graduate Studies in
Mathematics, no. 19. Providence, RI: AMS, 2010.
[13] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation A: A Unified Cri-
terion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo, 2026.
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
38


<!-- page 39 -->

[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
Appendix A: Machine-Check Protocol and Results
This appendix registers the complete protocols and readings of two groups of numerical
verification. Both protocols are finite-dimensional exact computations and contain no
statistical error. Protocol one verifies the squeezing inequality, failure time, and rate
scaling of the inviscid case; protocol two verifies the maximum principle and uniform
positive lower bound of the viscous case. Any standard numerical environment executing
the steps of this appendix should obtain the same results.
A.1 Protocol One: Numerical Verification of the Inviscid Condi-
tional Bidirectional Main Relation
A.1.1 Construction Conventions
Take the periodic circle with circumference L = 2π. Make a uniform N-cell partition
of label space, with cell width h = 2π/N.
Cell j is the interval [jh, (j + 1)h], j =
0, 1, . . . , N −1. Center-point grid: cell centers are located at (j + 1/2)h.
Take the characteristic map as the real-line lift:
Initial data one: u0(ξ) = −sin ξ, then
˜X(ξ, t) = ξ −t sin ξ.
Initial data two: u0(ξ) = −(sin ξ + 1
2 sin 2ξ), then
˜X(ξ, t) = ξ −t(sin ξ + 1
2 sin 2ξ).
Both satisfy
˜X(ξ + 2π, t) = ˜X(ξ, t) + 2π.
Edge weights are defined as
wj(t) = ˜X((j + 1)h, t) −˜X(jh, t).
When t is less than the shock time t∗, ˜X is strictly increasing, all edge weights are
positive, and
N−1
∑︂
j=0
wj(t) = 2π.
39


<!-- page 40 -->

Connect node j and j + 1 with edge weight wj, joining end to end into a cycle. The
quadratic form of the combinatorial Laplacian L is
∑︂
j
wj(fj+1 −fj)2,
with indices modulo N. The spectral gap λ2 is the second smallest eigenvalue of L,
obtained by dense eigensolving.
The algebraic connectivity of the uniform cycle CN is
λ2(CN) = 2(1 −cos(2π/N)).
The upper bound B is the minimum cut quotient over all arcs consisting of k consec-
utive cells. For an arc A, let its two boundary edge weights be wa and wb, and define
Q(A) = N(wa + wb)
k(N −k) ,
B = min
A Q(A).
A.1.2 Squeezing Verification
Initial data one: u0 = −sin ξ, shock time t∗= 1, N = 64. The squeezing inequality
m(t)λ2(CN) ≤λ2(t) ≤B(t)
has the following readings at four points.
t = 0.90: λ2 = 5.801×10−4, m = 9.959×10−3, lower bound mλ2(CN) = 9.591×10−5,
upper bound B = 4.741 × 10−3.
t = 0.95: λ2 = 4.943 × 10−4, m = 5.058 × 10−3, lower bound = 4.872 × 10−5, upper
bound B = 3.335 × 10−3.
t = 0.99: λ2 = 3.634 × 10−4, m = 1.138 × 10−3, lower bound = 1.096 × 10−5, upper
bound B = 1.449 × 10−3.
t = 0.999: λ2 = 2.613 × 10−4, m = 2.556 × 10−4, lower bound = 2.462 × 10−6, upper
bound B = 5.194 × 10−4.
All four points satisfy the squeezing inequality.
λ2 decreases monotonically from
5.801 × 10−4 to 2.613 × 10−4.
Initial data two: u0 = −(sin ξ+ 1
2 sin 2ξ), minimum derivative −2, shock time t∗= 0.5,
N = 64. Five-point readings are as follows.
t = 0.20: λ2 = 8.245 × 10−4, m = 5.906 × 10−2, lower bound = 5.688 × 10−4, upper
bound B = 9.833 × 10−3.
t = 0.28: λ2 = 7.565 × 10−4, m = 4.342 × 10−2, lower bound = 4.181 × 10−4, upper
bound B = 8.858 × 10−3.
t = 0.35: λ2 = 6.819 × 10−4, m = 2.973 × 10−2, lower bound = 2.863 × 10−4, upper
bound B = 8.004 × 10−3.
t = 0.42: λ2 = 5.822 × 10−4, m = 1.604 × 10−2, lower bound = 1.545 × 10−4, upper
bound B = 7.151 × 10−3.
t = 0.49: λ2 = 3.974 × 10−4, m = 2.349 × 10−3, lower bound = 2.262 × 10−5, upper
bound B = 3.251 × 10−3.
All five points satisfy the squeezing inequality.
40


<!-- page 41 -->

N-scan: initial data one, N = 32, 64, 128, 256, all verified at t = 0.9 and t = 0.99. λ2
scales as N −3. At t = 0.9, λ2 is successively 4.631 × 10−3, 5.801 × 10−4, 7.255 × 10−5,
9.070 × 10−6, with adjacent ratios about 8. The N-dependence of the spectral gap is a
direct reading of encoding dependence. All readings of the main example N = 64 are
unchanged under the N-scan.
A.1.3 Rate Scaling
Initial data one, N = 64, spectral gap readings at six time points are as follows.
t = 0.9: λ2 = 5.801 × 10−4.
t = 0.95: λ2 = 4.943 × 10−4.
t = 0.99: λ2 = 3.634 × 10−4.
t = 0.995: λ2 = 3.265 × 10−4.
t = 0.999: λ2 = 2.613 × 10−4.
t = 0.9999: λ2 = 2.204 × 10−4.
Logarithmic fit: ln λ2 = −7.209 + 0.1413 ln(1 −t), effective scaling exponent about
0.14, between the linear lower bound given by squeezing (exponent 1) and the square-
root-type upper bound (exponent 1/2). The plateau-power-law mixed fit λ2 ≈1.82 ×
10−4 +8.74×10−4(1−t)0.342 has a residual significantly smaller than the pure power law.
The exact asymptotics is an open problem, and rate openness does not affect the closure
event and failure time.
Plateau limit registration. The two limit values cited in the main text 4.4, 6.2, and
8.3—the numerical limit of λ2(t) as t →t∗−, about 2.14 × 10−4, and the corresponding
limit of B(t), about 3.2×10−4—are not independent new measurements, but are registered
by joint extrapolation from the last two readings (2.613× 10−4 at t = 0.999, 2.204× 10−4
at t = 0.9999) and the above plateau-power-law fit; the final window table in Appendix
C.5 gives the last two measured rows on which this extrapolation is based. The two values
are used only to describe the order of magnitude of the plateau and do not participate in
any proof of a theorem or in the determination of the closure event.
A.2 Protocol Two: Numerical Verification of the Viscous Uni-
form Lower Bound
A.2.1 Solver Conventions
Viscosity coefficient ν = 0.1, initial data u0 = −sin x. The potential initial data are
φ(x, 0) = exp
(︂
−cos x
2ν
)︂
= exp(−5 cos x).
The heat equation φt = νφxx is solved semi-analytically on a 4096 grid by the Fourier
method: each Fourier mode is exactly damped by exp(−νk2t), with no time-discretization
error. Inverse transform gives φ(x, t).
The spectral gap is computed according to the continuous weighted Laplacian operator
Ltf = −(φ2f ′)′:
λ(t) = min
{︃∫︁
φ2(f ′)2 dx
∫︁
f 2 dx
: f periodic, zero-mean, f̸ ≡0
}︃
.
41


<!-- page 42 -->

In the truncated Fourier basis |k| ≤K, a dense Hermitian matrix is constructed,
and the smallest positive eigenvalue is taken. Convergence checks: readings for K =
150, 300, 512 agree to the fourth significant digit; readings for grids 1024, 4096, 8192 agree
completely.
A.2.2 Results
The complete readings at eight times are as follows. In the table, φmin is the minimum
of the potential, φmax is the maximum, wmin = φ2
min, and λ is the spectral gap.
t = 0: φmin = 6.738×10−3, φmax = 1.484×102, wmin = 4.540×10−5, λ = 7.045×10−4,
λ ≥wmin holds.
t = 0.5: φmin = 9.324×10−3, φmax = 1.215×102, wmin = 8.693×10−5, λ = 2.070×10−3,
λ ≥wmin holds.
t = 1: φmin = 1.644×10−2, φmax = 1.056×102, wmin = 2.704×10−4, λ = 9.674×10−3,
λ ≥wmin holds.
t = 2: φmin = 9.582 × 10−2, φmax = 8.668 × 101, wmin = 9.181 × 10−3, λ = 0.3521,
λ ≥wmin holds.
t = 5: φmin = 2.231, φmax = 6.173 × 101, wmin = 4.979, λ = 62.65, λ ≥wmin holds.
t = 10: φmin = 9.973, φmax = 4.579 × 101, wmin = 9.947 × 101, λ = 405.9, λ ≥wmin
holds.
t = 20: φmin = 20.66, φmax = 3.384 × 101, wmin = 4.270 × 102, λ = 694.9, λ ≥wmin
holds.
t = 50: φmin = 26.91, φmax = 27.57, wmin = 7.241 × 102, λ = 741.9, λ ≥wmin holds.
Three readings.
First, the maximum principle holds pointwise: φmin is nondecreasing, increasing from
6.738 × 10−3 to 26.91; φmax is nonincreasing, decreasing from 1.484 × 102 to 27.57.
Second, the spectral gap increases monotonically to near the steady value. At t = 50,
λ = 741.9. The circular average of the steady potential is I0(5) = 27.2399, and the steady
limiting spectral gap is I0(5)2 = 742.0106; the distance of the reading at t = 50 from the
steady value is 0.12.
Third, exchange rate between the naive lower bound and the measured value. At
t = 0, the lower bound is k2
1wmin(0) = e−10 ≈4.54 × 10−5, and the measured value is
7.045 × 10−4, about 15.5 times the lower bound. At the steady limit, the measured value
742.01 differs from the lower bound about 724 by about 2.5%. The lower bound holds
uniformly, but is not sharp.
A.3 Reproduction Guidelines
Protocol one: reconstruct the edge weights and combinatorial Laplacian matrix according
to the construction conventions of A.1.1 in any standard environment, perform dense
eigendecomposition, and all readings of A.1.2 and A.1.3 should be reproduced.
The
arc-cut bound is the minimum of the quotient over all arcs according to A.1.1.
Protocol two: the Fourier mode damping exp(−νk2t) has no discretization error in the
semi-analytical sense. The spectral gap matrix entries are kl ˆwl−k, where ˆw is the Fourier
coefficient of the weight function. The readings stabilize after truncation K ≥150. Both
protocols are finite-dimensional exact computations with no statistical error.
42


<!-- page 43 -->

A.4 Description of Key Algorithms
The core algorithm of the inviscid protocol is as follows.
Input: periodic initial data u0, partition number N, time t.
Step one: compute h = 2π/N, and for j = 0 to N−1, compute ˜X(jh, t) = jh+tu0(jh).
Step two: for j = 0 to N −1, compute edge weights wj = ˜X((j + 1)h, t) −˜X(jh, t).
Step three: assemble the N × N combinatorial Laplacian matrix L. Diagonal entries
Ljj = wj−1 + wj, off-diagonal entries Lj,j+1 = −wj, Lj,j−1 = −wj−1, and all others zero.
Step four: perform dense eigendecomposition of L, and take the second smallest
eigenvalue λ2.
Step five:
compute m = minj wj, λ2(CN) = 2(1 −cos(2π/N)), lower bound =
mλ2(CN).
Step six: for each consecutive k-cell arc, compute boundary edge weights wa, wb,
quotient Q = N(wa + wb)/(k(N −k)), and take the minimum to obtain B.
The core algorithm of the viscous protocol is as follows.
Input: viscosity coefficient ν, initial data u0, time t, truncation K.
Step one: construct the potential initial data φ(x, 0) = exp(−U0(x)/(2ν)), where U0
is a periodic primitive of u0. Discretize on the grid.
Step two: perform Fourier transform of φ to obtain mode coefficients. For each mode
k, multiply by exp(−νk2t). Inverse transform gives φ(x, t).
Step three: compute φmin = minx φ(x, t), φmax = maxx φ(x, t), wmin = φ2
min.
Step four: in the truncated Fourier basis |k| ≤K, construct the weighted Laplacian
matrix with entries kl ˆwl−k, where ˆw is the Fourier coefficient of φ2. Take the smallest
positive eigenvalue λ.
Step five: check λ ≥wmin, and record the readings.
Appendix B: Formal Details of the Characteristic Trans-
port Network Construction
This appendix gives the formal construction of the characteristic transport network, the
mean-value form of edge weights, the explicit remainder control of the minimum edge
weight, and the folding behavior after crossing the shock time.
B.1 Partition and Coordinate Conventions
The circumference is L = 2π. The circumferential coordinate ξ is 2π-periodic, and the
direction of increasing ξ is the positive direction of the cycle. N is a positive integer, and
the cell width is h = L/N. The cells are
Ij = [jh, (j + 1)h],
j = 0, 1, . . . , N −1.
Node j corresponds to cell Ij, and node j is connected to j + 1, with indices modulo
N, joining end to end into a cycle CN. This is a center-point grid: the cell center is
located at (j + 1/2)h, and the distance from any coordinate to the nearest cell center
does not exceed h/2.
43


<!-- page 44 -->

B.2 Lift of the Characteristic Map and Edge Weights
The smooth solution of the inviscid Burgers equation is given by the characteristic con-
struction. The characteristic map
X(ξ, t) = ξ + tu0(ξ)
sends a label ξ to ξ + tu0(ξ). To compute elongation on the circle, take the lift
˜X(ξ, t) = ξ + tu0(ξ),
which satisfies
˜X(ξ + 2π, t) = ˜X(ξ, t) + 2π.
This lift is continuous and uniquely determined up to an additive integer constant.
The incremental reading of elongation is independent of the added constant.
Edge weights are defined as
wj(t) = ˜X((j + 1)h, t) −˜X(jh, t).
When t is less than the shock time t∗, the derivative of ˜X,
˜Xξ(ξ, t) = 1 + tu′
0(ξ),
is positive everywhere, ˜X is strictly increasing, and all wj > 0.
Zero-crossing rule: when the image of a cell crosses an angle zero, i.e. when the value
of ˜X crosses an integer multiple of 2π, the elongation is counted as the sum of its two
segments. Under this lift the rule is automatic: wj is the lifted increment, and the sum
of the two elongations of a cell crossing the cut is exactly its lifted increment, with no
separate repair needed.
B.3 Explicit Form of the Cycle-Graph Laplacian
The combinatorial Laplacian of the weighted cycle graph is determined by the quadratic
form
⟨f, Lf⟩=
∑︂
j
wj(fj+1 −fj)2,
with indices modulo N. The matrix entries are
Ljj = wj−1 + wj,
Lj,j+1 = −wj,
Lj,j−1 = −wj−1,
and all other entries zero. The spectral gap λ2 is the second smallest eigenvalue of L.
When all weights are 1, it degenerates to the algebraic connectivity of the uniform cycle
CN,
λ2(CN) = 2(1 −cos(2π/N)).
Variational characterization: λ2 equals the minimum of
44


<!-- page 45 -->

∑︁
j wj(fj+1 −fj)2
∑︁
j f 2
j
over zero-mean nonzero vectors.
B.4 Derivation of the Mean-Value Form of Edge Weights
Theorem (mean-value form of edge weights). Let u0 be C2 periodic initial data. For each
cell Ij, there exists ξ∗j ∈Ij such that
wj(t) = h(1 + tu′
0(ξ∗j)).
Proof:
˜X(·, t) is continuous on Ij and differentiable in its interior, with derivative
1 + tu′
0. By the integral mean value theorem,
wj = ˜X((j + 1)h) −˜X(jh) = h(1 + tu′
0(ξ∗j))
for some ξ∗j ∈Ij. This proves the statement.
B.5 Corollary on the Form of the Minimum Edge Weight
Let
min u′
0 = −γ < 0,
and let the shock time be
t∗= 1/γ.
Let ¯ξ be a minimum point of u′
0. Let
m(t) = min
j
wj(t).
Then
m(t) = h(1 −γt) + O(N −2),
and the remainder coefficient does not exceed
3
2∥u′′
0∥∞th2.
Proof: take the cell containing ¯ξ, whose midpoint ξ∗is at distance from ¯ξ no greater
than the cell width plus the center offset, i.e.
|ξ∗−¯ξ| ≤3
2h.
By C2 control,
|u′
0(ξ∗) −u′
0(¯ξ)| ≤∥u′′
0∥∞|ξ∗−¯ξ| ≤3
2∥u′′
0∥∞h.
45


<!-- page 46 -->

Multiplying by th gives the remainder. The edge weights of the remaining cells are
no smaller than that of this cell up to higher order. This proves the statement.
B.6 Fine Reading and Positive Lower Bound at the Shock Time
For the specific initial data one u0 = −sin ξ, ∥u′′
0∥∞= 1. Direct Taylor expansion of sin
gives
m(t) = h(1 −t) + th3/6 + O(h5),
and the remainder is actually O(N −3). The O(N −2) registered in the corollary is only
a general safe order depending on C2, and the two orders do not conflict.
At the shock time,
m(t∗) = t∗h3/6 + O(h5) > 0.
That is, the discrete minimum cell still retains a positive width lower bound at the
shock time. The spectral gap therefore does not close by exactly crossing zero at t∗, but
closes by the minimum cell folding back, the edge weight changing sign, and the Laplacian
losing positive semidefiniteness.
B.7 Folded Cells After Crossing the Shock Time
When t > t∗,
1 + tu′
0(¯ξ) = 1 −γt < 0.
The image of the cell containing ¯ξ folds back, and the edge weight
wj = h(1 + tu′
0(ξ∗j)) < 0.
The combinatorial Laplacian quadratic form takes negative values on vectors sup-
ported on the two endpoint nodes of this cell, and positive semidefiniteness is lost. The
boundedness of the solution itself is a direct reading of the characteristic construction:
velocity is conserved along characteristics, and its values always lie within the range of
the initial data. The complete form of spectral gap closure is: the positive lower-bound
squeezing persists until t∗, and after crossing it is completed by loss of positive semidef-
initeness, while the amplitude remains bounded. The singularity is purely a singularity
of the transport structure.
B.8 Numerical Verification Procedure
If one needs to reproduce the formal details of this appendix in a finite-dimensional
environment, the following procedure can be used.
Step one: take periodic initial data u0, compute min u′
0 = −γ, and the shock time
t∗= 1/γ.
Step two: construct the lift ˜X(ξ, t) according to B.2, and compute edge weights wj
according to uniform N cells.
46


<!-- page 47 -->

Step three: assemble the combinatorial Laplacian matrix according to B.3, and take
the second eigenvalue λ2 by dense eigendecomposition.
Step four: compute the minimum edge weight m(t), compare with h(1 −γt), and
verify the remainder bound.
Step five: for specific initial data, compute higher-order terms of the Taylor expansion
and verify the fine reading m(t) = h(1 −t) + th3/6.
Step six: when t > t∗, check the sign of the edge weight of the cell containing ¯ξ, and
confirm folding and loss of positive semidefiniteness.
This procedure is a finite-dimensional exact computation and does not depend on
public data sets.
Appendix C: Explicit Computation of the Rate Win-
dow
C.1 Source of the Arc-Cut Bound
For any arc A consisting of k consecutive cells, 1 ≤k ≤N −1, let its two boundary edge
weights be wa and wb. Take the test vector f as follows:
on A, take fj = N −k;
on the complementary arc, take fj = −k.
Then this vector is zero-mean, because
k(N −k) + (N −k)(−k) = 0.
The denominator is
∑︂
j
f 2
j = k(N −k)2 + (N −k)k2 = k(N −k)[(N −k) + k] = k(N −k)N.
In the numerator only the two boundary edges of A contribute differences, because
the internal nodes of A have the same value and the internal nodes of the complementary
arc also have the same value. The difference at the boundary is
(N −k) −(−k) = N.
Therefore
∑︂
j
wj(fj+1 −fj)2 = waN 2 + wbN 2 = N 2(wa + wb).
The Rayleigh quotient is
N 2(wa + wb)
k(N −k)N = N(wa + wb)
k(N −k)
= Q(A).
By the variational characterization of the spectral gap, λ2 does not exceed this quo-
tient. Taking the minimum over all arcs A gives
47


<!-- page 48 -->

B(t) = min
A Q(A),
and λ2(t) ≤B(t). This bound is an elementary form of the Cheeger-type inequality
for weighted cycle graphs, and its scope of use is limited to this explicit family of test
vectors.
C.2 Cluster Structure Near the Shock
Let u0 belong to C3(T) and be periodic.
Let ¯ξ be a minimum point of u′
0, and by
translation take ¯ξ = 0. By minimality,
u′
0(0) = −γ,
where
γ = −min u′
0 > 0,
and the shock time is
t∗= 1/γ.
Since 0 is a minimum point of u′
0, the first-order necessary condition gives
u′′
0(0) = 0.
Therefore u′′
0(0) cannot be taken as a nonzero curvature parameter. The quantity
controlling the parabolic scale of the neighborhood of the minimum point is the third
derivative. Assume nondegeneracy:
u′′′
0 (0) > 0.
Write
κ2 = u′′′
0 (0) > 0.
Taylor expansion gives
u′
0(ξ) = −γ + κ2
2 ξ2 + o(ξ2).
When κ2 > 0, the neighborhood of the minimum point has a nonzero quadratic term,
and the parabolic scale is controlled by κ2. If κ2 = 0 or higher derivatives are degenerate,
the neighborhood of the minimum point may be flatter, and higher-order information
or non-polynomial flatness assumptions are needed; the parabolic scale and endpoint
exponent must be analyzed separately.
Edge-weight expansion. For cell Ij, by the integral mean value theorem, there exists
ξ∗j ∈Ij such that
wj(t) = h(1 + tu′
0(ξ∗j)).
Substituting the Taylor expansion of u′
0:
48


<!-- page 49 -->

wj(t) = h(1 −γt) + htκ2
2 ξ2
∗j + o(ξ2
∗j).
Low-weight cells are determined by the balance of the two terms:
htκ2
2 ξ2 ∼h(1 −γt).
Hence
ξ ∼
√︃
2(1 −γt)
tκ2
.
The cluster radius contracts according to the parabolic scale √1 −γt. The number
of cells in the cluster is
k∗≈
√︁
2(1 −γt)/(tκ2)
h
.
Measured readings: initial data one u0 = −sin ξ, γ = 1, κ2 = u′′′
0 (0) = 1, N = 64,
and the optimal arc is taken from the arc-cut bound computation:
t = 0.9: optimal arc length k∗= 9, parabolic scale prediction
√︁
2(1 −t)/t/h ≈4.8;
t = 0.95: k∗= 7, prediction ≈3.3;
t = 0.99: k∗= 3, prediction ≈1.4;
t = 0.995: k∗= 3, prediction ≈1.0;
t = 0.999: k∗= 1, prediction ≈0.32;
t = 0.9999: k∗= 1, prediction ≈0.10.
The discrete rounding of the cluster width makes the measured arc length on the
small-t side about twice the continuous prediction (the arc contains cells on both sides),
and in the limit t →t∗the prediction and measurement converge to a single cell at the
same order.
C.3 Upper-Bound Asymptotics and Constants
Take the cluster boundary ξ∗such that the two terms of the expansion are of the same
order; the boundary edge weights satisfy
wa ≈wb ≈2h(1 −γt).
Substituting into the cut quotient and taking k = k∗≪N:
B ≈N · 4h(1 −γt)
k∗· N
= 4h(1 −γt)
k∗
= 4h2(1 −γt)
√︄
tκ2
2(1 −γt) = 2
√
2 κh2√︁
t(1 −γt).
Here
κ2 = u′′′
0 (0),
κ =
√︁
u′′′
0 (0).
This asymptotic formula holds only in the nondegenerate case κ2 > 0. If κ2 = 0
or higher-order degeneracy occurs, the parabolic scale changes, and the square-root-type
upper bound must be re-derived.
49


<!-- page 50 -->

Initial data one u0 = −sin ξ, γ = 1, κ2 = 1, N = 64, h = 2π/64:
asymptotic form
B(t) ∼2
√
2 h2√︁
t(1 −t),
asymptotic constant 2
√
2 h2 ≈2.726 × 10−2.
Measured constant B/
√︁
t(1 −t):
t = 0.9: about 1.58 × 10−2;
t = 0.95: about 1.53 × 10−2;
t = 0.99: about 1.46 × 10−2;
t = 0.995: about 1.57 × 10−2;
t = 0.999: about 1.64 × 10−2.
The measured constant approaches the asymptotic constant from below. There are
two sources of deviation: the h3 remainder of the cluster-boundary cells; and the discrete
rounding of the cluster width. In the interval where 1 −t is larger than order h2, the
power law 1/2 is stable.
Near-shock correction. When 1 −γt falls below order h2, the h3 remainder of the
minimum cell exceeds the main term h(1 −γt), and the pure square-root asymptotics
gives way to the discrete lower bound. The measured B = 3.40 × 10−4 at t = 0.9999
already includes this correction. The exact discrete asymptotics in this small interval is
registered as an open problem.
C.4 Lower Bound
The lower bound is
m(t)λ2(CN).
By the explicit form of the minimum edge weight:
m(t) = h(1 −γt) + O(N −2).
Uniform cycle spectral gap:
λ2(CN) = 2(1 −cos(2π/N)) = (2π/N)2(1 + O(N −2)).
The product is
LB(t) = h(1 −γt)(2π/N)2(1 + o(1)) = (2π)3(1 −γt)
N 3
(1 + o(1)).
Initial data one, N = 64, asymptotic constant (2π)3/N 3 ≈9.462 × 10−4.
Measured:
t = 0.9: LB = 9.591 × 10−5, asymptotic prediction 9.462 × 10−5, deviation about
1.4%;
t = 0.999: LB = 2.462 × 10−6, prediction 9.462 × 10−7, the deviation comes from
the contribution of the h3 remainder of m at the same order, and is within the expected
range of the fine reading of the minimum edge weight.
50


<!-- page 51 -->

C.5 Window Summary Table
t = 0.9: lower bound LB = 9.591 × 10−5, measured λ2 = 5.801 × 10−4, upper bound B =
4.741 × 10−3, measured position in the middle-upper part of the window.
t = 0.95: LB = 4.872 × 10−5, λ2 = 4.943 × 10−4, B = 3.335 × 10−3, middle.
t = 0.99: LB = 1.096 × 10−5, λ2 = 3.634 × 10−4, B = 1.449 × 10−3, middle-upper.
t = 0.995: LB = 6.238 × 10−6, λ2 = 3.265 × 10−4, B = 1.110 × 10−3, middle-upper.
t = 0.999: LB = 2.462 × 10−6, λ2 = 2.613 × 10−4, B = 5.194 × 10−4, upper.
t = 0.9999: LB = 1.613 × 10−6, λ2 = 2.204 × 10−4, B = 3.402 × 10−4, upper.
Window properties. The statement that the two ends are respectively linear in (1−γt)
(lower bound) and √1 −γt (upper bound) holds only in the interval where 1 −γt is
larger than order h2 (in general C2, order h∥u′′
0∥∞t). The measured width ratio B/LB
is successively 49.4, 68.5, 132.3, 177.9, 211.0, 211.0: the trend of increasing as the shock
is approached holds, but below the crossover order it is stopped by the discrete lower
bound at about 211. The continuous-scale form gives a divergence rate higher than the
measured one; this paper does not fit the width ratio by a single formula, and registers
it as a finite-dimensional reading. All measured λ2 lie within the window. The effective
exponent of the logarithmic fit is about 0.14, and the plateau-power-law mixed fit λ2 ≈
1.82×10−4+8.74×10−4(1−t)0.342 has a smaller residual. The exact asymptotics requires
finer structure within the window and is registered as an open problem. The closure event
and failure time are carried by the third item of Main Theorem 1 and Chapter 8, and do
not depend on the exact scaling within the window.
C.6 Numerical Verification Procedure
If one needs to reproduce the readings of this appendix in a finite-dimensional environ-
ment, the following procedure can be used.
Step one: take periodic initial data u0 ∈C3, compute min u′
0 = −γ, and the shock
time t∗= 1/γ. If the nondegeneracy assumption needs to be checked, compute u′′′
0 (¯ξ)
and confirm its positivity.
Step two: construct the characteristic map X(ξ, t) = ξ + tu0(ξ). According to the
uniform N-cell partition, h = 2π/N, compute edge weights
wj(t) = X((j + 1)h, t) −X(jh, t).
Step three: assemble the combinatorial Laplacian matrix of the weighted cycle graph:
Ljj = wj−1 + wj,
Lj,j+1 = −wj,
Lj,j−1 = −wj−1.
Take the second eigenvalue λ2(t) by dense eigendecomposition.
Step four: compute the minimum edge weight m(t) = minj wj(t), the uniform cycle
spectral gap λ2(CN) = 2(1 −cos(2π/N)), and the lower bound m(t)λ2(CN).
Step five: for all consecutive k-cell arcs, compute the cut quotient Q(A) = N(wa +
wb)/(k(N −k)), and take the minimum to obtain B(t).
Step six: at multiple time points, compute m(t), λ2(t), the lower bound, and the
upper bound B(t), and verify the squeezing inequality. Perform logarithmic fitting of λ2
against 1−γt, and compare the residuals of pure power-law and plateau-power-law mixed
fits. This procedure is a finite-dimensional exact computation and does not depend on
public data sets.
51


<!-- page 52 -->

Appendix E: Precise Formulations of Open Problems
E.1 Rate Conjecture
Let u0 ∈C2(T) be periodic, min u′
0 = −γ < 0, and let the shock time be t∗= 1/γ. Does
the spectral gap λ2(t) in the shock window satisfy
λ2(t) = c0 + c1(t∗−t)γ + o((t∗−t)γ),
where t tends to t∗from below, c0 ≥0, c1 > 0, and γ > 0 is a constant?
Numerical readings: the plateau-power-law mixed fit of the six-point window gives
c0 ≈1.8 × 10−4, γ ≈0.34. The pure logarithmic fit exponent 0.14 is the effective slope of
the six-point window, not the asymptotic exponent.
Rigorous formulation of the conjecture requires solving two subproblems.
First, the source of the plateau term. Its relation to the h3 lower bound of the discrete
minimum cell, i.e. whether the plateau term is a reading of continuous structure or a
product of the encoding. If the plateau term comes from the discrete minimum cell, it
may disappear in the continuous limit; if it comes from continuous structure, there should
exist a limit independent of N.
Second, the universality of the exponent γ. In the nondegenerate case, does it depend
only on the local third-order quantity at the shock point
κ2 = u′′′
0 (¯ξ) > 0,
i.e. the parabolic scale of the cluster? If u′′′
0 (¯ξ) = 0, the neighborhood of the shock
point is flatter, and the cluster scale and window endpoint exponent are expected to
change. The degenerate case is not included in this conjecture and needs separate analysis.
E.2 Quantitative Characterization of the ν Switch
For fixed initial data and time, the spectral gap λν(t) as a function of ν has been confirmed
at the two endpoints. When ν = 0, the spectral object fails at tN, tN →t∗. When ν > 0,
λ has a uniform positive lower bound k2
1wmin(0).
There are three open subproblems.
First, the monotonicity of λν(t) with respect to ν. At present only a single-point
finite-dimensional reading at ν = 0.1 has been completed; a single-point reading does
not constitute evidence of monotonicity, and monotonicity for general ν has not been
checked.
Second, the critical scaling of the transition from closure to a positive lower bound.
That is, for a given t, the scaling of ν that makes λν(t) cross any fixed threshold.
Third, the exchange rate between the naive lower bound and the measured constant.
For the instantaneous weight, the ratio λ(t)/wmin(t) decreases from 15.5 (t = 0) through
23.8 (t = 0.5) to 1.02 (steady state); whether this compression ratio is given by a universal
function determined by the initial data and ν.
52


<!-- page 53 -->

E.3 Cross-Encoding Invariants
The preservation of the conditional bidirectional logical structure, i.e. the correspondence
between the failure time and the singularity time, under other discretizations such as
Eulerian grids and Fourier-mode coupling graphs.
The confirmed part: within the characteristic cell encoding, the conditional bidirec-
tional relation holds unconditionally. The two ends of squeezing are simultaneously linear
in the minimum transport scale.
The conjectured invariant is the structure “the two ends of squeezing are simultane-
ously linear in the minimum transport scale” itself, rather than specific constants. The
N-scan shows that λ2 varies with N, and the constants are not invariants.
Rigorous path: establish a coarse-graining map between the characteristic encoding
and the candidate encoding that preserves the minimum edge weight and cluster struc-
ture, and prove that the bidirectional criterion is preserved under the map. At present it
is not claimed that this map has been established.
E.4 Numerical Verification Procedure
For E.1, compute λ2(t) according to the procedure of Appendix C.6, perform plateau-
power-law mixed fitting at multiple time points, and vary N to check whether the plateau
term depends on the discretization.
For E.2, fix the initial data and time, compute the Cole–Hopf potential and the
weighted Laplacian spectral gap at multiple values of ν, check the monotonicity of λν(t)
with respect to ν, and fit the critical scaling of the transition from closure to a positive
lower bound.
For E.3, construct the corresponding weighted graph Laplacian on an Eulerian grid or
a Fourier-mode coupling graph, and check whether the conditional bidirectional logical
structure is preserved. This procedure is parameterized simulation verification and does
not depend on public data sets.
53
