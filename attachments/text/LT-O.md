

<!-- page 1 -->

The Ladder of Truncation O: The Certified Value of
the Four-Dimensional Kakeya Second-Order
Cauchy–Schwarz Bookkeeping Is Exactly Two, and
the Calibration of the Necessity of Third-Order Data
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 9, 2026
Abstract
This paper answers a decidable quantitative question within an explicit model:
what can Cauchy–Schwarz-type bookkeeping certify for the four-dimensional Kakeya
problem when only second-order incidence data of pairwise intersection volumes are
used? The answer is given in closed form: the certified value is exactly two. The
model consists of direction δ-tubes whose directions are pairwise separated by at
least δ, with the number of tubes N of the same order as δ−3, and with the param-
eter µ = Nδ3 satisfying a two-sided nondegeneracy condition. The core lemma is
shell packing: for a direction set on the unit sphere S3 with angular separation δ,
the sum of reciprocals of angles from each direction to the remaining directions is
controlled by 7π2δ−3, and the proof relies only on spherical band volumes and dis-
joint counting of exclusive caps. Theorem 1 combines the general upper bound for
intersection volumes with shell packing and proves that Cauchy–Schwarz bookkeep-
ing certifies, for every admissible family, a lower bound for the volume of the union
of at least
16
63π2 · µδ2(1 −o(1)); at the same time, the cap-clustered hedgehog con-
figuration makes the certified output no larger than 8π
9 · δ2(1 + o(1)). According to
the conversion table, δ2 corresponds to certified dimension two, so the model value
is exactly two. The constant window is squeezed inside an asymptotic interval; the
lower end is a universal guarantee, the upper end is attained by cap clustering, and
the window ratio is approximately 7
2π3/µ. The optimal-constant side is asymptot-
ically attained by an energy-minimizing configuration; when the chordal kernel is
expanded in Gegenbauer polynomials, the sine coefficients in closed form are all
strictly positive.
Naive integer lattices and random uniform-type configurations
are of the same order and same scale and do not constitute extremal objects. The
model boundary statement precisely delimits the scope of applicability: Cauchy–
Schwarz bookkeeping does not read single-point multiplicity and does not read joint
incidences of three or more points, and therefore has a definitional blind spot for
multiplicity distributions. Within Wolff’s bush–brush framework, the exponent gap
required to raise the value from two to three is supplied by data of order three and
higher, and third-order data are sufficient within that framework; the universal
upper bound for second-order methods beyond this framework is registered as an
open problem. The contribution of this paper is a model-level diagnosis: within the
1


<!-- page 2 -->

most natural second-order bookkeeping model, the ceiling is two, and the source of
the gap can be precisely located in third-order data.
Keywords: Kakeya sets; bookkeeping model; Cauchy–Schwarz method; shell packing;
multiplicity data; third-order necessity
1
Introduction
The lower bound for the Hausdorff dimension certifiable by purely combinatorial counting
methods for the four-dimensional Kakeya problem has long remained at three. Besicov-
itch (1928) constructed sets of arbitrarily small volume that contain a unit line seg-
ment in every direction, opening the modern study of this problem. Wolff (1995) in-
troduced the bush–brush framework and raised the dimension lower bound for the four-
dimensional Kakeya maximal problem to three. Katz and Tao subsequently further im-
proved the relevant estimates by arithmetic-combinatorial methods. In 2025, Wang and
Zahl proved the three-dimensional Kakeya set conjecture, but the four-dimensional and
higher-dimensional cases remain open. Against this background, a natural diagnostic
question arises: what can Cauchy–Schwarz-type bookkeeping methods certify when only
pairwise intersection volumes, the weakest second-order incidence data, are used?
This paper answers precisely this narrower and more decidable question. The answer is
given in closed form: the certified value is exactly two. This result upgrades the folklore-
level intuition—that naive second-order methods cannot reach three—to a model-level
theorem with explicit constants, and it precisely quantifies the gap: the exponent gap
from the value two to Wolff’s value three comes, within Wolff’s framework, entirely from
data of order three and higher.
The model is defined as follows. A direction δ-tube is a right circular cylinder whose
axis is a unit direction, whose three-dimensional ball cross-section has radius δ, and whose
length is 1.
An admissible family requires that the directions are pairwise angularly
separated by at least δ, and that the number of tubes N is of the same order as δ−3.
The input of the Cauchy–Schwarz bookkeeping model is only the number of tubes and
all pairwise intersection volumes; its output is a lower bound for the volume of the union.
The model does not read single-point multiplicity, does not read joint incidences of three
or more points, and does not read the global spatial distribution shape of the tube family.
The core of the proof consists of three parts. The first part is the geometric analysis
of intersection volumes. Under transverse intersection and automatically satisfied axial
constraints, the intersection volume of two tubes is exactly 2πδ4/ sin θ. For arbitrarily
placed pairs of tubes, the same expression gives a general upper bound, and the proof
is completed by cross-section constraint comparison and a Jacobi change of variables.
The second part is the shell-packing lemma. Taking the direction under consideration as
the north pole, the remaining directions are layered by angular distance; the number of
directions in each layer is controlled by the spherical band volume and the disjointness of
exclusive caps as 56(m + 3/2)2, and summing layer by layer gives a sum of reciprocals of
angles no larger than 7π2δ−3. The third part characterizes the two ends of the constant
window. The optimal side is asymptotically attained by an energy-minimizing configura-
tion; the chordal energy on probability measures on the sphere is uniquely minimized by
the uniform measure, and when the chordal kernel is expanded in Gegenbauer polynomi-
als, the sine coefficients in closed form are all strictly positive. The worst side is attained
2


<!-- page 3 -->

by the cap-clustered hedgehog configuration, which makes the certified output approach
the upper end of the window.
The model boundary statement must be made clear. What this paper proves concerns
Cauchy–Schwarz-type lower bounds for the union, a bookkeeping model whose only input
is pairwise intersection volumes, and its certified value is two. This paper does not prove,
and does not claim, that no method using only second-order incidence data can certify
three. The ways of organizing second-order data are not limited to Cauchy–Schwarz; for
example, extracting direction-cluster structure from second-order data and then imposing
different weighted inequalities on the clusters does not fall within the scope of the present
model, and its certified value is registered as an open problem. The contribution of this
paper is a model-level diagnosis: within this most natural second-order model, the ceiling
cannot reach three, and the source of the gap can be precisely located in third-order data.
The calibration of the necessity of third-order data is as follows. The input of the
Cauchy–Schwarz bookkeeping model contains no single-point multiplicity, and therefore
it is completely blind to multiplicity distributions. Within Wolff’s bush–brush frame-
work, the branching condition is the existence of high-multiplicity points, and both case
geometries use data of order three and higher. Within that framework, the exponent
gap required to raise the value from two to three is supplied by third-order data, and
third-order data are sufficient within that framework. Stronger assertions beyond this
framework remain open.
The structure of the paper is arranged as follows. Chapter 2 establishes the encoding
objects, the intersection-volume lemma, and the bookkeeping model. Chapter 3 proves
the shell-packing lemma and its corollaries. Chapter 4 proves Theorem 1 and gives the
constant window.
Chapter 5 calibrates the necessity of third-order data.
Chapter 6
characterizes the two ends of the constant window. Chapter 7 gives open boundaries
and honest statements. Chapter 8 summarizes the whole paper. Appendices A to G
contain machine-check protocols, complete proof details, and descriptions of reproduction
algorithms.
2
Preliminaries: Encoding Objects, Intersection Vol-
ume Bounds, and the Second-Order Bookkeeping
Model
2.1
Symbols, Parameter Range, and Admissible Families
A direction δ-tube in four-dimensional space is defined as follows: its axis is a unit
direction, its cross-section perpendicular to the axis is a three-dimensional ball of radius
δ, and its length along the axis is 1. Thus the volume of a single δ-tube is (4/3)πδ3.
Directions are represented on a hemisphere, i.e., only one direction is taken from each
pair of antipodal directions. This does not change the size of the tube family and makes
the angle between the axes of any two tubes lie in the interval [δ, π/2].
3


<!-- page 4 -->

An admissible family satisfies two basic constraints. First, the pairwise angular sep-
aration of directions is at least δ. Second, the number of tubes N is of the same order
as δ−3. Write µ = Nδ3. Throughout this paper we assume that µ satisfies the two-sided
nondegeneracy condition: there exist constants µmin > 0 and µmax < ∞, independent of
δ, such that µ ∈[µmin, µmax]. This condition must be written explicitly into the model.
The certified dimension is defined as the worst case over all admissible families, i.e., the
model value is defined as the minimum of the certified dimensions over all admissible fam-
ilies. If degenerate families with N much smaller than δ−3 were allowed, the volume of
the union of a single-tube family or an approximately single-tube family would be Θ(δ3),
and according to the conversion table the certified dimension would be pressed down
to one, so the statement that the model value is “exactly two” would lose its meaning.
Therefore, the phrase “all admissible families” below always means admissible families
satisfying the above two-sided µ condition.
The total tube volume is denoted by A = ∑︁
i |Ti| = N · (4/3)πδ3 = (4/3)πµ.
Symbols and semantic conventions.
In this paper we fix the following notational
conventions, and they will not be explained point by point later. δ is the same parameter
used in three places rather than three parameters: the direction separation threshold (an
admissible family requires pairwise angular separation at least δ), the tube cross-section
radius (defined in Section 2.2), and half the angular radius of the exclusive cap (Chapter 3
takes angular radius δ/2); the same numerical value is used in all three places. θ appears in
three contexts, and its meaning is uniquely determined by the context: the angle between
the axes of two tubes or between two directions (the main body of Chapters 2, 3, 4, and
6), the spherical latitude angle (layering and spherical band volume in Chapter 3), and
an integration dummy variable (in lemma proofs and machine-check computations). µ
is unambiguously equal to Nδ3; the “two-sided nondegeneracy condition for µ” means
µ ∈[µmin, µmax]; the µ in the window ratio (7/2)π3/µ is the same parameter. I2 is always
the sum of intersection volumes over unordered pairs (the convention is given in Section
2.5), and A is always the total tube volume (4/3)πµ.
2.2
Exact Formula for Intersection Volumes
We first state the exact volume formula for transverse intersection with center lines in-
tersecting near the midpoint. It is the geometric basis for the subsequent upper bound
and tightness analysis.
Lemma 2.1. Let the axis of T1 be e1, let the axis direction of T2 be u = cos θe1+sin θe2,
let both tube centers pass through the origin, let both cross-section radii be δ, and let
both lengths be 1. If δ ≤tan(θ/2)/2, then the intersection volume is exactly
V (T1 ∩T2) = 2πδ4
sin θ .
Proof. Step one: write down the distance functions to the two axes. For a point
x = (x1, x2, x3, x4), the square of the distance to the axis of T1 is x2
2 + x2
3 + x2
4. The
square of the distance to the axis of T2 is (x1 sin θ −x2 cos θ)2 +x2
3 +x2
4. The cross-section
constraint for T1 is that the distance to the e1-axis not exceed δ, and the cross-section
constraint for T2 is that the distance to the u-axis not exceed δ.
Step two: fix (x1, x2) and write m = max(x2
2, (x1 sin θ −x2 cos θ)2). The common
requirement of the two cross-section constraints on (x3, x4) is x2
3 + x2
4 ≤δ2 −m. When
4


<!-- page 5 -->

m ≤δ2, this slice is a disk of radius
√
δ2 −m in the (x3, x4)-plane, with area π(δ2 −m).
When m > δ2, the slice is empty.
Step three: verify that the axial constraints are automatically satisfied.
Suppose
m ≤δ2. Let u−= x2 and v−= x1 sin θ −x2 cos θ. Then |u−| ≤δ and |v−| ≤δ. From
v−= x1 sin θ −x2 cos θ we obtain x1 = (v−+ u−cos θ)/ sin θ. Hence
|x1| ≤δ(1 + cos θ)
sin θ
= δ cot(θ/2).
By the condition δ ≤tan(θ/2)/2, we get δ cot(θ/2) ≤1/2. Therefore |x1| ≤1/2. On the
other hand,
x · u = x1 cos θ + x2 sin θ = v−cot θ + u−
sin θ,
so
|x · u| ≤δ cot θ +
δ
sin θ = δ(1 + cos θ)
sin θ
= δ cot(θ/2) ≤1/2.
Thus, in the region m ≤δ2, the axial length constraints of the two tubes are automatically
satisfied, and the integration region is not additionally truncated.
Step four: make the change of variables (x1, x2) ↦→(u−, v−). The absolute value of
its Jacobian determinant is 1/ sin θ. The condition m ≤δ2 is equivalent to |u−| ≤δ and
|v−| ≤δ. Hence the integration region is the square [−δ, δ]2.
Step five: compute the elementary integral. The intersection volume is
V =
π
sin θ
∫︂∫︂
[−δ,δ]2
(︁
δ2 −max(u2, v2)
)︁
du dv.
By symmetry, the two regions {|u| ≥|v|} and {|v| ≥|u|} contribute equally. For one
piece,
∫︂∫︂
|u|≥|v|
(δ2 −u2) du dv =
∫︂δ
−δ
2|u|(δ2 −u2) du = 4
∫︂δ
0
u(δ2 −u2) du = 4
(︃δ4
2 −δ4
4
)︃
= δ4.
The two pieces together give 2δ4. Therefore
V =
π
sin θ · 2δ4 = 2πδ4
sin θ .
This proves the lemma.
From sin θ ≥2θ/π, we immediately obtain the upper bound
V (T1 ∩T2) ≤π2δ4
θ
.
This form is used directly in the shell counting later.
2.3
General Upper Bound for Arbitrary Placement
The exact equality in Lemma 2.1 depends on transverse intersection and automatically
satisfied axial conditions. An admissible family only constrains direction separation, not
tube positions. Therefore, in the upper-bound direction, the same expression must be
used as a general upper bound for arbitrarily placed tube pairs. We give a rigorous proof
below.
5


<!-- page 6 -->

Lemma 2.2. Let T1 and T2 be two arbitrarily placed δ-tubes, and let the angle between
their axes be θ ∈(0, π/2]. Then
V (T1 ∩T2) ≤2πδ4
sin θ .
Proof. Translate the coordinates so that the axis of T1 is e1 and its center is at the
origin. Let the axis direction of T2 be u = cos θe1 + sin θe2, and suppose the axis of
T2 passes through the point p = (p1, p2, p3, p4). Write a = p1 sin θ −p2 cos θ. For any
point x = (x1, x2, x3, x4), the cross-section constraint for T1 is x2
2 + x2
3 + x2
4 ≤δ2. The
cross-section constraint for T2 is
(x1 sin θ −x2 cos θ −a)2 + (x3 −p3)2 + (x4 −p4)2 ≤δ2.
Let u−= x2 and v−= x1 sin θ −x2 cos θ −a. Fix (x1, x2). Then u−and v−are fixed. The
cross-section constraint for T1 requires x2
3 + x2
4 ≤δ2 −u2
−. The cross-section constraint
for T2 requires (x3 −p3)2 + (x4 −p4)2 ≤δ2 −v2
−. Therefore the common area of the two
cross-sections in the (x3, x4)-plane is at most the area of the smaller disk, i.e., at most
π(δ2 −max(u2
−, v2
−)). When max(u2
−, v2
−) > δ2, this area is zero. On the other hand, the
absolute value of the Jacobian determinant of the change of variables (x1, x2) ↦→(u−, v−)
is 1/ sin θ. A nonzero intersection volume can occur only within |u−| ≤δ and |v−| ≤δ.
The axial length constraints |x1| ≤1/2 and |(x −p) · u| ≤1/2 only further truncate the
integration region and do not increase the integrand. Therefore
V (T1 ∩T2) ≤
π
sin θ
∫︂∫︂
[−δ,δ]2
(︁
δ2 −max(u2, v2)
)︁
du dv = 2πδ4
sin θ .
This proves the lemma.
Lemma 2.2 does not require the two tube axes to intersect, does not require trans-
verse intersection at the midpoint, and does not require δ ≤tan(θ/2)/2. It is a general
upper bound for arbitrary placement. Equality can be attained when the intersection is
transverse and the axial constraints are automatically satisfied; in other positional con-
figurations, the axial constraints or transverse offset only make the intersection volume
smaller.
2.4
Truncation Band and Axial Constraints
The condition δ ≤tan(θ/2)/2 is equivalent to θ ≥2 arctan(2δ). When δ is very small,
2 arctan(2δ) is approximately 4δ. Therefore, direction pairs whose angle satisfies θ <
2 arctan(2δ) lie in the truncation band. Within this band, the step in Lemma 2.1 in
which the axial constraints are automatically satisfied fails, and the true intersection
volume is truncated by the finite length of the tubes, strictly less than 2πδ4/ sin θ.
The truncation band acts differently on the two directions. The upper-bound direction
only uses Lemma 2.2, and Lemma 2.2 holds for all θ; truncation only makes the true
volume smaller, so the upper bound for I2 is safe. The tightness direction needs a lower
bound for I2, so it must exclude neighboring pairs with angular separation within 5δ.
The number of neighbors of each direction within the 5δ neighborhood is controlled by
the spherical band volume and the exclusive cap lower bound by an explicit constant;
the total contribution of these neighboring pairs is o(1) relative to the main term. The
specific counting is given in the shell packing part below.
6


<!-- page 7 -->

2.5
Second-Order Bookkeeping Model and Certified Dimension
The Cauchy–Schwarz bookkeeping model is defined as follows. The input is the number
of tubes N of an admissible family and all pairwise intersection volumes. The output is
a lower bound for the volume of the union, given by the Cauchy–Schwarz inequality.
Let A = ∑︁
i |Ti| = (4/3)πµ, and define the sum of intersection volumes over unordered
pairs by
I2 =
∑︂
i<j
V (Ti ∩Tj).
The inclusion–exclusion identity gives
∑︂
i,j
|Ti ∩Tj| = A + 2I2.
Applying the Cauchy–Schwarz inequality to the volume of the union gives⃓⃓⃓⃓⃓
⋃︂
i
Ti⃓⃓⃓⃓⃓≥
A2
A + 2I2
.
Here I2 must use the unordered-pair convention. If the ordered-pair convention were
used, each pair’s intersection volume would be counted twice, which would be inconsistent
with the denominator A + 2I2. By Lemma 2.2,
I2 ≤2πδ4 ∑︂
i<j
1
sin θij
.
This upper bound holds for arbitrarily placed tube families, because each intersection
volume is controlled by the general upper bound.
The shell packing lemma further gives an explicit upper bound for this sum of recip-
rocals of sines. Its constant is directly verified in the certified lower-bound computation
of the subsequent theorem. The model value in this paper depends only on the exponent
and constant structure of this upper bound, not on the geometric positions of specific
configurations.
This model contains no multiplicity, no brush, no bush, and no data of order three or
higher. Its entire input is the number of tubes and the pairwise intersection volumes.
The certified dimension is defined according to the following conversion table.
If
the lower bound for the volume of the union has the form cδ4−d(1 + o(1)), then the
certified dimension is at least d. Thus δ0 corresponds to dimension four; δ1 corresponds
to dimension three; δ2 corresponds to dimension two; δ3 corresponds to dimension one.
The model value is defined as: the minimum certified dimension over all admissible
families satisfying µ ∈[µmin, µmax].
The condition µmin > 0 ensures that the model
does not degenerate to a single-tube family; the condition µmax < ∞ensures that the
parameter does not escape to an unbounded region.
Below we will prove under this
definition that the value of the model is exactly two.
2.6
Applicability Boundaries and Numerical Verification Prin-
ciples
First, Lemma 2.1 is an exact equality, but the applicability condition δ ≤tan(θ/2)/2 is
indispensable. If this condition is removed, the axial length will truncate the integration
7


<!-- page 8 -->

region, and the equality no longer holds. The true intersection volume within the trun-
cation band can only serve as a safe lowering term in the upper-bound direction, and
cannot serve as the main lower-bound term in the tightness direction.
Second, Lemma 2.2 is a general upper bound, not an equality. It can be used for
tube pairs with arbitrary placement, arbitrary offset, and arbitrary axial misalignment.
Mistaking this upper bound for an equality would overestimate the true intersection
volume; in this paper it is used only in the upper-bound direction for I2.
Third, the two-sided nondegeneracy condition on µ is indispensable.
If µmin = 0
were allowed, then the volume of the union of a single-tube family would be Θ(δ3), and
according to the conversion table the certified dimension would be one, so the minimum-
value definition of the model value would be dominated by degenerate families. Therefore,
the model boundary must explicitly fix µmin > 0 independently of δ.
Fourth, the unordered-pair convention for I2 must be consistent with the denominator
A + 2I2. Each pair’s intersection volume appears in the denominator through 2I2, so I2
can only be summed over unordered pairs. This convention also holds in the cap-clustered
lower bound in the tightness direction.
Fifth, the neighbor counting and the assembly of the lower bound in the tightness
direction depend on the explicit constants of the spherical band volume and the exclusive
cap lower bound given later. This chapter only gives the geometric upper bound and the
truncation-band handling principle; the specific constants are verified in the subsequent
shell packing part. If these constants change, only the constant window is affected, not
the exponent reading of δ2.
Sixth, the general upper bound can be numerically verified without relying on public
data sets. Fix δ and θ, let the offset of the second tube relative to the transverse position
scan from 0 to 2δ, compute the intersection volume, verify that it is monotonically nonin-
creasing in the offset and always does not exceed 2πδ4/ sin θ. This verification uses only
parametric geometric simulation and does not require external benchmark data. The
specific procedure is as follows: fix δ and θ, construct the first tube so that its axis is
e1 and its center is at the origin; construct the second tube so that its axis direction is
cos θe1 + sin θe2, with its center offset by t along the common perpendicular direction,
sampling t uniformly from 0 to 2δ; for each t, perform a high-density grid integration
or Monte Carlo volume estimation within a bounding box containing both tubes, and
compare the resulting intersection volume with the transverse formula value. The pass
criterion is: at all sample points the intersection volume does not exceed 2πδ4/ sin θ, and
as t increases no increasing trend beyond the statistical tolerance appears. This verifica-
tion only checks the directionality of the general upper bound and does not replace the
proof of Lemma 2.2.
8


<!-- page 9 -->

3
Shell Packing: Explicit Upper Bound for the Re-
ciprocal Sum of a Direction Set
3.1
Goal and Setup
This chapter fixes a direction set Ωwhose elements are unit directions in S3. The direction
set satisfies pairwise angular separation at least δ, and we take hemisphere representatives,
so the angle between the axes of any two tubes lies in the interval [δ, π/2]. For each
direction i ∈Ω, write
Si =
∑︂
j̸=i
1
θij
,
where θij is the angle between direction i and direction j. The core conclusion to be
proved in this chapter is: for each i,
Si ≤7π2δ−3(1 + o(1)).
At the same time we give the neighbor count: for any direction, the number of remaining
directions within angular distance 5δ is at most 2563. All o(1) are understood in the sense
δ →0. The size N of the direction set satisfies the two-sided nondegeneracy condition
fixed in Chapter 2, namely µ = Nδ3 satisfies µ ∈[µmin, µmax], where µmin > 0 and
µmax < ∞are both independent of δ.
This chapter uses only spherical volume counting and spherical cap disjointness, and
does not involve the spatial positions of the tubes. The intersection volume deviation
caused by tube positions is handled by the general upper bound in Chapter 2.
3.2
Spherical Geometry Preliminaries
In S3, the volume of the spherical cap with angular distance at most r from the north
pole is
Vol(Cr) = 4π
∫︂r
0
sin2 φ dφ.
Computing this integral:
4π
∫︂r
0
sin2 φ dφ = 4π
(︃r
2 −sin(2r)
4
)︃
= 2πr−π sin(2r) = π(2r−sin 2r) = 2π(r−sin r cos r).
In particular, taking r = δ/2 gives
Vol(Cδ/2) = π(δ −sin δ).
For 0 < δ ≤1, we have the expansion
δ −sin δ = δ3
6 −δ5
120 + · · · ,
and the lower bound
δ −sin δ ≥19δ3
120 .
9


<!-- page 10 -->

Therefore
Vol(Cδ/2) ≥19πδ3
120
≥πδ3
7 .
This lower bound is the volume basis for the subsequent exclusive cap counting.
Next consider the spherical band volume. Let the latitude band be {φ ∈[a, b]}, where
0 ≤a ≤b ≤π/2. The volume of this spherical band is
4π
∫︂b
a
sin2 φ dφ.
Since sin φ ≤φ for φ ≥0, we have
4π
∫︂b
a
sin2 φ dφ ≤4π
∫︂b
a
φ2 dφ ≤4π(b −a)b2.
More coarsely, if b ≤L, then
4π
∫︂b
a
sin2 φ dφ ≤4πL3
3
.
3.3
Layering and Exclusive Caps
Fix a direction i, and rotate the coordinates so that i is the north pole.
Layer the
remaining directions according to their angle with i. The m-th layer is defined as
Ωm = {j : mδ ≤θij < (m + 1)δ},
where m = 1, 2, . . . , M. Since we take hemisphere representatives, the angle does not
exceed π/2, so M = ⌈π/(2δ)⌉. For sufficiently small δ, we only need to consider layers
satisfying (m + 3/2)δ ≤π/2. The remaining at most constant number of layers have
contributions of lower order, which will be explained separately later.
Within the same layer, the angular distance between any two directions j, k is at least
δ. Draw a spherical cap Cj centered at each direction j with angular radius δ/2. Then
these caps within the same layer are pairwise disjoint. All caps Cj in the m-th layer are
contained in the latitude band
φ ∈[max(0, (m −1/2)δ), (m + 3/2)δ] .
The width of this latitude band is at most 2δ, and its maximum latitude is bm = (m +
3/2)δ.
Figure 1 depicts the layering band and the disjoint exclusive caps used in the counting
argument.
10


<!-- page 11 -->

Fixed direction i (north pole)
m-th layer band
Disjoint caps Cj of radius δ/2
Layering by θij
Legend: The green strip represents the latitude band containing a fixed layer;
red disks represent exclusive caps whose disjointness bounds Nm.
Figure 1: Layering band and exclusive-cap packing used in shell packing.
3.4
Upper Bound for the Number of Directions in a Layer
For layers satisfying bm ≤π/2, the volume of the m-th spherical band is bounded above
by
4π · 2δ · b2
m = 8π(m + 3/2)2δ3.
Each exclusive cap has volume at least πδ3/7, so the number of directions Nm in the m-th
layer satisfies
Nm ≤8π(m + 3/2)2δ3
πδ3/7
= 56(m + 3/2)2.
For the at most constant number of layers with bm > π/2, we instead use the volume
of the whole S3, namely 2π2, as an upper bound. Each cap has volume at least πδ3/7,
so the number of directions in each of these layers is at most
2π2
πδ3/7 = 14π
δ3 .
Their contribution to the reciprocal sum is O(δ−2), which is o(1) relative to the final main
term O(δ−3). Therefore these boundary layers do not affect the asymptotic constant.
3.5
Layer Contribution to the Reciprocal Sum
Within the m-th layer, all angles satisfy θij ≥mδ, so
1
θij
≤1
mδ.
11


<!-- page 12 -->

Hence
Si ≤
M
∑︂
m=1
Nm
mδ ≤56
δ
M
∑︂
m=1
(m + 3/2)2
m
.
Now handle the sum. Compute
(m + 3/2)2
m
= m2 + 3m + 9/4
m
= m + 3 + 9
4m.
Since m ≥1, we have
9
4m ≤9
4 = 2.25. Therefore
(m + 3/2)2
m
≤m + 3 + 2.25 = m + 5.25 = m + 21
4 .
Thus
M
∑︂
m=1
(m + 3/2)2
m
≤
M
∑︂
m=1
(︃
m + 21
4
)︃
= M(M + 1)
2
+ 21
4 M = M 2
2
+ M
2 + 21M
4
= M 2
2
+ 23M
4
= M 2
2
+ 5.75M.
Substituting back into the upper bound for Si:
Si ≤56
δ
(︃M 2
2
+ 5.75M
)︃
= 28M 2
δ
+ 322M
δ
= 28M 2
δ
(︃
1 + 11.5
M
)︃
.
Taking M = ⌈π/(2δ)⌉, we have M = (π/(2δ))(1 + O(δ)). Therefore
28M 2
δ
= 28 · π2
4δ2 · 1
δ(1 + o(1)) = 7π2δ−3(1 + o(1)).
The ratio of the second term to the main term is
11.5
M
= O(δ) = o(1).
Hence
Si ≤7π2δ−3(1 + o(1)).
3.6
Neighbor Counting
Fix a direction i. Consider all remaining directions j satisfying θij < 5δ. Each such j
corresponds to a spherical cap Cj of angular radius δ/2. These caps are pairwise disjoint.
To cover the layer boundaries and remain conservative, take the slightly wider latitude
band φ ∈[0, 13δ/2]. In the asymptotic range δ →0, we have 13δ/2 ≤π/2, so the volume
of this spherical band satisfies
Vol ≤4π(13δ/2)3
3
.
Each exclusive cap has volume at least πδ3/7, so the number Nnear of neighboring direc-
tions satisfies
Nnear ≤4π(13δ/2)3/3
πδ3/7
= 4 · 7 · (13/2)3
3
= 15379
6
= 2563.166 . . .
12


<!-- page 13 -->

Since Nnear is an integer, we have Nnear ≤2563. This upper bound is given directly by a
single spherical band volume and does not depend on the preceding layer summation. If
one takes only the strict band [0, 11δ/2] within 5δ, the constant can be further tightened;
2563 is already sufficient for excluding neighboring pairs later.
3.7
Sine Version and Tightness Interface
Since sin θ ≥2θ/π holds for θ ∈(0, π/2], we have
1
sin θ ≤π
2θ.
Therefore
∑︂
j̸=i
1
sin θij
≤π
2 Si ≤7
2π3δ−3(1 + o(1)).
This is exactly the form used for the upper bound of I2 later.
In the tightness direction, the cap-clustered configuration retains only direction pairs
with angular separation at least 5δ, in order to use the exact intersection volume formula.
The excluded neighboring pairs number at most 2563 per direction, so the total number
of excluded unordered pairs is at most 2563N/2. Each pair’s intersection volume is at
most the volume of a single tube, (4/3)πδ3, so the total excluded amount is
O(Nδ3) = O(µ).
The main term of I2 in the effective band is
Θ(δ4N 2) = Θ(µ2δ−2).
The relative excluded amount is
O(µ)
Θ(µ2δ−2) = O(δ2/µ) = o(1),
because µ has a positive lower bound and δ →0. Therefore the neighbor count 2563 is
sufficient to guarantee that the relative loss in the tightness lower bound is o(1).
3.8
Numerical Verification Principles
The geometric upper bounds of this chapter can be verified in a standard numerical
environment by parametric simulation, without external benchmark data sets. The pro-
cedure is as follows: input a small quantity δ and the number of directions N; generate
a direction set on the hemisphere of S3 with pairwise angular separation at least δ by a
sequential greedy procedure; for each direction compute the sum of reciprocals of angles
to the remaining directions and compare with 7π2δ−3; at the same time count the num-
ber of directions with angular distance less than 5δ and compare with 2563. The pass
criterion is that all samples satisfy the proved upper bounds and the neighbor count does
not exceed 2563. This verification only checks directionality and does not replace the
proof in this chapter.
13


<!-- page 14 -->

3.9
Conclusion and Risk/Limitation Statement
This chapter rigorously proves: under the conditions that directions are pairwise angularly
separated by at least δ and hemisphere representatives are taken, the sum of reciprocals
of angles for any direction is at most 7π2δ−3(1 + o(1)); the sum of reciprocals of sines is
at most (7/2)π3δ−3(1 + o(1)); and the number of neighboring directions within angular
distance 5δ is at most 2563. These conclusions depend only on spherical volume counting
and exclusive cap disjointness, not on the spatial positions of tubes, and are therefore
compatible with the general intersection volume upper bound of Chapter 2.
Risks and limitations are as follows. First, o(1) is an asymptotic statement as δ →0;
for finite δ, the lower-order terms are 5.75M and the contribution of the final constant
number of layers, and explicit constants can be retained but will vary with δ. Second,
the spherical band volume upper bound uses sin φ ≤φ, which requires the relevant
latitude band to lie in [0, π/2]; this holds asymptotically for small δ, and for finite δ
the excess part must be merged into the lower-order layers. Third, the neighbor count
2563 is a conservative integer upper bound, not an exact count; if used for finer constant
optimization, one can instead use the strict band [0, 11δ/2] to tighten it, but this does
not change the exponent conclusion. Fourth, this chapter controls only the reciprocal
sum of the direction set, not the spatial positions of the tubes; the intersection volume
deviation caused by spatial positions is absorbed by the general upper bound of Chapter
2. Fifth, numerical verification provides only a directional check and does not constitute
a substitute for proof.
4
Theorem One: The Certified Value Is Exactly Two
4.1
Statement
Under the definitions of direction δ-tubes, admissible families, the Cauchy–Schwarz book-
keeping model, and the certified dimension, we have the following conclusion.
Theorem One. Let the parameter µ = Nδ3 of an admissible family satisfy the two-
sided nondegeneracy condition µ ∈[µmin, µmax], where µmin > 0 and µmax < ∞are
both independent of δ. Then the Cauchy–Schwarz bookkeeping model certifies, for every
admissible family, a lower bound for the volume of the union of at least
16
63π2µδ2(1 −o(1)),
and there exists an admissible family for which the certified output of this model is at
most
8π
9 δ2(1 + o(1)).
Therefore the model value is exactly two.
14


<!-- page 15 -->

4.2
Lower-Bound Direction
Let the total tube volume be
A =
∑︂
i
|Ti| = N · 4
3πδ3 = 4
3πµ.
Let the sum of intersection volumes over unordered pairs be
I2 =
∑︂
i<j
V (Ti ∩Tj).
By the inclusion–exclusion identity,
∑︂
i,j
|Ti ∩Tj| = A + 2I2.
Applying the Cauchy–Schwarz inequality to the volume of the union gives⃓⃓⃓⃓⃓
⋃︂
i
Ti⃓⃓⃓⃓⃓≥
A2
A + 2I2
.
Here I2 uses the unordered-pair convention, consistent with the 2I2 in the denominator. If
the ordered-pair convention were used, each pair’s intersection volume would be counted
twice, conflicting with the denominator convention.
By the general upper bound for the intersection volume of arbitrarily placed tube
pairs,
V (Ti ∩Tj) ≤2πδ4
sin θij
.
Therefore
I2 ≤2πδ4 ∑︂
i<j
1
sin θij
.
By the sine version of shell packing, for each direction i,
∑︂
j̸=i
1
sin θij
≤7
2π3δ−3(1 + o(1)).
Summing over all ordered pairs gives at most
N · 7
2π3δ−3(1 + o(1)).
The sum over unordered pairs is half the sum over ordered pairs, so
∑︂
i<j
1
sin θij
≤N
2 · 7
2π3δ−3(1 + o(1)) = 7
4Nπ3δ−3(1 + o(1)).
Substituting into the upper bound for I2:
I2 ≤2πδ4 · 7
4Nπ3δ−3(1 + o(1)) = 7
2π4Nδ(1 + o(1)) = 7
2π4µδ−2(1 + o(1)).
15


<!-- page 16 -->

Hence
2I2 ≤7π4µδ−2(1 + o(1)).
As δ →0, A = (4/3)πµ is a constant term, while 2I2 is the main term. The ratio
satisfies
A
2I2
≤(4/3)πµ
7π4µδ−2 · (1 + o(1)) =
4
21π3δ2(1 + o(1)) = o(1).
Therefore
A + 2I2 = 2I2
(︃
1 + A
2I2
)︃
= 2I2(1 + o(1)).
Thus
A2
A + 2I2
≥A2
2I2
· (1 −o(1)).
Compute the lower bound for A2/(2I2):
A2 = 16
9 π2µ2,
2I2 ≤7π4µδ−2(1 + o(1)),
so
A2
2I2
≥(16/9)π2µ2
7π4µδ−2
· (1 −o(1)) =
16
63π2µδ2(1 −o(1)).
Therefore⃓⃓⃓⃓⃓
⋃︂
i
Ti⃓⃓⃓⃓⃓≥
16
63π2µδ2(1 −o(1)).
According to the conversion table, δ2 corresponds to certified dimension two. Hence every
admissible family certifies at least dimension two.
4.3
Tightness Direction
Construct the cap-clustered hedgehog configuration. Fix a common point, let all tubes
pass through this common point, and let the center of each tube be taken at this com-
mon point, with the axis passing through the center and length 1. The directions are
taken from a δ-separated set inside a spherical cap of radius 0.9, with size N = µδ−3,
corresponding to a parameter µ lying in the allowed interval.
Here taking the tube centers at the common point is an explicit prerequisite for
using the exact intersection volume formula: the applicability condition of Lemma 2.1 is
δ ≤tan(θ/2)/2, and when θ ≥5δ we have
tan(θ/2) ≥tan(5δ/2) ≥5δ/2 > 2δ,
so the condition is automatically satisfied. If the tube centers deviate from the common
point along the axis, the axial length constraint will truncate the integration region, the
true intersection volume can be strictly less than 2πδ4/ sin θ, and the exact formula fails.
Therefore this construction must be used together with the center declaration.
The δ-separation feasibility of this configuration is given by the spherical cap volume
and the disjointness of δ/2 exclusive caps, with size Θ(δ−3).
For this configuration, for direction pairs with angle at least 5δ, the intersection
volume is exactly 2πδ4/ sin θ, and for these direction pairs, 1/ sin θ ≥1.
16


<!-- page 17 -->

Neighboring pairs with angular distance less than 5δ must be excluded. By the neigh-
bor counting conclusion, the number of remaining directions within angular distance 5δ
of any direction is at most 2563. Therefore, the number of neighboring unordered pairs
is at most 2563N/2. The number of effective direction pairs is at least
(︃N
2
)︃
−2563N
2
= N(N −1)
2
−2563N
2
= N
2 (N −1 −2563) = N 2
2 (1 −o(1)).
Hence the lower bound for I2 in the effective band is
I2 ≥2πδ4 · N 2
2 (1 −o(1)) = πN 2δ4(1 −o(1)) = πµ2δ−2(1 −o(1)).
Therefore
2I2 ≥2πµ2δ−2(1 −o(1)).
On this configuration, the Cauchy–Schwarz certified output is A2/(A + 2I2). Here
A = (4/3)πµ = O(1), while 2I2 is the main term, and
A
2I2
= O(δ2) = o(1).
Therefore
A2
A + 2I2
≤A2
2I2
· (1 + o(1)).
Substituting A2 = (16/9)π2µ2 and 2I2 ≥2πµ2δ−2(1 −o(1)), we obtain
A2
2I2
≤(16/9)π2µ2
2πµ2δ−2
· (1 + o(1)) = 8π
9 δ2(1 + o(1)).
Therefore there exists an admissible family whose certified output is at most
8π
9 δ2(1 + o(1)).
4.4
Synthesis of the Model Value
The lower-bound direction shows: for every admissible family, the certified output is at
least
16
63π2µδ2(1 −o(1)).
Since µ has a positive lower bound µmin > 0, the exponent of this lower bound is δ2, so
the certified dimension is at least two.
The tightness direction shows: there exists an admissible family whose certified output
is at most
8π
9 δ2(1 + o(1)).
The exponent of this upper bound is δ2, and it cannot reach dimension three correspond-
ing to δ1. Therefore the model value cannot be greater than two.
Combining the two directions, the model value is exactly two.
17


<!-- page 18 -->

4.5
Constant Window and Adversary Strategy
Fix µ. The certified output is squeezed inside the asymptotic window
[︃16
63π2µδ2(1 −o(1)), 8π
9 δ2(1 + o(1))
]︃
.
The lower end is the proved guarantee, and the upper end is attained by the cap-clustered
configuration. Here the parameter carried by the cap-clustered configuration satisfies
µ ≤5.79 (Appendix D); therefore, for a fixed µ beyond this range, the two ends of the
window belong to different families: the lower end is the universal guarantee for that
µ, and the upper end is the upper end of the output of the cap-clustered family. The
window ratio in this section is thus a cross-family reading between the two ends.
The ratio of the constants at the two ends of the window is
8π/9
16/(63π2)µ = 8π
9 · 63π2
16µ = 504
144
π3
µ = 7
2
π3
µ .
Therefore the theoretical window ratio is (7/2)π3/µ.
The adversary’s cap-clustering strategy does not change the certified dimension at
the exponent level. All its gain is compressed into a constant factor. The certified expo-
nent is two for every maximal admissible family satisfying the two-sided nondegeneracy
condition.
4.6
Applicability Boundaries and Risk Statement
First, the key to the lower-bound direction is that I2 uses the unordered-pair convention,
and the denominator is A + 2I2. Each pair’s intersection volume appears through 2I2 in
the inclusion–exclusion identity. If the conventions are inconsistent, the constant will be
wrong.
Second, the lower-bound constant 16/(63π2) comes from A2/(2I2) and the upper
bound for I2. If each pair’s intersection volume were mistakenly taken as πδ4/ sin θ, or if
the unordered-pair sum were mistakenly taken as an ordered-pair sum, different constants
would be obtained. The conventions in this paper are consistent with the definitions in
Chapters 2 and 3.
Third, the output upper bound in the tightness direction,
8π
9 δ2, is an asymptotic
upper bound.
For finite δ, A/(2I2) is O(δ2), and the exclusion of neighbors is o(1);
neither changes the exponent.
Fourth, the neighbor count 2563 is a conservative upper bound. If it is tightened to
a smaller constant, only the constant window is improved, not the conclusion that the
certified dimension is two.
Fifth, the two-sided nondegeneracy condition on µ is indispensable.
If the lower
bound of µ were allowed to be zero, the volume of the union of a single-tube family or an
approximately single-tube family would be Θ(δ3), and according to the conversion table
the certified dimension would be pressed down to one, so the minimum-value definition
of the model value would be dominated by degenerate families.
Sixth, all o(1) are understood in the sense δ →0. The exponent conclusion of the
theorem holds for every admissible family satisfying µ ∈[µmin, µmax]; the constant window
varies with µ, but the exponent does not vary with µ.
18


<!-- page 19 -->

Seventh, the geometric upper bounds and tightness construction of this chapter can be
verified by parametric simulation without external benchmark data sets. The verification
procedure is: fix a small δ, generate a δ-separated direction set by sequential greedy
procedure, compute the sum of reciprocals of angles and the sum of reciprocals of sines
for each direction, count the number of neighbors with angular distance less than 5δ,
and compare the ratio of the certified output to δ2 under the tightness configuration.
This verification only provides a directional check and does not replace the proof in this
chapter.
5
Calibration of the Necessity of Third-Order Data
5.1
Problem Framework
The preceding text has determined the certified value of Cauchy–Schwarz bookkeeping
within an explicit model: for every admissible family satisfying the two-sided nondegen-
eracy condition µ ∈[µmin, µmax], the model certifies a lower bound for the volume of the
union of order δ2; at the same time there exists a cap-clustered hedgehog configuration for
which the certified output of the model is at most order δ2. According to the conversion
table, δ2 corresponds to certified dimension two, and δ1 corresponds to certified dimension
three. Therefore the value of the Cauchy–Schwarz bookkeeping model is exactly two.
The question to be answered in this chapter is not “what is the true dimension lower
bound for the four-dimensional Kakeya problem”, but a narrower and more decidable
question: after the value of the Cauchy–Schwarz bookkeeping model has been determined
to be two, to what level does the additional information required to raise the value
from two to three belong; within the known Wolff bush–brush framework, whether this
additional information must be supplied by data of order three or higher; and where the
precise scope of this “necessity” assertion lies.
The discussion in this chapter is divided into three layers. The first layer is definitional
isolation: what are the inputs and outputs of the Cauchy–Schwarz bookkeeping model,
and which quantities are definitionally impossible for the model to perceive. The second
layer is attribution within the framework: what data are used by the branching condition
and the two-case geometry of the Wolff framework, and which data go beyond pairwise
intersection volumes. The third layer is scope discipline: which assertions are proved
model-level conclusions, which are in-framework assertions within the Wolff framework,
and which questions must be registered as open.
5.2
Definitional Blind Spot of the Cauchy–Schwarz Bookkeep-
ing Model
The input of the Cauchy–Schwarz bookkeeping model is the number of tubes N of an
admissible family and all pairwise intersection volumes V (Ti ∩Tj). Its output is a lower
19


<!-- page 20 -->

bound for the volume of the union, of the form⃓⃓⃓⃓⃓
⋃︂
i
Ti⃓⃓⃓⃓⃓≥
A2
A + 2I2
,
where A = ∑︁
i |Ti| and I2 = ∑︁
i<j V (Ti ∩Tj). The model does not read any single-point
multiplicity, does not read any joint incidence of three or more points, does not read
the global spatial distribution shape of the tube family, and does not read whether the
direction set is clustered, uniform, or hierarchically structured. It perceives geometry
only through the single channel of pairwise intersection volumes.
Single-point multiplicity is defined as: how many tubes pass through a point x. For-
mally,
r(x) =
∑︂
i
1x∈Ti.
Any statistical feature of the multiplicity distribution, such as its maximum, its mo-
ments of various orders, its distribution shape, or the existence of high-multiplicity points,
is not a function of the pairwise intersection volumes. The reason is that a pairwise in-
tersection volume is obtained by integrating over each pair of tubes separately; it records
“where and by how much tube i and tube j intersect”, whereas single-point multiplicity
records “at the same point x, how many tubes pass through simultaneously”. The latter
involves joint information of the entire tube family. Even if all pairwise intersection vol-
umes are known, r(x) cannot be recovered definitionally. This is a definitional isolation,
not a technical computational difficulty.
Therefore the Cauchy–Schwarz bookkeeping model is completely blind to the multi-
plicity distribution. If some geometric phenomenon can only be detected through the
existence of high-multiplicity points, then the model is definitionally unable to perceive
this phenomenon. If the gap between the value two and the value three is, within some
framework, entirely supplied by the information content of the multiplicity distribution,
then the model must be unable to cross this gap.
It must be emphasized that definitional isolation itself only shows that the Cauchy–
Schwarz model does not read multiplicity; it does not automatically show that “any
method using only pairwise intersection volumes cannot certify three”. The latter as-
sertion is stronger, involving all possible ways of organizing second-order data, and this
chapter does not make such a universal prohibition.
5.3
Two-Case Structure and Third-Order Input in the Wolff
Framework
In Wolff’s bush–brush framework, the proof splits into cases according to a branching
condition. The branching condition is: whether there exists a point through which at
least
√
N tubes pass. Here N is the size of the tube family. This condition is a single-point
multiplicity condition, involving joint information of the entire tube family.
Case one is the bush case. If there exists a point through which at least
√
N tubes
pass, then the bush geometry centered at this point gives a superlinear lower bound for
the volume of the union. The entire input of case one is the multiplicity of this point
and the distribution of tubes in its neighborhood. Multiplicity is not a function of any
pairwise intersection volumes, and the distribution of tubes in the neighborhood is not
20


<!-- page 21 -->

completely determined by pairwise intersection volumes. Therefore case one goes beyond
the input scope of the Cauchy–Schwarz bookkeeping model.
Case two is the brush case. If there is no point through which at least
√
N tubes pass,
then the brush geometry with each tube as a backbone reduces the transverse incidence
problem of nearly co-directional tube families to a planar point–line incidence bound.
The geometric input of case two is the intersection structure of the tube family with a
transverse plane, which likewise involves joint intersection information of multiple tubes
and goes beyond the level of pairwise intersection volumes.
After combining the two cases, the Wolff framework outputs the dimension lower
bound three for the four-dimensional Kakeya maximal problem. The complete argument
belongs to Wolff’s bush–brush framework. This chapter does not provide a new proof of
that framework, nor does it replace it.
From the perspective of data hierarchy, both the branching condition and the two-
case geometry of the Wolff framework use data of order three or higher. The branching
condition “some point is passed through by at least
√
N tubes” is a third-order quantity;
the transverse incidence structure of case two also goes beyond pairwise intersection
volumes. Therefore, within the Wolff framework, the exponent gap that raises the value
from two to three is supplied by data of order three or higher.
5.4
Gap Quantification and Scope Statement
The values two and three are separated by one exponent. By the preceding theorem,
the value of the Cauchy–Schwarz bookkeeping model has been proved to be two, and
this model cannot perceive the two-case branching. Within the Wolff framework, third-
order data are necessary: the entire input of the two-case structure is multiplicities and
transverse incidence quantities, and these quantities are not within the scope of pairwise
intersection volumes. At the same time, within the Wolff framework, third-order data
are also sufficient: once one is allowed to read the multiplicity distribution and organize
the proof according to the two-case structure, the framework can output the dimension
lower bound three.
Therefore, the precise assertions of this chapter are:
First, the value of the Cauchy–Schwarz-type second-order bookkeeping model has
been proved to be two. This is a model-level theorem, and its proof does not depend on
any open conjecture about the true Kakeya dimension.
Second, within the Wolff framework, the one-exponent gap between the value two
and the value three is supplied by data of order three or higher, and third-order data
are sufficient within that framework to reach the value three. This is an in-framework
assertion, and all its technical content belongs to Wolff’s bush–brush framework.
Third, stronger assertions beyond the Wolff framework, namely “any model using
only second-order incidence data cannot certify dimension three”, are not claimed as
exclusions in this chapter. The ways of organizing second-order data are not limited to
Cauchy–Schwarz. For example, first extracting direction-cluster structure from second-
order data and then imposing different weighted inequalities on the clusters does not fall
within the scope of the Cauchy–Schwarz bookkeeping model, and its certified value is
registered as an open problem.
Fourth, this chapter does not claim that the Cauchy–Schwarz bookkeeping model is
the only second-order model, nor does it claim that the model value two is a universal
21


<!-- page 22 -->

upper bound for all second-order methods.
What this chapter gives is a model-level
diagnosis: within the most natural second-order bookkeeping model, the ceiling is two,
and the source of the gap can be precisely located in third-order data.
5.5
Potential Misreadings and Counterexample Boundaries
The first potential misreading is to equate definitional isolation with an information-
theoretic lower bound.
Definitional isolation says: the input of the Cauchy–Schwarz
model does not contain multiplicity, so multiplicity is invisible to the model. It does
not say that any other second-order model cannot extract multiplicity-related substitute
information from pairwise intersection volumes.
In fact, the distribution of pairwise
intersection volumes may indirectly reflect the degree of clustering of the direction set,
and the degree of clustering may in turn be related to the existence of high-multiplicity
points. Whether this indirect relation is sufficient to certify three in some non-Cauchy–
Schwarz second-order model is an open problem.
The second potential misreading is to generalize the necessity within the Wolff frame-
work to a universal necessity. The two-case structure of the Wolff framework indeed uses
high-multiplicity points as a branching condition, so within that framework third-order
data are necessary. But “necessary within that framework” is not equal to “necessary
within all possible frameworks”. There may exist other second-order ways of organizing
data that do not rely on multiplicity, and there may also exist other proof routes that
use data of order four or higher but bypass the two-case structure of Wolff. This chapter
does not exclude these possibilities.
The third potential misreading is to take the model value two as the true dimension
upper bound for the four-dimensional Kakeya problem. The Cauchy–Schwarz bookkeep-
ing model is only one of many possible methods. The model value two shows that this
model itself cannot certify three; it does not show that the four-dimensional Kakeya di-
mension lower bound cannot exceed two. In fact, the Wolff framework has already given
the dimension lower bound three, and this chapter fully acknowledges this.
The fourth boundary case is degenerate families. If the lower bound of µ were allowed
to be zero, i.e., if degenerate families with N much smaller than δ−3 were allowed, then
the volume of the union of a single-tube family or an approximately single-tube family
would be of order δ3, and according to the conversion table the model value would be
pressed down to one. Therefore, the preceding conclusion that the model value is two
depends on the two-sided nondegeneracy condition on µ. The third-order calibration
discussion of this chapter is also carried out under this condition.
The fifth boundary case is the truncation band. The exact intersection volume formula
holds only when θ is at least about 4δ. The tightness direction excludes neighboring pairs
with angular distance within 5δ, and the relative loss is o(1). This exclusion does not
affect the conclusion that the value is two, nor does it affect the hierarchical judgment
about third-order data in this chapter. The reason is that the third-order calibration
discusses the data hierarchy, not specific constants.
5.6
Boundaries and Risk Statement
The core judgment of this chapter is: the value two of the Cauchy–Schwarz bookkeeping
model is a proved model-level conclusion; within the Wolff bush–brush framework, the
22


<!-- page 23 -->

additional information required to raise the value from two to three is supplied by data of
order three or higher, and third-order data are sufficient within that framework; universal
prohibitions beyond the Wolff framework are not claimed, and the universal upper bound
for second-order methods is registered as an open problem.
Risks and limitations are as follows. First, the complete technical content of the Wolff
framework belongs to the original literature; this chapter only locates the data hierarchy
and does not repeat its proof. Second, definitional isolation is not equal to information-
theoretic impossibility; other ways of organizing second-order data may bypass the blind
spot of the Cauchy–Schwarz model, and this remains open. Third, the conclusion that
the model value is two depends on the two-sided nondegeneracy condition on µ; if de-
generate families were allowed, the minimum-value definition of the model value would
be dominated by single-tube families. Fourth, this chapter does not provide any new
lower or upper bound for the true four-dimensional Kakeya dimension; the third-order
calibration is a diagnosis of an existing framework, not a replacement for the framework.
Fifth, all assertions about “necessity” are limited to the specified framework; necessity
assertions outside the framework are neither supported nor excluded by this chapter.
6
Characterization of the Constant Window
6.1
Definition and Goal of the Window
Fix the parameter µ = Nδ3 of an admissible family, and require µ to satisfy the two-
sided nondegeneracy condition µ ∈[µmin, µmax], where µmin > 0 and µmax < ∞are both
independent of δ. The certified output of the Cauchy–Schwarz bookkeeping model is
A2/(A + 2I2), where
A =
∑︂
i
|Ti| = 4
3πµ,
I2 =
∑︂
i<j
V (Ti ∩Tj).
By the preceding theorem, the certified output is squeezed inside the asymptotic window
[︃16
63π2µδ2(1 −o(1)), 8π
9 δ2(1 + o(1))
]︃
.
The lower end is a universal guarantee over all admissible families, and the upper end is
attained by the cap-clustered hedgehog configuration (whose carrying parameter satisfies
µ ≤5.79, see Appendix D; for a fixed µ beyond this range, the two ends of the window
belong to different families, and the window ratio (7/2)π3/µ is a cross-family reading).
The ratio of the constants at the two ends is
8π/9
16/(63π2)µ = 8π
9 · 63π2
16µ = 7
2
π3
µ .
The goal of this chapter is to characterize the two ends of this window: which type of
configuration makes the certified output approach the upper end, which type makes the
certified output approach the lower end, and in what sense this characterization holds.
23


<!-- page 24 -->

6.2
Optimal-Constant Side: Energy-Minimizing Configurations
For fixed µ, the certified output A2/(A + 2I2) increases as I2 decreases. Therefore the
optimal-constant side corresponds to direction sets that make the sum of intersection
volumes over unordered pairs, I2, as small as possible. Since the upper bound for in-
tersection volume is proportional to 1/ sin θij, the core of minimizing I2 is to make the
direction set as uniform as possible on the sphere, so that the sum of reciprocals of sines
of angles, ∑︁
i<j 1/ sin θij, is as small as possible.
There is a classical connection between angular reciprocal sums on the sphere and
chordal energy. Consider the chordal Riesz one-energy
E(ν) =
∫︂∫︂
1
∥x −y∥dν(x) dν(y),
where ν is a probability measure on the sphere and ∥x−y∥is the chordal distance on the
sphere. The classical energy-minimization result states: among probability measures on
the sphere, the uniform measure uniquely minimizes this chordal energy. The positivity
framework for this uniqueness argument belongs to Schoenberg (1942): the Gegenbauer
expansion coefficients of the chordal kernel are all strictly positive, which implies that
the kernel is strictly positive definite, and a strictly positive definite kernel has a unique
energy-minimizing measure on the sphere, namely the uniform measure. For the classi-
cal discussion of extremal distributions for Euclidean distance energy integrals, see also
Bj¨orck (1956), whose theorem characterizes the maximizing distributions for integrals of
the form
∫︁∫︁
∥x −y∥δ dµ dµ (for 0 < δ < 2, the unique maximizer is the uniform mea-
sure); this belongs to a different problem in the same classical circle as the chordal energy
minimization here. For a survey, see Saff and Kuijlaars (1997).
To connect chordal energy with the angular reciprocal sum, examine the relation be-
tween chordal distance and angle. If the angle between two directions is θ, then the
chordal distance is 2 sin(θ/2), whose reciprocal is 1/(2 sin(θ/2)); the angular reciprocal is
1/θ. The difference between the two is uniformly bounded under hemisphere representa-
tives. Specifically, on θ ∈(0, π/2],
sup⃓⃓⃓⃓
1
2 sin(θ/2) −1
θ⃓⃓⃓⃓=
√
2
2 −2
π,
and this supremum is attained at θ = π/2 (independently verified by machine check
two). Therefore the angular reciprocal sum and the chordal energy have the same ex-
tremal direction: the measure that minimizes chordal energy simultaneously minimizes
the asymptotic main term of the angular reciprocal sum.
The spectral properties of the chordal kernel can be computed directly. Multiplying
the kernel by sin θ turns it into a half-angle cosine:
sin θ ·
1
2 sin(θ/2) = cos(θ/2).
What is relevant here is the expansion of cos(θ/2) itself in the orthogonal basis sin((k+1)θ)
(k ≥0) on [0, π]. Its k-th sine coefficient has the closed form
bk = 2
π
∫︂π
0
cos(θ/2) sin((k + 1)θ) dθ = 2
π ·
k + 1
(k + 1)2 −1/4.
24


<!-- page 25 -->

The derivation of the closed form requires only the product-to-sum formula: the
integrand equals
1
2 [sin((k + 3/2)θ) + sin((k + 1/2)θ)] ,
and the integrals of the two terms on [0, π] are respectively 1/(k + 3/2) and 1/(k + 1/2)
(half-integer order cosines vanish at the endpoints), and combining gives the formula
above.
There is an identity worth pointing out here: sin θ times the chordal kernel
is exactly the half-angle cosine cos(θ/2), while the Gegenbauer basis function Uk(cos θ)
times sin θ is exactly sin((k+1)θ); after the two are paired and cancelled in the coefficient
integral, the integrand is exactly cos(θ/2) · sin((k + 1)θ). Therefore bk is exactly the
Gegenbauer expansion coefficient of the chordal kernel on S3—the Gegenbauer coefficients
mentioned in the abstract, the sine coefficients computed in this section, and the closed
form verified by machine check one are the same object; the spectral sequence read by
Schoenberg’s (1942) positivity framework is precisely this sequence. This coefficient is
strictly positive for all k ≥0 (machine check one verifies: for k from 0 to 5, the numerical
integral agrees with the closed form to 15 decimal places, and for k from 0 to 39, the
closed form is all positive). Therefore the chordal energy equals a constant term plus
positive coefficients times the energies of the various harmonic orders. When all nontrivial
harmonics vanish, the energy attains its unique minimum, which corresponds exactly to
the uniform measure.
Thus we obtain the conclusion: the optimal-constant side of the constant window is
asymptotically attained by energy-minimizing configurations. In actual direction sets,
this corresponds to configurations that are as uniform as possible, not clustered configu-
rations.
6.3
Worst-Constant Side: Cap-Clustered Configurations
For fixed µ, the certified output decreases as I2 increases. Therefore the worst-constant
side corresponds to direction sets that make I2 as large as possible. The cap-clustered
hedgehog configuration is exactly such an extremal object: all tubes pass through a
common point, and the center of each tube is taken at this common point (axis through
the center, length 1, the same construction convention as Section 4.3), and the directions
are taken from a δ-separated set inside a spherical cap of radius 0.9, with size Θ(δ−3).
In this configuration, for direction pairs with angle at least 5δ, the intersection volume
is exactly 2πδ4/ sin θ, and for these direction pairs, 1/ sin θ ≥1. Neighboring pairs with
angular distance less than 5δ must be excluded, but by the neighbor count, the number
of remaining directions within angular distance 5δ of any direction is at most 2563, so
the excluded amount relative to the total number of pairs is only o(1). Hence
I2 ≥πµ2δ−2(1 −o(1)),
and therefore
2I2 ≥2πµ2δ−2(1 −o(1)).
On this configuration, the Cauchy–Schwarz certified output satisfies
A2
A + 2I2
≤8π
9 δ2(1 + o(1)).
25


<!-- page 26 -->

Therefore the cap-clustered configuration makes the certified output approach the upper
end of the window, i.e., the worst-constant side. This construction is consistent with the
tightness direction of the preceding theorem.
6.4
Numerical Simulation Verification
The two ends of the constant window can be checked directionally by parametric nu-
merical simulation, without relying on any public benchmark data set. The simulation
procedure is as follows.
Input parameters: direction set size 128, separation threshold 0.1. Construct three
types of direction sets on the unit hemisphere.
The first type is the cap-clustered family.
Uniformly randomly sample candidate
directions inside a spherical cap of radius 0.9, and use a sequential greedy protocol: each
candidate direction is checked by dot product against the already collected directions
one by one, and is collected only when the angular distance is at least the separation
threshold, until the prescribed size is reached.
The minimum angle of this family is
about 0.1003.
The second type is the random greedy family. Uniformly randomly sample candidate
directions on the hemisphere, and likewise use a sequential greedy protocol to enforce
separation. The minimum angle of this family is about 0.1066.
The third type is the naive integer lattice family.
Enumerate integer quadruples,
divide each component by its own norm to obtain unit directions; take undirected rep-
resentatives, i.e., the first nonzero component is taken positive; deduplicate to 7 decimal
places; sort in increasing order of norm; then truncate to the prescribed size by sequential
greedy procedure. The minimum angle of this family is about 0.3218.
For each family, compute the sum of reciprocals of sines of angles over all unordered
pairs,
∑︂
i<j
1
sin θij
.
The simulation readings are as follows: the cap-clustered family is about 1.2912×104;
the random greedy family is about 1.0262 × 104; the naive integer lattice family is about
1.0040 × 104.
These readings show: the cap-clustered family is significantly higher than the two
uniformly scattered types of configurations, by about 26% relative to the random greedy
family; the naive integer lattice family is of the same order and same scale as the random
greedy family, slightly lower by about 2%, and does not constitute an extremal object on
either side. The optimal-constant object is an energy-minimizing designed configuration,
not a naive integer lattice. The tightness witness is consistent with the cap-clustered
construction of the preceding theorem.
This simulation provides only a directional check and does not replace theoretical
proof. It covers three types of configuration families and does not claim to cover all pos-
sible direction sets. All readings are produced under the parametric simulation protocol
and allow statistical fluctuations.
26


<!-- page 27 -->

6.5
Applicability Boundaries and Risk Statement
First, the characterization of the optimal-constant side is asymptotic.
The energy-
minimization conclusion holds as the number of directions tends to infinity.
Quanti-
tative characterization at finite size depends on spherical design theory, and the optimal
constant remains open.
Second, the tightness witness on the worst-constant side is given by the cap-clustered
configuration. This configuration makes I2 reach the order δ−2, thereby lowering the
certified output to the upper end of order δ2. Its feasibility is guaranteed by the spherical
cap volume and the disjointness of exclusive caps.
Third, the window ratio (7/2)π3/µ is an asymptotic ratio. It varies with µ, but the
certified exponent is two for every admissible family satisfying the two-sided nondegen-
eracy condition.
Fourth, the readings of the numerical simulation verify only the directional ordering,
not a theoretical proof. The sequential greedy protocol used in the simulation enforces
separation, and different random seeds may bring small fluctuations. The direction of
the conclusion is insensitive to parameter choices, but specific numerical values should
not be regarded as precise constants.
Fifth, the lower end of the constant window is guaranteed by the universal upper
bound, and the upper end is attained by the tightness configuration. The actual output
between the two ends depends on the degree of uniformity of the direction set. Uniformly
distributed configurations tend to the lower end, and cap-clustered configurations tend
to the upper end. The naive integer lattice tends to neither the lower end nor the upper
end, and therefore does not constitute an extremal object.
Sixth, all assertions about the optimal side and the worst side hold within the pre-
ceding Cauchy–Schwarz bookkeeping model. They do not constitute universal assertions
about other second-order ways of organizing data, nor do they change the conclusion that
the model value is exactly two.
7
Open Boundaries and Honest Statements
7.1
Model Boundary
The Cauchy–Schwarz bookkeeping model discussed in this chapter has a clear input scope.
The input of the model is the number of tubes of an admissible family and all pairwise
intersection volumes; the output is a lower bound for the volume of the union.
The
model does not read single-point multiplicity, does not read joint incidences of three or
more points, and does not read the global spatial distribution shape of the tube family.
Therefore, the value of the model being exactly two is a model-level conclusion, not
a universal conclusion about the true dimension lower bound of the four-dimensional
Kakeya problem.
The ways of organizing second-order data are not limited to Cauchy–Schwarz. For
example, first extracting direction-cluster structure from pairwise intersection volumes
and then imposing different weighted inequalities on the clusters does not fall within the
definitional scope of the model in this chapter. Whether its certified value can reach three
27


<!-- page 28 -->

is an open problem. This chapter does not make the universal prohibition-style claim
that “any second-order method cannot certify three”. The role of the model boundary
statement is to limit the scope of applicability of the theorem, not to exclude other
second-order routes.
7.2
Literature Attribution and Capability Boundary
The proof of the dimension lower bound three belongs to Wolff’s bush–brush framework.
This framework splits into two cases according to a branching condition: if there exists a
point through which at least
√
N tubes pass, then the bush geometry gives a superlinear
lower bound; if no such point exists, then the brush geometry reduces the transverse
incidence problem of nearly co-directional tube families to a planar point–line incidence
bound. The two cases together output the dimension lower bound three for the four-
dimensional Kakeya maximal problem. The complete technical content of this framework
belongs to the original literature; this chapter does not provide a new proof of it, nor
does it replace its proof.
The theorem of this chapter only gives the value of the Cauchy–Schwarz bookkeeping
model: two. The gap structure between the value two and the value three is explained
by the third-order calibration part. The precise assertions of this calibration are: within
the Cauchy–Schwarz bookkeeping model, the value is the proved two; within the Wolff
framework, the additional information required to raise the value from two to three is
supplied by data of order three or higher, and third-order data are sufficient within
that framework; the universal upper bound for second-order methods beyond the Wolff
framework remains open.
7.3
Positioning Statement
The results of this chapter and the preceding text are modelized small-theorem-level
results: an explicit second-order bookkeeping model, a proof with constants that its
certified value is two, a characterization of the two ends of the constant window, and
an in-framework calibration of the necessity of third-order data. Their value lies in di-
agnosis and calibration, not in breakthrough. These results do not claim to solve the
four-dimensional Kakeya problem, nor do they claim to give new dimension lower or
upper bounds. They upgrade the folklore-level intuition—that naive second-order meth-
ods cannot reach three—to a model-level theorem with explicit constants, and precisely
quantify the source of the gap.
7.4
Asymptotic Nature of the Constant Window
The characterization of the optimal-constant side of the constant window holds as the
number of directions tends to infinity. Quantitative characterization at finite size depends
on spherical design theory, and the optimal constant remains open. The worst-constant
side is attained by the cap-clustered hedgehog configuration, which makes the sum of
intersection volumes over unordered pairs reach the order δ−2, thereby lowering the cer-
tified output to the upper end of order δ2. The ratio of the constants at the two ends
28


<!-- page 29 -->

of the window varies with the parameter µ, but the certified exponent is two for every
admissible family satisfying the two-sided nondegeneracy condition.
The multi-scale measured part is registered as absent first class due to execution in-
terruption; the main text and related chapters are anchored by proved theorems and
theoretical predictions derived from proved formulas, and do not backfill measured po-
sitions with predicted values. Restart conditions and execution procedures are given in
the corresponding algorithm descriptions, and can be rerun in a standard numerical en-
vironment. This absence registration does not affect the proof that the model value is
two, nor does it affect the asymptotic exponent conclusion of the constant window.
7.5
Machine-Check Boundary
Numerical verification is divided into four categories: finite-dimensional exact computa-
tion, closed-form arithmetic, constructive sampling, and Monte Carlo estimation. The
closed form for the sine coefficients of the chordal kernel and the computation of the
angle–chord difference bound are finite-dimensional exact computations or grid scans;
the ordering of the three sides of the constant window is constructive sampling plus pair-
wise angle summation; the numerical verification of the intersection volume formula is
a three-way cross-check among numerical evaluation of the analytic change-of-variables
integral, Monte Carlo volume estimation, and closed-form arithmetic.
The Monte Carlo arm of the intersection volume formula contains a statistical com-
ponent, with tolerance 5%. Its geometric verification covers two types of configurations,
transverse intersection and offset placement, and does not claim to cover all positional
configurations. The ordering of the three sides of the constant window covers three types
of configuration families, uniformly scattered, naive integer lattice, and cap-clustered,
and does not claim to cover all possible direction sets. The absence of multi-scale mea-
surements has been registered first class; the theoretical predictions derived from proved
formulas are directionally consistent with the corresponding reading positions in the main
text, and this prediction is registered only as an anchor, not accepted as measured data,
and does not participate in the argument of any conclusion. It is recommended to rerun
in a standard numerical environment and add an offset-arm verification to support the
general upper bound for arbitrarily placed tube pairs.
All numerical verifications provide only directional checks and do not replace the-
oretical proof. When the scales, separations, and sampling methods in the simulation
protocols are reproduced in different environments, statistically equivalent results should
be given. Monte Carlo arm readings allow statistical fluctuations, and specific numerical
values should not be regarded as precise constants.
7.6
Confirmatory Status of Classical Facts
The historical framework of the Kakeya problem and spherical energy theory are both
established content in the literature. The use of this content in this paper is limited to
statement and assembly, and no new contribution to it is claimed. Classical facts such
as spherical energy minimization, positive Gegenbauer expansion coefficients, and the
difference bound between angular reciprocals and chordal reciprocals are used as tools
in this paper, and their proofs belong to the original literature.
The contribution of
this paper is a model-level diagnosis: within the most natural second-order bookkeeping
29


<!-- page 30 -->

model, the ceiling is two, and the source of the gap can be precisely located in third-order
data.
7.7
Risks and Limitations
First, the model boundary statement limits the scope of applicability of the theorem. The
certified values of other second-order ways of organizing data are open, and this paper
does not make universal prohibition-style claims.
Second, the assertion of the necessity of third-order data is limited to the Wolff bush–
brush framework. Stronger assertions beyond this framework, namely that any model
using only second-order incidence data cannot certify dimension three, are neither claimed
nor excluded by this paper.
Third, the conclusion that the model value is two depends on the two-sided nonde-
generacy condition on µ. If the lower bound of µ were allowed to be zero, the volume
of the union of a single-tube family or an approximately single-tube family would be of
order δ3, and according to the conversion table the model value would be pressed down
to one. Therefore, the parameter range of admissible families must explicitly fix µmin > 0
independently of δ.
Fourth, the characterization of the two ends of the constant window is an asymptotic
conclusion. The optimal constant at finite size depends on spherical design theory and
remains open.
Fifth, numerical verification does not constitute a substitute for proof. The absence
of machine check four has been registered, and rerunning and offset-arm verification are
follow-up work. All assertions about “necessity” are limited to the specified framework;
necessity assertions outside the framework are neither supported nor excluded by this
paper.
8
Conclusion
This paper determines the certified value of Cauchy–Schwarz bookkeeping within an ex-
plicit model. Let an admissible family consist of direction δ-tubes, with pairwise angular
separation of directions at least δ, number of tubes N of the same order as δ−3, and
parameter µ = Nδ3 satisfying the two-sided nondegeneracy condition µ ∈[µmin, µmax],
where µmin > 0 and µmax < ∞are both independent of δ. Within this model, the total
tube volume is
A = 4
3πµ,
and the sum of intersection volumes over unordered pairs is
I2 =
∑︂
i<j
V (Ti ∩Tj).
The lower bound for the volume of the union is given by the Cauchy–Schwarz inequality:⃓⃓⃓⃓⃓
⋃︂
i
Ti⃓⃓⃓⃓⃓≥
A2
A + 2I2
.
30


<!-- page 31 -->

The general upper bound for the intersection volume of arbitrarily placed tube pairs and
the sine reciprocal upper bound of shell packing together give
I2 ≤7
2π4µδ−2(1 + o(1)).
Therefore
2I2 ≤7π4µδ−2(1 + o(1)),
and
A2
A + 2I2
≥
16
63π2µδ2(1 −o(1)).
According to the conversion table, δ2 corresponds to certified dimension two.
Hence
every admissible family satisfying the two-sided nondegeneracy condition certifies at least
dimension two.
The tightness direction is attained by the cap-clustered hedgehog configuration. In
this configuration all tubes pass through a common point, and the center of each tube
is taken at this common point (axis through the center, length 1, the same construction
convention as Section 4.3), and the directions are taken from a δ-separated set inside a
spherical cap of radius 0.9. The intersection volume of effective direction pairs is exactly
2πδ4/ sin θ, and the relative loss from excluding neighboring pairs is o(1). Hence
I2 ≥πµ2δ−2(1 −o(1)),
and therefore
2I2 ≥2πµ2δ−2(1 −o(1)).
On this configuration, the Cauchy–Schwarz certified output satisfies
A2
A + 2I2
≤8π
9 δ2(1 + o(1)).
Therefore the model value cannot be greater than two. Combining the two directions,
the model value is exactly two.
The constant window is squeezed inside the asymptotic interval
[︃16
63π2µδ2(1 −o(1)), 8π
9 δ2(1 + o(1))
]︃
.
The lower end is a universal guarantee over all admissible families, and the upper end
is attained by the cap-clustered configuration (the carrying parameter at the upper end
satisfies µ ≤5.79, see Appendix D; for a fixed µ beyond this range, the two ends of the
window are cross-family readings). The ratio of the constants at the two ends is
8π/9
16/(63π2)µ = 7
2
π3
µ .
The optimal-constant side is asymptotically attained by energy-minimizing configu-
rations. The chordal energy on probability measures on the sphere is uniquely minimized
by the uniform measure; when the chordal kernel is expanded in Gegenbauer polynomi-
als, the kernel multiplied by sin θ becomes a half-angle cosine, and its sine coefficients in
closed form are all strictly positive. The difference between the angular reciprocal and
the chordal reciprocal is uniformly bounded under hemisphere representatives, so the two
31


<!-- page 32 -->

functionals have the same extremal direction. The worst-constant side, i.e., the tight-
ness witness, is the cap-clustered configuration. The naive integer lattice and random
uniform-type configurations are of the same order and same scale and do not constitute
extremal objects on either side.
The calibration of the necessity of third-order data is as follows. The input of the
Cauchy–Schwarz bookkeeping model is only the number of tubes and all pairwise inter-
section volumes; it does not read single-point multiplicity, does not read joint incidences
of three or more points, and does not read the global spatial distribution shape of the
tube family. Therefore the model is blind to the multiplicity distribution, and its value
is the proved two. Within the Wolff bush–brush framework, the branching condition
is the existence of high-multiplicity points, and both case geometries use data of order
three or higher.
Within that framework, the one-exponent gap required to raise the
value from two to three is supplied by third-order data, and third-order data are suffi-
cient within that framework. Stronger assertions beyond that framework, namely that
any model using only second-order incidence data cannot certify dimension three, remain
open. The certified values of other second-order ways of organizing data are registered
as open problems.
The model boundary statement is as follows. This paper does not claim to solve the
four-dimensional Kakeya problem, and does not provide new dimension lower or upper
bounds.
The contribution of this paper is a model-level diagnosis: within the most
natural second-order bookkeeping model, the ceiling is two, and the source of the gap
can be precisely located in third-order data.
The certified exponent is two for every
admissible family satisfying the two-sided nondegeneracy condition; the adversary’s cap-
clustering strategy gains nothing at the exponent level, and its gain is compressed into
a constant factor. The conclusion that the model value is two depends on the two-sided
nondegeneracy condition on µ; if the lower bound of µ were allowed to be zero, the volume
of the union of a single-tube family or an approximately single-tube family would be of
order δ3, and according to the conversion table the model value would be pressed down
to one.
On the verification side, the closed form for the sine coefficients of the chordal kernel,
the angle–chord difference bound, the ordering of the three sides of the constant window,
and the numerical verification of the intersection volume formula have all been completed
according to the parametric simulation protocols.
The multi-scale measurements are
registered as absent first class, and the main text is anchored by proved theorems and
theoretical predictions derived from proved formulas, and does not backfill measured
positions with predicted values. All numerical verifications provide only directional checks
and do not replace theoretical proof. The simulation procedures do not rely on public
benchmark data sets and can be reproduced in a standard numerical environment.
Limitations and open problems are as follows. The characterization of the optimal
side of the constant window is asymptotic; the optimal constant at finite size depends
on spherical design theory and remains open. The worst side is attained by cap cluster-
ing, whose feasibility is guaranteed by the spherical cap volume and the disjointness of
exclusive caps. The assertion of third-order necessity is limited to the Wolff framework;
the universal upper bound for second-order methods outside the framework is open. All
assertions about “necessity” are limited to the specified framework; necessity outside the
framework is neither claimed nor excluded.
32


<!-- page 33 -->

Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Besicovitch, A. S. “On Kakeya’s Problem and a Similar One.” Mathematische
Zeitschrift 27, no. 1 (1928): 312–320. https://doi.org/10.1007/BF01171101.
[2] Wolff, Thomas. “An Improved Bound for Kakeya Type Maximal Functions.” Revista
Matem´atica Iberoamericana 11, no. 3 (1995): 651–674. https://doi.org/10.4171/
RMI/188.
[3] Katz, Nets Hawk, and Terence Tao. “New Bounds for Kakeya Problems.” Jour-
nal d’Analyse Math´ematique 87 (2002):
231–263. https://doi.org/10.1007/
BF02868476.
[4] Wang, Hong, and Joshua Zahl. “Volume Estimates for Unions of Convex Sets, and
the Kakeya Set Conjecture in Three Dimensions.” arXiv:2502.17655, 2025.
[5] Schoenberg, I. J. “Positive Definite Functions on Spheres.” Duke Mathematical Jour-
nal 9, no. 1 (1942): 96–108. https://doi.org/10.1215/S0012-7094-42-00908-6.
[6] Bj¨orck, G¨oran. “Distributions of Positive Mass, Which Maximize a Certain Gener-
alized Energy Integral.” Arkiv f¨or Matematik 3 (1956): 255–269.
[7] Saff, E. B., and A. B. J. Kuijlaars. “Distributing Many Points on a Sphere.” The
Mathematical Intelligencer 19, no. 1 (1997):
5–11. https://doi.org/10.1007/
BF03024331.
[8] Katz, Nets Hawk, Izabella Laba, and Terence Tao. “An Improved Bound on the
Minkowski Dimension of Besicovitch Sets in R3.” Annals of Mathematics 152, no. 2
(2000): 383–446.
[9] Bourgain, Jean. “Besicovitch Type Maximal Operators and Applications to Fourier
Analysis.” Geometric and Functional Analysis 1, no. 2 (1991): 147–187.
[10] Guth, Larry. “The Endpoint Case of the Bennett–Carbery–Tao Multilinear Kakeya
Conjecture.” Acta Mathematica 205, no. 2 (2010): 263–286.
[11] Dvir, Zeev. “On the Size of Kakeya Sets in Finite Fields.” Journal of the Ameri-
can Mathematical Society 22, no. 4 (2009): 1093–1097. https://doi.org/10.1090/
S0894-0347-08-00607-3.
[12] Ellenberg, Jordan S., Richard Oberlin, and Terence Tao. “The Kakeya Set and
Maximal Conjectures for Algebraic Varieties over Finite Fields.” Mathematika 56,
no. 1 (2010): 1–22.
33


<!-- page 34 -->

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
[23] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation K: Adjoint Con-
struction of Coalescence and Splitting.” Zenodo, 2026.
[24] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation L: The Riemann
Hypothesis as a Truncation Coordinate at the Number-Theoretic Layer.” Zenodo,
2026.
[25] Zhou, Changzheng, and Ziqing Zhou. “The Ladder of Truncation M: Condi-
tional Bidirectional Theorem for Spectral Gap Closure and Singularity Formation—
Characteristic Transport Network Criterion for the Burgers Equation.” Zenodo,
2026. https://doi.org/10.5281/zenodo.23250760.
Appendix A: Machine-Check Protocols and Results
Machine check one (closed-form positive coefficients of the Gegenbauer expansion). The
chordal kernel multiplied by sin θ becomes the half-angle cosine cos(θ/2), and the k-th
sine coefficient has the closed form
2
π ·
k + 1
(k + 1)2 −1/4.
34


<!-- page 35 -->

Numerical integration and the closed form agree to 15 decimal places for k = 0 to 5; for
k = 0 to 39, the closed form is all positive. The protocol is numerical integration and
closed-form arithmetic.
Machine check two (angle–chord difference bound). On an angle grid, compute the
absolute value of the difference between the angular reciprocal and the chordal distance
reciprocal; the difference function is monotonically nondecreasing on the grid. The supre-
mum on the whole domain (0, π] is 0.1816901138, equal to 1/2 −1/π, attained at θ = π;
under hemisphere representatives (θ ≤π/2), the supremum is 0.0704870088, equal to
√
2/2 −2/π, attained at θ = π/2.
The protocol is grid scanning plus monotonicity
verification.
Machine check three (energy ordering of the three sides of the constant window).
Size 128, separation 0.1.
Three families are constructed: the cap-clustered family is
random greedy sampling inside a 0.9 spherical cap; the naive integer lattice family is
integer quadruples made into undirected representatives (first nonzero component posi-
tive), deduplicated to 7 decimal places, sorted in increasing norm, and greedily truncated;
the random greedy family is hemisphere random greedy sampling. Separation is enforced
by a sequential protocol: each candidate direction is checked by dot product against
the entire collected family, and is collected only when the angular distance meets the
threshold. The sums of reciprocals of sines of pairwise angles are: cap-clustered family
1.2912×104; random greedy family 1.0262×104; naive integer lattice family 1.0040×104.
The minimum angles of the three families are 0.1003, 0.1066, 0.3218, all not less than
0.1. The ordering is that the cap-clustered family is significantly higher than the two
uniform-type configurations (by about +26% relative to the random greedy family), and
the naive lattice is of the same order and same scale as the random family, slightly lower
by about 2%. The protocol is constructive sampling plus exact summation of pairwise
angles.
Machine check four (multi-scale measurements of the certified value and constant
window).
Absent, registered first class.
Reason: computational execution was inter-
rupted, and by stop-loss discipline the same failure was not retried. Disposition: the
corresponding reading positions in the main text are anchored by proved theorems and
theoretical predictions, and predicted values are not used to backfill measured positions.
Protocol and restart conditions: run in a standard numerical environment according to
the pseudocode in Appendix G.4, set three scales δ ∈{0.15, 0.12, 0.10}, µ0 = 2.8, and a
five-times-δ neighbor threshold, and statistically equivalent readings should be obtained.
Theoretical predictions (derived from proved formulas, not measured): the ratio of the
certified output of the uniformly scattered family to δ2 stabilizes across the three scales
between 16µ0/(63π2) and the packing upper-bound constant; the corresponding ratio for
the cap-clustered family stabilizes at the order of 8π/9; the certified exponent reading is
obtained by taking the logarithm of the ratio of certified outputs of two adjacent scales
and dividing by ln 2, and tends to 2 as δ decreases; for fixed µ, the theoretical window
ratio is (7/2)π3/µ.
Machine check five (intersection volume formula).
Assertion verified:
under the
applicability condition δ ≤tan(θ/2)/2, the intersection volume of two tubes is ex-
actly 2πδ4/ sin θ. Three-way cross-check: numerical evaluation of the analytic change-
of-variables integral (two-dimensional trapezoidal integration, grid 4001 × 4001); Monte
Carlo volume estimation (sample size 2 × 106, bounding box 1 × (6δ)3, indicator function
of the two tubes, statistical tolerance 5%); and closed-form arithmetic. For five param-
eter groups (δ, θ) = (0.01, 0.2), (0.005, 0.4), (0.01, 1.0), (0.02, 1.5), (0.003, 0.3), the relative
35


<!-- page 36 -->

deviation between numerical integration and the closed form is 1.3 × 10−7, and Monte
Carlo agrees within the statistical tolerance. Scaling discrimination: the δ3 scaling hy-
pothesis (of the form c · δ3/ sin θ) produces a systematic deviation of order 1/δ from the
measurements (about 85 times at δ = 0.01), and the measurements exclude the δ3 scaling.
Review guidelines. Machine checks one and two are numerical integration and grid
scanning; machine check three is constructive sampling plus pairwise angle summation;
machine check five is numerical integration plus Monte Carlo. The scales, separations,
and sampling methods in the protocols should give statistically equivalent results when
reproduced in any standard numerical environment; Monte Carlo arm readings allow 5%
statistical fluctuation.
Appendix B: Intersection Volume Lemma and General
Upper Bound for Arbitrary Placement
Lemma B.1. Let T1 be a four-dimensional δ-tube with axis e1, and let T2 be a four-
dimensional δ-tube with axis u = cos θ · e1 + sin θ · e2 (three-dimensional ball cross-
section radius δ, length 1, center through the origin), and let δ ≤tan(θ/2)/2. Then the
intersection volume is exactly
2πδ4
sin θ .
Proof. Step one (distance functions). For a point x = (x1, x2, x3, x4), the square of
the distance to the axis of T1 is x2
2 +x2
3 +x2
4; the square of the distance to the axis of T2 is
(x1 sin θ−x2 cos θ)2+x2
3+x2
4. The cross-section constraint for Ti is that the corresponding
distance not exceed δ, and the axial constraints are that |x1| not exceed 1/2 and |x · u|
not exceed 1/2.
Step two (slice area). Fix (x1, x2) and write m = max(x2
2, (x1 sin θ −x2 cos θ)2). The
common requirement of the two cross-section constraints on (x3, x4) is x2
3 + x2
4 ≤δ2 −m;
when m ≤δ2, the slice is a disk of radius
√
δ2 −m with area π(δ2 −m), and otherwise
it is empty.
Step three (automatic satisfaction of axial constraints).
Suppose m ≤δ2.
Write
u−= x2, v−= x1 sin θ −x2 cos θ. Then |u−| and |v−| are both at most δ, and
x1 = v−+ u−cos θ
sin θ
,
so
|x1| ≤δ(1 + cos θ)
sin θ
= δ cot(θ/2) ≤1/2,
where the last step is the applicability condition. Also
x · u = x1 cos θ + x2 sin θ = v−cot θ + u−
sin θ,
so
|x · u| ≤δ cot θ +
δ
sin θ = δ(1 + cos θ)
sin θ
= δ cot(θ/2) ≤1/2.
Therefore, under the applicability condition, the integration region in the (x1, x2)-plane
is exactly {m ≤δ2}.
36


<!-- page 37 -->

Step four (change of variables).
Make the linear change of variables (x1, x2) ↦→
(u−, v−); the absolute value of its Jacobian determinant is 1/ sin θ. The condition m ≤δ2
is equivalent to |u−| ≤δ and |v−| ≤δ, and the integration region is a square of side
length 2δ.
Step five (elementary integral). The intersection volume is
π
sin θ
∫︂∫︂
[−δ,δ]2(δ2 −max(u2, v2)) du dv.
By symmetry, the two pieces {|u| ≥|v|} and {|v| ≥|u|} contribute equally, and one piece
equals
∫︂δ
0
2u(δ2 −u2) du
multiplied by 2 (width 2u in the v direction). Step by step:
∫︂∫︂
|u|≥|v|
(δ2 −u2) du dv =
∫︂δ
−δ
(δ2 −u2)·2|u| du = 4
∫︂δ
0
u(δ2 −u2) du = 4
(︃δ4
2 −δ4
4
)︃
= δ4.
The two pieces together give 2δ4.
Step six (conclusion). Volume = (π/ sin θ)· 2δ4 = 2πδ4/ sin θ. This proves the lemma.
Corollary B.2. Since sin θ ≥2θ/π for θ ∈(0, π/2], we have V ≤π2δ4/θ.
Remark B.3 (truncation band).
When θ < 2 arctan(2δ) (about 4δ), the inclusion
relation in step three fails, the axial constraints truncate the integration region, and the
true volume is strictly less than the formula value. The upper-bound direction only uses
the formula value as an upper bound; truncation makes the true I2 smaller, which is safe.
The tightness direction must exclude the truncation band, and the excluded amount is
of lower order. The number of neighboring pairs within angular distance 5δ is at most
2563 per direction, and each pair contributes at most one tube volume (4/3)πδ3, giving
a total of O(Nδ3) = O(µ), while the main term I2 is Θ(µ2δ−2), so the relative deviation
is o(1).
Corollary B.4 (general upper bound for arbitrary placement). Let T1 and T2 be two
arbitrarily placed δ-tubes, and let the angle between their axes be θ ∈(0, π/2]. Then
V (T1 ∩T2) ≤2πδ4
sin θ .
Proof. Translate the coordinates so that the axis of T1 is e1 and its center is at the
origin. Let the axis direction of T2 be u = cos θ · e1 + sin θ · e2, and suppose the axis
of T2 passes through the point p = (p1, p2, p3, p4). Write a = p1 sin θ −p2 cos θ. For any
point x = (x1, x2, x3, x4), the cross-section constraint for T1 is x2
2 + x2
3 + x2
4 ≤δ2; the
cross-section constraint for T2 is
(x1 sin θ −x2 cos θ −a)2 + (x3 −p3)2 + (x4 −p4)2 ≤δ2.
Let u−= x2 and v−= x1 sin θ −x2 cos θ −a. Fix (x1, x2); then u−and v−are fixed. The
cross-section constraint for T1 requires x2
3 + x2
4 ≤δ2 −u2
−; the cross-section constraint
for T2 requires (x3 −p3)2 + (x4 −p4)2 ≤δ2 −v2
−. Therefore the common area of the two
cross-sections in the (x3, x4)-plane is at most the area of the smaller disk, i.e., at most
π(δ2 −max(u2
−, v2
−)); when max(u2
−, v2
−) > δ2, this area is zero. On the other hand, the
absolute value of the Jacobian determinant of the change of variables (x1, x2) ↦→(u−, v−)
37


<!-- page 38 -->

is 1/ sin θ. A nonzero intersection volume can occur only within |u−| ≤δ and |v−| ≤δ.
The axial length constraints only further truncate the integration region and do not
increase the integrand. Therefore
V (T1 ∩T2) ≤
π
sin θ
∫︂∫︂
[−δ,δ]2(δ2 −max(u2, v2)) du dv = 2πδ4
sin θ .
This proves the corollary.
Corollary B.4 does not require the two tube axes to intersect, does not require trans-
verse intersection at the midpoint, and does not require δ ≤tan(θ/2)/2. Equality can be
attained when the intersection is transverse and the axial constraints are automatically
satisfied; in other positional configurations, the axial constraints or transverse offset only
make the intersection volume smaller.
Machine-check correspondence: machine check five.
Appendix C: Complete Counting of the Shell Packing
Lemma
Lemma C.1. Let a direction set on S3 have pairwise angular separation at least δ, and
take hemisphere representatives (pairwise angles lie in [δ, π/2]). Then for each direction
i,
∑︂
j̸=i
1
θij
≤7π2δ−3(1 + o(1)),
with explicit constant.
Proof. Step one (layering). Take i as the north pole, and layer the remaining directions
according to their angle with i: the m-th layer is
{j : mδ ≤θij < (m + 1)δ},
where m = 1, 2, . . . , M, and M = ⌈π/(2δ)⌉.
Step two (exclusive caps). Angular separation at least δ implies: the spherical caps
centered at the various j with angular radius δ/2 are pairwise disjoint. The exact volume
of a spherical cap of radius r on S3 is
4π
∫︂r
0
sin2 φ dφ = π(2r −sin 2r).
Taking r = δ/2: volume
= 4π
∫︂δ/2
0
sin2 φ dφ = π(δ −sin δ).
When δ does not exceed 1, δ −sin δ ≥19δ3/120, so each exclusive cap has volume at
least πδ3/7.
Step three (spherical band containment). The δ/2 caps of the directions in the m-th
layer all fall inside the latitude band
{φ ∈[(m −1/2)δ, (m + 3/2)δ]}
38


<!-- page 39 -->

(the lower end is taken as 0 when m = 1), whose volume is
4π
∫︂
sin2 φ dφ ≤4π · 2δ · ((m + 3/2)δ)2 = 8π(m + 3/2)2δ3.
Therefore the number of directions in the m-th layer satisfies
Nm ≤8π(m + 3/2)2δ3 · 7
πδ3
= 56(m + 3/2)2.
Step four (summing layer contributions). The contribution of the m-th layer to the
reciprocal sum is at most Nm/(mδ). Using
(m + 3/2)2
m
= m + 3 + 9
4m ≤m + 5.25
for m ≥1:
M
∑︂
m=1
Nm
mδ ≤56
δ
M
∑︂
m=1
(m + 5.25) = 56
δ
(︃M 2
2
+ 5.75M
)︃
= 28M 2
δ
(1 + o(1)) = 28 · π2/(4δ2)
δ
(1 + o(1)) = 7π2δ−3(1 + o(1)).
This proves the lemma.
Corollary C.2 (neighbor counting). In the same direction set, the number of remaining
directions within angular distance 5δ of any direction is at most 2563.
Proof. Take all directions within the 5δ neighborhood of the given direction, each
corresponding to an exclusive cap of angular radius δ/2. These caps are pairwise disjoint
and are all contained in the latitude band [0, 13δ/2]. The volume of this band is at most
4π(13δ/2)3/3. Dividing by the cap volume lower bound πδ3/7 gives
Nnear ≤4 · 7 · (13/2)3
3
= 15379
6
= 2563.166 . . . ,
so the integer upper bound is 2563. This proves the corollary.
Corollary C.3 (sine version). Since sin θ ≥2θ/π for θ ∈(0, π/2],
∑︂
j̸=i
1
sin θij
≤π
2 · 7π2δ−3(1 + o(1)) = 7
2π3δ−3(1 + o(1)).
This is the form directly used for the upper bound of I2 in the main text.
Appendix D: Packing Feasibility of the Cap-Clustered
Configuration
Lemma D.1. A spherical cap of radius 0.9 on S3 contains a δ-separated direction set of
size Θ(δ−3), with explicit two-sided bounds:
0.62δ−3(1 + o(1)) ≤N ≤5.79δ−3.
39


<!-- page 40 -->

Proof. Cap volume:
4π
∫︂0.9
0
sin2 φ dφ = 4π
(︃
0.45 −sin(1.8)
4
)︃
≈2.595.
Upper bound: the δ/2 caps of a δ-separated set are pairwise disjoint, and each cap has
volume at least πδ3/7 (Appendix C, step two), so
N ≤2.595 · 7
πδ3
= 5.79δ−3.
Lower bound: take a maximal δ-separated set; then the caps of radius δ cover the whole
cap, and each covering cap has exact volume π(2δ −sin 2δ) ≈(4/3)πδ3(1 + o(1)), so
N ≥
2.595
(4/3)πδ3(1 + o(1)) = 0.62δ−3(1 + o(1)).
This proves the lemma.
Remark D.2 (compatibility with Theorem One).
The cap-clustered family carries
µ ≤5.79. The condition for the two ends of the window to be nondegenerate is that the
lower-end constant does not exceed the upper-end constant, i.e., µ ≤(7/2)π3 ≈108.5;
since 5.79 is far less than 108.5, the lower bound πµ2δ−2 in the tightness direction does
not conflict with the universal upper bound (7/2)π4µδ−2, and the two ends of the window
are self-consistent. For a fixed µ beyond the carrying range of the cap-clustered family,
the two ends of the window belong to different families, and the corresponding readings
are cross-family readings (conventions in Sections 4.5 and 6.1).
Remark D.3 (assembly of the lower bound for I2). The tightness direction only takes
direction pairs with angular distance ≥5δ (the effective band of the formula), and the
number of such pairs is controlled by Appendix C, Corollary C.2 as at most 2563 per
direction; the number of excluded unordered pairs is at most 2563N/2, which is o(1)
relative to
(︁N
2
)︁
(since N = µδ−3 tends to infinity). In the effective band, 1/ sin θ ≥1, so
I2 ≥2πδ4 ·
(︃(︃N
2
)︃
−2563N
2
)︃
= πµ2δ−2(1 −o(1)).
Appendix E: Conversion Table and o(1) Bookkeeping
Conversion table (a lower bound for the volume of the union of the form c · δ4−d certifies
dimension d):
δ0 ↔dimension four;
δ1 ↔dimension three;
δ2 ↔dimension two;
δ3 ↔dimension one.
Sources of the two (1 + o(1)) factors in Section 4.2 of the main text.
First (certification direction). In the denominator A + 2I2, A = (4/3)πµ is a constant
term, and 2I2 ≤7π4µδ−2 is the main term. The ratio of A to 2I2 is at most
(4/3)πµ
7π4µδ−2 =
4
21π3δ2 = O(δ2),
40


<!-- page 41 -->

so after factoring out the main term, the correction factor of the denominator is 1 −
O(δ2) = 1 + o(1).
Second (tightness direction). The relative loss from excluding the neighbor band in
the lower bound for I2 is
2563N/2
(︁N
2
)︁
= 2563
N −1 = O(δ3) = o(1)
(with µ fixed). The absorption of the diagonal term in the denominator is the same as
in the first case, with ratio (2/3)δ2/µ = O(δ2).
Exponent reading. The certified output is Θ(δ2); the constants at the two ends differ
only by a constant factor, and the exponent reading is two for every admissible family.
The conversion table is verified step by step without error.
Appendix F: Technical Summary and Attribution Bound-
aries of the Wolff Two-Case Structure
F.1 Structure. Wolff’s framework proves the four-dimensional Kakeya maximal problem
by splitting into cases according to a branching condition. Branching condition: whether
there exists a point through which at least
√
N tubes pass. Case one (bush): if a high-
multiplicity point exists, then the bush geometry centered at that point gives a superlinear
lower bound for the volume of the union; the entire input of case one is the multiplicity
of that point and the distribution of tubes in its neighborhood. Case two (brush): if
no high-multiplicity point exists, then the brush geometry with each tube as a backbone
reduces the transverse incidence of nearly co-directional tube families to a planar point–
line incidence bound, giving a linear lower bound. The two cases together output the
dimension lower bound (n + 2)/2, which is three when n = 4.
F.2 Location of third-order nature. The branching condition “some point is passed
through by at least
√
N tubes” is a single-point multiplicity, involving joint information
of the entire tube family, and is not a function of any pairwise intersection volumes. By
the definitional isolation in Section 5, it is invisible to the Cauchy–Schwarz model. The
transverse incidence input of case two also goes beyond pairwise intersection volumes:
the intersection structure of tubes with a transverse plane within a brush is a third-order
incidence.
F.3 Attribution boundary. The complete argument belongs to Wolff; this paper does
not provide any new proof or substitute proof of it. The calibration assertions of this
paper are only two: the value of the Cauchy–Schwarz-type second-order model has been
proved to be two (Theorem One); within the Wolff framework, the one-exponent gap
between the value two and the value three is supplied by third-order data and third-
order data are sufficient (the two-case structure of F.1). The universal upper bound for
second-order methods beyond the Wolff framework is open.
41


<!-- page 42 -->

Appendix G: Reproduction Pseudocode
G.1 Machine check one. Input: integer k. Step one: numerically compute
2
π
∫︂π
0
cos(θ/2) · sin((k + 1)θ) dθ
(any high-precision integrator). Step two: compute the closed form
2
π ·
k + 1
(k + 1)2 −1/4.
Step three: if the absolute difference is less than 10−12, pass; verify that the closed form
is positive for k = 0 to 39 one by one.
G.2 Machine check two. Input: grid number M = 2 × 107. Step one: take M points
uniformly for θ from 10−9 to π, and compute
f(θ) =
1
2 sin(θ/2) −1
θ.
Step two: verify that the grid difference is monotonically nondecreasing. Step three:
report the difference between max f and 1/2 −1/π.
Step four: repeat with θ range
changed to π/2, and report
√
2/2 −2/π.
G.3 Machine check three.
Input: size 128, separation s = 0.1.
Construct three
families by sampling: cap-clustered family—uniformly randomly sample inside the unit
hemisphere, keep those with angle to the pole less than 0.9, and use sequential greedy
(each candidate is dot-product checked against the already collected family, and is col-
lected only when the angular distance is ≥s) up to 128; naive lattice family—enumerate
integer quadruples (component bound 14), divide each by its own norm, make undirected
representatives (first nonzero component positive), deduplicate to 7 decimal places, sort
in increasing norm, and truncate to 128 by the same sequential greedy procedure; random
greedy family—hemisphere random candidates with the same sequential greedy proce-
dure. Computation: for each family, compute the sum of reciprocals of sines of pairwise
angles (block matrix dot product plus trigonometric summation), and report the mini-
mum angle to verify separation.
G.4 Machine check four (multi-scale measured certified value, restart entry). Input:
three scales δ ∈{0.15, 0.12, 0.10}, µ0 = 2.8, N = ⌊µ0/δ3⌋, neighbor threshold 5δ. Step
one: construct, by the sequential greedy procedure of G.3, a hemisphere uniformly scat-
tered family and a 0.9 cap-clustered family, both of size N. Step two: compute pairwise
angles blockwise, obtaining the effective band (θ ≥5δ) sine reciprocal sum Sfar and the
number of neighboring pairs Pnear. Step three: lower bound for I2 is 2πδ4 · Sfar; up-
per bound for I2 is 2πδ4 · Sfar + Pnear · (4/3)πδ3. Step four: A = (4/3)πµ0 (with µ0
corrected by the measured N to Nδ3). The certified output of the uniform family is
at least A2/(A + 2 · Iupper
2
); the certified output of the cap-clustered family is at most
A2/(A + 2 · Ilower
2
). Step five: for each scale report the certified output, the ratio of the
output to δ2, and the ratio of the output to δ3; for two adjacent scales, take the loga-
rithm of the ratio of outputs and divide by ln 2 to obtain the exponent reading, which
should tend to 2; the window ratio should be of the same order as (7/2)π3/µ. Expected
statistical equivalence: repeat each arm 5 times and take the median, with fluctuation
tolerance 5%.
42


<!-- page 43 -->

G.5 Machine check five. Input: five groups (δ, θ) satisfying δ ≤tan(θ/2)/2. Arm one
(numerical integration): two-dimensional grid 4001 × 4001 to compute
π
sin θ
∫︂∫︂
[−δ,δ]2(δ2 −max(u2, v2)) du dv.
Arm two (Monte Carlo): sample size 2×106 in the bounding box 1×(6δ)3, determine the
indicator function of the two tubes (two distance constraints plus two axial constraints),
volume = hit ratio times bounding box volume, repeat 5 times and take the median. Arm
three (closed form): 2πδ4/ sin θ. Pass criterion: the relative deviation between arm one
and arm three is less than 10−5; the relative deviation between arm two and arm three
is less than 5%. Scaling discrimination: for the same parameters, compare a reading of
the form c · δ3/ sin θ with the measurements; a systematic deviation of order 1/δ should
appear.
Offset arm (supporting Corollary B.4). Input: fixed δ and θ, offset t scanned from
0 to 2δ with equally spaced samples. Step one: construct T1 with axis e1 and center at
the origin; construct T2 with axis direction cos θ · e1 + sin θ · e2, with center offset by t
along the common perpendicular direction. Step two: for each t, perform high-density
grid integration or Monte Carlo volume estimation within a bounding box containing
both tubes. Step three: compare the resulting intersection volume with 2πδ4/ sin θ. Pass
criterion: at all sample points the intersection volume does not exceed 2πδ4/ sin θ, and as
t increases no increasing trend beyond the statistical tolerance appears. This verification
only checks the directionality of the general upper bound and does not replace the proof
of Corollary B.4.
43
