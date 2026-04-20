![A proximity profile bar chart example](https://github.com/user-attachments/assets/125378f1-9dde-4f4f-845e-90afdb9e7c87)

## How to Read

For each proposal, we show its proximities with every other proposal, in the same order as they are defined.


### Bar Plot & Spider Plot

These two plots show the same data, but differently.

The bar plot shows everything at once, and the spider plot is interactive and shows only the proximities of one proposal.

> These are prototypes ; with time, hopefully, we'll streamline the proximity profile together.


### The Colored Bar

The colored bar is for the proposal's **proximity with itself**, which is why its value is always $`+1`$.

The minimum of this colored bar is the minimum possible proximity any other proposal may achieve with this proposal.

The notch is the "indistinguishable from random" proximity value for this proposal, its _relative zero_ of sorts.


### Commutativity

Since the proximity of $`A`$ and $`B`$ is the exact same as the proximity of $`B`$ and $`A`$, information is duplicated in the bar plot.


## Definition

The proximity profile is built from the geometrical distance _(the squared deviation)_ between proposals in the n-dimensional _(and euclidean and orthonormal)_ space of the ballots.

$$
proximity = (0.5 - \frac{\text{distance}}{\text{maxDistance}}) \times 2
$$

> [!TIP]
> We multiply by $`2`$, subtract to $`0.5`$ and divide by the maximum in order to ensure that proximity is defined between $`-1`$ and $`+1`$, with the following meaning:
> - $`+1`$ means that the two proposals received the exact same grades in every ballot
> - $`-1`$ means that the two proposals received extreme and opposite grades in every ballot
> - $`0`$ is indistinguishable from random _(when both proposals are random)_


We compute the geometrical distance like any squared deviation, using a generalization of Pythagoras' hypothenuse theorem:

$$
distance = \sqrt{\sum_{\forall ballots}{{(\text{grade}_{b} - \text{grade}_{a})}^2}}
$$

The maximum distance is easy to compute, as it is the diagonal of our n-hypercube.

$$
maxDistance = \sqrt{\text{amountOfBallots} \times (\text{amountOfGrades} - 1)^2}
$$


## Meaning

It shows how close _(stochastically)_ proposals are to each other in the hearts and minds of voters, I guess ?

> This is a Wiki, and you know as much as I do about this now.
> It is only the beginning.
> Do write your interpretation of this profile in here.  :)




