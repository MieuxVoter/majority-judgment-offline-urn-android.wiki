
The point of proportional representation is to give each candidate a percentage according to their merit, so that they may split a finite resource. _(assembly seats, money, time…)_

![image](https://github.com/user-attachments/assets/c546fe90-6316-4e56-baf6-12945a872f5d)

## Goals

- **backwards-compatible**: identity with uninominal in case of extreme polarization
- **robust**: my "lower" judgments don't affect my favorite candidate(s) _(no "cheating" incentive)_
- **holistic**: use all cast judgments, one way or another
- **exact**: no approximation
- **deterministic**: no random
- **scalable**: reasonably computable for billions of judges
- **simple**: elementary arithmetic

## Trigger Warning

The following is, as best as we could, written in natural language.
We also provide the symbolic equivalent in the language of mathematics.

But sometimes, we'll just drop a formula.  _Don't panic!_

> If you know how to improve or clarify this, contributions are welcome.  :)


## Algorithms

### The MJ-Score Algorithm

> This algorithm was discovered by Marc Paraire in 2024.

The idea is to compute a scalar merit value using a signed basis technique:

```mermaid
flowchart TD

Score>Scalar Merit]
Start((Start))
ForLoop{loop once <br> per grade left <br> in the set <br> eg. 6 times }
End((End))

BaseShift[Count Amount of Judges]
ComputeMedian[Compute Median Grade]
ComputeDecisionScore[Compute Decision Score]
Regrade[Regrade median <br> into current grade]

Start --> ComputeMedian
ForLoop --> |end| End
ForLoop --> |loop| BaseShift
End -.- |read| Score
ComputeMedian -.- | add | Score
ComputeMedian --> ForLoop
ComputeDecisionScore -.- | add | Score
ComputeDecisionScore --> Regrade
BaseShift -.- | multiply | Score
BaseShift --> ComputeDecisionScore
Regrade --> ForLoop
```

That scalar merit value gets higher as the merit profile it is computed from gets a better ranking at Majority Judgment.

The distribution of the scalar merit over all possible merit profiles looks like this:

![A plot curve descending in waves, showing the scalar merit distribution.](https://github.com/user-attachments/assets/d3fd7162-bedf-45b3-b12d-488fa3501c3e")

> [!WARNING]
> This algorithm is isomorphic with Majority Judgment, but is neither _robust to polarization_ nor _backwards-compatible_.

The proportion $`P_i`$ a proposal $`i`$ gets is computed relatively to the scalar merits of other proposals like so:

$$
P_i = \frac{\text{Scalar Merit}_i}{\sum_{\forall j}{\text{Scalar Merit}_j}}
$$

Hence, giving the lowest grade to any proposal but my favorite will minimize the divisor and therefore will maximize the proportion my favorite gets.  _(not robust to polarization)_


### The Osmotic Favoritism Algorithm

#### Glossary

- **Voter**: Also called a Judge, this is the person who decides.
- **Candidate**: Also called a Proposal, this is what's being judged, what receives Grades emitted by Voters.
- **Grade**: One of the available Grades for the Poll, eg: Excellent, Good, To Reject…
- **Judgment**: A Grade given to a Candidate by a Voter.
- **Ballot**: The collection of Judgments emitted by a single Voter.  There should be one Judgment per Candidate in each Ballot.

---

Let $`n`$ be the total amount of voters, and therefore also the total amount of ballots.
Let $`\mathbb{B}`$ be the set of ballots $\beta$.

```math
\mathbb{B} = \{ \beta_i \mid i \in [\![1, n]\!] \}
```
```math
n = | \mathbb{B} |
```

Let $`p`$ be the total amount of candidates.
Let $`\{ C_{k} \mid k \in [\![1, p]\!] \}`$ be the set of candidates.


Let's call _`acceptation threshold`_ the grade below which the judge rejects the candidate.

> It usually is the grade _`Passable`_.


Let's call _`rejection grade`_ any grade below the _acceptation threshold_.

Conversely, let's call _`acceptation grade`_ any grade above or equal to the _acceptation threshold_.

Let's call _`rejection ballot`_ any ballot whose grades are **all** _rejection grades_.

Let's call _`acceptation ballot`_ any ballot holding at least **one** _acceptation grade_.

> Therefore, any ballot is either an _acceptation ballot_ or a _rejection ballot_.

---
![image](https://github.com/user-attachments/assets/0236da0e-d783-4562-a307-df6d15f67467)
---

Let $`\mathbb{B}_{k}^{\star}`$ be the set of ballots whose highest acceptation grade (if any) was given to the candidate $`C_k`$. 

Let's call them the _`favoritism ballots`_ of $`C_k`$.

Conversely, let $`\mathbb{B}_{k}^{\diamond}`$ be the set of ballots whose highest acceptation grade (if any) was **not** given to the candidate $`C_k`$.

Let's call them the _`preference ballots`_ of $`C_k`$.

Therefore, a ballot is either a _favoritism ballot_ or a _preference ballot_ of any given candidate.

```math
\mathbb{B}_{k}^{\star} \cap \mathbb{B}_{k}^{\diamond} = \emptyset\ \ \forall k
```
```math
\mathbb{B}_{k}^{\star} \cup \mathbb{B}_{k}^{\diamond} = \mathbb{B}\ \ \forall k
```

#### Step 1: Compute the initial, favoritism proportions using only the favoritism ballots

Let's count the _favoritism ballots_ for each candidate $`C_k`$ to establish an initial, favoritism proportion $`P_{k}^{\star}`$ :

```math
P_{k}^{\star} = \frac{| \mathbb{B}_{k}^{\star} |}{\sum_{\forall k^{\prime}}{| \mathbb{B}_{k^{\prime}}^{\star} |}}
```

The purpose of the denominator is to ensure that proportions are normalized, that is:

```math
\sum_{\forall k}{P_{k}^{\star}} = 1
```

---
![grumpy cat meme](https://github.com/user-attachments/assets/38305b85-8d44-40d2-9b82-0e7f9449af95)
---

#### Step 2: For each unordered pair of candidates, compute how much of their proportion should seep from one to the other, using only the preference ballots

Let $`C_a`$ and $`C_b`$ be the two candidates of a pair, with initial proportions $`P_a^{\star}`$ and $`P_b^{\star}`$, as computed in step $`1`$.

Let $`\mathbb{B}_{ab}^{\diamond}`$ be the subset of all ballots where neither $`C_a`$ nor $`C_b`$ has received the highest acceptation grade of the ballot.

```math
\mathbb{B}_{ab}^{\diamond} = \mathbb{B}_{a}^{\diamond} \cap \mathbb{B}_{b}^{\diamond}
```

Let $`J_a^{\beta_i}`$ and $`J_b^{\beta_i}`$ be the judgments regarding respectively $`C_a`$ and $`C_b`$, in a ballot $`\beta_i`$.

Let $`\mathbb{B}_{ab}^{\diamond a}`$ be the subset of $`\mathbb{B}_{ab}^{\diamond}`$ where $`J_a^{\beta_i} > J_b^{\beta_i}`$

Let $`\mathbb{B}_{ab}^{\diamond b}`$ be the subset of $`\mathbb{B}_{ab}^{\diamond}`$ where $`J_a^{\beta_i} < J_b^{\beta_i}`$

---

Compute the seeping intent from $`C_a`$ to $`C_b`$:

```math
\delta_{a→b} = \frac{| \mathbb{B}_{ab}^{\diamond b} | - | \mathbb{B}_{ab}^{\diamond a} |}{n(p-1)}
```

Compute the seeping amount:

```math
\Delta_{a→b} = \delta_{a→b} \times P_{a}^{\star}\ \ \ \ \text{if}\ \ \ \ \delta_{a→b} \gt 0
```
```math
\Delta_{a→b} = \delta_{a→b} \times P_{b}^{\star}\ \ \ \ \text{if}\ \ \ \ \delta_{a→b} \lt 0
```
> We can see that $`\Delta_{a→b} + \Delta_{b→a} = 0`$, as it should to conserve merit.

---

#### Step 3: Finally, compute the new proportions by applying the preferential osmoses

```math
P_{k} = P_{k}^{\star} + \sum_{\forall k^{\prime} \ne k}{\Delta_{k^{\prime}→k}}
```

#### Done !

See the [Kotlin implementation of the algorithm](https://github.com/MieuxVoter/majority-judgment-offline-urn-android/blob/feat-proportional-representation/app/src/main/java/com/illiouchine/jm/service/OsmosisRepartitor.kt).


> [!WARNING]
> This algorithm is _robust to polarization_ and _backwards-compatible_ but not _isomorphic with Majority Judgment_.


