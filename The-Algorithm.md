## As defined in the Paper
The central idea of the algorithm is to ask questions of the form 'Is the previous word a verb?' or 'Is the 5th previous word a noun?' at the internal nodes of the tree and arrive at a probability distribution on the vocabulary for the next word that is going to be uttered. More formally, questions of the form Xi ∈ Si? Where Xi (i = 1,2,3,4...,m) called the predictor variables indicate the random discrete variable being questioned and m is the size of the memory(number of previous words) with which we decide to build our model and Si denotes a set of words. The paper reasons that this model will be atleast as good as the trigram model, because the trigram model can be also be represented in the form of a tree with questions like 'Is the previous word wi?' or 'Is the second to last word wj?' 

The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes *`li`* in the decision tree which can be computed as <br>
![Average Entropy](http://i.imgur.com/aAzCXCc.png) --- (1) <br>
where Hi(Y) is the entropy of the distribution associated with leaf li and Pr{li} is the probability of visiting leaf li.

The entropy at each of the leaf nodes can be computed as <br>
![Leaf entropy](http://i.imgur.com/ClbCjrF.png) --- (2)<br>
where V is the size of the vocabulary, and Pr { wj | li } is the probability that word wj will be the next word spoken given that the immediate word history leads to leaf li.

The tree-growing algorithm given by the paper is as follows<br>
>1. Let c be the current node of the tree. Initially, c is the root.
2. For each predictor variable Xi , ( i = 1, 2, ... m ) ,
find the set Si which minimizes the average conditional
entropy at node c <br>
![Average conditional entropy](http://i.imgur.com/T64fH9Z.png) -- (3)<br>
3. Determine which of the m questions derived in Step
2 leads to the lowest entropy. Let this be question k , i.e.,<br>
![](http://i.imgur.com/qqZV0cM.png) -- (4)<br>
4. The reduction at node c due to question k is <br>
![](http://i.imgur.com/0kJGsTg.png) -- (5)<br>
where <br>
![](http://i.imgur.com/NDpEeXu.png) -- (6)<br>
If this reduction is "significant" store question k, create two descendant nodes, c1 and c2,  corresponding to the conditions Xi ∈ Si and Xi ∉ Si and repeat Steps 2-4 for each of the new nodes separately.

The original paper suggests a simple greedy approach to constructing the sets to be used for asking questions in step 2 of the algorithm above (Si) 

>1. Let S be empty.
2. Insert into S the x ∈ X which leads to the greatest
reduction in the average conditional entropy. If no x
∈ X leads to a reduction, make no insertion.
3. Delete from S any member x, if so doing leads to a
reduction in the average conditional entropy.
4. If any insertions or deletions were made to S , return
to Step 2.

The computation of average conditional entropy for a question is in itself a computationally intensive task. Therefore, computing this every time a new word is inserted doesn't seem feasible for large vocabularies. Later, the paper suggests inserting and deleting hand made groups of words instead of words in the set construction algorithm.

>The sets were predefined to represent grammatical classes such as days of the week, months, nouns, verbs, etc. The classes were of differing coarseness and overlapped; many words belonged to several classes. For example, “July” belonged to the class of months, the class of nouns, as well as its own class, the class of “July,” which contained only that one word. Adding groups of words simultaneously allows set construction to proceed more rapidly.

But constructing sets this way still seemed like a computationally hard task for a large vocabulary and also building word groups by hand would require a lot of man hours and linguistic expertise which our team lacked.

We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 

So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://code.google.com/p/word2vec/) which gives us word vectors with interesting properties which we experimented with. We finally arrived at a process to find disjoint(non overlapping) groups of semantically similar words from a given vocabulary. Our experiments and the process we decided to use can be found [here](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec).

## As per current implementation
1. Set Construction - Given the vocabulary `V` that we obtain from the training text, we group `V` into `n` semantically similar, non-overlapping sets of words. Let us call this function as `build_sets`. 
Therefore, `build_sets(V) = {S1, S2, S3, ... Sn}` -- (7) 

2. Let our memory (number of previous words we consider) be `m`. We eliminate all punctuation from the training text except the period, which we considered as a word. We also eliminate any sentences that have less than `m+1` words. Let us call this processed training text as `T`. We obtain sample sequences of words by using a sliding window of length `m+1` on `T`, stopping at sentence boundaries(period) and restarting at the start of the next sentence. Let us call the set of sample sequences that we obtain here as `word_seqs`.

   Example:
   m = 2

   **Training text:** 

     w1 w2 w3 w4. w5 w6 w7.

   **Sample sequences:**

   Sample Sequence 1 = w1 w2 w3

   Sample Sequence 2 = w2 w3 w4

   Sample Sequence 3 = w3 w4 .

   Sample Sequence 4 = w5 w6 w7

   Sample Sequence 5 = w6 w7 .

   The `i`th word from each of the sample sequences  where i = 1, 2 ,3 ... , m is represented by a variable `Xi`. These are the predictor variables mentioned in step 2 of the algorithm original algorithm mentioned in the paper. Let the `m+1`th word in the sample sequences be represented by another variable called `Target`.
 
  
3. We move away from the original algorithm a little after this point. Using the sets from (7), we replace each word in `word_seqs` by the index of the set which contains the word. Let us call the output of this process as `set_seqs`, since the identity of words is replaced by the identity of the set they belong to. Because of this change, the Entropy at each leaf node `lj` is now modified from (2) to be

   ![Modified leaf entropy](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20H_%7Bl_%7Bj%7D%7D%28Y%29%3D%20-%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Clog_%7B2%7D%5CPr%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%5C%7D%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%288%29)

4. We store `set_seqs` in the root of the tree we want to build and the probability of reaching the root is set to 1.

5. Let `L` be the set of current leaf nodes in the tree which initially contains only the root node. For each node `lj` in `L`, find the predictor variable `Xi` (i = 1, 2, 3, ... m) and index `k` (k = 1, 2, 3, ... n) of a set `Sk` from (7) which minimizes the average conditional entropy at `lj`, which is modified from (3) as

   ![Modified Average Conditional Entropy](https://latex.codecogs.com/gif.latex?%5Cdpi%7B150%7D%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5Cmid%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%3F%22%29%3D%20%5Cnewline%20-%5CPr%5C%7BX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%3D%20k%5E%7Bl_%7Bj%7D%7D%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%2CX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%20%5Cnewline%20%5Ccdot%5Clog_%7B2%7D%5CPr%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%2C%20X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%5Cnewline%20-%20%5CPr%5C%7BX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%20%3D%20s%5Cmid%20l_%7Bj%7D%2CX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%20%5Cnewline%20%5Ccdot%5Clog_%7B2%7D%5CPr%5C%7BTarget%20%3D%20s%5Cmid%20l_%7Bj%7D%2C%20X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%289%29)

6. Determine the leaf node `lsplit` at which the question asked leads to lowest average conditional entropy.
    ![Modified argmin](https://latex.codecogs.com/png.latex?%5Cdpi%7B150%7D%20l_%7Bsplit%7D%20%3D%20%5Cunderset%7Bj%7D%7Bargmin%7D%5C%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5C%20%7C%5C%20%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%5C%20%3D%5C%20k%5E%7Bl_%7Bj%7D%7D%3F%22%29%5C%20%5C%20%5C%20%2810%29)

7. Partition `set_seqs` at `lsplit` into sample sequences where `Xi = k` and `Xi != k`<br>
   **if** both these partitions contain more than a particular number of sample sequences that we call `min_samples`, 

   * Make two child nodes of lsplit, lsplit1 and lsplit2 and store the respective partitions of set_seqs in lsplit into them.

   * Store the question `Xi ∈ Sk` into `lsplit`.

   * Remove `lsplit` from `L`, add `lsplit1` and `lsplit2` into `L`

   * Go to step 5 

   **else** 

   &nbsp; &nbsp; &nbsp; stop tree growing.

8. Since we have stored questions of the form `Xi ∈ Sk` in the internal nodes of the tree thus built, we can traverse the tree with the sample sequences in `word_seqs` obtained in step 2 of the implementation and reach different leaf nodes. In doing so, we can measure the relative frequencies of the `Target` word of the sample sequences that reach their respective leaf nodes and consequently obtain a probability distribution on the vocabulary at each leaf node which serves as our prediction.  

<!--6. The reduction at lj because of a question Xi = k ? is given as

    ![Modified Reduction](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20R_%7Bl_%7Bj%7D%7D%28X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%2C%20k%5E%7Bl_%7Bj%7D%7D%29%3D%20H_%7Bl_%7Bj%7D%7D%28Y%29%20-%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5Cmid%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%3D%20k%5E%7Bl_%7Bj%7D%7D%3F%22%5C%20%29%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%2810%29)
-->  