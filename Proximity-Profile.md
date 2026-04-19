## Definition

The proximity profile is built from the geometrical distance _(the squared deviation)_ between proposals in the n-dimensional _(and euclidean and orthonormal)_ space of the ballots.

$$
proximity = (0.5 - \frac{\text{distance}}{\text{maxDistance}}) \times 2
$$

> [!TIP]
> We multiply by $`2`$, subtract to $`0.5`$ and divide by the maximum in order to ensure that proximity is defined between $`-1`$ and $`+1`$, with the following meaning:
> - $`+1`$ means that the two proposals received the exact same grades in every ballot
> - $`-1`$ means that the two proposals received extreme and opposite grades in every ballot
> - $`0`$ is indistinguishable from random


We compute the geometrical distance like any squared deviation, using a generalization of Pythagoras' hypothenuse:

$$
distance = \sqrt{\sum_{\forall ballots}{{(\text{grade}_{b} - \text{grade}_{a})}^2}}
$$

The maximum distance is easy to compute, as it is the diagonal of our n-hypercube.

$$
maxDistance = \sqrt{\text{amountOfBallots} \times (\text{amountOfGrades} - 1)^2}
$$


## Meaning

It shows how close proposals are to each other in the hearts of voters, I guess ?

> This is a Wiki, and you know as much as I do about this now.
> It is only the beginning.
> Do write your interpretation of this profile in here.  :)




