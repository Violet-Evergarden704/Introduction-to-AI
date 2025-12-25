# Lec6: Alpha-Beta Pruning, Expectimax and Monte Carlo Tree Search
## Alpha-Beta Pruning
![1762391377709](image/lec6/1762391377709.png)
Just choose an $\alpha$ and we could prune $n$'s children at certain conditions.
Pruning the children of MAX is symmetric, just use $\beta$ be the best value MIN can get.

If we see a good enough value first, we might prune very fast.
If not, we might have to open up all its children.
With perfect ordering, we could decrease the depth of the tree by half, while might still too big for some cases.

This is an example of metareasoning.

## Resource Limits
When we get to the bottom of the tree, we can use our utility function to get its value.
While in real life, we can't search to leaves.
Solution: set an estimate limit and search to the limited depth
Use an **evaluation function** instead of utility function for these un-terminated nodes.
Try to estimate these numbers.

And so we can't guarantee this to be optimal
More layers make a big difference.

## Evaluation Function
Ideal function: return the actual minimax value of this state(not practical, can get only if we run the whole minimax which is impossible)
In practice: estimate how good this state is, usually a weighted linear sum of features.
![1763607464459](image/lec6/1763607464459.png)

Recall the heuristic function, they both take in a state and output a number.
Heuristic: how many steps am i away from the goal? Cost?
Evaluation: the minimax value of finishing the tree from this particular state.

Evaluation function design can be quite free-form, even not necessarily a linear function.
While a perfect evaluation function never exists, the deeper in the tree the evaluation function is buried, the less the quality of the evaluation function matters

An important example of the tradeoff between complexity of features and complexity of computation

## Expectimax
Now **uncertainty** comes. The opposite is making mistakes, not optimal all the time.
Uncertain outcomes controlled **by chance**, not an adversary.
![1763608852586](image/lec6/1763608852586.png)
We can't always use min nodes cuz the opposite is not playing optimally.
Use chance nodes to replace.
The chance nodes do not choose the worst outcome, but an average outcome weighted by probability.
That is, min node computes min utility value of its children, chance node computes **expected utility value** of its children.

Minimax is simply a special case of expectimax.
Minimizer nodes are simply chance nodes that assign a probability of 1 to their lowest-value child and probability 0 to all other children.

![1766626483890](image/lec6/1766626483890.png)
Need to mention that expectimax trees cannot be pruned using alpha-beta pruning.

## Mixed Layer Types
