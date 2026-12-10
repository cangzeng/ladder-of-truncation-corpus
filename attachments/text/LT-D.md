

<!-- page 1 -->

The Ladder of Truncation D: An Introductory
Anatomy of Geometric Soft Truncation—Explicit
Construction of the Five-Configuration, Exact Volume
Arithmetic, and Dimensional Fate
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 6, 2026
Abstract
This paper dissects an introductory case of geometric soft truncation: the five-
configuration in the three-dimensional Kakeya direction-covering problem—five δ-
tubes whose directions are pairwise intersecting while any three do not intersect.
This configuration is the smallest rigid unit in pure combinatorial bookkeeping.
The paper gives results at three levels. The first level is explicit construction and
exact volume arithmetic: taking the tangent family to the parabola on the pa-
rameter set t ∈{−0.7, −0.35, 0, 0.35, 0.7} as axes, and placing tube centers at the
midpoints of the axial windows of the four intersection points on each axis, the max-
imal arc length of the intersection window on each axis is about 0.9033, strictly less
than unit length 1; under this window adaptation, unit-length δ-tubes with radius
δ ≤0.008 realize a five-configuration whose nerve is exactly the complete graph on
five vertices K5. The transverse intersection volume of two tubes is exactly equal
to 16δ3/(3 sin θ) within the offset threshold δ ≤(1/2 −|s|) tan(θ/2), where θ is the
angle between the axes and s is the absolute value of the maximal axial offset of
the intersection point along the tube axis relative to the tube center; this threshold
degenerates to the classical midpoint threshold δ ≤(1/2) tan(θ/2) when s = 0.
The second-order inclusion–exclusion expansion of the union volume of the five-
configuration is an exact equality within δ ≤0.008, and the third-order and higher-
order terms are strictly zero. The second level is the three-dimensional dichotomy
theorem: if five lines with pairwise distinct directions intersect pairwise, then they
are either concurrent or all lie in the same plane; a non-concurrent five-configuration
exists if and only if the five directions are coplanar. The corresponding rank of the
linear system takes exact values: the rank is 7 for a non-coplanar direction set and
4 for a coplanar direction set. The third level is dimensional fate: in four dimen-
sions the dichotomy structure continues completely, and the necessary and sufficient
condition for the existence of a non-concurrent five-configuration becomes that the
five directions are contained in some two-dimensional subspace, in which case all
lines lie in the same affine 2-plane; the rank of the linear system is 11 for a general
direction set and 8 on the degenerate trajectory. The carrying trajectory of the
five-configuration contracts from codimension three in the three-dimensional case
to codimension six in the four-dimensional case; if measured by the neighborhood
1


<!-- page 2 -->

radius ρ in direction space, the volume order of the tubular neighborhood of the
trajectory drops from ρ3 to ρ6. The local obstruction does not disappear; it merely
moves into a smaller house in a higher dimension. All four theorems in the paper
are rigorously proved, the machine-check protocol is independently verified by pa-
rameterized simulation and linear-algebra computation, and the open boundary is
registered item by item. The three-dimensional full-dimensional theorem belongs
to Wang and Zahl; this paper does not claim any part of it.
Keywords: geometric soft truncation; Kakeya set; δ-tube; five-configuration; exact vol-
ume; rank of linear system; dimensional ablation
1
Introduction
The historical milestones of the Kakeya problem are clearly traceable. Besicovitch (1928)
constructed a planar set of Lebesgue measure zero that contains every direction. Davies
(1971) solved the two-dimensional case. In three dimensions, after Wolff’s (1995) 5/2
lower bound (the hairbrush argument), Bourgain’s (1999) subsequent advance, and Katz
and Tao’s (2002) further improvement, Wang and Zahl (2025) announced a complete
solution: the Hausdorff dimension of a three-dimensional Kakeya set is three. Four and
higher dimensions remain open (Katz and Tao 2002; Wang and Zahl 2025).
Three dimensions are already closed, but the manner of closure deserves dissection.
Wolff’s hairbrush argument and the final proof of Wang–Zahl share a common feature:
they treat the global structure of families of tubes—the planar trichotomy of coplanar
direction bundles, and fine estimates for the volume of unions of convex sets—rather than
any local rigid unit. This paper asks three questions: In three dimensions, does there
exist a minimal rigid unit that can be isolated separately, constructed explicitly, and
subjected to combinatorial bookkeeping; in what form does its volume arithmetic close;
and what is its fate under dimensional migration? The answers to the three questions
constitute the three levels of this paper.
A five-configuration is a legal family of five δ-tubes satisfying the following conditions:
all ten pairs of tubes intersect, and no three tubes share a common intersection point.
Its rectilinear skeleton consists of five lines with pairwise distinct directions, pairwise in-
tersecting, with no three concurrent. In the combinatorial encoding, the nerve complex
of the five-configuration is the complete graph on five vertices K5, with five vertices, ten
edges, and six independent cycles (Borsuk 1948). This combinatorial structure makes
it the minimal realization in which the third-order and higher-order terms are strictly
absent from the inclusion–exclusion expansion. For standard references on line geometry,
see Pottmann and Wallner (2001); for the standard treatment of general position and
transversality, see Guillemin and Pollack (1974); for standard sources on δ-neighborhood
volumes and covering, see Federer (1969). The incidence-combinatorial result of Sze-
mer´edi and Trotter (1983) provides background for counting degenerate trajectories in
direction space.
The construction in this paper is based on the tangent family to the parabola y =
x2. On the parameter set t ∈{−0.7, −0.35, 0, 0.35, 0.7}, this family gives ten distinct
intersection points, and no three tangent lines are concurrent. On each axis line, the
axial window of four intersection points has maximal arc length about 0.9033, strictly less
2


<!-- page 3 -->

than unit length 1, with endpoint margin at least about 0.0484. After the tube centers
are placed at the midpoints of the windows, the maximal axial offset is about 0.4516.
For the binding direction pair, the exact values are sin θ = 35/
√
11026 ≈0.333318 and
tan(θ/2) = 35/(99+
√
11026) ≈0.171565 (the approximate readings 1/3 and 1/(3+2
√
2)
for the two quantities, respectively; their arithmetic structure is given in Section 9.1),
and the offset threshold is exactly about 0.0082999. Taking δ ≤0.008, the exact second-
order expansion of the union volume holds, and the third-order and higher-order terms
are strictly zero.
The three-dimensional fate is completely characterized by a dichotomy theorem: five
lines with pairwise distinct directions and pairwise intersections are either concurrent or
coplanar. A non-concurrent five-configuration exists if and only if the five directions are
coplanar. The rank of the linear system is 7 for a non-coplanar direction set and 4 for a
coplanar direction set. The carrying trajectory has codimension three in direction space.
In the four-dimensional fate, the dichotomy continues while the support set dissolves:
five lines with pairwise distinct directions and pairwise intersections are either concurrent,
or their five directions are contained in some two-dimensional subspace and the five lines
lie in the same affine 2-plane.
A non-concurrent five-configuration exists if and only
if the five directions are contained in a two-dimensional subspace. The rank is 11 for a
general direction set and 8 for a degenerate direction set. The codimension of the carrying
trajectory increases from three in the three-dimensional case to six in the four-dimensional
case; measured by the neighborhood radius ρ in direction space, the volume order of the
tubular neighborhood of the trajectory drops from ρ3 to ρ6. The local obstruction does
not disappear; it merely moves into a smaller house in a higher dimension.
The contribution of this paper is a complete elementary dissection of the five-configuration
as a minimal rigid unit. All four theorems in the paper are rigorously proved, the machine-
check protocol is independently verified by parameterized simulation and linear-algebra
computations, and open boundaries are registered item by item. The three-dimensional
full-dimensional theorem belongs to Wang and Zahl (2025); this paper does not claim
any part of it. The Kakeya problem in four and higher dimensions remains open (Katz
and Tao 2002; Wang and Zahl 2025). Within the open boundary, this paper registers
only proved structures, conditional conclusions, and honest coordinate facts.
This paper is Part D of the series “The Ladder of Truncation”: Part A gives a unified
criterion for the trichotomy of hard truncation, soft truncation, and meta-truncation
(Zhou and Zhou 2026a); Part B establishes the paradigm of algebraic hard truncation
(Zhou and Zhou 2026b); Part C gives spectral readings of spectral gap preservation
and regularity boundaries (Zhou and Zhou 2026c). This paper gives the first explicit
dissection on the soft-truncation side, for Kakeya tube families. This paper does not rely
on the specific results of the first three parts; all constructions, theorems, and proofs in
Chapters 3 through 8 stand independently. The discussion of its positioning in the series
is concentrated in Section 9.3.
3


<!-- page 4 -->

2
Preliminaries:
Encoding and Bookkeeping Con-
ventions
This chapter fixes the objects, notation, and constraints used later. All definitions are
given in three-dimensional Euclidean space; the four-dimensional case is lifted in the same
way, only changing the dimension of the normal plane to the direction from 2 to 3.
2.1
δ-Tubes, Tube Cores, and Legal Families
Definition 2.1 (δ-tube) Let L be a line, u its unit direction, and p0 a given midpoint
on L. The δ-tube T(L, δ) of radius δ > 0 and length 1 is defined by
T(L, δ) = { p0 + au + v : |a| ≤1/2, v ⊥u, ∥v∥≤δ }.
Here a is the axial coordinate and v is the transverse displacement. The tube axis is L,
the mid-section is a = 0, and the two end faces are a = ±1/2. Length 1 means the total
axial span is 1, i.e. a runs from −1/2 to 1/2.
Definition 2.2 (Tube core) The tube core int T(L, δ) is the open set
int T(L, δ) = { p0 + au + v : |a| < 1/2, v ⊥u, ∥v∥< δ }.
In the sequel, “an intersection point falls inside the tube” means, unless otherwise stated,
that it falls into the tube core; if only closed-tube containment is required, the end-face
condition takes equality. Distinguishing the open core from the closed tube cannot be
omitted in the critical case of the length window.
Observation 2.3 (Hard constraint of length cutoff) Let S be a set of points
that must simultaneously fall into the same length-1 δ-tube core. Project each point onto
the tube axis to obtain the axial parameter a. If x, y ∈S correspond to axial parameters
ax, ay, respectively, then necessarily |ax −ay| < 1. Hence the axial parameter diameter
of S must be less than 1:
diamax(S) = sup{|ax −ay| : x, y ∈S} < 1.
Proof: By the definition of the tube core, ax, ay ∈(−1/2, 1/2), so ax −ay < 1 and
ay −ax < 1, i.e. |ax −ay| < 1. Taking the supremum gives axial diameter less than
1. Conversely, if diamax(S) < 1, then there exists a real number c such that all axial
parameters of S fall into (c−1/2, c+1/2); after translating the tube center along the axis
by c, the axial condition can be satisfied. The transverse condition still needs separate
verification.
This observation only treats axial length and does not involve the radius δ. It is a
length-scale constraint and cannot be replaced by shrinking δ. If the axial diameter of the
intersection window that must be carried by the same tube core on some axis is greater
than or equal to 1, then no matter how small δ is, the tube-core intersection structure
cannot be realized.
Definition 2.4 (Axial offset) If the axes of two δ-tubes intersect transversely, and
the axial coordinate of the intersection point along the first tube axis is s, then s is called
the axial offset of the intersection point relative to the first tube center. A length-1 tube
core requires |s| < 1/2. The exact volume threshold in Chapter 4 will depend on both
the angle θ and the offset s; this preliminary only registers its meaning: s = 0 means the
4


<!-- page 5 -->

intersection point lies in the tube mid-section, and |s| > 0 means the intersection point
is displaced toward an end face.
Definition 2.5 (Legal family) Let U = {Ti} be a family of δ-tubes with directions
ui. U is called a legal family if the spherical angular distance between any two directions
is at least δ. Equivalently, if the angle between two directions is θij, then θij ≥δ. From
the ratio of the area of the unit sphere to the area of a spherical cap of radius δ, the
number N of directions in a legal family is at most of order δ−2; this is the counting upper
bound given by the direction-separation condition and does not replace any dimension
lower-bound proof.
Definition 2.6 (Union volume) Let V (δ) denote the Lebesgue volume of the union
of all δ-tubes in a legal family. The goal of certifying that the Hausdorff dimension is not
less than s is equivalent to giving, for every legal family, a lower bound of the form
V (δ) ≥c · δ3−s,
where c > 0 is independent of δ. This paper only treats the minimal rigid unit, the
five-configuration, and does not claim a global dimension theorem.
2.2
Constraint Network Encoding
Definition 2.7 (Constraint network) Given a tube family U = {Ui}. Construct a
graph G: each tube Ui is a vertex; if Ui ∩Uj̸ = ∅, then an edge is drawn between vertices
i, j; the edge weight is the angular factor of the pair’s intersection volume. The exact
form of the angular factor is given by Theorem 2 in Chapter 4; within the threshold it is
16/(3 sin θij) · δ3.
The graph records which pairs of tubes intersect and the contribution of the intersection
volume under angular-factor weighting. Note: the edge weight has exact volume meaning
only when the threshold condition of Chapter 4 is satisfied; at the preliminary level it is
first a quantity to be computed.
Definition 2.8 (Nerve complex) The Nerve complex N(U) of a tube family U is
defined as follows: the vertex set is {1, . . . , n}; for any nonempty subset I ⊂{1, . . . , n}, if
∩i∈IUi̸ = ∅, then I is a simplex of N(U). The Nerve of the five-configuration in this paper
is the complete graph on five vertices K5: it has five vertices, ten edges, and contains
no two-dimensional or higher-dimensional simplex. The Nerve complex records only the
combinatorial pattern of nonempty intersections, not the size of intersection volumes; the
constraint network attaches volume angular factors to the edges of the Nerve. The two
are used together in the inclusion–exclusion expansion of Chapter 4.
2.3
Five-Configuration
Definition 2.9 (Five-configuration) A five-configuration is a legal family of five δ-
tubes U1, . . . , U5 satisfying:
(1) for any 1 ≤i < j ≤5, Ui ∩Uj̸ = ∅;
(2) for any 1 ≤i < j < k ≤5, Ui ∩Uj ∩Uk = ∅.
Its rectilinear skeleton is five axes L1, . . . , L5 satisfying: the directions are pairwise
distinct; any two lines intersect; any three lines are not concurrent. If the ten pairwise
intersection points are mutually distinct, the skeleton is said to be in general position.
5


<!-- page 6 -->

Definition 2.10 (Window fit) For the rectilinear skeleton of a five-configuration, on
each axis Li, it has one intersection point with each of the other four axes, four intersection
points in total. Denote the set of axial parameters of these intersection points along Li
by Si. To carry all four intersection points on Li by a unit-length δ-tube core, necessarily
diamax(Si) < 1.
If diamax(Si) < 1, one can choose the position of the tube center on Li so that Si falls into
(−1/2, 1/2); if diamax(Si) ≥1, no such center position exists. This condition involves
only length, not δ. The transverse condition also requires that each intersection point
has transverse distance less than δ from the corresponding axis, and that the intersection
regions of each pair of tubes do not interfere when δ is sufficiently small. The existence
construction in Section 3.1 will simultaneously complete direction selection, window fit,
and tube-center placement; Chapter 4 will give the threshold merging condition needed
for the exact volume expansion.
Proposition 2.11 (Combinatorial quantities of the five-configuration) If the
Nerve of the five-configuration is K5, then its vertex number is V = 5, edge number is
E = 10, and first Betti number
β1 = E −V + 1 = 6.
It contains no two-dimensional simplex, so the common intersection of any three tubes is
empty, and the third-order and higher-order inclusion–exclusion terms are strictly absent
at the combinatorial level. This conclusion does not depend on the specific parameter
choice, only on the fact that the Nerve is K5.
U1
U2
U3
U4
U5
Nerve of a Five-Configuration (K5)
Tube Ui (vertex)
Pairwise intersection Ui ∩Uj̸ = ∅(edge)
Figure 1: Constraint-network and nerve view: five tubes, ten pairwise intersections, and no
triple intersection.
6


<!-- page 7 -->

2.4
Applicability Boundaries at the Preliminary Level
(1) Separation of length and radius. Observation 2.3 shows that the length-1 cutoff is a
hard constraint independent of the radius δ. Shrinking δ can guarantee transverse sepa-
ration and transverse intersection, but cannot shorten the axial span of the intersection
window on an axis. Therefore, any tube-core realization must first pass the window fit,
and then discuss the value of δ.
(2) Necessary and sufficient conditions. diamax(Si) < 1 is a necessary condition for
all intersection points on Li to enter the same unit-length tube core; when the window
diameter is less than 1, an axial center position exists, but transverse distance, inter-tube
interference, and Nerve isomorphism still require additional conditions. Section 3.1 gives
a complete sufficient construction.
(3) General position. General position only requires the ten intersection points to be
mutually distinct; it does not automatically guarantee window fit. The choice of direction
parameters must simultaneously satisfy mutual distinctness of intersection points, no
three lines concurrent, and axial window diameter less than 1 for the four intersection
points on each axis.
(4) Legal family counting. The fact that the number of directions in a legal family is at
most of order δ−2 is a direct counting upper bound from direction separation; dimension
certification requires a volume lower bound, and cannot be deduced in reverse from a
counting upper bound.
(5) Nerve and volume. The Nerve complex records whether intersections are empty,
and edge weights record the angular factors of intersection volumes. The exactness of the
inclusion–exclusion expansion depends on the thresholds in Chapter 4; in this chapter,
the Nerve is only a combinatorial encoding and is not treated as a volume identity.
(6) Symbol consistency. In the sequel, δ uniformly denotes the tube radius, θ denotes
the angle between two axes, s denotes the axial offset, K5 denotes the complete graph on
five vertices, and Gr(k, n) denotes the Grassmannian. The difference between three and
four dimensions appears only in the dimension of direction space and the parameters of
the linear system, and does not change the definitions of this chapter.
3
Explicit Construction of the Five-Configuration
3.1
Theorem 1 (Existence)
Take the parabola y = x2. Choose five parameters
t1 = −7/10,
t2 = −7/20,
t3 = 0,
t4 = 7/20,
t5 = 7/10.
For each t, define the tangent line
Lt : y = 2tx −t2.
Its direction vector is dt = (1, 2t), and the unit direction is
ut = (1, 2t)/
√
1 + 4t2.
7


<!-- page 8 -->

We now verify step by step the rectilinear skeleton, the length window, and the tube
realization.
Lemma 3.1.1 (Intersection formula) Take any two distinct tangent lines Li and
Lj. They intersect at the unique point
Pij = ((ti + tj)/2, titj).
Proof: Solve the equations
2tix −t2
i = 2tjx −t2
j.
Since ti̸ = tj, we get
x = (ti + tj)/2.
Substituting into either equation gives
y = titj.
Thus the intersection point is unique and the formula holds.
Lemma 3.1.2 (Mutual distinctness of the ten intersection points and min-
imum spacing) The ten intersection points Pij are pairwise distinct. The minimum
Euclidean distance between any two intersection points is 7/40 = 0.175.
Proof: If Pij = Pkl, then
(ti + tj)/2 = (tk + tl)/2,
titj = tktl.
This shows that the two unordered pairs {ti, tj} and {tk, tl} have the same sum and the
same product, hence they are the same unordered pair. Therefore {i, j} = {k, l}, and the
intersection points are the same. Ten unordered pairs correspond to ten distinct points.
The minimum spacing occurs between two pairs of intersection points sharing the
parameter 0. For example
P(−7/10, 0) = (−7/20, 0),
P(−7/20, 0) = (−7/40, 0).
Their distance is
| −7/20 + 7/40| = 7/40 = 0.175.
All other point pairs have distance no less than this value. The lemma is proved.
Lemma 3.1.3 (No three tangent lines concurrent) Any three distinct tangent
lines are not concurrent.
Proof: Suppose La, Lb, Lc are concurrent. Then Pab = Pac. By Lemma 3.1.2, the
unordered pairs {a, b} and {a, c} are the same, so b = c, contradicting that the three
tangent lines are distinct. Therefore any three tangent lines are not concurrent.
Lemma 3.1.4 (Window fit) For each tangent line Lt, the axial window length of
its four intersection points with the other four tangent lines along Lt is at most
21
√
74/200 ≈0.9033,
strictly less than 1. The end margin is at least
(1 −21
√
74/200)/2 ≈0.0484.
Proof: Fix t. The x-coordinate of the intersection point Pt,tj on Lt is
xj = (t + tj)/2.
8


<!-- page 9 -->

Along the unit direction of Lt, the difference of axial parameters equals the difference of
x-coordinates multiplied by
√
1 + 4t2.
Therefore the window length of the four intersection points along Lt is
√
1 + 4t2 · (max xj −min xj).
We divide into three cases.
Case one: |t| = 7/10. The other four parameters are −7/10, −7/20, 0, 7/20. The
corresponding x-coordinates are
0, 7/40, 7/20, 21/40.
The maximum difference is 21/40. Multiplying by
√︁
1 + 4(49/100) =
√︁
74/25 =
√
74/5,
we obtain the window length
(21/40) ·
√
74/5 = 21
√
74/200 ≈0.9033.
Case two: |t| = 7/20. The other four parameters are −7/10, −7/20, 0, 7/10. The
corresponding x-coordinate range is 7/10. Multiplying by
√︁
1 + 4(49/400) =
√︁
149/100 =
√
149/10,
we obtain the window length
(7/10) ·
√
149/10 = 7
√
149/100 ≈0.8545.
Case three: t = 0. The other four parameters are ±7/10, ±7/20. The corresponding
x-coordinate range is 7/10. The unit direction vector is (1, 0), so the window length is
7/10 = 0.7.
The maximum among the three cases is 21
√
74/200 ≈0.9033, strictly less than 1.
The end margin is
(1 −21
√
74/200)/2 ≈0.0484.
The lemma is proved.
Lemma 3.1.5 (Tube-center placement) For each Lt, place the center of the length-
1 δ-tube at the midpoint of the axial window of the four intersection points on that axis.
Then the absolute value of the axial offset of each intersection point along that axis is at
most
21
√
74/400 ≈0.4516,
strictly less than 1/2.
Proof: By Lemma 3.1.4, the maximum window length is 21
√
74/200. With midpoint
placement, the axial distance from the farthest intersection point to the center equals
half the window length, namely
(21
√
74/200)/2 = 21
√
74/400 ≈0.4516.
The tube half-length is 1/2 = 0.5, so the absolute axial offset is less than 1/2. The lemma
is proved.
9


<!-- page 10 -->

Proof of Theorem 1:
Take δ ≤0.008. For each t ∈{−7/10, −7/20, 0, 7/20, 7/10}, place the tube center
according to Lemma 3.1.5, use Lt as the axis, and construct a δ-tube Ut of radius δ and
length 1.
First prove that the ten pairs of tubes intersect pairwise. Take any two tubes Ui and
Uj. By Lemma 3.1.1, their axes Li and Lj intersect at Pij. This intersection point lies
on both axes, so its transverse distance to both axes is 0. By Lemma 3.1.5, the absolute
axial offset of Pij along Li is less than 1/2, and its absolute axial offset along Lj is also
less than 1/2. Therefore Pij simultaneously lies in the tube cores of Ui and Uj. Hence all
ten pairs of tubes intersect.
Second prove that any three tubes have no common intersection point. Take any
three tubes Ua, Ub, Uc. By Lemma 3.1.3, their axes La, Lb, Lc pairwise intersect and are
not concurrent, forming a non-degenerate triangle. If there existed a point x belonging
simultaneously to the tube cores of the three tubes, then the distance from x to the three
axes would all be less than δ. For a triangle formed by three non-concurrent lines, the
inradius r is the minimum possible value of the maximum distance to the three sides.
Therefore, if δ < r, no point has distance less than δ to all three sides.
Check item by item all combinations of any three of the five tangent lines. Using
the symmetry of the parameter set about the origin, it suffices to check combinations
containing non-positive parameters. The minimum inradius among the ten three-line
combinations is
343
40(35 +
√
3626 +
√
7301) ≈0.04747.
This minimum occurs for the three tangent lines with parameters −7/10, −7/20, 0. Since
δ ≤0.008 < 0.04747,
the common intersection of the three tubes is empty.
Therefore the Nerve complex
contains no two-dimensional simplex.
Finally check the legal family condition.
The minimum angle between directions
occurs between the directions corresponding to parameters 7/20 and 7/10. At this time
tan θ = 0.7/1.98 = 35/99,
θ is approximately 19.47◦, and the exact values are
sin θ = 35/
√
11026 ≈0.333318
(1/3 is an approximate reading; see Section 9.1 for its arithmetic structure),
tan(θ/2) = 35/(99 +
√
11026) ≈0.171565.
The minimum angle between directions is about 0.34 radians, far larger than δ ≤0.008.
Therefore the angular distance between any two of the five directions is at least δ, and
the tube family is a legal family.
In summary, the five δ-tubes form a five-configuration whose Nerve is exactly the
complete graph on five vertices K5. Theorem 1 is proved.
10


<!-- page 11 -->

3.2
Nerve Complex Structure
By Theorem 1, the Nerve complex of the five-configuration has five vertices, one edge
between each pair of vertices, and ten edges in total. Any three tubes have no common
intersection point, so it contains no two-dimensional simplex. Hence the Nerve complex
is exactly the complete graph on five vertices K5.
Its combinatorial quantities are
V = 5,
E = 10,
β1 = E −V + 1 = 10 −5 + 1 = 6.
The six independent cycles mean that the third-order and higher-order terms in the
inclusion–exclusion expansion are strictly absent at the combinatorial level. The second-
order term of the volume inclusion–exclusion expansion is contributed by the ten pairs
of tube intersections; the vanishing of the third-order and higher-order terms is not an
estimate but an equality directly given by the fact that the Nerve is K5.
3.3
Minimality
The smallest graph containing six independent cycles is the complete graph on five vertices
K5. Indeed, if a graph has n vertices, then the complete graph Kn has n(n −1)/2 edges,
and its first Betti number is n(n −1)/2 −n + 1 = (n −1)(n −2)/2. Requiring the first
Betti number to be at least 6 gives
(n −1)(n −2)/2 ≥6,
i.e.
(n −1)(n −2) ≥12.
For n = 5, (4)(3)/2 = 6, exactly attained.
For n = 4,
(3)(2)/2 = 3, insufficient. Therefore K5 is the minimal combinatorial structure realizing
six independent cycles.
Under the encoding of this paper, the six independent cycles of the five-configuration
correspond to six independent ways of entanglement among inclusion–exclusion paths.
This is the minimal realization of the lower bound on the degrees of freedom of the
combinatorial scheme. The explicitness of the construction, the strict fit of the length
window, and the Nerve isomorphism after tubification jointly guarantee that this minimal
unit can be instantiated in three-dimensional space.
4
Volume Arithmetic
4.1
Theorem 2 (Exact Volume of the Intersection of Two Tubes)
Set up two δ-tubes: both have radius δ, both have length 1, and the angle between their
axes is θ, with 0 < θ < π. The two axes intersect transversely at a point O. Let the
absolute value of the axial offset of O along the first tube axis relative to the first tube
center be s1, and along the second tube axis relative to the second tube center be s2. Let
s = max(s1, s2), and assume s < 1/2. If
δ ≤(1/2 −s) tan(θ/2),
11


<!-- page 12 -->

then the intersection volume of the two tubes is exactly
V∩= 16δ3/(3 sin θ).
The proof is as follows.
Take O as the origin. Let the first tube axis be the x-axis, and let the direction of
the second tube axis be u = (cos θ, sin θ, 0). Let the coordinate of the first tube center
along the x-axis be c1, and the coordinate of the second tube center along its axis be c2.
By definition, |c1| ≤s1 ≤s, |c2| ≤s2 ≤s. A point (x, y, z) in the first tube satisfies
|x −c1| ≤1/2, y2 + z2 ≤δ2. A point in the second tube satisfies the axial condition
|x cos θ + y sin θ −c2| ≤1/2 along the second tube axis, and the transverse distance
condition to the second tube axis (x sin θ −y cos θ)2 + z2 ≤δ2.
Introduce the variable a = x sin θ −y cos θ. The Jacobian determinant of the trans-
formation from (x, y, z) to (a, y, z) is sin θ, so dx dy dz = da dy dz/ sin θ. The transverse
condition of the second tube becomes a2 + z2 ≤δ2. For fixed z, let A =
√
δ2 −z2. Then
the transverse admissible interval for a is [−A, A], and A ≤δ. The transverse condition
of the first tube gives the admissible interval for y also as [−A, A], because y2 + z2 ≤δ2.
Now check whether the axial conditions truncate the transverse interval. The axial
condition of the second tube is |a cot θ + y/ sin θ −c2| ≤1/2.
Multiplying by tan θ
gives |a + y/ cos θ −c2 tan θ| ≤(1/2) tan θ. Therefore the center of the axial admissible
interval for a from the second tube is ac2 = c2 tan θ −y/ cos θ, and the half-length is
B = (1/2) tan θ. The axial condition of the first tube is |(a + y cos θ)/ sin θ −c1| ≤1/2,
i.e. |a+y cos θ−c1 sin θ| ≤(1/2) sin θ. Therefore the center of the axial admissible interval
for a from the first tube is ac1 = c1 sin θ −y cos θ, and the half-length is C = (1/2) sin θ.
To ensure that the transverse interval [−A, A] lies completely inside the axial admis-
sible interval of the second tube, it suffices that |ac2| + A ≤B. From |c2| ≤s, |y| ≤δ,
A ≤δ, we get the sufficient condition s tan θ + δ/ cos θ + δ ≤(1/2) tan θ. Rearranging:
δ(1/ cos θ + 1) ≤(1/2 −s) tan θ. The left side is δ(1 + cos θ)/ cos θ, and the right side is
(1/2 −s) sin θ/ cos θ. Multiplying both sides by cos θ gives δ(1 + cos θ) ≤(1/2 −s) sin θ.
Using 1 + cos θ = 2 cos2(θ/2), sin θ = 2 sin(θ/2) cos(θ/2), we get 2δ cos2(θ/2) ≤2(1/2 −
s) sin(θ/2) cos(θ/2). Dividing by 2 cos(θ/2) > 0 gives δ cos(θ/2) ≤(1/2 −s) sin(θ/2), i.e.
δ ≤(1/2 −s) tan(θ/2). Similarly, to ensure that the transverse interval [−A, A] lies com-
pletely inside the axial admissible interval of the first tube, it suffices that |ac1| + A ≤C,
which also reduces to δ ≤(1/2 −s) tan(θ/2). Therefore, when δ ≤(1/2 −s) tan(θ/2),
for every (y, z) satisfying y2 + z2 ≤δ2, the admissible range of the variable a is exactly
[−A, A], and is not truncated by either axial condition.
Thus the intersection volume is
V∩=
1
sin θ
∫︂∫︂∫︂
da dy dz =
4
sin θ · 4δ3
3
= 16δ3
3 sin θ.
Next verify that the axial constraints of the first and second tubes are automat-
ically satisfied within the threshold.
From the condition δ ≤(1/2 −s) tan(θ/2), we
get δ cot(θ/2) ≤1/2 −s. For any point in the intersection, the transverse constraints
y2 + z2 ≤δ2 and a2 + z2 ≤δ2 give |y| ≤δ, |a| ≤δ. Hence |x| = |(a + y cos θ)/ sin θ| ≤
δ(1 + cos θ)/ sin θ = δ cot(θ/2) ≤1/2 −s. Similarly, the absolute value of the coordinate
along the second tube axis does not exceed 1/2 −s. The offset of the tube center itself
has absolute value at most s, so the axial distance of the point from the respective tube
center along each tube axis does not exceed 1/2. The axial constraints of both tubes are
automatically satisfied. The theorem is proved.
12


<!-- page 13 -->

4.2
Binding Constraints of the Offset Threshold in the Five-
Configuration
In the five-configuration of Chapter 3, the five direction parameters are
t ∈{−7/10, −7/20, 0, 7/20, 7/10}. The minimum angle between directions occurs be-
tween the two tangent lines corresponding to parameters 7/20 and 7/10. At this time
tan θ = 35/99 is an exact equality, sin θ = 35/
√
11026 ≈0.333318, and tan(θ/2) =
35/(99 +
√
11026) ≈0.171565 are exact values (1/3 and 1/(3 + 2
√
2) are their approx-
imate readings; see Section 9.1). The maximum axial offset of this pair of intersection
points along the two tube axes is s = 21
√
74/400 ≈0.4516. Substituting into the offset
threshold:
(1/2 −s) tan(θ/2) = (0.5 −0.4516) × 0.171565 ≈0.0082999.
Therefore taking δ ≤0.008 guarantees that this binding pair satisfies the exact volume
equality, with about 3.6
4.3
Corollary (Exact Second-Order Expansion of the Union Vol-
ume)
In the five-configuration of Chapter 3, take five δ-tubes of radius δ ≤0.008, direction
parameters t ∈{−7/10, −7/20, 0, 7/20, 7/10}, and place the tube centers at the midpoints
of the axial windows of the four intersection points on each axis. Then the union volume
satisfies the exact equality
V (δ) = 5πδ2 −
∑︂
1≤i<j≤5
16δ3
3 sin θij
,
and the third-order and higher-order terms are strictly zero. The proof is as follows.
Each δ-tube is a right circular cylinder of radius δ and length 1, so the volume of
a single tube is V1 = πδ2, and the sum of the five tube volumes is 5πδ2. By Theorem
1 of Chapter 3, any three tubes have no common intersection point, so all third-order
and higher-order intersections in the inclusion–exclusion expansion are empty, and the
corresponding volumes are zero.
By Theorem 2 and its offset threshold, the intersection volume of each pair of tubes
is exactly V∩,ij = 16δ3/(3 sin θij), provided that the pair of tubes satisfies the offset
threshold.
Check pair by pair: the minimum angle between directions θmin satisfies
sin θmin = 35/
√
11026 ≈0.333318, tan(θmin/2) ≈0.171565. The maximum axial offset of
the binding pair is 0.4516, and the threshold is about 0.0082999. After taking δ ≤0.008,
all ten pairs satisfy δ ≤(1/2 −sij) tan(θij/2) (the true value for each pair is given in
Appendix C). Therefore the exact equality for each pair’s intersection volume holds.
It remains to confirm that the common intersection of any three tubes is empty under
δ ≤0.008. Chapter 3 has given: the minimum inradius of the triangle formed by any
three axes is
rmin =
343
40(35 +
√
3626 +
√
7301) ≈0.04747.
If there were a point belonging simultaneously to three tubes, then its distance to the
three axes would all be less than δ, hence less than the inradius rmin, a contradiction.
Since δ ≤0.008 < 0.04747, the common intersection of any three tubes is empty.
13


<!-- page 14 -->

Further check that each pair’s intersection does not touch the tube ends. For any pair
of tubes, its intersection is contained in the region centered at the intersection point of
the two axes and with axial half-length not exceeding Rax = δ cot(θ/2). Since θ ≥θmin,
we have cot(θ/2) ≤cot(θmin/2) = (99 +
√
11026)/35 ≈5.8287. When δ ≤0.008, Rax ≤
0.008×5.8287 ≈0.04663. The transverse radius does not exceed δ = 0.008. Therefore the
intersection is contained in a ball of radius not exceeding
√
0.046632 + 0.0082 ≈0.04731.
The midpoint placement of the window in Chapter 3 guarantees that each intersection
point is at distance no more than 0.4516 from the tube center along the tube axis, the tube
half-length is 0.5, and the end margin is at least 0.5 −0.4516 = 0.0484. Since 0.04731 <
0.0484, the intersection does not touch the tube ends, and the end-face truncation effect
does not intervene.
Therefore the inclusion–exclusion expansion is exactly truncated at the second order:
V (δ) = 5πδ2 −
∑︂
1≤i<j≤5
16δ3
3 sin θij
,
and the third-order and higher-order terms are strictly zero. The corollary holds.
4.4
Status Declaration of the Bookkeeping Unit
Each intersecting pair of the five-configuration contributes a bit-level distinction, namely
whether they intersect or not.
Its Nerve complex is the complete graph on five ver-
tices K5, with five vertices, ten edges, and six independent cycles. The six independent
cycles mean that there are six independent ways of mutual entanglement among the
inclusion–exclusion paths. Under the encoding of this paper, it is the minimal unit of
local bookkeeping that combinatorial bookkeeping cannot avoid. This reading is a direct
translation of standard combinatorial-geometric language under the encoding of this pa-
per; its quantitative correspondence with external information measures is outside the
scope of this paper.
4.5
Applicability Boundaries and Risk Statements
The exact equality of Theorem 2 holds only within the offset threshold δ ≤(1/2 −
s) tan(θ/2). Beyond this threshold, end-face truncation and transverse edge effects inter-
vene, and the order of deviation is not quantified in this paper.
The exactness of the union expansion depends on the common intersection of any
three tubes being empty. In the construction of this paper, this condition is guaranteed
by the inradius criterion, i.e. δ ≤0.008 is far smaller than the minimum inradius about
0.04747. Five-configurations in more general positions require case-by-case verification of
empty triple intersections and offset thresholds.
δ ≤0.008 is a conservative open condition. The binding constraint comes from the
combination of the minimum direction angle and the maximum axial offset; the remain-
ing constraints are looser. This condition is sufficient to guarantee exact intersection
volume for each pair, empty common intersection of any three tubes, and intersections
not touching the tube ends.
If numerical verification is performed, it can be carried out by parameterized simu-
lation: uniformly sample inside the first tube, decide whether the sample falls into the
14


<!-- page 15 -->

second tube, multiply the hit frequency by the first tube volume to obtain a Monte Carlo
estimate, and compare with the exact value 16δ3/(3 sin θ). This process does not de-
pend on external data sources and is only used to verify the numerical consistency of the
theoretical derivation.
Finally, the convention for the obtuse-angle case. The statement of Theorem 2 takes
0 < θ < π, but in the proof the half-length (1/2) tan θ of the axial interval is negative
when the angle is obtuse, and the derivation itself is valid only for the acute-angle reading.
Since a tube is an undirected cylinder (the axial directions u and −u are equivalent),
when the oriented angle between the two tube axes is obtuse, one can reverse one axis,
replace θ by its supplement π −θ, and correspondingly change the threshold to δ ≤
(1/2 −s) tan((π −θ)/2); the volume formula is unchanged because sin(π −θ) = sin θ; the
offset s is an absolute value and is not affected by the reversal. Among the ten pairs of
the five-configuration in this paper, only the pair of parameters −7/10 and 7/10 has an
obtuse oriented angle (108.92◦); the pair-by-pair registration table in Appendix C takes
its tight threshold according to this convention.
5
The Fate in Three Dimensions: Dichotomy Theo-
rem
5.1
Theorem 3 (Concurrent or Coplanar)
Let five lines L1, L2, L3, L4, L5 in space have pairwise distinct directions, and let any two
lines intersect. Then either the five lines are concurrent, or all five lines lie in the same
plane. In particular, a non-concurrent five-configuration exists if and only if the five
directions are coplanar.
15


<!-- page 16 -->

Three dimensions (Theorem 3)
Input: five lines L1, . . . , L5
with pairwise distinct direc-
tions and pairwise intersections
Outcome A: concurrent at one
point
Outcome B: coplanar; a non-
concurrent five-configuration
exists exactly in this case
Rank facts: rank = 7 for non-
coplanar directions; rank = 4
for coplanar directions; trajec-
tory codimension = 3 in direc-
tion space
Four dimensions (Theorem 4)
Input: five lines with pairwise
distinct directions and pairwise
intersections
Outcome A: concurrent at one
point
Outcome B: directions lie in a
2D subspace; all lines lie in one
affine 2-plane
Rank facts: rank = 11 generi-
cally; rank = 8 on the degener-
ate trajectory; trajectory codi-
mension increases from 3 to 6
Assumption or outcome box
Logical implication in the dichotomy statement
Figure 2: Dichotomy structure in three and four dimensions, including the rank and codimen-
sion readings used later in the paper.
Proof:
Take the intersection point P of L1 and L2. Since L1 and L2 have different directions,
they span a unique affine plane π. For each remaining line Lk, k = 3, 4, 5, consider its
intersection points with L1 and L2.
Let ak = Lk ∩L1, bk = Lk ∩L2. By hypothesis, Lk intersects both L1 and L2, so ak
and bk exist. Also ak lies on L1, bk lies on L2, and both L1 and L2 are contained in π, so
ak and bk both lie in π.
There are two cases.
Case one: ak̸ = bk. Then Lk passes through two distinct points ak and bk in π. A line
is uniquely determined by two distinct points, so Lk lies entirely in π.
Case two: ak = bk. Then this point lies simultaneously on L1 and L2, hence equals
the unique intersection point P of L1 and L2. Thus Lk passes through P. At this point
the direction of Lk has two possibilities: its direction vector lies in the direction space of
π, or it does not. If it does, then Lk actually lies in π; if it does not, then Lk pierces out
of π from P.
Now examine whether there exists a line piercing out of π.
If there exists some Lk that passes through P and whose direction is not in the
direction space of π, i.e. Lk pierces out of π. Then for any other Lm, there are two
possibilities:
First, Lm lies in π. Since Lm and Lk must intersect, and Lk intersects π only at P,
the intersection of Lm and Lk can only be P. Therefore Lm passes through P.
Second, Lm passes through P. Whether or not the direction of Lm pierces out of π,
it passes through P, and the conclusion is the same.
16


<!-- page 17 -->

Thus all remaining lines pass through P, and the five lines are concurrent.
If there is no line piercing out of π, then for each Lk, either ak̸ = bk so that Lk lies in
π, or ak = bk so that Lk passes through P and its direction lies in the direction space of
π, in which case Lk also lies in π. Therefore all five lines lie in the same plane π.
The above two cases exhaust all possibilities. The theorem is proved.
Finally, explain the necessary and sufficient condition.
If the five lines are non-
concurrent, then by the theorem they can only all lie in the same plane, and their di-
rections are automatically coplanar. Conversely, if the five directions are coplanar, the
tangent-line construction of Chapter 3 gives a non-concurrent example: the five tangent
lines all lie in the xy-plane, their directions are pairwise distinct, any two intersect, the
ten intersection points are mutually distinct, and no three are concurrent. Therefore the
necessary and sufficient condition for the existence of a non-concurrent five-configuration
is exactly that the five directions are coplanar.
5.2
Exact Rank of the Linear System
Fix five directions u1, u2, u3, u4, u5, pairwise distinct. Write each line as
Li : pi + tui,
where pi is a base point in the normal plane to the direction, satisfying pi · ui = 0. In
three dimensions each pi has two degrees of freedom, so the five base points have ten
unknowns in total.
Two lines Li and Lj intersect if and only if the difference vector pi −pj is coplanar
with the two directions ui, uj, i.e.
(pi −pj) · (ui × uj) = 0.
The ten pairs of lines give ten homogeneous linear equations in p1, . . . , p5, forming
Mp = 0,
where M is a 10 × 10 matrix whose entries are rational functions of the direction coordi-
nates.
By Theorem 3, the structure of the solution set is completely clear.
If the five directions are not coplanar, then the solution set is exactly the concurrent
family. The concurrent family is parameterized by the common point P belonging to
three-dimensional space:
pi = P −(P · ui)ui.
Since the five directions span three dimensions, the map from P to (p1, . . . , p5) is injective,
so the solution space has dimension 3. Hence
rank M = 10 −3 = 7.
The null space is three-dimensional and coincides with the span of perturbations of the
concurrent family.
If the five directions are coplanar, suppose they are contained in some two-dimensional
subspace V . By Theorem 3, all five lines lie in the same affine plane P0 +V . The position
of each line in this plane is determined by one offset, so the five offsets give five dimensions;
17


<!-- page 18 -->

the affine plane itself has one translation height in the normal direction, one dimension.
Hence the solution space has dimension
5 + 1 = 6.
Therefore
rank M = 10 −6 = 4.
There are no other degenerate cases: the rank takes only the two values 7 and 4 on
direction space, and the dividing line is exactly whether the five directions are coplanar.
The tangent direction set of Chapter 3 can serve as an example of the coplanar case.
The direction vectors of the five tangent lines are (1, 2t, 0), whose z-components are
all zero, so the five directions are coplanar, corresponding to rank 4. Machine check 3
confirms, over 40 random general direction sets, that the rank is always 7, that the null
space coincides with the span of perturbations of the concurrent family, and that the rank
of the tangent direction set is 4; the execution environment, random seeds, and result
tables are given in Appendix F.6. This numerical verification is consistent with the exact
counting above.
5.3
Combinatorial Consequences
A three-dimensional tube family in general position does not contain a five-configuration-
type rigid unit. The reason is that the coplanarity of five directions is a codimension-three
closed set in direction space. The counting is as follows: the space of five directions is
(S2)5, of dimension 5 × 2 = 10.
The direction trajectory carrying the five-configuration is: first choose a two-dimensional
subspace, i.e.
the Grassmannian Gr(2, 3), of dimension 2; each of the five directions
chooses a point on the unit circle of this subspace, contributing 5 dimensions. The total
dimension of the trajectory is
2 + 5 = 7.
The codimension is
10 −7 = 3.
Therefore the five-configuration exists only on this degenerate trajectory.
Wolff’s planar trichotomy and hairbrush argument treat the residual case of coplanar
degenerate bundles. The final proof of Wang and Zahl bypasses all local bookkeeping by
using volume estimates for convex sets and directly treats the global structure. Three
dimensions therefore exhibit the following phase: a rigid unit exists, but is concentrated
on a codimension-three trajectory, and can be bypassed as a whole by a global argument.
Its combinatorial function is not to obstruct the proof, but to indicate the coordinate at
which the proof must leave local bookkeeping.
5.4
Applicability Boundaries and Risk Statements
Theorem 3 holds for any five spatial lines with pairwise distinct directions that pairwise
intersect, and does not depend on the δ-tube radius or length cutoff. The proof uses only
the intersection properties of affine planes and lines, with no hidden metric assumptions.
18


<!-- page 19 -->

The exact rank values depend on the description of the solution space. In the non-
coplanar case, the injectivity of the map from P to (p1, . . . , p5) is guaranteed by the five
directions spanning three dimensions. In the coplanar case, the six-dimensional solution
space consists of five in-plane offsets plus one plane translation height, provided that
the five directions span at least two dimensions, which is guaranteed by the pairwise
distinctness of directions.
The existence of the five-configuration only shows that a non-concurrent example can
be embedded in the coplanar direction trajectory. It does not claim that every point on
this trajectory gives a general-position five-configuration, nor that after tubification any
δ realizes Nerve isomorphism. The tubification thresholds are given by the conditions of
Chapters 3 and 4.
Machine check 3 is a numerical verification using random direction generation, matrix
assembly, and singular value decomposition, used to confirm the theoretical predictions
of rank and null-space dimension. It does not replace the proof of Theorem 3 and the
rank counting.
The three-dimensional full-dimensional theorem belongs to Wang and Zahl, and this
paper does not claim any part of it. In the three-dimensional fate section, this paper only
uses the dichotomy theorem and rank counting, as well as literature facts as corroboration.
Four and higher dimensions remain open.
6
The Fate in Four Dimensions: The Exact Form of
Ablation
This chapter fixes four-dimensional Euclidean space.
All lines mean affine lines, and
direction vectors are taken to have unit length.
The terms five-configuration, Nerve
complex, inclusion–exclusion expansion, concurrent family, and coplanar direction set
remain consistent with Chapters 2 to 5. In four dimensions, “the directions are contained
in a two-dimensional subspace” means that the five unit direction vectors lie in the same
two-dimensional linear subspace; this corresponds to the same type of degeneration as
“coplanar directions” in three dimensions, but the geometric support set is different.
6.1
Theorem 4 (Four-Dimensional Dichotomy)
Let five lines L1, L2, L3, L4, L5 in four-dimensional space have pairwise distinct directions,
and let any two lines intersect.
Then either the five lines are concurrent, or all five
directions are contained in some two-dimensional subspace and all five lines lie in the
same affine two-dimensional plane.
In particular, a non-concurrent five-configuration
exists if and only if the five directions are contained in some two-dimensional subspace.
Proof:
Take the intersection point P of L1 and L2. Since L1 and L2 have different directions,
they span a unique affine two-dimensional plane π. Note that in four dimensions, two
intersecting lines with different directions still span only a two-dimensional affine plane,
not a three- or higher-dimensional object.
19


<!-- page 20 -->

For each remaining line Lk, k = 3, 4, 5, consider its intersection points with L1 and
L2. Let
ak = Lk ∩L1,
bk = Lk ∩L2.
By hypothesis, Lk intersects both L1 and L2, so ak and bk exist. Also ak lies on L1, bk
lies on L2, and both L1 and L2 are contained in π, so ak and bk both lie in π.
There are two cases.
Case one: ak̸ = bk. Then Lk passes through two distinct points ak and bk in π. A line
is uniquely determined by two distinct points, so Lk lies entirely in π.
Case two: ak = bk. Then this point lies simultaneously on L1 and L2, hence equals
the unique intersection point P of L1 and L2. Thus Lk passes through P. At this point
the direction of Lk has two possibilities: its direction vector lies in the direction space of
π, or it does not. If it does, then Lk actually lies in π; if it does not, then Lk pierces out
of π from P.
Now examine whether there exists a line piercing out of π.
If there exists some Lk that passes through P and whose direction is not in the
direction space of π, i.e. Lk pierces out of π. Then for any other Lm, there are two
possibilities:
First, Lm lies in π. Since Lm and Lk must intersect, and Lk intersects π only at P,
the intersection of Lm and Lk can only be P. Therefore Lm passes through P.
Second, Lm passes through P. Whether or not the direction of Lm pierces out of π,
it passes through P, and the conclusion is the same.
Thus all remaining lines pass through P, and the five lines are concurrent.
If there is no line piercing out of π, then for each Lk, either ak̸ = bk so that Lk lies in π,
or ak = bk so that Lk passes through P and its direction lies in the direction space of π, in
which case Lk also lies in π. Therefore all five lines lie in the same affine two-dimensional
plane π. Their directions are all contained in the two-dimensional direction subspace of
π.
The above two cases exhaust all possibilities. The theorem is proved.
Finally, explain the necessary and sufficient condition.
If the five lines are non-
concurrent, then by the theorem they can only all lie in the same affine two-dimensional
plane, and their directions are automatically contained in the two-dimensional direc-
tion subspace of that plane.
Conversely, if the five directions are contained in some
two-dimensional subspace V , then embedding the tangent-line construction of Chapter 3
directly into the affine two-dimensional plane corresponding to V gives a non-concurrent
example with five pairwise distinct directions, any two intersecting, ten mutually dis-
tinct intersection points, and no three concurrent. Therefore the necessary and sufficient
condition for the existence of a non-concurrent five-configuration is exactly that the five
directions are contained in some two-dimensional subspace.
6.2
Exact Rank of the Linear System and Codimension of the
Degenerate Trajectory
Fix five directions u1, u2, u3, u4, u5, pairwise distinct. Write each line as
Li : pi + tui,
20


<!-- page 21 -->

where pi is a base point in the normal plane to the direction, satisfying pi · ui = 0. In
four dimensions each pi has three degrees of freedom, so the five base points have fifteen
unknowns in total.
Two lines Li and Lj intersect if and only if the difference vector pi −pj belongs to
the two-dimensional subspace span(ui, uj) spanned by the two directions. Equivalently,
pi −pj is orthogonal to the orthogonal complement of span(ui, uj). In four dimensions,
span(ui, uj) has dimension 2, and its orthogonal complement has dimension 4 −2 = 2.
Take a basis vij,1, vij,2 of the orthogonal complement; then the intersection condition
becomes two linear equations:
(pi −pj) · vij,1 = 0,
(pi −pj) · vij,2 = 0.
The ten pairs of lines give twenty homogeneous linear equations in p1, . . . , p5, forming
Mp = 0,
where M is a 20 × 15 matrix whose entries are rational functions of the direction coordi-
nates.
By Theorem 4, the structure of the solution set is completely clear.
If the five directions span at least three dimensions, then the solution set is exactly
the concurrent family. The concurrent family is parameterized by the common point P
belonging to four-dimensional space:
pi = P −(P · ui)ui.
The map from P to (p1, . . . , p5) is injective. The reason is as follows: if P and Q give the
same set of pi, then for each i,
P −(P · ui)ui = Q −(Q · ui)ui,
i.e.
P −Q = ((P −Q) · ui)ui.
If P −Q is nonzero, then P −Q must be parallel to every ui. But the five directions are
pairwise distinct and span at least three dimensions, so they cannot all be parallel to the
same nonzero vector. Therefore P −Q = 0. Hence the map is injective.
Thus the solution space has dimension 4. The rank is
rank M = 15 −4 = 11.
The null space is four-dimensional and coincides with the span of perturbations of the
concurrent family.
If the five directions are contained in some two-dimensional subspace V , then all five
lines lie in the same affine two-dimensional plane P0 + V . The orthogonal complement
V ⊥of V has dimension 4 −2 = 2. The translation of the affine plane is determined by
the projection of P0 onto V ⊥, giving two translation degrees of freedom. The position of
each line in V is determined by one offset, so the five offsets give five dimensions. Hence
the solution space has dimension
5 + 2 = 7.
Therefore
rank M = 15 −7 = 8.
21


<!-- page 22 -->

The null space is seven-dimensional, corresponding to five offsets plus the two translation
degrees of freedom of the two-dimensional plane.
There are no other degenerate cases: the rank takes only the two values 11 and 8 on
direction space, and the dividing line is exactly whether the five directions are contained
in some two-dimensional subspace.
The tangent direction set of Chapter 3 can serve as an example of the degenerate
case. The direction vectors of the five tangent lines are (1, 2t, 0), whose third coordinate
is all zero, so the five directions are contained in the two-dimensional subspace spanned
by the first two coordinates, corresponding to rank 8. Machine check 4 confirms, over
40 random general direction sets, that the rank is always 11, that the null space is four-
dimensional and coincides with the span of the concurrent family; and confirms that the
rank of the two-dimensional plane embedding direction set is 8, with a seven-dimensional
null space corresponding to five offsets plus the two translation degrees of freedom of the
two-dimensional plane. The execution environment, random seeds, and result tables are
given in Appendix F.6. This numerical verification is consistent with the exact counting
above.
6.3
Declaration of the Gap from Naive Expectation
Twenty equations for fifteen unknowns: naive counting would suggest that non-concurrent
solutions are completely absent in four dimensions. Theorem 4 shows that this suggestion
is wrong: the overdetermined count describes only the behavior of general directions.
On the degenerate trajectory the rank drops from 11 to 8, exactly admitting a seven-
dimensional plane family.
The true mechanism of dimensional ablation is not the disappearance of the local
obstruction, but the increase of the codimension in direction space of the support set of
the local obstruction. The direction trajectory carrying the five-configuration has codi-
mension three in the three-dimensional case and codimension six in the four-dimensional
case. The codimension increases from three to six, an increase of three.
If measured by the neighborhood radius ρ in direction space, the volume order of
the tubular neighborhood of this trajectory is ρ3 in three dimensions and ρ6 in four
dimensions. Therefore the accurate statement is: the neighborhood volume order of the
carrying trajectory drops from ρ3 to ρ6, equivalently, the codimension increases from
three to six. Here one cannot say “three orders of magnitude are concentrated”: the
codimension increasing from three to six is an increase of three in codimension, while the
neighborhood volume order changing from ρ3 to ρ6 is a power-law change; as ρ tends to
zero, the ratio of ρ6 to ρ3 is ρ3, not a fixed three orders of magnitude.
The counting of the trajectory dimension is as follows.
Three-dimensional case: the direction space is (S2)5, of dimension 5 × 2 = 10. The
direction trajectory carrying the five-configuration is: first choose a two-dimensional
subspace, i.e. the Grassmannian Gr(2, 3), of dimension 2 × (3 −2) = 2; each of the five
directions chooses a point on the unit circle of this subspace, contributing 5 dimensions.
The total dimension of the trajectory is 2 + 5 = 7. The codimension is 10 −7 = 3.
Four-dimensional case: the direction space is (S3)5, of dimension 5 × 3 = 15. The
direction trajectory carrying the five-configuration is: first choose a two-dimensional
subspace, i.e. the Grassmannian Gr(2, 4), of dimension 2 × (4 −2) = 4; each of the five
directions chooses a point on the unit circle of this subspace, contributing 5 dimensions.
22


<!-- page 23 -->

The total dimension of the trajectory is 4 + 5 = 9. The codimension is 15 −9 = 6.
Therefore, the carrying trajectory contracts from codimension three in the three-
dimensional case to codimension six in the four-dimensional case. The five-configuration
degenerates into a planar object in four dimensions, and its tube-body volume arith-
metic is isomorphic to that of a three-dimensional planar bundle, no longer providing
combinatorial information beyond planar bookkeeping.
The dividing line between the two phases is precisely calibrated by the rank structures
of Theorem 3 and Theorem 4. In three dimensions, the general direction set has rank 7,
and the coplanar direction set has rank 4; in four dimensions, the general direction set has
rank 11, and the degenerate direction set has rank 8. In four dimensions, rank 11 for fif-
teen unknowns gives a null-space dimension of 4, exactly the dimension of the concurrent
family; in three dimensions, rank 7 for ten unknowns gives a null-space dimension of 3,
also exactly the dimension of the concurrent family. The persistent concurrent-family null
space on general direction sets calibrates the structural reason why global bookkeeping
cannot be reduced to local units.
6.4
Applicability Boundaries and Risk Statements
Theorem 4 holds for any five four-dimensional lines with pairwise distinct directions that
pairwise intersect, and does not depend on the δ-tube radius or length cutoff. The proof
uses only the intersection properties of affine two-dimensional planes and lines, with no
hidden metric assumptions.
The exact rank values depend on the construction of the linear system. It is required
that the five directions be pairwise distinct; otherwise the dimension of span(ui, uj) may
be less than 2, and the number of equations given by each pair’s intersection condition
may change. This paper only treats the case of pairwise distinct directions.
The injectivity of the concurrent-family parameterization depends on the five direc-
tions spanning at least three dimensions. If the five directions are contained in a two-
dimensional subspace, then the solution space becomes a seven-dimensional plane family,
and the rank drops to 8. There are no other degenerate cases; the dividing line is exactly
whether the five directions are contained in some two-dimensional subspace.
The existence of the five-configuration only shows that a non-concurrent example can
be embedded in a two-dimensional direction trajectory. It does not claim that every point
on this trajectory gives a general-position five-configuration, nor that after tubification
any δ realizes Nerve isomorphism. The tubification thresholds are given by the conditions
of Chapters 3 and 4.
Machine check 4 is a numerical verification using random direction generation, matrix
assembly, and singular value decomposition, used to confirm the theoretical predictions
of rank and null-space dimension. It does not replace the proof of Theorem 4 and the
rank counting. The Kakeya problem in four and higher dimensions remains open; this
paper only gives the local fate of the five-configuration in four dimensions and does not
claim a full-dimensional result.
The accurate meaning of dimensional ablation is: the local obstruction does not
disappear; it survives precisely on the degenerate trajectory where the five directions
are contained in a two-dimensional subspace; the codimension of this trajectory increases
from three to six, and the volume order of its tubular neighborhood drops from ρ3 to
ρ6. The local obstruction does not disappear; it merely moves into a smaller house in a
23


<!-- page 24 -->

higher dimension.
7
Spectral Diagnostic Signatures: Rigid Mode and
Pseudo-Gap
7.1
Signature Coordinates and Boundaries
The term “spectral diagnosis” in this chapter is not a physical spectral theorem, but
rather treats the degenerate trajectory in direction space, the rank structure of the linear
system, and the support set of the local obstruction as distinguishable structural readings.
All signatures are directly supported by the proved results of Chapters 3 to 6, and no
additional assumptions are introduced.
This chapter fixes the following terminology. Local obstruction means the appearance
of a five-configuration-type non-concurrent intersection structure at the line level or tube-
body level. Rigid mode means that the local obstruction exists, but eliminating it requires
a finite deformation in direction space, and the codimension of the obstruction support
set is positive, so a global argument can bypass it as a whole. Pseudo-gap means that
the local obstruction does not disappear, but the codimension of the trajectory on which
it survives increases, the configuration on it degenerates to a planar object, and general
direction sets no longer support volume bookkeeping anchored at this obstruction. These
readings are combinatorial-geometric language under the encoding of this paper; their
quantitative correspondence with external information measures is outside the scope of
this paper.
7.2
Three-Dimensional Rigid Mode
Fix five pairwise distinct directions. The line level is given by Theorem 3 of Chapter 5:
five lines in space with pairwise distinct directions that pairwise intersect are either all
concurrent or all lie in the same plane. In particular, a non-concurrent five-configuration
exists if and only if the five directions are coplanar.
The direction space is the product space of five unit directions. In three dimensions
each direction has two degrees of freedom, so the direction space has dimension 5×2 = 10.
The direction trajectory carrying a non-concurrent five-configuration is: first choose
a two-dimensional subspace, i.e. the Grassmannian Gr(2, 3), whose dimension is 2 × (3 −
2) = 2; each of the five directions chooses a point on the unit circle of this two-dimensional
subspace, contributing 5 dimensions. The total dimension of the trajectory is 2 + 5 = 7.
Therefore the codimension of this trajectory in direction space is 10 −7 = 3.
On the linear-system side, after fixing the five directions, each line is characterized by
its base point in the normal plane to the direction. In three dimensions each base point
has two degrees of freedom, so the five base points have ten unknowns in total. The ten
pair-intersection conditions give ten homogeneous linear equations. If the five directions
are not coplanar, the solution set is exactly the concurrent family, parameterized by
the common point P belonging to three-dimensional space, and the solution space has
24


<!-- page 25 -->

dimension 3, so the rank is 10 −3 = 7. If the five directions are coplanar, the solution
set is a plane family, consisting of five in-plane offsets plus one plane translation height,
of dimension 5 + 1 = 6, so the rank is 10 −6 = 4. The drop in rank from 7 to 4 is exactly
equal to the extra three-dimensional solution space admitted by coplanar degeneration.
The rigid-mode reading is as follows. Under general directions, no non-concurrent
five-configuration exists; to obtain a non-concurrent five-configuration, the five directions
must enter the coplanar closed set. The coplanarity condition is a codimension-three
closed set in direction space. Given a general direction, it is not in this closed set, and
its distance to the closed set is positive, so it cannot enter by infinitesimal direction
perturbation.
In other words, in the general-direction phase, the local obstruction is
absent; creating or eliminating a five-configuration-type obstruction requires a nonzero
finite deformation in direction space, not a continuous perturbation. On the other hand,
once the obstruction exists, its support set has codimension three, has measure zero in
direction space, and can be bypassed as a whole by a global argument. Three dimensions
therefore exhibit a rigid mode: the local obstruction exists and cannot be eliminated
by perturbation, but is concentrated on a positive-codimension closed set and can be
bypassed by global structural estimates.
7.3
Four-Dimensional Pseudo-Gap
Fix five pairwise distinct directions. The line level is given by Theorem 4 of Chapter 6: five
lines in four-dimensional space with pairwise distinct directions that pairwise intersect
are either all concurrent, or all five directions are contained in some two-dimensional
subspace and all five lines lie in the same affine two-dimensional plane. In particular, a
non-concurrent five-configuration exists if and only if the five directions are contained in
some two-dimensional subspace.
The direction space is the product space of five unit directions. In four dimensions each
direction has three degrees of freedom, so the direction space has dimension 5 × 3 = 15.
The direction trajectory carrying a non-concurrent five-configuration is: first choose
a two-dimensional subspace, i.e. the Grassmannian Gr(2, 4), whose dimension is 2 × (4 −
2) = 4; each of the five directions chooses a point on the unit circle of this two-dimensional
subspace, contributing 5 dimensions. The total dimension of the trajectory is 4 + 5 = 9.
Therefore the codimension of this trajectory in direction space is 15 −9 = 6.
On the linear-system side, in four dimensions the base point of each line lies in the
normal plane to the direction, with three degrees of freedom, so the five base points
have fifteen unknowns in total. Each pair-intersection condition has codimension two,
and ten pairs give twenty linear equations in total. If the five directions span at least
three dimensions, the solution set is exactly the concurrent family, parameterized by the
common point P belonging to four-dimensional space. The map from P to the five base
points is injective, so the solution space has dimension 4, and the rank is 15 −4 = 11. If
the five directions are contained in some two-dimensional subspace, the solution set is a
plane family, consisting of five in-plane offsets plus the two translation degrees of freedom
of the two-dimensional plane, of dimension 5 + 2 = 7, so the rank is 15 −7 = 8. The
drop in rank from 11 to 8 is three, corresponding to the extra three-dimensional solution
space admitted by the degenerate trajectory.
The pseudo-gap reading is as follows. The local obstruction does not disappear; it
survives precisely on the degenerate trajectory where the five directions are contained in
25


<!-- page 26 -->

some two-dimensional subspace. This trajectory has codimension three in three dimen-
sions and codimension six in four dimensions. The codimension increases from three to
six, an increase of three. If measured by the neighborhood radius ρ in direction space, the
volume order of the tubular neighborhood of this trajectory is ρ3 in three dimensions and
ρ6 in four dimensions. Therefore the accurate statement is: the neighborhood volume or-
der of the carrying trajectory drops from ρ3 to ρ6, equivalently, the codimension increases
from three to six. Here one cannot say “three orders of magnitude are concentrated”,
because as ρ tends to zero, the ratio of ρ6 to ρ3 is ρ3, not a fixed constant.
On general direction sets in four dimensions, the only incidence structure at the line
level is the concurrent family. Any volume bookkeeping that attempts to anchor at a
five-configuration-type unit finds no support in general directions. The five-configuration
on the degenerate trajectory is itself a planar object, and its tube-body volume arith-
metic is isomorphic to that of a three-dimensional planar bundle, no longer providing
combinatorial information beyond planar bookkeeping. Therefore four dimensions ex-
hibit a pseudo-gap: the local obstruction is still defined, but its support set becomes
smaller in direction space, and its support for global bookkeeping is ablated by dimen-
sion. The obstruction does not disappear; it merely moves into a smaller house in a
higher dimension.
7.4
Reading of the Offset Threshold and Tube-Window Mis-
alignment
Theorem 2 of Chapter 4 gives the exact equality threshold for the transverse intersection
volume of two tubes. If the absolute value of the axial offset of the transverse intersection
point along the tube axis relative to the tube center is |s|, then when
δ ≤(1/2 −|s|) tan(θ/2),
the intersection volume of the two tubes is exactly
16δ3/(3 sin θ).
When s = 0, the threshold degenerates to
δ ≤(1/2) tan(θ/2).
In the five-configuration, each axis has four intersection points.
The tube center is
placed at the midpoint of the axial window of the four intersection points, and the
maximum offset of the outermost intersection point along the axis relative to the tube
center is about 0.4516. The exact values of the angle θ of the binding direction pair are
sin θ = 35/
√
11026 ≈0.333318, tan(θ/2) = 35/(99 +
√
11026) ≈0.171565 (the arith-
metic structure of the approximate readings 1/3 and 1/(3+2
√
2) is given in Section 9.1).
Substituting into the offset threshold:
(1/2 −0.4516) × 0.171565 ≈0.0082999.
Therefore taking δ ≤0.008 guarantees that all ten pairs of tubes satisfy the exact volume
equality, with about 3.6
This offset threshold can be connected with the rigid-mode reading as follows. The
offset s measures the misalignment of the obstruction center relative to the tube window:
26


<!-- page 27 -->

the intersection point should lie as close as possible to the tube mid-section, but the
same tube axis must simultaneously carry four intersection points, and after midpoint
placement of the window the outermost intersection point still has an axial offset of about
0.4516. If s increases, the allowed δ decreases; when |s| approaches 1/2, the threshold
tends to zero, and a unit-length tube core cannot carry the intersection point. Therefore,
at the tube-body level, the realizability of the local obstruction is controlled not only
by coplanarity of directions, but also by the joint constraint of window length and axial
offset. To make the five-configuration realizable again for a given δ, one must adjust
the direction parameters or the tube-center placement so that the |s| of each intersection
point falls into the allowed threshold range.
This adjustment is subject to the hard
constraint of the unit-length window and cannot be accomplished by an arbitrarily small
perturbation.
A level distinction must be maintained. The direction level determines whether the
local obstruction exists: in three dimensions the coplanarity condition has codimension
three, and in four dimensions the two-dimensional-subspace condition has codimension
six. The tube-body level determines whether, for a given δ, the obstruction can be exactly
carried by a unit-length tube core: the offset threshold gives the open condition for the
exact volume equality. The two cannot replace each other, but together they constitute
the signatures of the three-dimensional rigid mode and the four-dimensional pseudo-gap.
In three dimensions, the direction level requires a finite direction deformation to enter the
coplanar trajectory; the tube-body level further requires the offset and radius to satisfy
the exact threshold. In four dimensions, the degenerate trajectory at the direction level
has larger codimension, and even if the tube-body level satisfies the offset threshold,
the five-configuration on the degenerate trajectory is only a planar object and does not
provide combinatorial information beyond planar bookkeeping.
7.5
Applicability Boundaries and Risk Statements
First, the spectral diagnostic language is framework-internal language, not a physical
spectral theorem. All signatures are supported by the proved results of Chapters 3 to 6
and contain no additional assumptions.
Second, the three-dimensional rigid mode depends on Theorem 3 of Chapter 5 and
the rank counting of the linear system. The coplanarity condition is a codimension-three
closed set in direction space. Given a general direction, its distance to this closed set is
positive, so infinitesimal direction perturbation cannot enter it. But “finite deformation”
does not mean that there is a uniform positive lower bound; it only means that a nonzero
direction change is required, and the specific magnitude depends on the distance between
the initial direction and the target coplanar set.
Third, the four-dimensional pseudo-gap depends on Theorem 4 of Chapter 6 and the
rank counting of the linear system. The codimension increasing from three to six is an
exact count, and the neighborhood volume order changing from ρ3 to ρ6 is an asymptotic
statement. One cannot say “three orders of magnitude”, because as ρ tends to zero the
ratio is not a fixed constant.
Fourth, the offset threshold connects to the exact volume condition at the tube-
body level, not to the codimension in direction space. It does not change the line-level
conclusions of Chapters 5 and 6. When juxtaposing the two, one must maintain the level
distinction: the direction level determines the existence of the local obstruction, and the
27


<!-- page 28 -->

tube-body level determines the realizability and the exactness of the volume arithmetic
for a given δ.
Fifth, the Kakeya problem in four and higher dimensions remains open. This chapter
only gives the signature of the local fate of the five-configuration and does not claim a
full-dimensional result.
Sixth, the numerical verification protocol can be executed independently: randomly
generate directions, assemble the linear system, and use singular value decomposition to
read the rank and null-space dimension; at the tube-body level, for a given angle θ and
axial offset s, estimate the intersection volume by uniform sampling and compare with
the exact value. This protocol does not depend on external data sources and is only used
to check the theoretical predictions.
8
Open Boundaries and Honest Declarations
8.1
Organizing Principles of Open Boundaries
This chapter registers what this paper cannot or should not claim, distinguishing three
classes of statements.
The first class is proved conclusions. They have complete proofs or exact equalities,
including the offset threshold for the intersection volume of two tubes, the exact second-
order expansion of the union volume of the five-configuration, the three-dimensional di-
chotomy theorem, the four-dimensional dichotomy theorem, the exact values of the rank
of the linear system, and the codimension counting of the direction trajectory.
The second class is conditional conclusions.
They hold within explicit open con-
ditions, and beyond the open conditions the deviations or higher-order terms are not
quantified. The exactness of the union expansion and the exactness of the intersection
volume equality both belong to this class.
The third class is open problems and framework-internal readings. The full-dimensional
Kakeya problem in four and higher dimensions remains open. The bookkeeping termi-
nology and spectral diagnostic signatures are combinatorial-geometric language under
the encoding of this paper; their quantitative correspondence with external information
measures is outside the scope of this paper.
The following registers them item by item.
8.2
Attribution of the Three-Dimensional Full-Dimensional Re-
sult
The Hausdorff dimension of a three-dimensional Kakeya set is three, announced as solved
by Wang and Zahl in 2025. This paper does not claim any part of this theorem. In the
three-dimensional fate section, this paper only uses the dichotomy theorem for the five-
configuration and the rank counting of the linear system, and uses the result of Wang
and Zahl as a literature fact for corroboration: the three-dimensional global argument
can bypass local rigid units.
28


<!-- page 29 -->

If this literature fact is deleted, the constructions, exact volume equalities, dichotomy
theorem, rank counting, and trajectory codimension computation of Chapters 3 to 7 are
unaffected. The contribution of this paper is limited to a complete elementary dissection
of the minimal rigid unit, the five-configuration.
8.3
Applicability Scope of the Offset Threshold of Theorem 2
The exact equality for the transverse intersection volume of two tubes holds within the
offset threshold. Let both δ-tubes have radius δ, both have length 1, and let the angle
between the axes be θ, 0 < θ < π. Let the maximum absolute value of the axial offset of
the intersection point of the two axes along the two tube axes relative to their respective
tube centers be s, with s < 1/2. If
δ ≤(1/2 −s) tan(θ/2),
then the intersection volume of the two tubes is exactly
16δ3/(3 sin θ).
The sufficiency of this condition can be derived from the axial constraints. In the slice
integration, the half-length A of the admissible interval for the transverse variable a does
not exceed δ. The axial conditions of the first and second tubes respectively add a center
offset to the admissible interval for a. In the worst case, the axial condition of the second
tube requires
s tan θ + δ/ cos θ + δ ≤(1/2) tan θ.
The left side rearranges to δ(1 + cos θ)/ cos θ, and the right side is (1/2 −s) sin θ/ cos θ.
Multiplying both sides by cos θ, and using 1+cos θ = 2 cos2(θ/2), sin θ = 2 sin(θ/2) cos(θ/2),
gives
δ ≤(1/2 −s) tan(θ/2).
The axial condition of the first tube gives the same inequality. Therefore this threshold
is a sufficient condition.
When s = 0, the threshold degenerates to
δ ≤(1/2) tan(θ/2).
Beyond this threshold, the transverse interval is truncated by the axial conditions, and
edge trimming and tube-end effects intervene. The order of deviation is not quantified in
this paper. This paper only claims an exact equality within the threshold and does not
claim exactness outside the threshold.
8.4
Open Conditions and Parameter Registration for the Union
Expansion
The exact second-order expansion of the union volume of the five-configuration uses the
following parameter set:
t ∈{−0.7, −0.35, 0, 0.35, 0.7}.
29


<!-- page 30 -->

The direction of each parabola tangent is (1, 2t). The tube centers are placed at the
midpoints of the axial windows of the four intersection points on each axis.
Under
this placement, the pair-by-pair offset thresholds and the condition that the common
intersection of any three tubes is empty combine, and the final open condition is
δ ≤0.008.
Within this open condition, the union volume satisfies the exact equality
V (δ) = 5πδ2 −
∑︂
1≤i<j≤5
16δ3
3 sin θij
.
The third-order and higher-order terms are strictly zero.
The binding constraint comes from the combination of the minimum direction angle
and the maximum axial offset. The minimum direction angle occurs between the two
tangent lines corresponding to parameters 0.35 and 0.7. At this time
tan θ = 35/99,
sin θ = 35/
√
11026 ≈0.333318,
tan(θ/2) = 35/(99 +
√
11026) ≈0.171565
(1/3 and 1/(3 + 2
√
2) are their approximate readings; see Section 9.1). The maximum
absolute axial offset of this pair of intersection points along the two tube axes is
s = 21
√
74/400 ≈0.4516.
Substituting into the offset threshold:
(1/2 −0.4516) × 0.171565 ≈0.0082999.
Therefore δ ≤0.008 guarantees that this binding pair satisfies the exact volume equality,
retaining about 3.6
The common intersection of any three tubes being empty is guaranteed by the inradius
criterion. The minimum inradius of the triangle formed by any three axes is
343
40(35 +
√
3626 +
√
7301) ≈0.04747.
δ ≤0.008 is smaller than this value, so any three tubes have no common intersection
point.
The intersection not touching the tube ends is guaranteed by the end margin. The
maximum axial offset is 0.4516, the tube half-length is 0.5, and the end margin is at least
0.5−0.4516 = 0.0484. For any pair of tubes, the axial half-length of the intersection does
not exceed
δ cot(θ/2) ≤0.008 × (99 +
√
11026)/35 ≈0.04663.
The transverse radius does not exceed δ = 0.008. The intersection is contained in a
ball of radius not exceeding
√
0.046632 + 0.0082 ≈0.04731. Since 0.04731 < 0.0484, the
end-face truncation effect does not intervene.
Five-configurations in more general positions require case-by-case verification of empty
triple intersections, pair-by-pair offset thresholds, and end margins.
This paper only
claims the open condition under the above parameter set and window midpoint placement.
30


<!-- page 31 -->

8.5
Construction Registration: Coordinate Facts of the Unit-
Length Window
The parameters previously examined by the equidistant choice
t ∈{−2, −1, 0, 1, 2}
do not satisfy window fit under the unit-length tube core condition. The reason is as
follows.
Take the tangent line L0 corresponding to t = 0, i.e. y = 0. Its intersection points
with the other four tangent lines have x-coordinates
x = tj/2 ∈{−1, −0.5, 0.5, 1}.
The axial span of these four points along L0 is 1 −(−1) = 2. The axial range of the
tube core of a unit-length δ-tube is length 1, i.e. the axial parameter runs from −1/2 to
1/2. Any length-1 window can cover at most a point set with span not exceeding 1. The
above four intersection points have span 2, greater than 1, so there is no placement that
makes the same unit-length tube core simultaneously contain all four intersection points
on L0. Thus under this parameter set, the tube-core claim that “the tube intersection
structure is isomorphic to the tangent intersection structure” is refuted by a coordinate
fact.
This fact only refutes the tube-core realization for that set of parameters; it does not
refute the line-level conclusions, nor any theorem. At the line level, the ten intersection
points are mutually distinct and no three tangent lines are concurrent. The exact vol-
ume equality for two-tube intersections, the three-dimensional dichotomy theorem, the
four-dimensional dichotomy theorem, and the rank counting of the linear system are all
independent of the parameter choice.
After adopting the parameters
t ∈{−0.7, −0.35, 0, 0.35, 0.7}
the unit-length window fit holds. On the extreme line t = 0.7, the axial window length
of the four intersection points is the largest, namely
21
√
74/200 ≈0.9033,
strictly less than 1. The end margin is at least
(1 −21
√
74/200)/2 ≈0.0484.
The maximum axial offset is half the window length, namely
21
√
74/400 ≈0.4516.
The minimum spacing of intersection points is
7/40 = 0.175.
The minimum direction angle satisfies
sin θ = 35/
√
11026 ≈0.333318.
All downstream constants have been recomputed according to this parameter set and win-
dow midpoint placement. The registration date is the finalization date of this manuscript.
This registration is an honesty requirement: the coordinate facts of the construction must
be consistent with its proof conditions.
31


<!-- page 32 -->

8.6
Framework-Internal Status of the Bookkeeping Terminol-
ogy
The constraint network of Chapter 2 and the bookkeeping unit of Chapter 4 are direct
translations of standard combinatorial-geometric language under the encoding of this
paper. The Nerve complex of the five-configuration is the complete graph on five vertices
K5, with five vertices, ten edges, and six independent cycles. The six independent cycles
correspond to six independent ways of entanglement among inclusion–exclusion paths.
The status of these readings is limited to the encoding of this paper. Their quantitative
correspondence with external information measures is outside the scope of this paper. If
the bookkeeping terminology is deleted, the constructions, volume equalities, dichotomy
theorems, and rank counting of Chapters 3 to 6 are unaffected.
8.7
Case Corroboration and Literature Attribution
The theorems of Besicovitch, Davies, Wolff, Katz and Tao, and Wang and Zahl are all
established literature facts. Their use in this paper is limited to corroborating historical
position and global structure. If these cases are deleted, the constructions, theorems,
proofs, and numerical checks of Chapters 3 to 7 are unaffected.
Literature facts do not replace the proofs in this paper. This paper does not claim the
three-dimensional full-dimensional theorem, nor full-dimensional Kakeya results in four
and higher dimensions.
8.8
Four and Higher Dimensions Open and Higher-Order Terms
The Kakeya problem in four and higher dimensions remains open.
This paper only
gives the local fate of the five-configuration in four dimensions: a non-concurrent five-
configuration survives precisely on the degenerate trajectory where the five directions
are contained in some two-dimensional subspace. This trajectory has codimension three
in three dimensions and codimension six in four dimensions. The codimension increases
from three to six, an increase of three. If measured by the neighborhood radius ρ in
direction space, the volume order of the tubular neighborhood of this trajectory is ρ3 in
three dimensions and ρ6 in four dimensions. The accurate statement is that the neigh-
borhood volume order drops from ρ3 to ρ6; one cannot say “three orders of magnitude
are concentrated”.
As for higher-order inclusion–exclusion terms, within the five-configuration open con-
dition δ ≤0.008, any three tubes have no common intersection point, so the third-order
and higher-order terms are strictly zero. Five-configurations in more general positions
require case-by-case verification of empty triple intersections and offset thresholds. This
paper only claims exactness under the above parameter set and window midpoint place-
ment.
32


<!-- page 33 -->

8.9
Numerical Verification Protocol and Reproducibility Bound-
ary
This paper does not depend on public benchmark datasets. Numerical verification uses
parameterized simulation and linear algebra computation.
First, verification of the two-tube intersection volume. Input the angle θ, radius δ, and
axial offset s. Uniformly sample inside the first tube: uniform sampling in the transverse
disk and uniform sampling along the entire tube length in the axial direction. Decide
whether the sample falls into the second tube. Multiply the hit frequency by the first
tube volume to obtain a Monte Carlo estimate. Compare with the exact value
16δ3/(3 sin θ).
The sample size, random seed, and hit-decision tolerance should be registered.
This
verification only checks the numerical consistency of the theoretical equality and does
not replace a proof.
Second, verification of the union volume of the five-configuration. Input the parameter
set t ∈{−0.7, −0.35, 0, 0.35, 0.7}, with tube centers placed at the window midpoints.
Compute the sum of the ten pair intersection volumes, subtract from 5πδ2 to obtain
the second-order expansion prediction. Compare with direct Monte Carlo sampling of
the union volume. The third-order term should be judged zero because the common
intersection of any three tubes is empty.
Third, verification of the rank of the three-dimensional linear system.
Randomly
generate five three-dimensional unit directions, assemble the 10×10 matrix whose entries
are rational functions of the direction coordinates. Use singular value decomposition to
read the rank and null-space dimension.
The general direction set should have rank
7, with a three-dimensional null space coinciding with the span of perturbations of the
concurrent family; the coplanar direction set should have rank 4, with a six-dimensional
null space corresponding to five offsets plus the plane translation height.
Fourth, verification of the rank of the four-dimensional linear system.
Randomly
generate five four-dimensional unit directions, assemble the 20 × 15 matrix, with each
pair-intersection condition giving one row for each of two basis directions of the orthog-
onal complement of the spanned plane. Use singular value decomposition to read the
rank and null-space dimension. The general direction set should have rank 11, with a
four-dimensional null space coinciding with the span of the concurrent family; the two-
dimensional plane embedding direction set should have rank 8, with a seven-dimensional
null space corresponding to five offsets plus the two translation degrees of freedom of the
two-dimensional plane.
Fifth, environment registration. Random seeds, singular value decomposition toler-
ance, sample size, output table location, and running time should be recorded with the
verification. If not recorded, the numerical results serve only as statistical equivalence
checks, not as formal proofs.
8.10
Summary of Risks and Limitations
The contents that definitely hold include: the exact equality for the two-tube intersection
volume within the offset threshold; under the parameter set t ∈{−0.7, −0.35, 0, 0.35, 0.7}
and window midpoint placement, the exact second-order expansion of the union volume
33


<!-- page 34 -->

within δ ≤0.008; the three-dimensional dichotomy theorem and ranks 7/4; the four-
dimensional dichotomy theorem and ranks 11/8; the direction trajectory codimensions
three and six; the coordinate refutation fact that the unit-length window does not fit the
equidistant parameters t ∈{−2, −1, 0, 1, 2}.
The conditional contents are: after exceeding the offset threshold, the edge trim-
ming and tube-end effect deviations are not quantified; higher-order inclusion–exclusion
terms for five-configurations in more general positions require case-by-case verification;
numerical verification only checks theoretical predictions and does not replace proofs.
The open contents are: the full-dimensional Kakeya problem in four and higher di-
mensions; the quantitative correspondence between bookkeeping terminology and exter-
nal information measures; the applicability of spectral diagnostic signatures under more
general encodings.
This paper does not claim the three-dimensional full-dimensional theorem, nor full-
dimensional results in four and higher dimensions. Within the open boundary, this paper
registers only proved structures, conditional conclusions, and honest coordinate facts.
9
Exact Constants, Safety Margins, and Series In-
terfaces
9.1
Exact Registration of the Binding Constants and Near-Miss
Structure
This paper uses in several places the trigonometric constants of the binding direction pair
(the two tangent lines corresponding to parameters 7/20 and 7/10). This section gives
their exact registration and registers an accompanying arithmetic fact.
For the binding direction pair, tan θ = 35/99 is an exact equality. Hence sin θ =
35/
√
11026, cos θ = 99/
√
11026, and tan(θ/2) = 35/(99 +
√
11026) are all exact values,
numerically about 0.333318, 0.942814, and 0.171565, respectively.
Arithmetic fact: the denominator 11026 = 992 + 352 = 1052 + 1.
If 11026 were
exactly 1052, then sin θ = 35/105 = 1/3 would hold exactly. It differs by 1, so 1/3 is
not an exact value but a Diophantine approximation of sin θ, with relative error about
4.5 × 10−5; similarly, 1/(3 + 2
√
2) is an approximation of tan(θ/2), with relative error
about 4.8 × 10−5. The two approximations are indistinguishable from the exact values at
the fourth decimal place, and therefore entered earlier drafts of this paper. This paper
now uniformly registers the exact values; wherever binding constants are involved in the
sequel and appendices, 35/
√
11026, 35/(99 +
√
11026), and 0.0082999 are authoritative.
Downstream verification after the near-miss correction: the true value of the offset
threshold 0.0082999 is still strictly greater than 0.008; the end-criterion ball radius 0.04731
is still strictly less than the end margin 0.0484; the relative magnitude of the intersection
volume correction is about 4.6 × 10−5, below the statistical error of the Monte Carlo
verification in Appendix F.6. All inequality directions remain unchanged after the near-
miss correction.
This near-miss structure is an arithmetic property of the parameter set {−0.7, −0.35, 0, 0.35, 0.7},
not a designed feature: the reason for choosing this parameter set is window fit (Lemma
34


<!-- page 35 -->

3.1.4) and intersection spacing (Lemma 3.1.2), and the binding constant happening to
lie next to a near-miss integer point is an accompanying coordinate fact. This paper
registers it because its self-positioning is exact volume arithmetic: any constant claiming
to be “exact” must withstand independent recomputation.
9.2
Safety Margin Readings
The open condition δ ≤0.008 has explicit margins at each constraint, which are summa-
rized and registered in this section.
Threshold margin: the true value of the binding offset threshold is 0.0082999, (0.0082999−
0.008)/0.0082999 ≈3.6%.
End margin: the intersection envelope ball radius is 0.04731, the end margin is 0.0484,
and the absolute margin is about 0.0011 (2.3
Inradius margin: the minimum inradius is about 0.04747, and its ratio to δ = 0.008
is about 5.9.
Direction separation margin: the minimum direction angle is about 0.34 radians, and
its ratio to δ = 0.008 is about 42.
Reading: δ ≤0.008 is not a tight construction. The near-miss structure (Section
9.1) does not change any inequality direction, and the open condition maintains all strict
inequalities under the exact constants. At the same time, register: the above margins
are numerical robustness readings, not structural theorems; five-configurations in more
general positions still require case-by-case verification (see 8.4).
9.3
Position and Interfaces in This Series
This paper is Part D of the series “The Ladder of Truncation”, and its interfaces with
the first three parts are as follows.
Interface with Part A (Zhou and Zhou 2026a): Part A gives a unified criterion for
the trichotomy of hard truncation, soft truncation, and meta-truncation. Observation
2.3 of this paper (length cutoff cannot be replaced by shrinking δ) is exactly a coordinate
realization of that trichotomy criterion on Kakeya tube families: the unit-length window
is a hard cutoff, and δ is a soft parameter. This paper is the first explicit dissection on the
soft-truncation side: the window fit of the five-configuration gives explicit coordinates at
which the hard cutoff constraint takes effect.
Interface with Part B (Zhou and Zhou 2026b): Part B establishes the paradigm of
algebraic hard truncation, from Hurwitz’s theorem to G2 rigid anchoring, showing that
truncation is not arbitrary regularization but rigid structure. This paper gives a geometric
counterpart of the same idea: the axial diameter constraint (Observation 2.3) takes effect
before the radius constraint, and length scale and transverse scale are not interchangeable.
Interface with Part C (Zhou and Zhou 2026c): Part C gives spectral readings of
spectral gap preservation and regularity boundaries. The rank drop in Chapter 7 of this
paper (three dimensions 7→4, four dimensions 11→8, as a spectral gap reading) is an
encoding-internal instance of the same spectral diagnostic idea in a finite-dimensional
linear system. This correspondence is a framework-internal reading and does not claim
an external theorem.
Interface declaration: this paper does not depend on the specific results of Parts
A/B/C. All constructions, theorems, and proofs in Chapters 3 to 8 stand independently
35


<!-- page 36 -->

after deleting the positioning references of this section. The functions of the first three
parts in this paper are limited to historical positioning and reading comparison.
10
Conclusion
The five-configuration is the minimal rigid unit of geometric soft truncation. This paper
gives its complete elementary dissection: explicit construction, exact volume arithmetic,
the three-dimensional dichotomy theorem, the four-dimensional dichotomy theorem, and
dimensional ablation coordinates.
In terms of construction, take the tangent lines to the parabola y = x2 at parameters
t ∈{−0.7, −0.35, 0, 0.35, 0.7}. Any two tangent lines intersect at ((ti + tj)/2, titj). The
ten intersection points are mutually distinct, and no three tangent lines are concurrent.
The axial window of the four intersection points of each tangent line with the other four
along that axis is at most about 0.9033, strictly less than unit length 1, and the end
margin is at least about 0.0484. The tube centers are placed at the window midpoints,
and the maximum axial offset is about 0.4516. Therefore the unit-length cutoff can be
satisfied by window fit, and the intersection structure of five unit-length δ-tubes can be
realized as the complete graph on five vertices K5.
In terms of volume arithmetic, the transverse intersection volume of two tubes within
the offset threshold
δ ≤(1/2 −|s|) tan(θ/2)
is exactly
16δ3/(3 sin θ),
where θ is the angle between the axes and s is the maximum axial offset of the intersec-
tion point along the tube axis relative to the tube center. When s = 0, the threshold
degenerates to
δ ≤(1/2) tan(θ/2).
In the five-configuration, the exact constants of the binding direction pair are sin θ =
35/
√
11026, tan(θ/2) = 35/(99 +
√
11026), s ≈0.4516, and the threshold is about
0.0082999. After taking δ ≤0.008, the union volume has the exact second-order ex-
pansion:
V (δ) = 5πδ2 −
∑︂
1≤i<j≤5
16δ3
3 sin θij
,
and the third-order and higher-order terms are strictly zero. This expansion simulta-
neously requires that any three tubes have no common intersection point and that the
intersections do not touch the tube ends; δ ≤0.008 is less than the minimum inradius
about 0.04747, and the intersection envelope radius about 0.04731 is less than the end
margin about 0.0484.
The three-dimensional fate is completely characterized by the dichotomy theorem:
five lines with pairwise distinct directions that pairwise intersect are either concurrent or
coplanar. A non-concurrent five-configuration exists if and only if the five directions are
coplanar. The rank of the linear system is 7 for a non-coplanar direction set and 4 for a
coplanar direction set. The carrying trajectory has codimension three in direction space.
36


<!-- page 37 -->

In the four-dimensional fate, the dichotomy continues while the support set is ablated:
five lines with pairwise distinct directions that pairwise intersect are either concurrent,
or the five directions are contained in some two-dimensional subspace and the five lines
lie in the same affine two-dimensional plane. A non-concurrent five-configuration exists
if and only if the five directions are contained in a two-dimensional subspace. The rank is
11 for a general direction set and 8 for a degenerate direction set. The codimension of the
carrying trajectory increases from three in three dimensions to six in four dimensions;
if measured by the neighborhood radius ρ in direction space, the volume order of the
tubular neighborhood of the trajectory drops from ρ3 to ρ6. The local obstruction does
not disappear; it merely moves into a smaller house in a higher dimension.
This paper also gives an exact registration of the binding constants and the near-miss
structure (Section 9.1): 992 + 352 = 11026 = 1052 + 1, and 1/3 is a Diophantine ap-
proximation of sin θ, not an exact value; all downstream inequalities keep their directions
under the exact values (four safety margins are registered in Section 9.2). This paper is
Part D of the series “The Ladder of Truncation”, and its interfaces with Parts A/B/C
are positioning references; Chapters 3 to 8 stand independently (Section 9.3).
The three-dimensional full-dimensional theorem belongs to Wang and Zahl, and this
paper does not claim any part of it. The Kakeya problem in four and higher dimensions
remains open. The contribution of this paper is a complete elementary dissection of the
minimal rigid unit, the five-configuration, and explicit coordinates for realizability under
unit-length cutoff.
The unit-length cutoff itself constitutes a constraint, not mere regularization: the
intersection window must fit into length 1, forcing a trade-off between direction angular
spread and configuration scale. The above explicit family realizes K5 within δ ≤0.008
and realizes exact second-order bookkeeping.
Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Besicovitch, A. S. (1928). On Kakeya’s problem and a similar one. Mathematische
Zeitschrift, 27(1), 312–320.
[2] Davies, R. O. (1971). Some remarks on the Kakeya problem. Proceedings of the
Cambridge Philosophical Society, 69(3), 417–421.
[3] Federer, H. (1969). Geometric Measure Theory. Springer-Verlag, Berlin.
[4] Wolff, T. (1995). An improved bound for Kakeya type maximal functions. Revista
Matem´atica Iberoamericana, 11(3), 651–674.
37


<!-- page 38 -->

[5] Katz, N. H., & Tao, T. (2002). New bounds for Kakeya problems. Journal d’Analyse
Math´ematique, 87, 231–263.
[6] Bourgain, J. (1999). On the dimension of Kakeya sets and related maximal inequal-
ities. Geometric and Functional Analysis, 9(2), 256–282.
[7] Pottmann, H., & Wallner, J. (2001). Computational Line Geometry. Springer-Verlag,
Berlin.
[8] Wang, H., & Zahl, J. (2025). Volume estimates for unions of convex sets, and the
Kakeya set conjecture in three dimensions. arXiv:2502.17655.
[9] Borsuk, K. (1948). On the imbedding of systems of compacta in simplicial complexes.
Fundamenta Mathematicae, 35, 217–234.
[10] Guillemin, V., & Pollack, A. (1974). Differential Topology. Prentice-Hall, Englewood
Cliffs.
[11] Szemer´edi, E., & Trotter, W. T. (1983). Extremal problems in discrete geometry.
Combinatorica, 3(3–4), 381–392.
[12] Zhou, Changzheng, and Zhou, Ziqing. (2026). The Ladder of Truncation A: A Uni-
fied Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation. Zenodo.
https://doi.org/10.5281/zenodo.23148873
[13] Zhou, Changzheng, and Zhou, Ziqing. (2026). The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid An-
choring. Zenodo. https://doi.org/10.5281/zenodo.23151835
[14] Zhou, Changzheng, and Zhou, Ziqing. (2026). The Ladder of Truncation C: Spectral
Gap Preservation and Regularity Boundaries—Second-Order Convergence of Elliptic
Operator Discretizations and the Infeasibility Boundary Calibration for the Three-
Dimensional Navier–Stokes Problem. Zenodo. https://doi.org/10.5281/zenodo.
23156381
Appendix A: Explicit Construction and Combinato-
rial Verification (Theorem 1)
A.1 Parabola Tangent Family
Take the parabola y = x2. Choose five parameters
t1 = −7/10,
t2 = −7/20,
t3 = 0,
t4 = 7/20,
t5 = 7/10.
For each parameter t, define the tangent line
Lt : y = 2tx −t2.
38


<!-- page 39 -->

The direction vector is (1, 2t), and the unit direction is
ut = (1, 2t)/
√
1 + 4t2.
Take any two distinct tangent lines Li and Lj. Solve
2tix −t2
i = 2tjx −t2
j.
Since ti̸ = tj, we get
x = (ti + tj)/2,
y = titj.
Therefore the intersection formula is
Pij = ((ti + tj)/2, titj).
A.2 Mutual Distinctness of Intersection Points, Minimum Spac-
ing, and Window Fit
The five parameters are pairwise distinct, and the ten unordered pairs give ten intersection
points. If Pij = Pkl, then
(ti + tj)/2 = (tk + tl)/2,
titj = tktl.
The two unordered pairs have the same sum and the same product, hence are the same
unordered pair. Therefore the ten intersection points are mutually distinct.
The minimum spacing occurs between two pairs of intersection points sharing the
parameter 0. For example
P(−7/10, 0) = (−7/20, 0),
P(−7/20, 0) = (−7/40, 0).
Their distance is 7/40 = 0.175. All other point pairs have distance no less than this
value.
No three tangent lines are concurrent. If La, Lb, Lc are concurrent, then Pab = Pac.
By mutual distinctness of intersection points, the unordered pairs {a, b} and {a, c} are
the same, so b = c, contradicting that the three tangent lines are distinct.
Fix a tangent line Lt. The axial window length of its four intersection points with
the other four tangent lines along Lt is computed as follows. The x-coordinate of the
intersection point Pt,tj on Lt is
xj = (t + tj)/2.
Along the unit direction of Lt, the difference of axial parameters equals the difference of
x-coordinates multiplied by
√
1 + 4t2. Therefore the window length is
√
1 + 4t2 · (max xj −min xj).
We divide into three cases.
Case one: |t| = 7/10. The other four parameters are −7/10, −7/20, 0, 7/20. The
corresponding x-coordinates are
0, 7/40, 7/20, 21/40.
39


<!-- page 40 -->

The maximum difference is 21/40. Multiplying by
√︁
1 + 4(49/100) =
√︁
74/25 =
√
74/5,
gives the window length
(21/40) ·
√
74/5 = 21
√
74/200 ≈0.9033.
Case two: |t| = 7/20. The other four parameters are −7/10, −7/20, 0, 7/10. The
corresponding x-coordinate range is 7/10. Multiplying by
√︁
1 + 4(49/400) =
√︁
149/100 =
√
149/10,
gives the window length
(7/10) ·
√
149/10 = 7
√
149/100 ≈0.8545.
Case three: t = 0. The other four parameters are ±7/10, ±7/20. The corresponding
x-coordinate range is 7/10. The unit direction vector is (1, 0), so the window length is
7/10 = 0.7.
The maximum among the three cases is 21
√
74/200 ≈0.9033, strictly less than 1.
The end margin is
(1 −21
√
74/200)/2 ≈0.0484.
Place the center of the length-1 δ-tube at the midpoint of the axial window of the four
intersection points on that axis. Then the axial distance from the farthest intersection
point to the center is half the window length, namely
21
√
74/400 ≈0.4516.
This value is less than 1/2.
A.3 Projection Band Disjointness Criterion and Three-Tube Ex-
clusion
Take any three axes. By the fact that no three tangent lines are concurrent, the three
axes pairwise intersect and are not concurrent, forming a planar triangle. A nonempty
common intersection of the three tubes means there exists a point whose distance to the
three axes is all less than δ.
In the plane of the triangle, a point with distance less than δ to all three sides exists if
and only if δ is greater than the inradius of the triangle. Therefore a sufficient condition
for the common intersection of the three tubes to be empty is δ < rmin, where rmin is the
minimum inradius of the triangles formed by all three-axis combinations.
Check item by item all combinations of any three of the five tangent lines. Using
the symmetry of the parameter set about the origin, it suffices to check combinations
containing non-positive parameters. The minimum inradius among the ten three-line
combinations is
343
40(35 +
√
3626 +
√
7301) ≈0.04747.
This minimum occurs for the three tangent lines with parameters −7/10, −7/20, 0.
40


<!-- page 41 -->

A coarser projection band disjointness criterion is δ < 0.055, obtained from the dis-
jointness of the projections of the three side bands in the triangle plane. The final binding
constraint takes the tighter δ ≤0.008, so the common intersection of any three tubes is
empty.
A.4 Tubification and Open Condition
Take δ ≤0.008. For each tangent line Lt, place the tube center according to the window
midpoint placement of A.2, and construct a δ-tube Ut of radius δ and length 1.
Take any two tubes Ui and Uj. Their axes intersect at Pij. This intersection point
lies on both axes, with transverse distance 0; its axial offsets along the two tubes are at
most 0.4516 and 0.4272, respectively, less than 1/2. Therefore Pij simultaneously lies in
the tube cores of both tubes. The ten pairs of tubes intersect pairwise.
The common intersection of any three tubes is empty, for the reason in A.3. δ ≤0.008
is less than the minimum inradius about 0.04747.
Check the legal family condition. The minimum direction angle occurs between the
directions corresponding to parameters 7/20 and 7/10. At this time tan θ = 35/99, θ
is approximately 19.47◦, and the exact value is sin θ = 35/
√
11026 ≈0.333318 (1/3 is
an approximate reading; see Section 9.1). The minimum direction angle is about 0.34
radians, far larger than δ ≤0.008. Therefore the angular distance between any two of
the five directions is at least δ, and the tube family is a legal family.
Thus the five δ-tubes form a five-configuration whose Nerve is exactly the complete
graph on five vertices K5.
Appendix B: Complete Slice Integration for the Two-
Tube Intersection Volume (Theorem 2)
B.1 Coordinates and Constraints
Let two δ-tubes both have radius δ, both have length 1, and let the angle between their
axes be θ, 0 < θ < π. The two axes intersect transversely at the origin O. Let the
absolute value of the axial offset of O along the first tube axis relative to the first tube
center be s1, and along the second tube axis relative to the second tube center be s2. Let
s = max(s1, s2), and assume s < 1/2.
Take the first tube axis as the x-axis, and the direction of the second tube axis as
u = (cos θ, sin θ, 0). Let the coordinate of the first tube center along the x-axis be c1,
and the coordinate of the second tube center along its axis be c2. By definition, |c1| ≤s,
|c2| ≤s.
A point (x, y, z) in the first tube satisfies |x −c1| ≤1/2, y2 + z2 ≤δ2. A point in the
second tube satisfies the axial condition |x cos θ + y sin θ −c2| ≤1/2, and the transverse
distance condition (x sin θ −y cos θ)2 + z2 ≤δ2.
41


<!-- page 42 -->

B.2 Change of Variables
Let a = x sin θ −y cos θ. The Jacobian determinant of the transformation from (x, y, z)
to (a, y, z) is sin θ, so dx dy dz = da dy dz/ sin θ. The transverse condition of the second
tube becomes a2+z2 ≤δ2. For fixed z, let A =
√
δ2 −z2. Then the transverse admissible
interval for a is [−A, A], and A ≤δ. The transverse condition of the first tube gives the
admissible interval for y also as [−A, A].
B.3 Midpoint Case Threshold
First consider s = 0, i.e. the intersection point lies in the mid-sections of both tubes.
The axial condition of the second tube is |a cot θ + y/ sin θ| ≤1/2. Multiplying by tan θ
gives |a + y/ cos θ| ≤(1/2) tan θ. Therefore the center of the axial admissible interval
for a from the second tube is ac2 = −y/ cos θ, and the half-length is B = (1/2) tan θ.
To require the transverse interval [−A, A] to lie completely inside the axial admissible
interval of the second tube, it suffices that |ac2| + A ≤B. The worst case is |y| ≤δ,
A ≤δ, so δ/ cos θ + δ ≤(1/2) tan θ. Rearranging:
δ(1/ cos θ + 1) ≤(1/2) tan θ.
The left side is δ(1 + cos θ)/ cos θ, and the right side is (1/2) sin θ/ cos θ. Multiplying
both sides by cos θ gives δ(1 + cos θ) ≤(1/2) sin θ. Using 1 + cos θ = 2 cos2(θ/2), sin θ =
2 sin(θ/2) cos(θ/2), this simplifies to
δ ≤(1/2) tan(θ/2).
The axial condition of the first tube gives the same inequality.
B.4 Exact Integration
Below the threshold, for every (y, z) satisfying y2 + z2 ≤δ2, the admissible range of the
variable a is exactly [−A, A], and is not truncated by the axial conditions. Therefore the
intersection volume is
V∩=
1
sin θ
∫︂δ
−δ
∫︂A
−A
∫︂A
−A
da dy dz =
1
sin θ
∫︂δ
−δ
(2A)2dz =
1
sin θ
∫︂δ
−δ
4(δ2 −z2)dz
=
4
sin θ
∫︂δ
−δ
(δ2 −z2)dz =
4
sin θ · 4δ3
3
= 16δ3
3 sin θ.
Therefore the exact equality in the midpoint case is
V∩= 16δ3/(3 sin θ).
42


<!-- page 43 -->

B.5 Automatic Axial Verification
From δ ≤(1/2) tan(θ/2), we get δ cot(θ/2) ≤1/2. For any point in the intersection, the
transverse constraints give |y| ≤δ, |a| ≤δ. Hence
|x| = |(a + y cos θ)/ sin θ| ≤δ(1 + cos θ)/ sin θ = δ cot(θ/2) ≤1/2.
Similarly,
|x cos θ + y sin θ| = |a cot θ + y/ sin θ| ≤δ(cos θ + 1)/ sin θ = δ cot(θ/2) ≤1/2.
Therefore the absolute value of the axial coordinate of the point along either tube axis
relative to the intersection point does not exceed 1/2. In the midpoint case the tube
center is at the intersection point, so the axial constraints are automatically satisfied.
B.6 Generalization to Axial Offsets
Now allow |c1| ≤s, |c2| ≤s, s < 1/2.
The axial condition of the second tube is |a cot θ + y/ sin θ −c2| ≤1/2. Multiplying
by tan θ gives |a + y/ cos θ −c2 tan θ| ≤(1/2) tan θ. Therefore the center of the axial
admissible interval for a from the second tube is ac2 = c2 tan θ −y/ cos θ, and the half-
length is B = (1/2) tan θ.
Thus |ac2| ≤|c2| tan θ + |y|/ cos θ ≤s tan θ + δ/ cos θ.
The transverse half-length
A ≤δ. Requiring |ac2| + A ≤B, a sufficient condition is
s tan θ + δ/ cos θ + δ ≤(1/2) tan θ.
Rearranging:
δ(1/ cos θ + 1) ≤(1/2 −s) tan θ.
The left side is δ(1 + cos θ)/ cos θ, and the right side is (1/2 −s) sin θ/ cos θ. Multiplying
both sides by cos θ gives δ(1 + cos θ) ≤(1/2 −s) sin θ. Using 1 + cos θ = 2 cos2(θ/2),
sin θ = 2 sin(θ/2) cos(θ/2), we get
2δ cos2(θ/2) ≤2(1/2 −s) sin(θ/2) cos(θ/2).
Dividing by 2 cos(θ/2) > 0 gives δ cos(θ/2) ≤(1/2 −s) sin(θ/2), i.e.
δ ≤(1/2 −s) tan(θ/2).
The axial condition of the first tube is |(a + y cos θ)/ sin θ −c1| ≤1/2, i.e. |a + y cos θ −
c1 sin θ| ≤(1/2) sin θ.
The center of its a-interval is ac1 = c1 sin θ −y cos θ, and the
half-length is C = (1/2) sin θ. From |c1| ≤s, |y| ≤δ, A ≤δ, a sufficient condition is
s sin θ + δ cos θ + δ ≤(1/2) sin θ,
i.e. δ(1 + cos θ) ≤(1/2 −s) sin θ, which also simplifies to
δ ≤(1/2 −s) tan(θ/2).
Therefore the offset threshold is uniformly
δ ≤(1/2 −s) tan(θ/2).
When s = 0, it degenerates to δ ≤(1/2) tan(θ/2). Within this threshold, the intersection
volume is still exactly 16δ3/(3 sin θ).
43


<!-- page 44 -->

Appendix C: Exact Second-Order Inclusion–Exclusion
Expansion of the Union Volume (Section 4.3)
C.1 Single-Tube Volume
Each δ-tube is a right circular cylinder of radius δ and length 1, so the single-tube volume
is V1 = πδ2. The sum of the five tube volumes is 5πδ2.
C.2 Second-Order Term
In the five-configuration, any two tubes intersect transversely.
By Appendix B, the
intersection volume of the (i, j)-th pair is
V∩,ij = 16δ3/(3 sin θij),
where θij is the angle between the axes of the i-th and j-th tubes.
C.3 Absence of Third Order
The Nerve complex of the five-configuration is K5, which contains no two-dimensional
simplex, i.e. any three tubes have no common intersection point. Therefore V∩,ijk = 0
for all distinct indices i, j, k. Higher-order intersections are likewise zero.
C.4 Exact Expansion and Pair-by-Pair Offset Threshold Truth
Table
The inclusion–exclusion expansion is exactly truncated at the second order:
V (δ) = 5πδ2 −
∑︂
1≤i<j≤5
16δ3
3 sin θij
.
The third-order and higher-order terms are strictly zero. This expansion requires simul-
taneously satisfying the pair-by-pair offset thresholds, the common intersection of any
three tubes being empty, and the intersections not touching the tube ends.
The pair-by-pair parameter truth table is as follows. The parameters are
t ∈{−7/10, −7/20, 0, 7/20, 7/10}, and the direction slope is 2t. Let s denote the maxi-
mum absolute value of the axial offsets of the two axes of each pair of tubes (computed
according to midpoint placement of the four-intersection window on each axis), and let
the threshold be T = (1/2 −s) tan(θ/2). The angles in the table uniformly adopt the
acute-angle convention θ ∈(0, π/2].
For (1, 2) and (4, 5): sin θ = 35/
√
11026 ≈0.333318, tan(θ/2) ≈0.171565, s =
0.45162, T ≈0.008300.
For (1, 3) and (3, 5): sin θ ≈0.813733, tan(θ/2) ≈0.514620, s = 0.35000, T ≈
0.077193.
For (1, 4) and (2, 5): sin θ ≈0.999955, tan(θ/2) ≈0.990523, s = 0.42723, T ≈
0.072080.
44


<!-- page 45 -->

For (1, 5): sin θ ≈0.945946, tan(θ/2) ≈0.714286, s = 0.45162, T ≈0.034556.
For (2, 3) and (3, 4): sin θ ≈0.573462, tan(θ/2) ≈0.315214, s = 0.17500, T ≈
0.102445.
For (2, 4): sin θ ≈0.939596, tan(θ/2) ≈0.700000, s = 0.21361, T ≈0.200472.
Convention note: for (1, 5), the oriented angle between the two directions is obtuse
108.92◦; under the (0, π) convention of Theorem 2, taking tan(θ/2) = 1.4000 gives a
looser threshold (about 0.0678). This paper uniformly adopts the acute-angle convention
and takes the tight threshold; both readings are far larger than δ ≤0.008, and neither
affects the judgment of the open condition.
The tightest constraint comes from (1, 2) and (4, 5), i.e. the parameter pair −7/10
and −7/20, and the pair 7/20 and 7/10, whose threshold is T ≈0.0082999. Therefore
taking δ ≤0.008 satisfies all ten pairs, retaining about 3.6
The common intersection of any three tubes being empty is guaranteed by the inradius
criterion. The minimum inradius is about 0.04747, and δ ≤0.008 is less than this value.
The intersections do not touch the tube ends. For any pair of tubes, the axial half-
length of the intersection does not exceed
δ cot(θ/2) ≤0.008 × (99 +
√
11026)/35 ≈0.04663.
The transverse radius does not exceed δ = 0.008. Hence the intersection is contained in
a ball of radius not exceeding
√
0.046632 + 0.0082 ≈0.04731. The end margin is at least
0.5 −0.4516 = 0.0484. Since 0.04731 < 0.0484, the end-face truncation effect does not
intervene.
The final open condition is δ ≤0.008. Within this open condition, the union volume
satisfies the exact second-order expansion, and the third-order and higher-order terms
are strictly zero.
Appendix D: Three-Dimensional Dichotomy and Ex-
act Rank of the Linear System (Theorem 3, Section
5.2)
D.1 Three-Dimensional Dichotomy Theorem
Let five lines L1, L2, L3, L4, L5 in space have pairwise distinct directions, and let any two
lines intersect. Then either the five lines are concurrent, or all five lines lie in the same
plane. In particular, a non-concurrent five-configuration exists if and only if the five
directions are coplanar.
The proof is as follows.
Take the intersection point P of L1 and L2. Since the directions are different, L1 and
L2 span a unique affine plane π. For the remaining lines Lk, let ak = Lk∩L1, bk = Lk∩L2.
Both ak and bk lie in π.
If ak̸ = bk, then Lk passes through two distinct points in π, so Lk lies entirely in π.
If ak = bk, then this point lies simultaneously on L1 and L2, hence equals P. At this
point Lk passes through P. If the direction of Lk lies in the direction space of π, then Lk
lies in π; if not, then Lk pierces out of π from P.
45


<!-- page 46 -->

If there exists some Lk piercing out of π, then for any other Lm: if Lm lies in π, its
intersection with Lk can only be P, so Lm passes through P; if Lm also passes through
P or also pierces out of π, the conclusion is likewise that it passes through P. Thus all
lines pass through P, and the five lines are concurrent.
If there is no line piercing out of π, then all five lines lie in π.
The two cases exhaust all possibilities. The theorem is proved.
If the five lines are non-concurrent, then by the theorem they can only all be coplanar,
and their directions are automatically coplanar. Conversely, if the five directions are
coplanar, the tangent-line construction of Chapter 3 gives a non-concurrent example.
Therefore the necessary and sufficient condition for the existence of a non-concurrent
five-configuration is that the five directions are coplanar.
D.2 Construction of the Three-Dimensional Linear System
Fix five directions ui. Write each line as
Li : pi + tui,
where pi ·ui = 0. In three dimensions each pi has two degrees of freedom, so the five base
points have ten unknowns in total.
Two lines Li and Lj intersect if and only if
(pi −pj) · (ui × uj) = 0.
The ten pairs of lines give ten homogeneous linear equations, forming Mp = 0, where M
is a 10 × 10 matrix whose entries are rational functions of the direction coordinates.
D.3 Non-Coplanar Direction Set: Rank 7
If the five directions are not coplanar, by Theorem 3 the solution set is exactly the
concurrent family. The concurrent family is parameterized by the common point P:
pi = P −(P · ui)ui.
The map from P to (p1, . . . , p5) is injective, so the solution space has dimension 3. Hence
rank M = 10 −3 = 7.
The null space is three-dimensional and coincides with the span of perturbations of the
concurrent family.
D.4 Coplanar Direction Set: Rank 4
If the five directions are coplanar, suppose they are contained in a two-dimensional sub-
space V . By Theorem 3, all five lines lie in the same affine plane. The position of each
line in this plane is determined by one offset, so the five offsets give five dimensions;
46


<!-- page 47 -->

the affine plane itself has one translation height in the normal direction, one dimension.
Hence the solution space has dimension 5 + 1 = 6. Therefore
rank M = 10 −6 = 4.
There are no other degenerate cases: the rank takes only 7 and 4, and the dividing line
is whether the five directions are coplanar.
D.5 Machine-Check Correspondence
Machine check 3 confirms, over 40 random general direction sets, that the rank is always
7, and that the null space coincides with the span of perturbations of the concurrent
family; it also confirms that the rank of the tangent direction set is 4.
The tangent
direction vectors are (1, 2t, 0), whose third coordinate is all zero, so the five directions
are coplanar. The execution environment, random seeds, and result tables are given in
Appendix F.6.
Appendix E: Four-Dimensional Dichotomy, Rank, and
Trajectory Codimension (Theorem 4, Section 6.2)
E.1 Four-Dimensional Dichotomy Theorem
Let five lines L1, L2, L3, L4, L5 in four-dimensional space have pairwise distinct directions,
and let any two lines intersect.
Then either the five lines are concurrent, or all five
directions are contained in some two-dimensional subspace and all five lines lie in the
same affine two-dimensional plane.
In particular, a non-concurrent five-configuration
exists if and only if the five directions are contained in some two-dimensional subspace.
The proof is isomorphic to the three-dimensional case. Take the intersection point P
of L1 and L2; the two lines span an affine two-dimensional plane π. For the remaining
Lk, let ak = Lk ∩L1, bk = Lk ∩L2, both in π.
If ak̸ = bk, then Lk lies in π. If ak = bk, then this point equals P, and Lk passes
through P. If there exists Lk passing through P and whose direction pierces out of π,
then the intersection of any other line with Lk can only be P, so all pass through P, and
the five lines are concurrent. If no such piercing exists, then all five lines lie in π, and
their directions all lie in the two-dimensional direction subspace of π.
When the directions are coplanar, embedding the tangent-line construction of Chapter
3 into this two-dimensional plane gives a non-concurrent example. The theorem is proved.
E.2 Construction of the Four-Dimensional Linear System
Fix five directions ui. Write each line as
Li : pi + tui,
47


<!-- page 48 -->

where pi · ui = 0. In four dimensions each pi has three degrees of freedom, so the five
base points have fifteen unknowns in total.
Two lines Li and Lj intersect if and only if
pi −pj ∈span(ui, uj).
Equivalently, pi−pj is orthogonal to the orthogonal complement of span(ui, uj). span(ui, uj)
has dimension 2, and its orthogonal complement has dimension 4 −2 = 2. Take a basis
vij,1, vij,2 of the orthogonal complement; the intersection condition becomes two linear
equations:
(pi −pj) · vij,1 = 0,
(pi −pj) · vij,2 = 0.
The ten pairs of lines give twenty equations in total, forming Mp = 0, where M is a
20 × 15 matrix.
E.3 General Direction Set: Rank 11
If the five directions span at least three dimensions, by Theorem 4 the solution set is
exactly the concurrent family. The concurrent family is parameterized by the common
point P:
pi = P −(P · ui)ui.
The map from P to (p1, . . . , p5) is injective. If P and Q give the same set of pi, then
P −Q = ((P −Q) · ui)ui
holds for each i. If P −Q is nonzero, then it must be parallel to every ui. The five
directions are pairwise distinct and span at least three dimensions, so they cannot all be
parallel to the same nonzero vector. Hence P = Q. The solution space has dimension 4.
Therefore
rank M = 15 −4 = 11.
The null space is four-dimensional and coincides with the span of the concurrent family.
E.4 Degenerate Direction Set: Rank 8
If the five directions are contained in a two-dimensional subspace V , then all five lines
lie in the same affine two-dimensional plane P0 + V . The orthogonal complement of V
has dimension 2, and the translation of the affine plane is determined by the projection
of P0 onto V ⊥, giving two translation degrees of freedom. The position of each line in V
is determined by one offset, so the five offsets give five dimensions. Hence the solution
space has dimension 5 + 2 = 7. Therefore
rank M = 15 −7 = 8.
The null space is seven-dimensional, corresponding to five offsets plus the two translation
degrees of freedom of the two-dimensional plane.
There are no other degenerate cases: the rank takes only 11 and 8, and the dividing
line is whether the five directions are contained in some two-dimensional subspace.
48


<!-- page 49 -->

E.5 Trajectory Dimension and Codimension
Three-dimensional case. The direction space is (S2)5, of dimension 5 × 2 = 10. The
direction trajectory carrying the five-configuration is: first choose a two-dimensional
subspace, i.e. Gr(2, 3), of dimension 2 × (3 −2) = 2; each of the five directions chooses a
point on the unit circle of this subspace, contributing 5 dimensions. The total dimension
of the trajectory is 2 + 5 = 7. The codimension is 10 −7 = 3.
Four-dimensional case. The direction space is (S3)5, of dimension 5 × 3 = 15. The
direction trajectory carrying the five-configuration is: first choose a two-dimensional
subspace, i.e. Gr(2, 4), of dimension 2 × (4 −2) = 4; each of the five directions chooses a
point on the unit circle of this subspace, contributing 5 dimensions. The total dimension
of the trajectory is 4 + 5 = 9. The codimension is 15 −9 = 6.
Therefore the carrying trajectory changes from codimension three in the three-dimensional
case to codimension six in the four-dimensional case, an increase in codimension of three.
If measured by the neighborhood radius ρ in direction space, the volume order of the
tubular neighborhood of the trajectory drops from ρ3 to ρ6. The accurate statement is
that the neighborhood volume order drops from ρ3 to ρ6; one cannot say “three orders of
magnitude are concentrated”.
Appendix F: Machine-Check Protocol, Algorithm De-
scription, and Numerical Tables
F.1 Machine Check 1: Explicit Construction of the Five-Configuration
Input parameters t = −0.7, −0.35, 0, 0.35, 0.7. Compute the ten intersection points ac-
cording to the intersection formula
Pij = ((ti + tj)/2, titj).
Output:
The ten intersection points are mutually distinct;
minimum spacing 7/40 = 0.175;
maximum arc length of the single-line intersection window 21
√
74/200 ≈0.9033;
end margin at least (1 −21
√
74/200)/2 ≈0.0484;
after placing the tube center at the window midpoint, maximum axial offset 21
√
74/400 ≈
0.4516;
binding direction pair sin θ = 35/
√
11026 ≈0.333318, tan(θ/2) = 35/(99+
√
11026) ≈
0.171565, offset threshold ≈0.0082999;
union expansion open condition δ ≤0.008.
Algorithm description: for each t, generate the other four parameters, compute the
intersection point x-coordinates, sort them, take the maximum difference, multiply by
the axial factor
√
1 + 4t2 from direction normalization, and obtain the window length.
Take the maximum over all t. The tube center is taken at the window midpoint.
49


<!-- page 50 -->

F.2 Machine Check 2: Monte Carlo for Two-Tube Intersection
Nine groups for the midpoint case. Two tubes of radius δ, length 1, axis angle θ, with
center lines intersecting transversely at their respective midpoints. Uniformly sample
inside the first tube: uniform sampling in the transverse disk and uniform sampling
along the entire tube length in the axial direction.
Decide whether the sample falls
simultaneously into the second tube.
Sampling parameters: θ ∈{90◦, 60◦, 30◦}; δ ∈{0.04, 0.02, 0.01}.
Corresponding
thresholds: δ0(90◦) = 0.5, δ0(60◦) ≈0.288675, δ0(30◦) ≈0.133975.
All nine groups’
δ are below their respective thresholds. The exact value is
Vexact = 16δ3/(3 sin θ).
The Monte Carlo estimate is VMC = hit count/N × πδ2. N is taken as 2 000 000. The
deviations of the nine groups from the exact values should fall within statistical error.
Offset case protocol. Take the binding direction pair, θ∗≈19.47◦, sin θ∗= 35/
√
11026 ≈
0.333318. The axial offsets of the two tubes are about 0.4516 and 0.4272. Take δ ∈
{0.007, 0.003, 0.001}. The offset threshold is about 0.0082999, and all three δ are below
the threshold. Estimate the volume by the same sampling and hit decision, and compare
with the exact value.
Algorithm description:
for theta in [90 deg, 60 deg, 30 deg]:
compute threshold delta0 = 0.5 * tan(theta/2)
for delta in [0.04, 0.02, 0.01]:
if delta <= delta0:
uniformly sample N points in the first tube
count points that also fall in the second tube
V_MC
= (count / N) * pi * delta^2
V_exact = 16 * delta^3 / (3 * sin(theta))
record relative deviation and standard error
Offset case:
theta* = 19.47 deg, sin(theta*) = 35/sqrt(11026)
offsets about 0.4516 and 0.4272
delta in [0.007, 0.003, 0.001]
threshold (0.5 - 0.4516) * tan(theta*/2) approx 0.0083
execute with the same sampling and decision
50


<!-- page 51 -->

F.3 Machine Check 3: Rank Structure of the Three-Dimensional
Linear System
Randomly generate five three-dimensional unit directions, 40 independent samples. As-
semble the 10×10 matrix whose entries are rational functions of the direction coordinates.
Use singular value decomposition to determine the rank and null space. Output: gen-
eral direction set: rank always 7, null space three-dimensional, coinciding with the span
of perturbations of the concurrent family; tangent direction set: rank 4, null space six-
dimensional, corresponding to five offsets plus the plane translation height. Algorithm
description: random direction generation, pairwise cross products, assembly of intersec-
tion condition rows, singular value decomposition, and determination of the number of
zero singular values by tolerance. Execution results are registered in F.6.
F.4 Machine Check 4: Rank Structure of the Four-Dimensional
Linear System
Randomly generate five four-dimensional unit directions, 40 independent samples. As-
semble the 20 × 15 matrix, with each pair-intersection condition giving one row for each
of the two basis directions of the orthogonal complement of span(ui, uj). Use singular
value decomposition to determine the rank and null space. Output: general direction
set: rank always 11, null space four-dimensional, coinciding with the span of the con-
current family; two-dimensional plane embedding direction set: rank 8, null space seven-
dimensional, corresponding to five offsets plus the two translation degrees of freedom of
the two-dimensional plane. Execution results are registered in F.6.
F.5 Verification Guidelines
Machine check 1 is closed-form formula computation and can be checked step by step by
hand. Machine check 2 is parameterized Monte Carlo and does not depend on external
data sources; the sample size, random seed, and hit-decision tolerance should be regis-
tered. Machine checks 3 and 4 are random direction generation, matrix assembly, and
singular value decomposition, and do not depend on external data sources; the singu-
lar value decomposition tolerance and random seed should be registered. All numerical
verifications only check the numerical consistency of theoretical predictions and do not
replace formal proofs.
F.6 Registration Table of Machine-Check Execution Results
F.6.1 Environment registration. Python 3, NumPy float64, independent implemen-
tation (not reuse of the manuscript appendix scripts); vectorized Monte Carlo sampling;
singular value decomposition tolerance 1e-8; random seeds registered row by row; running
date is the finalization date of this manuscript.
F.6.2 Reproduction confirmation of machine check 1. Ten intersection points
mutually distinct; minimum spacing 0.175000; window maximum 0.903244; end margin
0.048378; maximum axial offset 0.451622; true threshold of the binding pair 0.0082999;
all consistent with the closed form.
51


<!-- page 52 -->

F.6.3 Machine check 2 result table (N = 2×106 per group, seeds 20261006–
20261017).
Midpoint θ = 90◦, δ = 0.04, seed 20261006: VMC = 3.411016 × 10−4, Vexact =
3.413333 × 10−4, deviation −0.068%, SE 0.262
Midpoint θ = 90◦, δ = 0.02, seed 20261007: VMC = 4.243224 × 10−5, Vexact =
4.266667 × 10−5, deviation −0.549%, SE 0.376
Midpoint θ = 90◦, δ = 0.01, seed 20261008: VMC = 5.294840 × 10−6, Vexact =
5.333333 × 10−6, deviation −0.722%, SE 0.536
Midpoint θ = 60◦, δ = 0.04, seed 20261009: VMC = 3.936240 × 10−4, Vexact =
3.941378 × 10−4, deviation −0.130%, SE 0.242
Midpoint θ = 60◦, δ = 0.02, seed 20261010: VMC = 4.897240 × 10−5, Vexact =
4.926722 × 10−5, deviation −0.598%, SE 0.349
Midpoint θ = 60◦, δ = 0.01, seed 20261011: VMC = 6.146212 × 10−6, Vexact =
6.158403 × 10−6, deviation −0.198%, SE 0.500
Midpoint θ = 30◦, δ = 0.04, seed 20261012: VMC = 6.822107 × 10−4, Vexact =
6.826667 × 10−4, deviation −0.067%, SE 0.178
Midpoint θ = 30◦, δ = 0.02, seed 20261013: VMC = 8.542493 × 10−5, Vexact =
8.533333 × 10−5, deviation +0.107%, SE 0.262
Midpoint θ = 30◦, δ = 0.01, seed 20261014: VMC = 1.066382 × 10−5, Vexact =
1.066667 × 10−5, deviation −0.027%, SE 0.377
Offset θ∗≈19.47◦, δ = 0.007, seed 20261015: VMC = 5.479117 × 10−6, Vexact =
5.488249 × 10−6, deviation −0.166%, SE 0.367
Offset θ∗≈19.47◦, δ = 0.003, seed 20261016: VMC = 4.345058 × 10−7, Vexact =
4.320196 × 10−7, deviation +0.575%, SE 0.569
Offset θ∗≈19.47◦, δ = 0.001, seed 20261017: VMC = 1.598757 × 10−8, Vexact =
1.600073 × 10−8, deviation −0.082%, SE 0.988
Interpretation: the maximum ratio of the absolute deviation to the respective standard
error among the twelve groups is about 1.7 (occurring in the θ = 60◦, δ = 0.02 group);
all |ratio| ≤2, falling within statistical error.
F.6.4 Machine check 3 results (seed 20261005, 40 random general direction
sets). Rank 7 occurs 40/40; null space three-dimensional; the minimum typical angle
cosine between the null space and the span of perturbations of the concurrent family is
about 4.6 × 10−17; the tangent direction set has rank 4 and a six-dimensional null space.
F.6.5 Machine check 4 results (seed 20261005, 40 random general direction
sets). Rank 11 occurs 40/40; null space four-dimensional; the difference between the
typical angle cosine of the null space and the span of the concurrent family and 1 is
about 2 × 10−16; the two-dimensional plane embedding direction set has rank 8 and a
seven-dimensional null space.
F.6.6 Union volume verification (seed 777, N = 4 × 106, δ = 0.008). The
bounding box is x ∈(−1.3, 1.3), y ∈(−1.0, 1.0), z ∈(−δ, δ), with volume Vbox =
0.0768.
Hit samples h = 50078, hit frequency f = h/N ≈0.0125194, VMC = f ×
Vbox ≈9.6149 × 10−4. The second-order exact expansion prediction is 9.614355 × 10−4,
with relative deviation +0.006%. The standard error is computed structurally: SE =
√︁
(1 −f)/(fN) ≈0.44%, and the deviation is about 0.014 times the standard error. In
the sample overlap number distribution, the proportion with m ≥3 is 0, consistent with
the Nerve reading that “any three tubes have no common intersection point”.
52


<!-- page 53 -->

Appendix G: Registration Table of Open Boundaries
and Conditional Statements
G1 Attribution of the three-dimensional full-dimensional result
Established in the literature, belonging to Wang and Zahl. This paper does not claim
any part of it. Used only for corroboration.
G2 Applicability scope of the offset threshold of Theorem 2
It is an exact equality within δ ≤(1/2 −s) tan(θ/2). Beyond the threshold, edge
trimming and tube-end effects intervene, and the order of deviation is not quantified in
this paper. When s = 0, it degenerates to δ ≤(1/2) tan(θ/2).
G3 Open condition of the union expansion
Parameter set t ∈{−0.7, −0.35, 0, 0.35, 0.7}, with tube centers placed at window
midpoints. The open condition is δ ≤0.008. It requires simultaneously satisfying the
pair-by-pair offset thresholds, the common intersection of any three tubes being empty,
and the intersections not touching the tube ends. More general positions require case-
by-case verification of higher-order terms.
G4 Framework-internal status of the bookkeeping terminology
Direct translation of standard combinatorial-geometric language under the encoding
of this paper. The quantitative correspondence with external information measures is
outside the scope of this paper.
G5 Corroborative status of literature cases
The theorems of Besicovitch, Davies, Wolff, Katz and Tao, and Wang and Zahl are
established facts. If the cases are deleted, Chapters 3 to 7 are unaffected.
G6 Kakeya problem in four and higher dimensions
Still open. This paper only gives the local fate of the five-configuration. The full-
dimensional problem is outside the scope of this paper.
G7 Higher-order inclusion–exclusion terms
Strictly zero within the five-configuration open condition, because any three tubes
have no common intersection point. More general positions require case-by-case verifica-
tion.
G8 Machine-check environment
Reproducible in a standard numerical environment. Random seeds, singular value
decomposition tolerance, and sample size should be registered.
G9 Construction coordinate registration
The equidistant parameters t ∈{−2, −1, 0, 1, 2} do not satisfy window fit under the
unit-length tube core condition. Taking the tangent line y = 0 at t = 0, the four intersec-
tion points have x-coordinates −1, −0.5, 0.5, 1, with span 2, greater than unit length 1, so
no placement makes the same unit-length tube core simultaneously contain the four inter-
section points. At the line level, the ten intersection points are mutually distinct and no
three are concurrent. After adopting the parameters t ∈{−0.7, −0.35, 0, 0.35, 0.7}, win-
dow midpoint placement satisfies window fit, the maximum axial offset is about 0.4516,
the binding offset threshold is about 0.0082999, and the final open condition is δ ≤0.008.
All downstream constants have been recomputed according to this parameter set. The
registration date is the finalization date of this manuscript.
53


<!-- page 54 -->

Appendix H: Notation Table, Glossary, and Repro-
duction Checklist
H.1 Notation Table
δ: δ-tube radius.
θ: angle between two tube axes.
s: maximum absolute value of the axial offset of an intersection point along the tube
axis relative to the tube center.
δ∗(θ, s): offset threshold, equal to (1/2 −|s|) tan(θ/2).
V (δ): union volume of a tube family.
V∩: intersection volume of two tubes.
ui: unit direction of the i-th line.
pi: base point of the i-th line in the normal plane to the direction.
Li: the i-th line.
K5: complete graph on five vertices, the Nerve complex of the five-configuration.
Gr(k, n): Grassmannian, the k-dimensional subspaces of n-dimensional space.
M: matrix of the linear system of intersection conditions.
r: rank of the linear system.
N: number of directions in a legal family or Monte Carlo sample size.
ρ: neighborhood radius in direction space.
sdim: Hausdorff dimension lower-bound parameter; distinguished from the axial offset
s.
H.2 Glossary
Geometric soft truncation: geometric soft cutoff.
δ-tube: δ-tube.
Legal family: legal family.
Five-configuration: pentagonal configuration.
Nerve complex: Nerve complex.
Inclusion–exclusion expansion: inclusion–exclusion expansion.
Dichotomy theorem: dichotomy theorem.
Dimensional ablation: dimensional ablation.
Rigid mode: rigid mode.
Pseudo-gap: pseudo-gap.
Concurrent family: concurrent family.
Coplanar direction set: coplanar direction set.
Axial offset: axial offset.
Offset threshold: offset threshold.
Window fit: window fit.
Midpoint placement of window: midpoint placement of window.
54


<!-- page 55 -->

H.3 Reproduction Checklist
Machine check 1: closed-form script. Input t = −0.7, −0.35, 0, 0.35, 0.7. Output ten in-
tersection points, minimum spacing, maximum window arc length, end margin, maximum
axial offset, binding threshold, open condition.
Machine check 2: Monte Carlo script. Input θ, δ, N. Output hit count, VMC, Vexact,
relative deviation, standard error. Nine groups for the midpoint case; three groups for
the offset case, θ∗≈19.47◦, offsets 0.4516 and 0.4272, δ ∈{0.007, 0.003, 0.001}.
Machine check 3: three-dimensional SVD script. Input five three-dimensional unit
directions. Output 10 × 10 matrix, rank, null-space dimension, coincidence of the null
space with the concurrent family. General rank 7, coplanar rank 4.
Machine check 4: four-dimensional SVD script. Input five four-dimensional unit di-
rections. Output 20×15 matrix, rank, null-space dimension, coincidence of the null space
with the concurrent family or plane family. General rank 11, degenerate rank 8.
Environment: standard numerical environment, preferably Python, NumPy, SciPy,
or equivalent.
Registration items: random seed, singular value decomposition tolerance, sample size,
output table location, running time.
Output tables: consistent with the numerical tables in Appendix F, retaining inter-
mediate quantities for item-by-item verification.
55
