

<!-- page 1 -->

The Ladder of Truncation I: Application Landscape
and Open Boundaries—Cosmology, Origin of Life,
Cryptography, and the Honest List
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
October 7, 2026
Abstract
The ultimate test of truncation theory is its constraint on external systems. This
article projects the truncation coordinate system onto four physical and information
systems—inflation exit, black hole evaporation, the percolation phase transition of
the origin of life, and cryptographic collision resistance—each executed with the
same structure: all physical inputs come from verifiable literature, and the contri-
bution of this article is the transcription of spectral arithmetic and machine-check
confirmation. Four results. First, the arithmetic basis of inflation exit: when the
Hubble horizon is taken as the resolution scale, the number of resolvable modes
within the horizon is inversely proportional to the cube of the resolution; doubling
the resolution compresses the number of modes by a factor of eight. The spectral
arithmetic of modes exiting the horizon thus obtains an elementary formulation;
the freezing mechanism of continuum field theory is transcribed as a literature in-
put. Second, the Page time of a black hole: under continuous evaporation and a
fixed radiation coefficient model, the entropy-halving condition gives the ratio of
tPage to the total evaporation time as 1 −2−3/2, approximately 0.6464; the ratio is
independent of the radiation coefficient. This value is registered as a model output;
values from different approximations in the literature are scattered between 0.5 and
0.7. Third, the percolation phase diagram of the origin of life: the numerical phase
diagram of two-dimensional bond percolation exhibits, at the critical probability
one-half, a transition of the giant-cluster fraction from zero to positive; the subcrit-
ical, critical, and supercritical phases are clearly distinguishable. The exact values
of critical exponents are literature facts; the machine check of this article does not
enter exponent fitting. Fourth, the annihilation indicator of cryptography: the fi-
nite presentation of the multiplicative group of the prime 23 shows that when the
base element is a generator, the image of the power map is full and collision-free,
and the annihilation indicator is zero; when it is a non-generator, collisions exist.
The contraction of the image is the loss of distinguishable points on a finite set, and
the amount of loss is locked at once by the difference between the group order and
the order of the base element. On this basis, this article connects the four groups
of arithmetic back to the main line of truncation necessity: inflation gives an irre-
movable cutoff within the model, black holes give the failure boundary of the model
truncation, percolation gives the disappearance of structure below the resolution,
and cryptography gives the zero-loss and positive-loss criteria of finite truncation.
1


<!-- page 2 -->

The four systems thus become computable working points of this proposition. The
back-connection is a qualitative positioning, adds no new arithmetic, and its limits
are registered in the same chapter. Finally, this article registers three open nodes—
three-dimensional Navier–Stokes regularity, the quantum Yang–Mills mass gap, and
a complete family of knot invariants—and declares categorical independence: all
theorems and machine checks in this article do not depend on any of them.
Keywords: truncation; inflation; black hole evaporation; percolation; collision resis-
tance; open problems; honest list.
1
Introduction: Tasks and Discipline of Application
The applied value of a boundary theory does not lie in how many phenomena it explains,
but in whether it can say testable things about concrete systems with a minimum of new
input. The discipline of this article is: the physical input of each applied system is entirely
taken from verifiable literature; this article introduces no new physical parameters; the
contribution of this article is limited to two places—transcribing literature mechanisms
into the language of spectral arithmetic, and using machine checks to nail down the
transcribed arithmetic.
Four applications, one honest list, and one back-connection to the main line constitute
the whole piece: inflation (Chapter 3), black holes (Chapter 4), origin of life (Chapter
5), cryptography (Chapter 6), the list of open nodes and the declaration of categorical
independence (Chapter 7), and the back-connection to the main line (Chapter 8). The
first four chapters carry out transcription and machine checking one by one; Chapter 7
registers the boundaries that the framework cannot reach; Chapter 8 connects the four
applications back to the main line of truncation necessity and registers the limits of the
back-connection. The conclusion is in Chapter 9.
Three rules. First, each application item explicitly states three layers: the literature
layer (established facts), the model layer (computation under explicit assumptions), and
the registration layer (what this article does not claim). Second, all numerical values
are reproducible. Third, any inference beyond the support of the literature and explicit
model is marked on the spot and does not enter the conclusion.
2


<!-- page 3 -->

Three-layer architecture used throughout this article
Literature layer: established, citable facts
Model layer: explicit assumptions and computations
Registration layer: what is not claimed and known limits
Verifiable sources
Machine-check protocol
Reproducible outputs
Legend. Each application chapter is written in three layers: facts are recorded in the lit-
erature layer, computations happen in the model layer, and non-claims and failure bound-
aries are listed in the registration layer. Machine checks certify only the transcribed arith-
metic, not new physics.
2
Truncation Coordinate System: Minimal Defini-
tions and Usage Conventions
2.1
Functional Boundary of the Coordinate System
This article transcribes the mechanisms of several external systems into one and the same
language of spectral arithmetic. This language does not undertake the task of establishing
new physical laws; it only performs a coordinate function: given a system, first choose
a positive scalar that characterizes the current limit of distinguishability, and then write
the system’s distinguishable states, irreducible structures, information loss, and channel
handover as arithmetic propositions about this scalar. All propositions are registered
according to the three-layer discipline established in Section 1: the literature layer records
established facts, the model layer records computations under explicit assumptions, and
the registration layer records what this article does not claim.
Therefore, the definitions in this chapter are model conventions, not physical conclu-
sions derived from the literature. Their role is to make the transcriptions in Sections
3 to 6 verifiable item by item. If the connection of a definition to an external system
requires additional assumptions, those assumptions must be explicitly registered in the
corresponding chapter and must not be hidden in terminology.
2.2
Five Minimal Definitions
Definition 1: resolution scale R. For each application system, choose a positive scalar
R to characterize the characteristic scale of the current limit of distinguishability in
that system. R may be a physical length, a mass parameter, an effective connectivity
scale, or the cardinality of a finite set, but its specific identity must be registered in the
corresponding chapter. If R varies with the process, a parametrized form must be given,
3


<!-- page 4 -->

for example R(t) or R(p), together with the interval of variation and monotonicity. The
choice of R is a coordinate choice and is not automatically equal to the physical scale of
the system.
Boundary conditions: R must be positive and finite.
R may vary with external
parameters, but two definitions of R whose relation is unspecified must not be used
simultaneously in the same arithmetic proposition. The physical correspondence of R is
a model convention, not a literature fact.
Definition 2: number of distinguishable states and spectral arithmetic. Given a res-
olution scale R, denote by N(R) the number of states or modes distinguishable by the
system at that scale. This article handles only two classes of N(R): first, closed-form
arithmetic forms, for example N(R) = V/(6π2R3), where V is a registered volume pa-
rameter; second, finite enumeration forms, for example N is the cardinality of a finite
set. Spectral arithmetic means identity transformations, ratios, compression rates, image
sizes, and deficiency computations performed on N(R) or its variants. All reproducible
assertions in this article belong to these two classes.
Boundary conditions: N(R) is a counting object, not physical entropy itself. If a sec-
tion identifies N(R) with entropy or another thermodynamic quantity, that identification
must be registered as a model-layer assumption. The closed form of N(R) holds only
under the given model assumptions and does not carry physical predictions beyond those
assumptions.
Definition 3: rigid kernel. Given the space of distinguishable states XR at resolution
R and the distinguishability equivalence relation on it. If the nontrivial structure of XR
is maintained by several independent degrees of freedom, then the rigid kernel is the
minimum number of independent generators needed to maintain at least one nontrivial
connected class or nontrivial image. In percolation-type systems, a nontrivial connected
class appears as a giant connected component of the same order as the system scale; hence
a positive rigid kernel is equivalent to the emergence of a giant cluster. In finite-group
power-map systems, a nontrivial image appears as an image that fills the entire group;
hence a full rigid kernel is equivalent to the power map image being full.
Boundary conditions: the rigid kernel is a qualitative or semi-quantitative indicator
used to describe structural changes near a threshold; it does not replace critical exponents.
A positive rigid kernel is not equivalent to giving the exact value of the critical proba-
bility; the critical probability and critical exponents remain based on the corresponding
literature facts.
Definition 4: annihilation indicator. Let f be a map from a finite set A to a set B.
Denote the size of A by |A|, and the size of the image Im(f) by | Im(f)|. The annihilation
indicator is defined as
A(f) = |A| −| Im(f)|.
The kernel of the map is nontrivial, that is, there exist x̸ = y with f(x) = f(y), if and
only if | Im(f)| < |A|, if and only if A(f) > 0. For a finite group G and a base element
g, the power map fg(x) = gx has domain G and image the cyclic subgroup generated by
g, and the annihilation indicator is
|G| −|⟨g⟩|.
Boundary conditions: the annihilation indicator applies only to finite sets or finite
structures that can be completely enumerated.
It measures the counting loss caused
by distinguishable inputs being merged under a map; it does not measure computational
4


<!-- page 5 -->

complexity, and it does not by itself constitute a cryptographic security claim. For infinite
structures, one must first obtain a finite set by a registered truncation or finitization
procedure; otherwise the indicator is not applicable.
Definition 5: dual-network spectral gap, used only in the black hole evaporation
section.
Formalize an evaporation process as two weighted networks: the black hole
network and the radiation network. For a weighted graph, take the smallest nonzero
eigenvalue of its Laplacian matrix as the spectral gap; if the graph is disconnected,
handle it according to the convention registered in the corresponding chapter. The two
spectral gaps are denoted by λBH(t) and λrad(t). If there exists a time tcross such that
λBH(tcross) = λrad(tcross),
then this time is called the spectral-gap crossing point, and it is interpreted as the model
time at which the information channel changes hands.
Boundary conditions: the dual-network construction is a model reading, not an es-
tablished object in the semi-classical gravity framework. The rigorous formulation of the
spectral-gap crossing point requires input beyond the scope of this model and is registered
as open content. This definition must not be used in reverse as an independent physical
proof of the Page time.
2.3
Types of Transcription and Three-Layer Registration
The transcription in each application item must be labeled by type. This article uses
three grades:
Strict transcription: once the identification or assumption holds, the subsequent arith-
metic itself has no degrees of freedom. For example, given a finite group and a base
element, the size of the power-map image can be completely enumerated, and the anni-
hilation indicator is thereby determined.
Model convention: the identification itself is a transcription convention, not a conclu-
sion derived from a literature mechanism. For example, choosing the Hubble horizon as
the resolution scale, or formalizing the evaporation process as a dual network, are model
conventions.
Status statement: only indicate that a direction of correspondence exists between two
objects, without claiming isomorphism. For example, the correspondence between the
finite cyclic group demonstration and lattice cryptography is only a status statement; its
rigorous formulation requires additional reduction arguments.
The structure of the three-layer registration is as follows. The literature layer records
only established facts, such as standard evaporation laws, percolation critical probabili-
ties, and basic properties of finite groups. The model layer records computations under
explicit assumptions, such as continuous evaporation, no recoil, entropy proportional to
mass squared, and lattice percolation sampling protocols. The registration layer records
what this article does not claim, such as not claiming that the dual network is a physical
entity, not claiming that the finite group demonstration constitutes an actual crypto-
graphic system, and not claiming that critical exponents are obtained by the machine
checks of this article.
5


<!-- page 6 -->

2.4
Usage Conventions
First, the five definitions in this chapter perform only a transcription function. This article
does not claim that they are established physical objects in any application system, nor
that they exhaust the entire structure of that system.
Second, wherever a definition connects with a literature mechanism, the transcription
type is explicitly labeled in each section according to the literature layer, model layer,
and registration layer. The correspondence table is provided in Appendix C, but the
meanings of terms are governed by the definitions in this chapter.
Third, all numerical assertions must be reproducible. Closed-form arithmetic and
finite enumeration should be reproduced digit by digit; random sampling should report
mean and standard deviation, and statistical equivalence should be the standard for
rechecking. A single random reading must not be treated as an exact value, and critical
exponents must not be extracted without registered scaling analysis.
Fourth, the arithmetic of the applications is mutually independent. If the transcription
of one application is re-conventioned, it does not affect the arithmetic validity of the
other applications. The unified statement in the conclusion is a union property of the
transcriptions of the applications, not a premise of any single application.
Fifth, once a term is defined in this chapter, subsequent chapters must not assign it
an ambiguous meaning. If a section needs a new auxiliary quantity, its definition, range,
and dependency assumptions must be explicitly registered in that section.
2.5
Coordinate Correspondences of Subsequent Applications
Section 3, inflation exit, uses Definitions 1 and 2. R is taken as the Hubble horizon
radius, and N(R) = V/(6π2R3) denotes the number of modes with wavenumber below
the current limit of distinguishability within a given volume V . The spectral arithmetic
treated in that section is the closed-form relation that the number of modes is compressed
by a factor of eight when the resolution scale is doubled, together with the descriptive
transcription of modes exiting the horizon.
Section 4, black hole evaporation, uses Definitions 1, 2, and 5. R is the mass scale
parametrized by evaporation time. The spectral arithmetic treats the mass evolution and
the ratio given by the entropy-halving condition. The dual-network spectral-gap crossing
point enters that section as a model reading, and its rigorous formulation is registered as
open content.
Section 5, percolation in the origin of life, uses Definitions 1, 2, and 3. R is the effec-
tive distinguishable connectivity scale jointly formed by the lattice size and occupation
probability. The spectral arithmetic treats the change of the giant-cluster fraction with
occupation probability; a positive rigid kernel corresponds to the emergence of a giant
cluster. The critical probability and critical exponents are based on literature facts, and
the machine checks of this article do not enter exponent fitting.
Section 6, cryptography, uses Definitions 1, 2, and 4.
R is the order of a finite
group. The spectral arithmetic treats the size of the power-map image, the existence
of collisions, and the annihilation indicator. In the generator case the image is full and
the annihilation indicator is zero; in the non-generator case the image contracts and the
annihilation indicator is positive. This demonstration is a strict instance on a finite set,
and for lattice cryptography it is only a status statement.
6


<!-- page 7 -->

Section 7 registers open nodes and the types of boundaries that the current framework
cannot reach. Section 8 connects the four applications back to the main line: truncation
necessity has one billable working point in each of the four systems, and the standard
of back-connection, the section-by-section readings, and the limits are registered in that
chapter. Section 9 concludes with the unified statement under the definitions of this
chapter: each application respectively has the structure of loss of a distinguishable set,
ratio locking, or image contraction, and the unified proposition is that “the loss of a
distinguishable set is measurable.” This unity does not in reverse constitute a premise of
any application arithmetic.
2.6
Reproducibility Protocol and Algorithm Descriptions
The protocol descriptions in this section are used to make subsequent numerical assertions
independently verifiable. All protocols use only elementary arithmetic, finite enumera-
tion, or standard random sampling, and do not depend on external data sources.
Algorithm 1, resolution compression verification. Input: positive volume V , positive
scale sequence Ri. Compute Ni = V/(6π2R3
i ). Output Ni and adjacent ratios Ni+1/Ni.
Verification condition: when Ri+1 = 2Ri, Ni+1/Ni = 1/8. Boundary: this algorithm only
verifies closed-form arithmetic and does not explain the physical origin of V .
Algorithm 2, ratio locking verification. Input: evaporation law dM/dt = −K/M2,
entropy relation S = CM 2, initial mass M0. Integrating M 2dM = −Kdt gives M 3(t) =
M 3
0 −3Kt. Setting M(tevap) = 0 gives tevap = M 3
0/(3K). The entropy-halving condition
S(t) = S0/2 is equivalent to M(t)2 = M 2
0/2. Substituting and solving gives
t/tevap = 1 −2−3/2.
Output this ratio. Verification condition: K and M0 cancel in the ratio. Boundary: this
result depends on the three assumptions of continuous evaporation, no recoil, and entropy
strictly proportional to mass squared.
Algorithm 3, percolation phase-diagram verification. Input: two-dimensional square
lattice side length L, occupation probability sequence p, number of realizations m. For
each realization, independently retain each bond, and use union-find or breadth-first
search to find the largest connected component size. Output the mean and standard
deviation of the largest-component fraction for each p. Verification condition: near the
phase transition the mean changes significantly, and the standard deviation increases near
the critical point. Boundary: critical exponents are not extracted at finite scale; their
true values are based on literature records.
Algorithm 4, annihilation indicator verification. Input: prime p, multiplicative group
G = (Z/pZ)∗. Traverse base elements g = 2, 3, . . . , p −1. For each g, compute the image
set {gx mod p : x = 1, . . . , p −1}, and record the image size | Im(fg)| and annihilation
indicator |G|−| Im(fg)|. Output the number of generators and the classification by image
size. Verification condition: the number of generators equals the Euler function φ(p −1).
Boundary: this algorithm only verifies counting facts of power maps on finite groups and
does not constitute a cryptographic security proof.
7


<!-- page 8 -->

2.7
Open Content and Independence Boundary
The following content is registered as open: the rigorous formulation of the dual-network
spectral gap; the rigorous formulation of the correspondence between the finite cyclic
group demonstration and lattice cryptography; finite-scale extraction of percolation criti-
cal exponents; and the rigorous formulation of the Page reading beyond the semi-classical
setting. These open contents persist in registered form and do not constitute a reverse
dependence on the validity of the arithmetic of the applications in this article.
The independence boundary is as follows. Each arithmetic assertion in Sections 3 to 6
invokes only the definitions in this chapter, the corresponding literature facts, and explicit
model assumptions. The open nodes in Section 7 float outside the framework boundary,
and no proposition inside the framework takes their resolution as a premise. The exact
values of percolation critical exponents in Section 5 do not enter machine-check fitting;
the lattice correspondence in Section 6 does not claim isomorphism; the dual-network
spectral-gap crossing point in Section 4 is only a model reading. The above boundaries
remain in force, and the incompleteness of the list remains open.
3
Inflation Exit: Spectral Arithmetic of Resolution
Truncation
3.1
Literature Layer: Horizon Crossing and Freezing
In the continuum description of the inflationary phase, a perturbation mode with co-
moving wavenumber k stops oscillating when its physical wavelength exceeds the Hubble
radius, and its amplitude enters a frozen state; after horizon re-entry, the mode resumes
evolution. Let the scale factor be a(t), the Hubble parameter be H(t), and the rela-
tion between physical wavelength and comoving wavenumber be λphys = 2πa(t)/k, while
the Hubble radius is the reciprocal of H(t). The horizon-crossing condition is that the
physical wavelength equals the Hubble radius, equivalently written as
k = a(t)H(t).
The literature layer registers only this standard mechanism and introduces no new in-
flationary dynamics. The property that the frozen amplitude is preserved belongs to
standard results of continuum field theory; this article’s treatment of the mechanism is
limited to transcribing it into mode counting at the resolution scale and arithmetic of
exit times.
3.2
Model Layer: Conditionalization of Exit-Time Intervals
Let the comoving wavenumber k be fixed; the exit time t(k) is implicitly determined by
k = a(t)H(t). Taking the natural logarithm of the equation:
ln k = ln a(t) + ln H(t).
8


<!-- page 9 -->

Differentiating totally with respect to ln k, and noting that k is a fixed comoving wavenum-
ber, the left-hand derivative is zero, giving
0 = d ln a
dt
+ d ln H
dt
.
Introduce the slow-roll parameter
ε = −d ln H
d ln a = −d ln H/dt
H
.
Then
d ln H
dt
= −εH,
so that
d ln a
dt
+ d ln H
dt
= H −εH = H(1 −ε).
Therefore
dt
d ln k =
1
H(1 −ε).
For two modes whose comoving wavenumbers differ by ∆ln k, the interval between their
exit times is
∆t =
∆ln k
H(1 −ε).
If the two modes differ by one e-fold in wavenumber, that is, ∆ln k = 1, then
∆t =
1
H(1 −ε).
Within the accuracy that slow roll holds and ε is sufficiently small, this interval is ap-
proximately the reciprocal of the Hubble time H. This article takes (1−ε) approximately
as 1, but does not treat it as an exact identity. If the slow-roll factor is retained, the
exit-time interval is the Hubble time multiplied by the reciprocal of (1 −ε).
For adjacent comoving modes in a fixed box, let the comoving box scale be L. Then
∆k = 2π
L .
At the exit time k = aH = 1/R, where R is the comoving Hubble scale, defined as
R = (aH)−1.
Thus
∆ln k = ∆k
k
= 2π
L R.
Substituting into the exit-time interval formula gives
∆t = 2πR/L
H(1 −ε).
This interval is generally much smaller than the Hubble time unless R and L are of the
same order. Therefore, the universal statement that “the exit-time interval of adjacent
comoving modes is the Hubble time” holds only when the wavenumbers differ by one
e-fold; for adjacent comoving modes in a fixed box, the interval is suppressed by the ratio
of R to L.
9


<!-- page 10 -->

3.3
Model Layer: Number of Distinguishable Modes and Cutoff
Convention
Take a comoving volume V in three-dimensional space. The distinguishable comoving
wavenumbers satisfy
k < kmax = 1/R,
where R = (aH)−1. The mode density in k-space is V/(2π)3, and the volume of the
sphere is (4/3)πk3
max, so the number of distinguishable modes is
N(R) =
V
(2π)3 × 4
3π
(︃1
R
)︃3
=
V
6π2R3.
This expression counts frozen modes with wavenumber k < aH. If one instead uses the
reciprocal of the physical Hubble radius H and writes Rphys, then the comoving cutoff is
kmax = a/Rphys, and the form of N is unchanged, but the physical identity of R must be
converted according to the scale factor. This section adopts the comoving Hubble scale
R = (aH)−1 as the resolution scale; this is a model convention, not a physical conclusion
derived from the literature.
From N(R) = V/(6π2R3), it is evident that the number of modes is inversely propor-
tional to the cube of the resolution scale. When R is doubled,
N(2R)
N(R) = 1/(2R)3
1/R3
= 1
8.
That is, each doubling of the resolution scale compresses the number of distinguishable
modes by a factor of eight. This relation is closed-form arithmetic and does not depend
on a numerical environment.
3.4
Spectral Arithmetic Formulation: Number of Frozen Modes
per Hubble Time
Near the exit time, the number of modes as a function of wavenumber is
N(k) = V k3
6π2 .
Differentiating with respect to ln k gives the number of modes per e-fold interval of
wavenumber:
dN
d ln k = V k3
2π2 .
The exit time satisfies d ln k/dt = H(1 −ε). Therefore the freezing rate of modes with
time is
dN
dt = dN
d ln k × d ln k
dt
= V k3
2π2 × H(1 −ε).
The number of modes frozen per Hubble time H−1 is
dN
dt × H−1 = V k3
2π2 × (1 −ε).
10


<!-- page 11 -->

The number of modes in one e-fold interval of wavenumber is
dN
d ln k × 1 = V k3
2π2 .
The two are equal when (1 −ε) is taken as 1. If the slow-roll factor is retained, the
number of modes frozen per Hubble time equals (1 −ε) times the number of modes in
one e-fold interval of wavenumber.
Within slow-roll accuracy, this article adopts the
equality formulation:
The number of modes frozen per Hubble time equals the number of modes in one
e-fold interval of wavenumber.
This formulation is a model-layer transcription, not a new physical prediction. It
rewrites the continuum freezing mechanism as mode counting at the resolution scale.
3.5
Machine-Check Verification: Mode Compression
Take unit comoving volume V = 1, and resolution scale R equal to 1, 2, 4, 8.
From
N(R) = 1/(6π2R3):
For R = 1, N = 1/(6π2) ≈0.0168869, four decimal places 0.0169;
For R = 2, N = 1/(48π2) ≈0.00211086, four decimal places 0.0021;
For R = 4, N = 1/(384π2) ≈0.000263857, four decimal places 0.0003;
For R = 8, N = 1/(3072π2) ≈0.00003298, four decimal places 0.0000.
Here 0.0000 is the four-decimal display result; the exact value is approximately 3.30×
10−5, not zero. Each doubling of R compresses N by a factor of eight. This verification
is closed-form arithmetic and can be recomputed digit by digit by hand.
3.6
Registration Layer: What Is Not Claimed
This section does not claim any new result of inflationary dynamics. The identification of
the Hubble horizon as the resolution scale R is a transcription convention, not a conclusion
derived from a literature mechanism. N(R) is a model-layer counting object, not physical
entropy, particle number, or the observable power spectrum itself. The spectral arithmetic
formulation of the freezing mechanism only rewrites the known continuum mechanism and
does not produce predictions beyond the support of the literature and the explicit model.
The slow-roll factor (1 −ε) is taken as 1 within the accuracy of this article; if higher
accuracy is needed, one must return to the formulas of this section and explicitly retain
the factor. The choices of the three-dimensional box, continuous k-space, and comoving
volume V are all model conventions; boundary conditions may change order-unity factors,
but they do not change the power law that the number of modes is inversely proportional
to the cube of R.
3.7
Reproducibility Algorithm Descriptions
Algorithm 1: resolution compression verification.
Input: positive comoving volume V , positive resolution scale sequence Ri.
Compute: for each i, compute Ni = V/(6π2R3
i ).
Output: Ni and adjacent ratios Ni+1/Ni.
11


<!-- page 12 -->

Verification condition: when Ri+1 = 2Ri, Ni+1/Ni = 1/8.
Boundary: this algorithm only verifies closed-form arithmetic and does not explain
the physical origin of V .
Algorithm 2: exit-time interval verification.
Input: Hubble parameter H, slow-roll parameter ε, comoving wavenumber k, wavenum-
ber difference ∆k.
Compute: ∆ln k = ∆k/k; ∆t = ∆ln k/[H(1 −ε)].
Verification condition one: when ∆ln k = 1, ∆t = 1/[H(1 −ε)].
Verification condition two: fixed box scale L, exit time k = 1/R, then ∆t = (2πR/L)/[H(1−
ε)].
Boundary: this algorithm only treats the logarithmic derivative of the horizon-crossing
condition and does not enter a specific inflationary potential model.
Algorithm 3: spectral arithmetic formulation verification.
Input: comoving volume V , exit-time wavenumber k.
Compute:
dN/d ln k = V k3/(2π2); number of modes frozen per Hubble time =
dN/d ln k × (1 −ε).
Verification condition: when ε is taken as 0, the number of modes frozen per Hubble
time equals the number of modes in one e-fold interval.
Boundary: this algorithm is a model-layer verification and does not constitute an
independent proof of the literature freezing mechanism.
3.8
Applicable Boundaries and Risks
First, the slow-roll parameter ε is not assigned a specific numerical value in the machine
checks of this section. The formulas remain formally valid when ε does not satisfy the
slow-roll condition, but the factor (1 −ε) cannot be neglected and the approximate
formulation fails.
Second, the specific identity of R depends on the conversion between comoving and
physical scales. If R is taken as the reciprocal of the physical Hubble radius H, then the
comoving cutoff is kmax = a/R, and R in the mode-number formula must be replaced
accordingly. This section uniformly adopts the comoving Hubble scale R = (aH)−1.
Third, the derivation of N(R) assumes continuous k-space, a three-dimensional box,
and spherical cutoff. Real boundary conditions may introduce order-unity factors, but
they do not change the inverse-cube relation between N and R.
Fourth, the horizon-crossing condition k = aH is an approximate condition in stan-
dard cosmology, and its exact form depends on perturbation equations and background
evolution. This article uses this condition only at the level of standard literature mecha-
nisms and does not claim conclusions beyond that level.
Fifth, the statement that the number of modes frozen per Hubble time equals the
number of modes in one e-fold interval holds in the sense that the slow-roll factor is
taken as 1; if the slow-roll factor is retained, the former is (1 −ε) times the latter. This
difference belongs to model-accuracy registration and does not change the closed-form
arithmetic of mode compression.
12


<!-- page 13 -->

4
Page Time of Black Hole Evaporation: Ratio and
Spectral Reading under the Continuous Evapora-
tion Model
4.1
Literature Layer: Evaporation Law and Information Recov-
ery Criterion
Hawking radiation gives the basic picture of black hole evaporation: a black hole releases
radiation by losing mass, and in the Schwarzschild case the mass-loss rate is inversely
proportional to the square of the mass. This article adopts the standard evaporation law
dM
dt = −K
M 2
as a literature-layer input.
Here M is the black hole mass, and K is the radiation
coefficient, absorbing all content of universal constants, the radiation spectrum, and the
greybody approximation.
The model layer of this section further assumes that K is
constant during evaporation; if K varies with mass or radiation spectrum, the integral
form must be changed accordingly.
The information recovery criterion adopts the standard formulation of the Page time:
the time when the radiation entropy catches up with the black hole entropy marks the
beginning of information recovery. Under the model convention of total entropy con-
servation, this article equivalently writes the criterion as the black hole entropy-halving
condition. This equivalence is a model convention, not an unconditional identity; if total
entropy is not conserved, the radiation entropy catching up with the black hole entropy
and the black hole entropy halving must be registered separately.
4.2
Model Layer:
Continuous Evaporation and the Entropy-
Halving Ratio
The resolution scale R of this section is taken as the mass scale parametrized by evapora-
tion time, that is, R(t) = M(t). This choice is the registration of Definition 1 of Section 2
in the black hole application. The spectral arithmetic object of this section is the ratio of
mass squared to entropy, which belongs to the variants allowed by Definition 2 of Section
2. The entire derivation depends on three explicit assumptions:
First, continuous evaporation: the mass evolution is treated as a smooth process,
ignoring the discrete quantum steps of evaporation.
Second, no recoil: ignoring corrections to the evaporation law from radiation recoil
and infalling matter.
Third, entropy strictly proportional to mass squared: S = CSM 2, where CS is a
coefficient related to universal constants, ignoring higher-order correction terms.
The derivation proceeds step by step as follows.
Step one, evaporation law. From the literature-layer input,
dM
dt = −K
M 2.
13


<!-- page 14 -->

Step two, integration. Move the mass term to the left-hand side:
M 2 dM = −K dt.
Integrating both sides:
∫︂
M 2 dM = −
∫︂
K dt.
The left-hand side is M 3/3, and the right-hand side is −Kt plus a constant of integration.
Taking the initial condition M = M0 at t = 0, we have
M 3
3
= −Kt + M 3
0
3 .
Rearranging gives
M 3(t) = M 3
0 −3Kt.
Step three, total evaporation time. Setting M(tevap) = 0, we obtain
0 = M 3
0 −3Ktevap,
so
tevap = M 3
0
3K .
Step four, normalized mass evolution. From the result of step two,
M(t) = M0
(︃
1 −
t
tevap
)︃1/3
.
This holds for 0 ≤t ≤tevap, and the mass is positive.
Step five, literature input for entropy. The Bekenstein–Hawking entropy is propor-
tional to mass squared:
S(t) = CSM(t)2.
The initial entropy is
S0 = CSM 2
0.
Step six, entropy-halving condition. The Page time is given by the black hole entropy
halving:
S(tPage) = S0
2 .
Substituting the entropy expression:
CSM(tPage)2 = CS
M 2
0
2 .
Since CS is nonzero, canceling both sides gives
M(tPage)2 = M 2
0
2 .
Taking the positive root:
M(tPage) = M0
√
2.
14


<!-- page 15 -->

Step seven, solving for the time ratio. Substituting the mass evolution of step four
into step six:
M 2
0
(︃
1 −tPage
tevap
)︃2/3
= M 2
0
2 .
Canceling M 2
0 on both sides:
(︃
1 −tPage
tevap
)︃2/3
= 1
2.
Raising both sides to the power 3/2:
1 −tPage
tevap
=
(︃1
2
)︃3/2
= 2−3/2.
Therefore
tPage
tevap
= 1 −2−3/2.
Numerically,
23/2 = 2
√
2 ≈2.828427124,
2−3/2 ≈0.353553391,
tPage
tevap
≈0.646446609.
Step eight, cancellation of coefficients.
K appears only in the combination 3Kt,
M0 appears both in tevap and in the mass evolution, and CS cancels in the entropy-
halving condition. Therefore the ratio tPage/tevap does not depend on K, M0, or CS. This
independence is a model output, not a physical theorem; it depends on the three explicit
assumptions above.
Under the explicit assumptions, the above derivation is strict algebra. If any assump-
tion is relaxed, the ratio changes. Different approximations in the literature that include
radiation-spectrum details, recoil corrections, and higher-order entropy corrections give
values scattered between 0.5 and 0.7. The value 0.646446609 in this article is registered
as a closed-form model output under the three assumptions and is not claimed to be the
exact physical value.
4.3
Spectral Reading: Dual-Network Spectral-Gap Crossing
According to Definition 5 of Section 2, formalize the evaporation process as two weighted
networks: the black hole network and the radiation network. The black hole network
carries spectral gap λBH(t), and the radiation network carries spectral gap λrad(t). If
there exists a time tcross such that
λBH(tcross) = λrad(tcross),
then this time is called the spectral-gap crossing point, and it is interpreted as the model
time at which the information channel changes hands.
The spectral reading of this section registers this crossing point as a model transcrip-
tion of the Page time. The logical direction is: first there is the continuous evaporation
and entropy-halving ratio of 4.2, and then there is the dual-network spectral-gap crossing
15


<!-- page 16 -->

as the channel-handover language of the same process. The two are not in a relation
of mutual proof; 4.2 gives the closed-form arithmetic of the time ratio, and 4.3 gives a
spectral-coordinate description of the information-channel handover. The dual-network
construction is a model reading, not an established object in the semi-classical gravity
framework, and its rigorous formulation is registered as open content.
4.4
Registration Layer: What Is Not Claimed and Applicable
Boundaries
This section does not claim any new physical result of black hole evaporation. The mass-
loss rate, Bekenstein–Hawking entropy, and Page criterion are all taken as literature-layer
inputs; continuous evaporation, no recoil, entropy strictly proportional to mass squared,
K constant, and entropy-halving equivalence under total entropy conservation are all
registered as model-layer assumptions.
The choice of resolution scale R(t) = M(t) is a transcription convention, not a physical
conclusion derived from the literature. tPage/tevap = 1 −2−3/2 is a model output, not an
exact prediction for real black hole evaporation. The dual-network spectral-gap crossing
point, as the spectral language of the Page time, requires input beyond the scope of this
article’s model for its rigorous formulation.
Applicable boundaries include:
First, if K depends on M, then the integral form of dM/dt = −K(M)/M 2 changes,
and steps three and four no longer hold.
Second, if evaporation is a discrete process, the continuous-integration approximation
fails, especially near the end of evaporation.
Third, if entropy contains higher-order correction terms, S = CSM 2 no longer holds
strictly, and the mass condition corresponding to the entropy-halving condition changes.
Fourth, if total entropy is not conserved, the radiation entropy catching up with the
black hole entropy is not equivalent to the black hole entropy halving, and the model
formulation of the Page criterion must be registered separately.
Fifth, the dual-network spectral-gap crossing point is defined only within the model
convention; it does not in reverse constitute an independent verification of the 4.2 ratio.
4.5
Reproducible Algorithm Description
Algorithm: continuous evaporation ratio verification.
Input: initial mass M0, radiation coefficient K, entropy coefficient CS, and the regis-
tration status of the three explicit assumptions.
Step one, compute total evaporation time tevap = M 3
0/(3K).
Step two, write the mass evolution M(t) = M0(1 −t/tevap)1/3.
Step three, write the entropy S(t) = CSM(t)2.
Step four, set S(tPage) = S0/2, obtaining M(tPage) = M0/
√
2.
Step five, substitute into the mass evolution and solve tPage/tevap = 1 −2−3/2.
Step six, output the numerical value 0.646446609.
Verification conditions: K, M0, and CS cancel in the final ratio; tPage/tevap lies between
0 and 1; the mass is positive for 0 ≤t ≤tevap.
16


<!-- page 17 -->

Boundary: this algorithm only verifies the closed-form algebra under the three as-
sumptions of continuous evaporation, no recoil, and entropy strictly proportional to mass
squared; it does not enter radiation-spectrum details, recoil corrections, or discrete evap-
oration simulations.
4.6
Risks, Counterexamples, and Open Content
The parts that definitely hold: under the three explicit assumptions, deriving tPage/tevap =
1 −2−3/2 from dM/dt = −K/M 2 and S = CSM 2 is strict algebra; the cancellation of K,
M0, and CS is certain.
The parts awaiting verification: the correspondence between the dual-network spectral-
gap crossing point and the Page time is a model transcription, and its rigorous formulation
has not been completed within the framework of this article. The source of the scattered
values between 0.5 and 0.7 in the literature needs to be checked item by item for the
specific approximations; this article does not treat that range as an exact error bar.
Potential defects: the continuous-evaporation assumption is weakest near the end of
evaporation; the no-recoil assumption ignores the feedback of radiation on the background
geometry; entropy strictly proportional to mass squared ignores logarithmic corrections
and higher-order terms; if the total-entropy-conservation convention is relaxed, the Page
criterion and the entropy-halving condition are no longer equivalent. Any of the above
defects will change the ratio, but will not change the core conclusion of this section: within
the explicit model, the ratio of the Page time to the total evaporation time is jointly locked
by the exponent of the mass evolution and the mass-squared dependence of entropy, and
is independent of the radiation coefficient, initial mass, and entropy coefficient.
5
Percolation Phase Diagram of the Origin of Life:
Rigid Kernel and Critical Fluctuations
5.1
Literature Layer: Percolation Transition and Random Cat-
alytic Networks
Percolation theory gives the standard phase-transition picture of randomly connected
systems. In two-dimensional square-lattice bond percolation, each bond is independently
retained with probability p, and the critical probability is
pc = 1
2.
This critical probability is a rigorous theorem.
In the thermodynamic limit, when p
is less than pc, the fraction of the largest connected component tends to zero; when p
is greater than pc, the system has a unique giant connected component, and the order
parameter, the giant-cluster fraction, is positive; when p equals pc, the order parameter is
zero, but the correlation length diverges. The critical exponent of the order parameter in
17


<!-- page 18 -->

two dimensions is five thirty-sixths, a literature fact. This article does not enter critical-
exponent fitting; the true exponent values are based on literature records.
On the origin-of-life side, there is an independent literature tradition of random cat-
alytic reaction network models. In such models, when the density of catalytic connec-
tions crosses a threshold, an autocatalytic set emerges in a phase-transition manner.
This threshold behavior shares the phase-transition language of the percolation order
parameter. This article does not enter the chemical details of such models and does not
claim that there is a strict isomorphism between random catalytic networks and two-
dimensional bond percolation; it only confirms that the percolation phase diagram, as
the standard mathematical form of this literature tradition, is completely reproduced
within the machine-check scope of this article.
5.2
Model Layer: Resolution Scale, Distinguishable Connectiv-
ity Structure, and Rigid Kernel
According to Definition 1 of Section 2, the resolution scale R of this section is registered
as the joint parameter R(L, p) of the lattice size L and the occupation probability p.
This section does not give a closed-form function for R(L, p), nor does it use it as a
premise of subsequent arithmetic; R only performs a coordinate function, indicating that
the currently distinguishable connectivity scale is jointly determined by L and p.
Given L and p, for each realization compute the number of vertices of the largest
connected component Mmax(L, p). The giant-cluster fraction is defined as
PL(p) = Mmax(L, p)
L2
.
This quantity is the distinguishable-connectivity-structure reading of this section and
belongs to the finite enumeration and ratio computations allowed by Definition 2 of
Section 2.
According to Definition 3 of Section 2, the rigid kernel represents the minimum number
of independent generators needed for the system to maintain an irreducible structure at
resolution R. In percolation-type systems, a connected class of the same order as the
system scale appears as a giant connected component. Therefore:
Subcritical phase: when p is less than pc, the ratio of the largest connected component
size to the system scale tends to zero in the thermodynamic limit, there is no connected
class of the same order as the system scale, and the rigid kernel is zero.
Critical phase: when p is near pc, the system is in the transition region from no giant
cluster to a giant cluster. On a finite lattice, the largest-component fraction is nonzero,
but its distribution is broad and fluctuations are large. The rigid kernel is in a transition
state from zero to positive.
Supercritical phase: when p is greater than pc, a giant connected component emerges,
its fraction is positive, and the rigid kernel is positive.
The above correspondence is a combinatorial-language transcription, not a derivation
of chemical mechanism. The chemical implementation details of the origin of life are
outside the scope of this section.
18


<!-- page 19 -->

5.3
Machine-Check Protocol and Phase-Diagram Readings
This section uses parametric simulation and does not depend on external data sources.
The parameters are set as follows: the side length of the two-dimensional square lattice L
is taken as 80; the occupation probabilities p are taken as 0.30, 0.40, 0.50, 0.55, 0.60, 0.70;
each p is independently executed 20 times. In each realization, each bond is independently
retained with probability p, and union-find or breadth-first search is used to find the
number of vertices of the largest connected component, which is then divided by L2 to
obtain the giant-cluster fraction of that realization.
Under the given protocol, representative readings are as follows. The mean and stan-
dard deviation are both given by 20 realizations:
p = 0.30: mean approximately 0.0075, standard deviation approximately 0.0014.
p = 0.40: mean approximately 0.0250, standard deviation approximately 0.0086.
p = 0.50: mean approximately 0.43, standard deviation approximately 0.15; different
random seeds can give a mean of approximately 0.44 within statistical equivalence.
p = 0.55: mean approximately 0.8497, standard deviation approximately 0.0256.
p = 0.60: mean approximately 0.9392, standard deviation approximately 0.0099.
p = 0.70: mean approximately 0.9853, standard deviation approximately 0.0017.
The readings show the following structure. At p = 0.30 and 0.40, the giant-cluster
fraction is small and the standard deviation is small, belonging to the subcritical re-
gion. At p = 0.50, the mean rises significantly, while the standard deviation reaches its
maximum, indicating that fluctuations near the critical point are significantly enhanced.
At p = 0.55, 0.60, 0.70, the giant-cluster fraction is high and the standard deviation
decreases, belonging to the supercritical region. This structure is consistent with the
standard picture of enhanced fluctuations near the critical point and finite-size effects.
This section does not enter critical-exponent fitting. At the finite scale of an eighty-
site lattice, exponent extraction requires scaling analysis and finite-size corrections, which
exceed the machine-check scope of this section. The true critical exponents are based on
the literature.
5.4
Three-Layer Readings: Rigid Kernel and Phase-Diagram
Transition
This section registers according to the three-layer discipline.
Literature layer: the critical probability of two-dimensional square-lattice bond perco-
lation is one-half; the order parameter changes from zero to positive at the critical point;
the critical exponent of the order parameter is a literature fact; there is a literature tra-
dition of threshold-type autocatalytic emergence in random catalytic reaction network
models.
Model layer: the resolution scale R is defined jointly by L and p; the giant-cluster
fraction PL(p) is used as the distinguishable-connectivity-structure reading; a positive
rigid kernel corresponds to the emergence of a giant cluster; the mean and standard
deviation of 20 independent realizations are reported as phase-diagram readings.
Registration layer: this section does not claim that the chemical mechanism of the
origin of life has been explained by the percolation phase diagram; does not claim that
random catalytic networks and two-dimensional bond percolation are strictly isomorphic;
does not claim that finite-lattice readings can replace critical-exponent fitting; and does
not claim that a single random reading has the status of an exact value.
19


<!-- page 20 -->

The spectral-coordinate formulation of the phase-diagram transition is as follows: the
subcritical phase has no giant cluster and no positive rigid kernel; the critical phase is a
transition, and the rigid kernel is in an intermediate state; the supercritical phase has an
emergent giant cluster, and the rigid kernel is positive. This formulation is a consistency
confirmation in combinatorial language, not a derivation of the chemical pathway of the
origin of life.
5.5
Registration Layer and Applicable Boundaries
What this section does not claim includes:
First, it does not claim that the chemical implementation details of the origin of life
can be derived from the percolation machine checks of this section.
Second, it does not claim that random catalytic reaction networks and two-dimensional
bond percolation are the same model.
Third, it does not claim that the machine check at finite scale L = 80 can accurately
give the critical probability or critical exponents.
Fourth, it does not claim that a single reading at p = 0.50 is deterministic.
Fifth, it does not claim that a positive rigid kernel is equivalent to life having appeared.
Applicable boundaries include:
First, finite-size effects near the critical point are significant. At L = 80, the giant-
cluster fraction distribution for p near 0.50 is broad, and the mean depends on the random
seed.
Second, the definition of the largest connected-component fraction depends on the
counting method for connected components.
This section uses bond percolation and
vertex counting; if site percolation or edge counting is used, the readings change.
Third, boundary conditions affect finite-size corrections.
Periodic boundaries and
open boundaries give different tails.
Fourth, critical exponents do not enter the machine checks of this section. If expo-
nents are needed, finite-size scaling analysis must be performed, and the fitting interval,
correction terms, and error estimates must be registered.
Fifth, the correspondence between random catalytic networks and the percolation
phase diagram is a model analogy in the literature tradition, not a strict mathematical
equivalence.
5.6
Reproducibility Algorithm Description
Algorithm: two-dimensional bond percolation phase-diagram verification.
Input: square lattice side length L, occupation probability sequence pi, number of
realizations m.
Step one: for each pi, repeat steps two to five a total of m times.
Step two: initialize an L × L square lattice, and independently retain each bond with
probability pi.
Step three: use union-find or breadth-first search to enumerate all connected compo-
nents.
Step four: record the number of vertices of the largest connected component Mmax.
Step five: compute the giant-cluster fraction of this realization P = Mmax/L2.
Step six: for each pi, compute the mean and standard deviation of the m realizations.
20


<!-- page 21 -->

Step seven: output pi, mean, and standard deviation.
Verification conditions: in the subcritical region the mean is small and the standard
deviation is small; near the critical point the standard deviation increases significantly;
in the supercritical region the mean is high and the standard deviation decreases.
Boundary: this algorithm only verifies phase-diagram readings under the given L, p
sequence, and m realizations; it does not extract critical exponents, does not perform
finite-size scaling analysis, and does not replace the rigorous literature conclusions on
critical probability and critical exponents.
5.7
Risks and Open Content
The parts that definitely hold: the critical probability of two-dimensional square-lattice
bond percolation being one-half is a literature theorem; under the given protocol, the
qualitative distinction of the three phases—subcritical, critical, and supercritical—can
be reproduced; enhanced fluctuations near the critical point are the expected behavior of
finite-scale percolation.
The parts awaiting verification: the correspondence between random catalytic reaction
networks and the percolation phase diagram requires item-by-item checking of threshold
definitions, connection rules, and order-parameter choices; finite-scale exponent extrac-
tion requires independent scaling analysis; the chemical implementation details of the
origin of life require independent literature input at the chemical and biological levels.
Potential defects: the finite scale L = 80 is relatively small, the standard deviation
at p = 0.50 is large, and the mean may fluctuate with the random seed; open boundaries
and periodic boundaries change the tails; although bond percolation and site percolation
have critical behavior in the same percolation universality class, their specific readings
differ; interpreting a positive rigid kernel as giant-cluster emergence is a correspondence
within the definition, not an independent physical mechanism.
Open content is registered as follows: finite-scale extraction of percolation critical
exponents; rigorous correspondence between random catalytic networks and the perco-
lation phase diagram; the interface between chemical pathways of the origin of life and
phase-diagram language; fluctuation statistics at larger lattice sizes and larger numbers
of realizations. The above content persists in registered form and does not constitute a
reverse dependence on the validity of the arithmetic of the applications in this article.
21


<!-- page 22 -->

6
Annihilation Indicator in Cryptography:
Finite-
Group Power Maps and Loss of Distinguishable
Points
6.1
Literature Layer: Finite Cyclic Groups and the Discrete
Logarithm Background
Let p be a prime, and let the multiplicative group G = (Z/pZ)∗be a finite cyclic group
of order p −1. This article takes p = 23, so
|G| = 22.
This group is cyclic, and the number of generators is given by the Euler function:
φ(22) = φ(2 × 11) = 22 ×
(︃
1 −1
2
)︃
×
(︃
1 −1
11
)︃
= 10.
Therefore, among all group elements from 1 to 22, exactly 10 are generators, and the
remaining 12 are non-generators. The base-element traversal range in this article is 2 to
22, excluding the identity element 1, so the number of base elements participating in the
demonstration is 21, of which 10 are generators and 11 are non-generators.
The discrete logarithm problem is set against the background of power maps on cyclic
groups: given g and y, find x such that gx ≡y (mod p). The computational hardness
of this problem is one of the foundational assumptions of several public-key cryptosys-
tems. This article does not enter the proof or attack of this hardness; it uses only the
complete enumeration property of power maps on finite groups. The impact of quantum
algorithms on integer factorization and discrete logarithms is a literature fact; this fact
does not change the arithmetic content of the finite enumeration in this section, nor does
it constitute a claim in this section about the security of any cryptographic system.
6.2
Model Layer: Definition of the Annihilation Indicator and
Power Maps
According to Definition 4 of Section 2, let f be a map from a finite set A to a set B.
Denote the size of A by |A|, and the size of the image Im(f) by | Im(f)|. The annihilation
indicator is defined as
A(f) = |A| −| Im(f)|.
The kernel of the map is nontrivial, that is, there exist x̸ = y with f(x) = f(y), if and
only if | Im(f)| < |A|, if and only if A(f) > 0.
For a base element g, define the power map
fg(x) = gx mod 23,
where the domain is the entire group G. The image of this map is the cyclic subgroup
generated by g:
Im(fg) = ⟨g⟩= {gx mod 23 : x = 1, 2, . . . , 22}.
22


<!-- page 23 -->

The size of the image equals the order of g:
| Im(fg)| = ord(g).
Therefore, the annihilation indicator of the power map in this section is
A(g) = |G| −ord(g) = 22 −ord(g).
The kernel is nontrivial if and only if ord(g) < 22; in the generator case ord(g) = 22, the
image fills the entire group, and the annihilation indicator is zero.
6.3
Complete Enumeration and Classification
The cyclic group G has order 22, whose divisors are
1, 2, 11, 22.
In a cyclic group, the number of elements of order d is φ(d). Computing item by item:
φ(1) = 1, corresponding to the identity element 1;
φ(2) = 1, corresponding to the element of order 2, namely −1 ≡22 (mod 23);
φ(11) = 10, corresponding to elements of order 11;
φ(22) = 10, corresponding to elements of order 22, namely generators.
The base-element traversal range 2 to 22 excludes the identity element 1, therefore:
There are 10 base elements of order 22. They are generators, their image size is 22,
their annihilation indicator is 22 −22 = 0, and the map has no collisions.
There are 10 base elements of order 11. They are not generators, their image size is
11, their annihilation indicator is 22 −11 = 11, and the map has collisions.
There is 1 base element of order 2, namely g = 22. Its image is {1, 22}, the image
size is 2, the annihilation indicator is 22 −2 = 20, and the map has collisions.
The total number of non-generators is 10 + 1 = 11, with image sizes 11 or 2. The
number of generators is 10, consistent with the Euler-function prediction φ(22) = 10.
The above classification is a result of complete enumeration of a finite group and does
not depend on a numerical environment or probabilistic assumptions. The enumeration
can be checked by hand or recomputed by standard integer arithmetic.
6.4
Spectral-Coordinate Interpretation: Image Contraction as
Loss of Distinguishable Points
Treat the 22 elements of the domain G as 22 distinguishable inputs. After the map fg is
applied, if two different inputs map to the same output, they are indistinguishable in the
image space. The annihilation indicator
A(g) = 22 −ord(g)
is exactly the number of distinguishable points lost in the domain due to merging under
the map.
Generator case: ord(g) = 22, the image fills the entire group, 22 inputs correspond to
22 outputs, the annihilation indicator is zero, and there is no indistinguishable merging.
23


<!-- page 24 -->

Non-generator case: ord(g) < 22, the image contracts to a proper subgroup. A base
element of order 11 loses 11 distinguishable points; a base element of order 2 loses 20
distinguishable points. The amount of loss is locked at once by the order of the base
element and does not accumulate with the number of iterations, because after applying
the same power map multiple times the image no longer changes.
This demonstration is therefore a strict instance on a finite set of “the loss of reso-
lution occurs at a measurable rate.” Here “rate” refers to the proportion or number of
distinguishable inputs merged by a single map, determined by the ratio of the group order
to the order of the base element. If the map is regarded as a discrete single step, the loss
is a fixed amount per step; if the same map is applied repeatedly, the image remains the
same subgroup and no new loss is produced.
In the unity of the whole article, the three groups of inflation, black holes, and perco-
lation have the structure of contraction of the resolution scale or channel handover, while
this group has the structure of image contraction on a finite set. The two are unified
under a broader proposition: the loss of a distinguishable set is measurable, and the
measured value is locked by arithmetic parameters within the model.
6.5
Status Statement: Lattice Cryptography and Quantum Al-
gorithms
The collision resistance of one-way functions can be put into correspondence with the
triviality of the kernel of a linearized map. In the finite cyclic group demonstration, this
correspondence obtains a strict instance: generators correspond to trivial kernel and zero
annihilation indicator, while non-generators correspond to nontrivial kernel and positive
annihilation indicator.
The correspondence to lattice cryptography is only a status statement. The arithmetic
structures of finite cyclic groups and lattices differ: the power-map image of a cyclic
group is a single cyclic subgroup, while the short-vector problem of lattices involves high-
dimensional geometry and lattice basis reduction; a strict correspondence between the
two requires additional reduction arguments. This article does not claim that they are
isomorphic, nor does it treat the finite demonstration as evidence for the security of
lattice cryptography.
Regarding quantum algorithms, Shor’s algorithm solves integer factorization and dis-
crete logarithms in polynomial time, which is a literature fact. This fact shows that
discrete-logarithm-type cryptography over finite cyclic groups is insecure in the quantum
model, but it does not change the arithmetic content of the power-map image size and
annihilation indicator in this section, nor does it make a judgment about the quantum
security of lattice cryptography.
6.6
Registration Layer and Applicable Boundaries
This section does not claim that the finite demonstration constitutes an actual crypto-
graphic system, does not claim that discrete logarithm hardness is proved by this demon-
stration, does not claim that lattice cryptography and the finite cyclic group demon-
stration are strictly correspondent, and does not claim that the conclusions of Shor’s
algorithm change finite enumeration arithmetic.
24


<!-- page 25 -->

Applicable boundaries include:
First, the domain is the entire group G. If the domain is changed to a subset, the
annihilation indicator changes accordingly.
Second, the base-element range is 2 to 22, excluding the identity element 1. If 1 is
included, a degenerate case with image size 1 and annihilation indicator 21 is added.
Third, the image of the power map is a cyclic subgroup, and its size equals the order
of the base element. This property depends on G being cyclic. If the group is non-cyclic,
the image structure is more complicated.
Fourth, the existence of collisions is an algebraic fact and is not equivalent to collisions
being findable in polynomial time. The cryptographic requirement of collision resistance
involves computational complexity, while this section only treats existence and counting.
Fifth, the number of generators is given by the Euler function, but the specific gener-
ators must be determined by enumeration. The Euler function only guarantees the count
and does not directly give the list of elements.
6.7
Reproducible Algorithm Description
Algorithm: finite-group power-map annihilation indicator verification.
Input: prime p = 23, base-element range g = 2, 3, . . . , 22.
Step one: determine the group G = (Z/23Z)∗, order |G| = 22.
Step two: for each base element g, compute the image set Im(fg) = {gx mod 23 : x =
1, 2, . . . , 22}.
Step three: record the image size | Im(fg)|, namely ord(g).
Step four: compute the annihilation indicator A(g) = 22 −| Im(fg)|.
Step five: classify by image size. Image size 22 is recorded as a generator; image size
11 or 2 is recorded as a non-generator.
Step six: count the number of each class, and verify that the number of generators
equals φ(22) = 10.
Step seven: output the image size and annihilation indicator for each base element,
or output a classification summary.
Verification conditions: generators have image size 22 and annihilation indicator 0;
elements of order 11 have image size 11 and annihilation indicator 11; elements of order
2 have image size 2 and annihilation indicator 20; the total number of generators is 10;
the total number of non-generators is 11.
Boundary: this algorithm only verifies counting facts of power maps on finite cyclic
groups; it does not compute discrete logarithms, does not evaluate computational com-
plexity, and does not constitute a cryptographic security proof.
6.8
Risks, Counterexamples, and Open Content
The parts that definitely hold: in G = (Z/23Z)∗, the power-map image size equals the
order of the base element; the number of generators is 10; non-generators have image
size 11 or 2; the annihilation indicators are 0, 11, 20 respectively. The above conclusions
are given by the fundamental theorem of cyclic groups and the Euler function and are
reproducible by complete enumeration.
The parts awaiting verification: the correspondence between the finite cyclic group
demonstration and lattice cryptography requires additional reduction arguments; the
25


<!-- page 26 -->

correspondence between the security of one-way functions and triviality of the map kernel
requires a precise definition at the computational-complexity level; the impact of Shor’s
algorithm on specific cryptosystems must be analyzed separately according to system
parameters and quantum resource models.
Potential defects: misreading the existence of algebraic collisions as the feasibility
of an actual collision attack; misreading the finite group demonstration as an actual
cryptographic system; misreading the status statement about lattice cryptography as a
claim of isomorphism; misreading the loss amount of a single map as a time-evolution
rate. The above misreadings do not change the arithmetic of this section, but they change
the interpretive scope of the conclusions.
Open content is registered as follows: rigorous formulation of the lattice correspon-
dence; interface between computational complexity and kernel triviality; enumeration
extensions to larger primes and non-cyclic groups; security analysis under quantum re-
source models. The above content persists in registered form and does not constitute a
reverse dependence on the validity of the arithmetic of the applications in this article.
7
Honest List of Open Nodes and Categorical Inde-
pendence
7.1
Selection Criteria for the Three Open Nodes
The framework of this article has performed the same operation in four application items:
choose a resolution scale, write the distinguishable structure as arithmetic propositions,
and verify within an explicit model. This operation has clear applicable boundaries. Be-
yond the boundary is not a blank, but a region where truncation control fails—there,
the choice of resolution scale itself loses binding force, or the controllability of the dis-
tinguishable structure cannot be guaranteed from within the framework. This section
registers three such regions; each is a coordinate of truncation-control failure.
The global regularity problem of the three-dimensional Navier–Stokes equations asks
whether, after the viscous truncation is removed, the small-scale degrees of freedom re-
main controlled. The viscous term provides dissipation under finite truncation, but after
the truncation is removed, whether the control given by the energy inequality is sufficient
to constrain the quantity that determines regularity is an open problem. The type of
boundary marked by this node is: removal of the dissipative truncation may cause the
distinguishable degrees of freedom to become uncontrolled.
The mass gap problem of quantum Yang–Mills theory asks whether the infrared trun-
cation, namely mass, can be produced by the theoretical construction itself.
Under
finite truncation, a mass scale can be introduced artificially, but the construction of
four-dimensional quantum Yang–Mills fields and the establishment of a positive mass
gap require that this scale emerge from within the theory rather than be input exter-
nally. The type of boundary marked by this node is: if the infrared truncation cannot be
endogenous, then the choice of resolution scale loses theoretical basis.
The problem of a complete family of knot invariants asks whether the resolution of a
discrete invariant family can exhaust the equivalence classes of continuous deformation.
26


<!-- page 27 -->

The convergence of the spectral sequence of the two-parameter HOMFLY polynomial has
not been proved in general, and no complete system distinguishing knot families is known.
The type of boundary marked by this node is: the resolution of discrete distinguishable
quantities may be insufficient to cover the space of continuous deformation.
Together, the three mark the types of boundaries that the current framework of this
article cannot reach. This reading is a structural observation within the framework, not
a new claim about the difficulty of the three famous problems, nor a conjecture about
their mutual relations. They are included in the honest list because the framework of this
article is in principle responsible for pointing out where it stops, not because this article
has any partial result on them.
7.2
Declaration of Categorical Independence and Its Scope
All theorems and machine checks in this article do not depend on any of the above three
open nodes.
This declaration can be decomposed into item-by-item verification: the
mode arithmetic and compression rate of Section 3 are closed-form arithmetic; the ratio
of Section 4 is closed-form algebra under an explicit model; the phase-diagram readings
of Section 5 are parametric simulation; the image sizes and annihilation indicators of
Section 6 are finite enumeration. The dependency set of each proposition contains only
the corresponding literature facts, explicit model assumptions, and the five definitions of
Section 2, and has no intersection with the three open nodes.
This direction can be directly confirmed by checking the dependency sets line by
line: the closed-form arithmetic of Section 3, the parametric simulation of Section 5, and
the finite enumeration of Section 6 all have dependency sets that do not contain any of
the three open nodes. The verification table in Appendix E registers line by line the
dependency set of each proposition and the emptiness of its intersection with the three
nodes. This confirmation only excludes one superficial objection; it does not constitute
the substantive content of the independence declaration. The force of the declaration
lies in the reverse direction: this article does not depend on the three nodes, while
any potential feedback from the three nodes to the framework of this article is entirely
registered as open content. By potential feedback is meant what new input would be
needed to maintain truncation control if the framework were in the future to attempt
to reach these regions. For example, to incorporate removal of the viscous truncation
into spectral arithmetic, one would first need a definition of distinguishable degrees of
freedom that remains controlled after removal of the truncation; to incorporate the mass
gap into the language of resolution scale, one would first need to explain how the mass
scale is produced from within the theory rather than registered externally; to incorporate
a complete family of knots into discrete invariant counting, one would first need to give
a resolution metric on the space of continuous deformation. The above requirements all
persist in the form of open content and do not constitute hidden premises of any current
conclusion.
The method of verifying the independence declaration is to check the dependency
sets line by line. For each substantive proposition in Sections 3 to 6, register its property
classification, dependency set, and intersection with the three nodes. The verification
standard is: the dependency set is complete, the property classification holds, and the
intersection is empty. The verification does not depend on any tool outside this article;
closed-form arithmetic can be recomputed by hand, finite enumeration can be checked
27


<!-- page 28 -->

item by item, and the simulation protocols and parameters have all been registered. This
verification is directed only at the independence declaration itself, not at the completeness
of the list.
7.3
Openness of the List and Unclosed Content
Beyond the three open nodes, this article has several other unclosed contents that persist
in registered form.
First, finite-scale extraction of percolation critical exponents. The machine checks
of Section 5 only report the three-phase distinction and enhanced fluctuations near the
critical point, and do not enter exponent fitting. Scaling analysis and finite-size correc-
tions at eighty lattice sites require an independent numerical protocol, and true values
are based on literature records.
Second, rigorous formulation of the lattice cryptography correspondence.
Section
6 only makes a status statement; the arithmetic structures of finite cyclic groups and
lattices differ, and a strict correspondence requires additional reduction arguments.
Third, rigorous formulation of the dual-network spectral gap. The dual-network con-
struction of Section 4 is a model reading, and the rigorous formulation of the spectral-gap
crossing point requires input beyond the scope of this article’s model.
Fourth, rigorous formulation of the Page reading beyond the semi-classical setting.
Relaxing the three assumptions of continuous evaporation, no recoil, and entropy strictly
proportional to mass squared changes the ratio; the scattered values of different approx-
imations in the literature need to be checked item by item.
The above content and the three open nodes belong to different levels. The three open
nodes are the types of boundaries that the framework cannot reach; the unclosed contents
are interfaces that have been registered within the framework but not yet completed. Both
persist in registered form and do not constitute a reverse dependence on any verified
proposition.
The list is incomplete. Subsequent work may continue to register new open nodes
and unclosed contents. The discipline of registration is: any inference beyond the sup-
port of the literature and explicit model is marked on the spot and does not enter the
conclusion; any boundary that the framework currently cannot handle is listed truthfully,
without evasion and without exaggeration. The function of the honest list is not to claim
completeness of the framework, but to give a precise map of the current boundary.
8
Back-Connection to the Main Line: Four Working
Points of Truncation Necessity
8.1
Task and Standard of Back-Connection
Sections 3 to 6 performed transcription: the literature mechanism of each system was
written as spectral arithmetic propositions and nailed down by machine checks.
But
28


<!-- page 29 -->

transcription answers “how to describe”; it has not yet answered “why precisely these
four systems.” This chapter supplies the latter question.
The proposition established by the main line of this series is: truncation is not an
optional approximation technique, but a constitutive precondition of any computable,
distinguishable description; if all truncation is removed, counting diverges, processes be-
come uncontrolled, and the system enters a failure phase; information conservation and
computability jointly require the existence of truncation. If this proposition remains only
at the level of assertion, it lacks reproducible contact points with the physical systems
it describes. This chapter connects the four groups of arithmetic of Sections 3 to 6 back
to this proposition one by one. The back-connection standard has three items: first,
whether the system has an irremovable truncation—removing it would make the arith-
metic of that section lose its object; second, whether the loss of the distinguishable set
after truncation is measurable; third, whether the measured value is locked by arithmetic
parameters within the model. If all three are satisfied simultaneously, it is a working
point of the main-line proposition.
This chapter adds no new arithmetic. All readings are taken from the verified content
of Sections 3 to 6; the back-connection itself is a qualitative positioning, and its limits
are registered in 8.6.
8.2
Inflation Working Point: The Cutoff Is an Irremovable Trun-
cation within the Model
The arithmetic object of Section 3 is N(R) = V/(6π2R3), and its derivation presupposes
the cutoff kmax = 1/R. Without a cutoff, mode counting is an integral over all wavenum-
ber space, which diverges, and N(R) has no finite value. This is not a precision problem
but an object problem: without a cutoff, even the starting point of the arithmetic of
Section 3 does not exist.
The Hubble horizon gives precisely this irremovable truncation. Once the truncation
is present, the loss is immediately measurable: each doubling of the resolution scale
compresses the number of distinguishable modes by a factor of eight, the compression
rate is locked by the cubic power law, and the volume parameter V only serves as an
overall scale. The choice of truncation is still a model convention (registered in 3.3), but
“some truncation must exist” is not a convention—it is the positive reading of the main-
line proposition in the inflation system: the reason the continuum field theory freezing
mechanism can be rewritten as spectral arithmetic is precisely that the horizon provides
an intrinsic scale that makes the count finite.
8.3
Black Hole Working Point: Failure Boundary of the Model
Truncation
Among the three explicit assumptions of Section 4, “continuous evaporation” is itself
a truncation: it ignores the discrete quantum steps of evaporation and treats the mass
evolution as a smooth process. The potential defects registered in 4.6 point out that this
truncation is weakest near the end of evaporation. Reading these two statements together
29


<!-- page 30 -->

is precisely the reverse confirmation of the main-line proposition: the ratio formula
tPage
tevap
= 1 −2−3/2
presupposes that the continuous truncation is present; once the truncation is removed
(discrete evaporation), the integral form of steps three and four fails, and the closed-form
ratio fails with it. Here truncation is not a decorative approximation but a condition for
the arithmetic to hold—the failure boundary is precisely located at the end of evaporation.
The Page time is also the channel-handover point of loss bookkeeping: before it,
information loss is recorded on the black hole side; after it, on the radiation side. The
handover time is jointly locked by the mass evolution and the entropy dependence as
0.6464, independent of the radiation coefficient, initial mass, and entropy coefficient. The
dual-network spectral-gap crossing, as a spectral-coordinate reading of the handover, still
has its rigorous formulation registered as open content, and this chapter does not connect
it back as proved.
8.4
Percolation Working Point: Structures below the Resolu-
tion Disappear as a Whole
The resolution scale R of Section 5 is jointly defined by the lattice size and occupation
probability. Below this scale, the system has no distinguishable connectivity structure;
in the subcritical phase, the ratio of the largest connected component to the system scale
tends to zero, and the rigid kernel is zero—the distinguishable structure disappears as a
whole. The necessary direction of the main line obtains its most direct form here: any
reading about connectivity structure presupposes a finite lattice and finite realizations;
the “giant-cluster fraction” on an infinite system itself requires a limiting definition, and
every computational step before the limiting definition runs inside a truncation.
When the truncation is present, the loss is measurable: near the critical point fluctua-
tions reach their maximum, precisely the position where the measurement precision of the
loss is lowest—uncertainty concentrates at the threshold, a quantitative echo of truncation
necessity. In the supercritical phase the rigid kernel is positive, showing that the irre-
ducible structure after truncation indeed exists and is distinguishable. The machine-check
distinction of the three phases is a reproducible confirmation of this reading; chemical
implementation details and exponent fitting are still handled according to the registration
layer of Section 5.
8.5
Cryptography Working Point: Zero-Loss and Positive-Loss
Criteria for Finite Truncation
The boundary conditions of Definition 4 already contain the main line: the annihilation
indicator applies only to finite sets or finite structures that can be completely enumer-
ated; infinite structures must first be made finite by a registered finitization procedure,
otherwise the indicator is not applicable. In other words, in cryptographic systems, the
existence of truncation does not need argument—a finite group itself is a completed
truncation; what needs argument is whether the truncation is lossless.
30


<!-- page 31 -->

The discrimination of loss is given by the two-way classification by generators: in the
generator case the image is full, the annihilation indicator is zero, and the truncation
is lossless; in the non-generator case the image contracts to a proper subgroup, the
annihilation indicator is 22 −ord(g), and the truncation has positive loss, with the loss
amount locked at once by the group order and the order of the base element. This is the
purest form of the main-line clause among the four working points: the count is finite,
the loss is measurable, and the measured value is locked, all three completed on the same
page.
8.6
Limits of the Back-Connection
Three registrations. First, back-connection adds no arithmetic: the independence and
reproducibility of the four groups of arithmetic and the usage conventions of Section
2.4 are not changed by this chapter; if any group of arithmetic is re-conventioned, the
other groups and the other sections of the back-connection to the main line are unaf-
fected. Second, back-connection does not change the registration layer of any chapter:
the rigorous formulation of the spectral gap, the chemical mechanism of random catalytic
networks, and the reduction arguments for the lattice cryptography correspondence still
persist in registered form, and this chapter does not upgrade any registered content to
proved. Third, back-connection itself is a qualitative positioning and does not enter the
reproducible part of the conclusion.
The back-connection advances the “union property” of the unified statement in Sec-
tion 9.2 by one level: the four applications are not unrelated transcription samples, but
four billable working points of the same main line in four systems—inflation gives trunca-
tion that makes counting finite, black holes give the failure boundary of truncation, per-
colation gives truncation that makes structure distinguishable, and cryptography gives
truncation that makes loss discriminable. The testability of the main-line proposition
thereby obtains four reproducible anchors; but “four” is not a completeness claim, and
the incompleteness of the list remains valid.
9
Conclusion
9.1
Execution Results of the Coordinate System
The truncation coordinate system has completed on four external systems the operation
it promised: choose a resolution scale, write the distinguishable structure as arithmetic
propositions, and verify within an explicit model. All physical inputs are taken from
verifiable literature, and this article introduces no new physical parameters. The contri-
bution is limited to two places: transcribing literature mechanisms into the language of
spectral arithmetic, and using reproducible machine checks to nail down the transcribed
arithmetic.
The spectral arithmetic of the inflation-exit section uses the Hubble horizon as the
resolution scale R, and the number of distinguishable modes is N(R) = V/(6π2R3). Each
31


<!-- page 32 -->

doubling of R compresses the number of modes by a factor of eight. This relation is closed-
form arithmetic and does not depend on a numerical environment. The formulation of
the exit-time interval is conditionalized: only for two modes whose wavenumbers differ
by one e-fold do the exit times differ by one Hubble time; for adjacent comoving modes
in a fixed box, the interval is suppressed by the ratio of the comoving Hubble scale to the
box scale. The number of modes frozen per Hubble time equals the number of modes in
one e-fold interval of wavenumber; this formulation holds within the accuracy that the
slow-roll factor is taken as 1.
The spectral arithmetic of black hole evaporation uses the mass scale as the resolution
scale. Under the three explicit assumptions of continuous evaporation, no recoil, and en-
tropy strictly proportional to mass squared, the evaporation law and the entropy-halving
condition give the ratio of tPage to tevap equal to 1 minus 2 to the power −3/2, approx-
imately 0.6464. This ratio does not depend on the radiation coefficient, initial mass, or
entropy coefficient. This independence is a model output, not a physical theorem. Differ-
ent approximations in the literature give values scattered between 0.5 and 0.7; the value
in this article is registered as a closed-form model output under the three assumptions.
The dual-network spectral-gap crossing point, as a model reading of information-channel
handover, has its rigorous formulation registered as open content.
The percolation phase diagram of the origin of life uses the joint parameter of lattice
size and occupation probability as the resolution scale. The critical probability of two-
dimensional square-lattice bond percolation is one-half, a literature theorem. Parametric
simulation shows that the giant-cluster fraction is small with small fluctuations in the
subcritical region, rises significantly with maximum fluctuations near the critical point,
and is high with decreasing fluctuations in the supercritical region. Critical exponents
do not enter fitting; true values are based on literature records. A positive rigid kernel
corresponds to the emergence of a giant cluster; this correspondence is a combinatorial-
language transcription, not a derivation of chemical mechanism.
The annihilation indicator of cryptography uses the order of a finite group as the
resolution scale. In the multiplicative group of the prime 23, the image size of the power
map equals the order of the base element. In the generator case the image is full, the
annihilation indicator is zero, and there are no collisions; in the non-generator case the
image contracts to a proper subgroup, the annihilation indicator is positive, and collisions
exist. The number of generators is 10, consistent with the Euler-function prediction. The
contraction of the image is the loss of distinguishable points in the domain, and the loss
amount is locked at once by the difference between the group order and the order of the
base element. This demonstration is a strict instance on a finite set.
Chapter 8 connects the four groups of arithmetic back to the main line: inflation
gives an irremovable cutoff within the model, black holes give the failure boundary of the
model truncation, percolation gives the disappearance of structure below the resolution,
and cryptography gives the zero-loss and positive-loss criteria of finite truncation. The
four systems thereby become reproducible working points of the proposition of truncation
necessity. This back-connection adds no arithmetic and does not change the independent
validity of each of the four groups of arithmetic.
32


<!-- page 33 -->

9.2
Unified Statement and Its Boundary
The four groups of arithmetic are mutually independent. The mode compression of infla-
tion, the ratio locking of black holes, the critical transition of percolation, and the image
contraction of the power map each invoke only the corresponding literature facts, explicit
model assumptions, and the five definitions of Section 2. If any group of arithmetic is
re-conventioned, it does not affect the validity of the other groups.
Under a broader proposition, the four groups of arithmetic share the same structure:
the loss of a distinguishable set is measurable, and the measured value is locked by
arithmetic parameters within the model. In the inflation section, the loss appears as the
mode number compressing at a cubic rate when the resolution scale is doubled; in the
black hole section, the loss appears as the information-channel handover time being jointly
locked by the mass evolution and the entropy dependence; in the percolation section, the
loss appears as enhanced fluctuations of distinguishable connectivity structure near the
critical point and the transition of the rigid kernel; in the cryptography section, the loss
appears as distinguishable inputs merging into the same output under a finite-set map,
with the loss amount equal to the annihilation indicator.
Under the readings of Chapter 8, the unity obtains a main-line-clause formulation:
the four working points respectively display one side of truncation necessity—truncation
makes counting finite, makes handover bookkeepable, makes structure distinguishable,
and makes loss discriminable. This formulation is a union property of the four transcrip-
tions, not a premise of any single group of arithmetic, and not a physical theorem. The
unity declaration does not in reverse constitute support for any application arithmetic, nor
is it depended on by any application arithmetic. The transcription dictionary of Appendix
C registers line by line the physical object, spectral-coordinate object, transcription type,
and anchor; the verification method is to check line by line the transcription-type labels
and the arithmetic independence.
9.3
Honest List and Categorical Independence
The three open nodes are included in the list in the capacity of coordinates of truncation-
control failure. Three-dimensional Navier–Stokes regularity asks whether small-scale de-
grees of freedom remain controlled after the viscous truncation is removed; the quan-
tum Yang–Mills mass gap asks whether the infrared truncation can be produced by the
theoretical construction itself; the complete family of knot invariants asks whether the
resolution of a discrete invariant family can exhaust the equivalence classes of continuous
deformation. The three mark the types of boundaries that the current framework of this
article cannot reach, and do not constitute a new claim about the difficulty of the three
famous problems.
All theorems and machine checks in this article do not depend on any of the above
three open nodes.
This independence can be directly confirmed by checking the de-
pendency sets line by line, and its force lies in the reverse direction: this article does
not depend on the three nodes, and any potential feedback from the three nodes to the
framework of this article is entirely registered as open content, not constituting a hidden
premise of any current conclusion. The verification method is to check line by line the
dependency set, property classification, and intersection with the three nodes for each
substantive proposition in Sections 3 to 6. If the intersection is empty, the independence
declaration holds. This verification is directed only at the independence declaration itself,
33


<!-- page 34 -->

not at the completeness of the list.
Beyond the three open nodes, several unclosed contents persist in registered form:
finite-scale extraction of percolation critical exponents; rigorous formulation of the cor-
respondence between the finite cyclic group demonstration and lattice cryptography;
rigorous formulation of the dual-network spectral gap; rigorous formulation of the Page
reading beyond the semi-classical setting. These contents and the three open nodes be-
long to different levels: the former are the types of boundaries that the framework cannot
reach, while the latter are interfaces that have been registered within the framework but
not yet completed. Neither constitutes a reverse dependence on any verified proposition.
The list is incomplete. Subsequent work may continue to register new open nodes and
unclosed contents. The discipline of registration is: any inference beyond the support of
the literature and explicit model is marked on the spot and does not enter the conclusion;
any boundary that the framework currently cannot handle is listed truthfully, without
evasion and without exaggeration.
9.4
Risks, Limitations, and Parts That Definitely Hold
The parts that definitely hold include: under the given model assumptions, the closed-
form arithmetic of inflation mode compression, the closed-form algebra of the black hole
ratio, the qualitative distinction of the three percolation phases, and the complete enu-
meration classification of finite-group power maps are all reproducible. The protocols and
results of the four machine checks have been registered. The categorical independence dec-
laration can be confirmed by checking dependency sets line by line. The back-connection
to the main line is a qualitative positioning and itself does not depend on any numerical
value.
The parts awaiting verification include: rigorous formulation of the correspondence
between the dual-network spectral gap and the Page time; rigorous formulation of the
correspondence between the finite cyclic group demonstration and lattice cryptography;
finite-scale extraction of percolation critical exponents; the scattered values of the Page
reading after relaxing the three assumptions; item-by-item model correspondence between
random catalytic networks and the percolation phase diagram; and whether the main-line
proposition has other billable working points beyond the four systems.
Potential defects include: the continuous-evaporation assumption is weakest near the
end of evaporation; the no-recoil assumption ignores the feedback of radiation on the
background geometry; entropy strictly proportional to mass squared ignores higher-order
corrections; if the total-entropy-conservation convention is relaxed, the Page criterion
and the entropy-halving condition are no longer equivalent; the percolation finite lattice
is relatively small, and near the critical point the mean depends on the random seed; the
existence of collisions in the finite group demonstration is an algebraic fact, not equivalent
to the feasibility of an actual collision attack; misreading a status statement as a claim
of isomorphism expands the interpretive scope of the conclusions; misreading the back-
connection readings as an incompleteness claim beyond the four systems expands the
interpretive scope of Chapter 8.
The above risks and limitations do not change the validity of each group of arithmetic
within the explicit model. The function of this article is not to claim to cover everything,
but to give a precise map of the current boundary. The maturity of a theory lies not in
how much it claims to cover, but in its ability to point out one by one where it stops.
34


<!-- page 35 -->

Remark
The translation of this article was done by DeepSeek, and the mathematical modeling
and the literature review of this article were assisted by DeepSeek.
References
[1] Hawking, S. W. 1975. “Particle Creation by Black Holes.” Communications in Math-
ematical Physics 43 (3): 199–220.
[2] Page, Don N. 1993. “Information in Black Hole Radiation.” Physical Review Letters
71 (23): 3743–3746.
[3] Liddle, Andrew R., and David H. Lyth. 2000. Cosmological Inflation and Large-Scale
Structure. Cambridge: Cambridge University Press.
[4] Grimmett, Geoffrey R. 1999. Percolation. 2nd ed. Grundlehren der mathematischen
Wissenschaften 321. Berlin: Springer-Verlag.
[5] Erd˝os, Paul, and Alfr´ed R´enyi. 1960. “On the Evolution of Random Graphs.” Pub-
lications of the Mathematical Institute of the Hungarian Academy of Sciences 5 (1):
17–61.
[6] Diffie, Whitfield, and Martin E. Hellman. 1976. “New Directions in Cryptography.”
IEEE Transactions on Information Theory 22 (6): 644–654.
[7] Shor, Peter W. 1997. “Polynomial-Time Algorithms for Prime Factorization and
Discrete Logarithms on a Quantum Computer.” SIAM Journal on Computing 26
(5): 1484–1509.
[8] Fefferman, Charles L. 2000. “Existence and Smoothness of the Navier–Stokes Equa-
tion.” In The Millennium Prize Problems, edited by James Carlson, Arthur Jaffe,
and Andrew Wiles, 57–67. Cambridge, MA: Clay Mathematics Institute.
[9] Jaffe, Arthur, and Edward Witten. 2006. “Quantum Yang–Mills Theory.” In The
Millennium Prize Problems, edited by James Carlson, Arthur Jaffe, and Andrew
Wiles, 129–152. Cambridge, MA: Clay Mathematics Institute.
[10] Guth, Larry. 2015. “Polynomial Partitioning for a Set of Varieties.” Mathematical
Proceedings of the Cambridge Philosophical Society 159 (3): 459–469.
[11] Kauffman, Stuart A. 1986. “Autocatalytic Sets of Proteins.” Journal of Theoretical
Biology 119 (1): 1–24.
[12] Mossel, Elchanan, and Mike Steel. 2005. “Random Biochemical Networks: The Prob-
ability of Self-Sustaining Autocatalysis.” Journal of Theoretical Biology 233 (3):
327–336.
35


<!-- page 36 -->

[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation A: A Unified
Criterion for Hard Truncation, Soft Truncation, and Meta-Truncation.” Zenodo.
https://doi.org/10.5281/zenodo.23148873.
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation B: The
Paradigm of Algebraic Hard Truncation—From Hurwitz’s Theorem to G2 Rigid An-
choring.” Zenodo. https://doi.org/10.5281/zenodo.23151835.
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation C: Spec-
tral Gap Preservation and Regularity Boundaries—Second-Order Convergence of
Elliptic Operator Discretizations and the Infeasibility Boundary Calibration for the
Three Dimensional Navier–Stokes Problem.” Zenodo. https://doi.org/10.5281/
zenodo.23156381.
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation D: An In-
troductory Anatomy of Geometric Soft Truncation—Explicit Construction of the
Five Configuration, Exact Volume Arithmetic, and Dimensional Fate.” Zenodo.
https://doi.org/10.5281/zenodo.23177031.
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation E: Bookkeep-
ing Recalculation of the Four-Dimensional Kakeya Combinatorial Ceiling—Lattice
Extremality Conjecture, Fixed-Order Scheme Classes, and the Information Kernel
Criterion.” Zenodo. https://doi.org/10.5281/zenodo.23179661.
[18] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation F: Meta-
Truncation—The Non-Self-Bootstrapping of the Rule Ladder and the Three-Layer
Rigid Architecture.” Zenodo. https://doi.org/10.5281/zenodo.23182796.
[19] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation G: Categor-
ical Unification—A Diagonalization Witness of Three Truncation Traditions in the
Category of Sets.” Zenodo. https://doi.org/10.5281/zenodo.23200767.
[20] Zhou, Changzheng, and Zhou, Ziqing. 2026. “The Ladder of Truncation H: Residue
as Boundary—Topological Effects of Truncation Points and Global Reconstruction
of Hierarchical Chains.” Zenodo. https://doi.org/10.5281/zenodo.23202905.
Appendix A: Machine-Check Protocols and Results
This appendix registers the protocols, results, and rechecking guidelines for all machine
checks in the main text. The four groups of machine checks fall into two classes: closed-
form arithmetic and finite enumeration, whose truth values do not depend on any numeri-
cal environment; and random sampling, whose truth values are based on the protocol and
whose rechecking standard is statistical equivalence. Anchors are registered according to
the structure of Chapters 1 to 9 of the main text.
Machine check one: mode counting under resolution truncation. Three-dimensional
unit-volume box, number of distinguishable modes N(R) = 1/(6π2R3).
Taking R =
1, 2, 4, 8 gives 0.0169, 0.0021, 0.0003, 0.0000.
Each doubling compresses by a factor of
36


<!-- page 37 -->

eight. Here 0.0000 is the four-decimal display result; the exact value is approximately
3.30×10−5, not zero. The protocol is closed-form arithmetic and can be checked by hand.
Anchor: main text 3.2, 3.5.
Machine check two: Page time ratio. Continuous evaporation model: the entropy-
halving condition gives tPage/tevap = 1 −2−3/2 = 0.646447. The protocol is closed-form
algebra; the derivation is in Appendix D and is registered as a model output. Anchor:
main text 4.2.
Machine check three: two-dimensional bond percolation phase diagram. An eighty-
by-eighty lattice, bonds independently retained with probability p, twenty realizations
taking the mean and standard deviation, and union-find or breadth-first search for the
largest connected-component fraction. p is taken as 0.30, 0.40, 0.50, 0.55, 0.60, 0.70. Rep-
resentative readings are as follows:
p = 0.30: mean 0.0075, standard deviation 0.0014.
p = 0.40: mean 0.0250, standard deviation 0.0086.
p = 0.50: mean approximately 0.43, standard deviation approximately 0.15; different
random seeds can give a mean of approximately 0.44 within statistical equivalence.
p = 0.55: mean 0.8497, standard deviation 0.0256.
p = 0.60: mean 0.9392, standard deviation 0.0099.
p = 0.70: mean 0.9853, standard deviation 0.0017.
The transition occurs near the critical probability, and the three phases—subcritical,
critical, and supercritical—are clearly distinguishable. Near the critical point the stan-
dard deviation increases significantly, consistent with the picture of enhanced fluctuations
in finite-scale percolation. Critical exponents are not fitted; true values are based on the
literature. Anchor: main text 5.2, 5.3.
Machine check four: finite demonstration of the annihilation indicator. Multiplicative
group of the prime 23, base element g from 2 to 22.
The image size of the power
map g to the x-th power modulo 23 is completely enumerated: 10 generators, image
size 22, annihilation indicator zero, no collisions; 11 non-generators, image size 11 or
2, annihilation indicator positive, collisions exist. The Euler-function prediction for the
number of generators is φ(22) = 10, which is matched. Anchor: main text 6.1, 6.3.
Rechecking guidelines. Machine checks one, two, and four are closed-form arithmetic
and finite enumeration; any verifier recomputing by hand should reproduce them digit by
digit. Machine check three involves random sampling; any standard numerical environ-
ment executing according to the protocol should give statistically equivalent results, and
differences in the tails of single readings do not constitute a defect. Random sampling
must report mean and standard deviation; a single reading must not be treated as an
exact value.
Appendix B: Literature-Layer Source Table
Each literature-layer assertion in the application items of Sections 3 to 6 of the main
text is anchored to its source item by item in this appendix. There are two anchoring
methods: page anchoring, for journal articles, where volume, issue, and page numbers are
unique; and content anchoring, for monographs and textbooks, where the cited relation
is the anchor, page numbers vary with printing, and content checking is the standard.
37


<!-- page 38 -->

Perturbation modes stop oscillating and their amplitudes freeze when the physical
wavelength crosses the Hubble horizon, and they resume evolution after horizon re-entry.
Source: Liddle and Lyth 2000, Cosmological Inflation and Large-Scale Structure, Cam-
bridge University Press, section on scalar perturbation evolution. Anchor: the crossing
condition is that the physical wavelength 2πa/k equals the reciprocal of the Hubble ra-
dius H, and the frozen amplitude is preserved until re-entry. Verification method: check
the corresponding chapter of the textbook against the relation.
Hawking radiation causes a black hole to evaporate at a mass-loss rate inversely
proportional to the square of the mass.
Source: Hawking 1975, Communications in
Mathematical Physics, 43(3), 199–220. Anchor: black hole temperature is proportional
to surface gravity, and in the Schwarzschild case is inversely proportional to mass, so
the mass-loss rate is inversely proportional to mass squared. Verification method: page
anchor, direct check.
The time when radiation entropy catches up with black hole entropy is the informa-
tion recovery criterion time. Source: Page 1993, Information in black hole radiation,
Physical Review Letters, 71(23), 3743–3746. Anchor: the Page curve turning-point crite-
rion of evaporation. Verification method: page anchor, direct check. This item has been
registered with the correct source. The other paper, Average entropy of a subsystem, has
page numbers 71(9), 1291–1294; the two anchors belong to different works and must not
be interchanged.
On random graphs, a giant connected component emerges when edge density crosses
a critical value, and the order parameter changes from zero to positive. Source: Erd˝os
and R´enyi 1960, Publications of the Mathematical Institute of the Hungarian Academy
of Sciences, 5, 17–61. Anchor: in the evolution of random graphs, a giant component
appears when the number of edges crosses a threshold fraction. Verification method:
check the conclusion against the original.
The critical probability of two-dimensional square-lattice bond percolation is one-half.
Source: Grimmett 1999, Percolation, 2nd ed., Springer-Verlag. Anchor: the classical
theorem that the critical probability of square-lattice bond percolation is exactly one-
half. Verification method: check the theorem content against the monograph.
The critical exponent of the order parameter is five thirty-sixths.
Source: value
recorded in Grimmett 1999. Historical registration: this exact value was a known exact
value at the time the second edition of the literature was written, originating from a
rigorous conjecture in statistical physics; its mathematical rigorous proof was completed
via conformal invariance methods, later than that edition. This article, following the
discipline of low-key parameter hallucination, does not cite literature outside the list;
true values are based on literature records, and the historical development is registered
here. Verification method: check the recorded value against the literature; the historical
development is a public fact of mathematical history.
The use of percolation-type phase-transition language in origin-of-life models has an
independent literature tradition. Source: Kauffman, S. A. (1986). Autocatalytic sets
of proteins. Journal of Theoretical Biology, 119(1), 1–24. Anchor: in random catalytic
reaction networks, when the density of catalytic connections crosses a threshold, an au-
tocatalytic set emerges in a phase-transition manner; this threshold behavior shares the
phase-transition language of the percolation order parameter. Verification method: check
the content against the original. This article does not enter the chemical details of such
models and does not claim that random catalytic networks and two-dimensional bond
percolation are strictly isomorphic.
38


<!-- page 39 -->

Cryptographic use of the one-way function assumption and discrete logarithm hard-
ness. Source: Diffie and Hellman 1976, IEEE Transactions on Information Theory, 22(6),
644–654. Anchor: public-key cryptography is based on the hardness assumption of one-
way functions. Verification method: check the content.
Polynomial-time quantum algorithms exist for integer factorization and discrete loga-
rithms. Source: Shor 1997, SIAM Journal on Computing, 26(5), 1484–1509. Verification
method: page anchor, direct check.
Official statement of three-dimensional Navier–Stokes global regularity. Source: Fef-
ferman 2000, The Millennium Prize Problems, Clay Mathematics Institute, 57–67. Veri-
fication method: page anchor.
Official statement of the quantum Yang–Mills mass gap. Source: Jaffe and Witten
2006, The Millennium Prize Problems, Clay Mathematics Institute, 129–152. Verification
method: page anchor.
Modern tool background for knot invariant counting problems. Source: Guth 2015,
Mathematical Proceedings of the Cambridge Philosophical Society, 159(3), 459–469. Ver-
ification method: page anchor. This item is registered only as background tooling and
does not carry the core conclusion.
Appendix C: Spectral Arithmetic Transcription Dic-
tionary
The conclusion of the main text claims that the four applications share the same structure:
the loss of a distinguishable set is measurable. This appendix unfolds this claim line by
line into a verifiable comparison table.
Each row registers four things: the physical
object in the application item, the spectral-coordinate object, the transcription type,
and the main-text anchor. The transcription type has three grades: strict transcription,
where once the identification or assumption holds, the arithmetic itself has no degrees of
freedom; model convention, where the identification itself is a transcription convention
rather than a derivation; and status statement, which only indicates that a direction of
correspondence exists and does not claim isomorphism.
Inflation: Hubble horizon. Spectral-coordinate object: resolution scale R. Transcrip-
tion type: model convention; the identification is a transcription convention rather than
a derivation. Anchor: main text 3.3.
Inflation: frozen perturbation modes.
Spectral-coordinate object: distinguishable
mode set N(R) = V/(6π2R3). Transcription type: strict transcription; once the iden-
tification holds, mode counting is pure arithmetic with no degrees of freedom. Anchor:
main text 3.2, machine check one.
Inflation: continuum freezing mechanism of modes exiting the horizon.
Spectral-
coordinate object: the distinguishable set loses modes at a cubic rate when the resolution
contracts. Transcription type: descriptive transcription, rewritten as resolution arith-
metic, producing no prediction beyond the literature. Anchor: main text 3.3.
Black hole: evolution of black hole mass and entropy. Spectral-coordinate object: de-
cay of the conserved-constraint dimension in the dual-network spectrum. Transcription
type: model transcription, depending on explicit assumptions of the continuous evapora-
tion model. Anchor: main text 4.2.
39


<!-- page 40 -->

Black hole: the time when radiation entropy catches up with black hole entropy.
Spectral-coordinate object: crossing point of the dual-network spectral gaps. Transcrip-
tion type: model-mechanism transcription; rigorous formulation beyond the semi-classical
gravity framework is registered as open content. Anchor: main text 4.3.
Origin of life: giant connected component. Spectral-coordinate object: positive rigid
kernel.
Transcription type: combinatorial-language transcription, delivering a consis-
tency confirmation of phase-diagram language. Anchor: main text 5.3.
Origin of life: order-parameter transition at the critical probability. Spectral-coordinate
object: phase-diagram transition point. Transcription type: combinatorial-language tran-
scription; the machine-checked three-phase diagram and the literature critical probability
corroborate each other. Anchor: main text 5.2, machine check three.
Origin of life: threshold of random catalytic networks. Spectral-coordinate object:
literature form of the percolation phase diagram. Transcription type: literature-tradition
transcription, not claiming strict isomorphism. Anchor: main text 5.1, Kauffman 1986.
Cryptography: collision resistance of one-way functions. Spectral-coordinate object:
triviality of the kernel of a linearized map, annihilation indicator zero. Transcription type:
strict demonstration in the finite cyclic group case. Anchor: main text 6.1, machine check
four.
Cryptography: power-map image is full. Spectral-coordinate object: annihilation in-
dicator zero, conserved-constraint dimension full. Transcription type: strict demonstra-
tion in the finite cyclic group case; the generator criterion gives a two-way classification.
Anchor: main text 6.1, machine check four.
Cryptography: power-map image contracts from 22 to 11 or 2. Spectral-coordinate
object: resolution loss on a finite set; the annihilation indicator measures the loss amount.
Transcription type: strict transcription. Anchor: main text 6.1, machine check four.
Cryptography: security parameters of lattice cryptography. Spectral-coordinate ob-
ject: dimension of the shortest-vector space. Transcription type: status statement; the
arithmetic structures of finite cyclic groups and lattices differ, and rigorous formulation
requires additional reduction arguments, registered as open. Anchor: main text 6.2.
Line-by-line verification method. For each row, verification has two steps: first verify
whether the transcription-type label is consistent with the main-text registration, and
then verify whether the arithmetic or fact of that row holds independently. The four
groups of application arithmetic are mutually independent; if any row is refuted, it does
not affect the validity of the other rows.
The same structure is a union property of
the transcriptions of the rows, not a premise of any single row. Rows marked as status
statements in the dictionary do not carry structural claims; removing them does not
affect the strength of the conclusion, only the breadth of coverage.
Appendix D: Explicit Derivation of the Page Time
Ratio
The model output tPage/tevap = 1−2−3/2 ≈0.646447 registered in main text 4.2 is derived
completely as follows. The derivation uses only the Hawking evaporation law and the
Bekenstein–Hawking entropy formula, plus the three explicit assumptions, and introduces
no new parameters.
40


<!-- page 41 -->

Step one: evaporation law. The literature input of Hawking radiation is the mass-loss
rate dM/dt = −K/M 2, where K is the radiation coefficient, absorbing all content of
universal constants, the radiation spectrum, and the greybody approximation.
Step two: integration. From M 2dM = −Kdt we obtain M 3(t) = M 3
0 −3Kt.
Step three: total evaporation time.
M(tevap) = 0 gives tevap = M 3
0/(3K).
After
normalization, M(t) = M0(1 −t/tevap)1/3.
Step four: entropy input. The Bekenstein–Hawking entropy is proportional to mass
squared, S = CSM 2, where CS is a coefficient related to universal constants. In the
halving condition CS cancels, so its value does not affect the result.
Step five: entropy-halving condition. S(tPage) = S0/2 is equivalent to M(tPage)2 =
M 2
0/2, that is, M(tPage) = M0/
√
2.
Step six: solve for the ratio. Substituting into step three: (1 −tPage/tevap)1/3 = 2−1/2.
Cubing both sides gives 1−tPage/tevap = 2−3/2, that is, tPage/tevap = 1−2−3/2 ≈0.646447.
The numerical value is confirmed by machine check two.
Step seven: explicit explanation of coefficient cancellation. K appears only in the
combination 3Kt; after solving for the ratio, K and M0 cancel simultaneously.
This
is the exact meaning of the ratio being independent of the radiation coefficient. This
independence is a model output rather than a physical theorem: it depends on the model
holding, not on the value of K.
List of dependency assumptions. First, continuous evaporation: the mass evolution is
treated as a smooth process, ignoring the discrete quantum steps of evaporation. Second,
no recoil: ignoring corrections to the evaporation law from radiation recoil and infalling
matter.
Third, entropy strictly proportional to mass squared: ignoring higher-order
correction terms. Different approximations in the literature give scattered values between
0.5 and 0.7, whose source is precisely the relaxation of the above three items: the greybody
factor changes the radiation-spectrum weights, recoil corrections change the effective
evaporation law, and entropy correction terms change the halving condition. This article
registers the closed-form value under the three assumptions together with a truthful
scattering statement.
Appendix E: Verification Protocol for the Honest List
Main text 7.2 declares that all theorems and machine checks in this article do not depend
on any of the three open nodes. This appendix unfolds this declaration into a step-by-step
verification table. For each substantive proposition in the main text, the verification table
registers three things: property classification, dependency set, and intersection with the
three open nodes, namely three-dimensional Navier–Stokes global regularity, the quantum
Yang–Mills mass gap, and the complete family of knot invariants. The back-connection
readings of Chapter 8 are new content of this article, and their rows are registered in the
table below; the propositions of the Chapter 9 conclusion are restatements of the rows
below and do not receive separate rows.
Main text 2.2, five definitions: property classification is model convention; dependency
set is none; intersection is empty.
Main text 3.2, mode arithmetic and eightfold compression: property classification is
closed-form arithmetic; dependency set is Appendix A machine check one; intersection is
41


<!-- page 42 -->

empty.
Main text 3.3, descriptive transcription statement: property classification is registra-
tion statement; dependency set is none, it is itself a statement; intersection is empty.
Main text 4.1, evaporation law and Page criterion: property classification is literature
fact; dependency set is literature Hawking 1975 and Page 1993; intersection is empty.
Main text 4.2, ratio 0.6464: property classification is closed-form algebra under model
assumptions; dependency set is the derivation of Appendix D and the three explicit
assumptions; intersection is empty.
Main text 4.3, spectral-gap crossing reading: property classification is model tran-
scription; dependency set is the dual-network formulation, an internal construction of
the framework; intersection is empty. Its rigorous formulation is registered as open con-
tent, and the registration does not in reverse constitute a dependence.
Main text 5.1, critical probability, giant-cluster emergence, critical exponent: property
classification is literature fact; dependency set is Grimmett 1999 and Erd˝os and R´enyi
1960; intersection is empty.
Main text 5.1, Kauffman literature assertion: property classification is literature fact;
dependency set is Kauffman 1986; intersection is empty.
Main text 5.2, six phase-diagram readings: property classification is random-sampling
machine check; dependency set is Appendix A machine check three; intersection is empty.
Main text 5.3, three-layer readings: property classification is transcription reading;
dependency set is main text 5.1 and 5.2; intersection is empty.
Main text 6.1, generator two-way classification demonstration: property classification
is finite enumeration; dependency set is Appendix A machine check four and the Euler
function, elementary number theory; intersection is empty.
Main text 6.2, status statement: property classification is registration statement;
dependency set is Diffie and Hellman 1976 and Shor 1997; intersection is empty.
Main text 7.1, description of the three open nodes: property classification is liter-
ature fact; dependency set is Fefferman 2000, Jaffe and Witten 2006, and Guth 2015;
intersection is not applicable. The list itself is a list, not a dependency of the list.
Main text 8.1, back-connection standard and the “adds no arithmetic” statement:
property classification is method-layer statement; dependency set is none, it is itself a
statement; intersection is empty.
Main text 8.2, inflation working-point readings: property classification is restatement
of closed-form arithmetic and qualitative reading; dependency set is main text 3.2, 3.3,
and Appendix A machine check one; intersection is empty.
Main text 8.3, black hole working-point readings: property classification is restatement
of closed-form algebra and model reading; dependency set is main text 4.2, 4.4, 4.6, and
Appendix D; intersection is empty.
Main text 8.4, percolation working-point readings: property classification is restate-
ment of simulation readings; dependency set is main text 5.1, 5.2, 5.3, and Appendix A
machine check three; intersection is empty.
Main text 8.5, cryptography working-point readings: property classification is restate-
ment of finite enumeration; dependency set is main text 6.1, 6.2, and Appendix A machine
check four; intersection is empty.
Main text 8.6, back-connection limit statement: property classification is registration
statement; dependency set is none, it is itself a statement; intersection is empty.
Execution of the verification protocol. To verify the declaration of 7.2, one need only
check the table row by row: whether the dependency set is complete, whether the property
42


<!-- page 43 -->

classification of each row holds, and whether the intersection of the dependency set with
the three open nodes is empty. The rows of Chapter 8 are restatements of already verified
content of Sections 3 to 6, and the emptiness of their intersections holds along with the
verification of the restated rows. If the three intersections are all empty, the declaration
passes verification. The verification does not depend on any tool outside this article: the
reproduction protocols for machine-check rows are in Appendix A, the derivation rows
are in Appendix D, and the literature rows are checked against the anchors of Appendix
B.
Boundary registration. This protocol verifies the declaration of 7.2, not the complete-
ness of the list. The unclosed contents registered in main text 7.3—finite-scale extraction
of percolation critical exponents, rigorous formulation of the lattice correspondence, rig-
orous formulation of the dual-network spectral gap, and rigorous formulation of the Page
reading beyond the semi-classical setting—are not within the scope of this table. They
persist in registered form and do not constitute any threat to the passing of verification.
The back-connection readings of Chapter 8 are not unclosed content: their dependency
sets have been registered row by row in the table above, and the intersection is empty. The
incompleteness of the list remains valid, and subsequent work may continue to register.
Appendix F: Index of Terms, Symbols, and Cross-
References
This appendix gives an index of terms, symbols, and cross-references for the whole article,
to keep the numbering of Chapters 1 to 9 and Appendices A to E consistent.
Terms and symbols are as follows.
R: resolution scale. Definition in main text 2.2, Definition 1. In the inflation sec-
tion it is the Hubble-horizon-related scale; in the black hole section it is the mass scale
parametrized by evaporation time; in the percolation section it is the joint parameter of
lattice size and occupation probability; in the cryptography section it is the order of a
finite group.
N(R): number of distinguishable states or modes at a given resolution scale R. Defi-
nition in main text 2.2, Definition 2.
Rigid kernel: the minimum number of independent generators needed for the system to
maintain an irreducible structure at resolution R. Definition in main text 2.2, Definition
3.
Annihilation indicator: the difference between the domain size and the image size
under a finite map. Definition in main text 2.2, Definition 4.
Dual-network spectral gap: the spectral gaps carried respectively by the black hole
network and the radiation network, whose crossing point is registered as the model time
of information-channel handover. Definition in main text 2.2, Definition 5.
tPage: Page time. See main text 4.2 and Appendix D.
tevap: total evaporation time. See main text 4.2 and Appendix D.
PL(p): giant-cluster fraction on a finite lattice. See main text 5.2.
pc: percolation critical probability. In two-dimensional square-lattice bond percola-
tion, pc = 1/2. See main text 5.1.
Main-text cross-references are as follows.
43


<!-- page 44 -->

Chapter 1: tasks and discipline of application.
Chapter 2: truncation coordinate
system, minimal definitions and usage conventions. Chapter 3: inflation exit, spectral
arithmetic of resolution truncation. Chapter 4: Page time of black hole evaporation, ratio
and spectral reading under the continuous evaporation model. Chapter 5: percolation
phase diagram of the origin of life, rigid kernel and critical fluctuations. Chapter 6: an-
nihilation indicator in cryptography, finite-group power maps and loss of distinguishable
points. Chapter 7: honest list of open nodes and categorical independence. Chapter 8:
back-connection to the main line, four working points of truncation necessity. Chapter
9: conclusion.
Appendix cross-references are as follows.
Appendix A: machine-check protocols and results. Machine check one corresponds to
main text 3.2, 3.5; machine check two to main text 4.2; machine check three to main text
5.2, 5.3; machine check four to main text 6.1, 6.3.
Appendix B: literature-layer source table. Corresponds to main text 3.1, 4.1, 5.1, 6.1,
6.2, 7.1.
Appendix C: spectral arithmetic transcription dictionary. Corresponds to main text
3.2, 3.3, 4.2, 4.3, 5.1, 5.2, 5.3, 6.1, 6.2.
Appendix D: explicit derivation of the Page time ratio. Corresponds to main text 4.2.
Appendix E: verification protocol for the honest list. Corresponds to main text 7.2
and 7.3.
Appendix F: index of terms, symbols, and cross-references. Corresponds to the whole
article.
Consistency verification conditions. All main-text numbering and appendix anchors
must be consistent; the meanings of terms are governed by the definitions in Chapter 2
of the main text; the transcription-type labels of Appendix C must be consistent with
the three-layer registrations of the main-text sections; the dependency sets of Appendix
E must be consistent with the registrations of Appendices A, B, and D. If any anchor has
inconsistent numbering, recheck according to the term definitions and dependency sets,
not according to the local wording.
44
