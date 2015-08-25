The original paper suggests a simple approach to constructing sets to be used for asking questions. 

> 1. Let S be empty.
2. Insert into S the x ∈ X which leads to the greatest
reduction in the average conditional entropy. If no x
∈ X leads to a reduction, make no insertion.
3. Delete from S any member x, if so doing leads to a
reduction in the average conditional entropy.
4. If any insertions or deletions were made to S , return
to Step 2.

The computation of average conditional entropy for a question is in itself a computationally intensive task. Therefore, computing this every time a new word is inserted doesn't seem feasible. Later, the paper suggests inserting and removing hand made groups of words instead of words.

> The sets were predefined to represent grammatical classes such as days of the week, months, nouns, verbs, etc. The classes were of differing coarseness and overlapped

But it still seems a hard task for a large vocabulary and also building word groups by hand would require the skill of a linguist, and ofcourse a lot of person hours.