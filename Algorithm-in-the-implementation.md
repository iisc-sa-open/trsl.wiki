1. Set Construction - Given the vocabulary `V` that we obtain from the training text, we group `V` into `n` semantically similar, non-overlapping sets of words. Let us call this function as `build_sets`. 
Therefore, `build_sets(V) = {S1, S2, S3, ... Sn}` -- (7) 

2. Let our memory (number of previous words we consider) be `m`. We eliminate all punctuation from the training text except the period, which we considered as a word. We also eliminate any sentences that have less than `m+1` words. Let us call this processed training text as `T`. We obtain sample sequences of words by using a sliding window of length `m+1` on `T`, stopping at sentence boundaries(period) and restarting at the start of the next sentence. Let us call the set of sample sequences that we obtain here as `word_seqs`.
    * Let's consider a value for m: `m = 2`
    * Training text: `w1 w2 w3 w4. w5 w6 w7`
    * Sample sequences / sentences
        * Sample Sequence 1 = `w1 w2 w3`
        * Sample Sequence 2 = `w2 w3 w4`
        * Sample Sequence 3 = `w3 w4`
        * Sample Sequence 4 = `w5 w6 w7`
        * Sample Sequence 5 = `w6 w7`
    * The `i`th word from each of the sample sequences  where `i = 1, 2 ,3 ... m` is represented by a variable `Xi`. These are the predictor variables mentioned in step 2 of the algorithm original algorithm mentioned in the paper. Let the `m+1`th word in the sample sequences be represented by another variable called `Target`.  

3. We move away from the original algorithm a little after this point. Using the sets from (7), we replace each word in `word_seqs` by the index of the set which contains the word. Let us call the output of this process as `set_seqs`, since the identity of words is replaced by the identity of the set they belong to. Because of this change, the Entropy at each leaf node `lj` is now modified from (2) to be
   ![Modified leaf entropy](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20H_%7Bl_%7Bj%7D%7D%28Y%29%3D%20-%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Clog_%7B2%7D%5CPr%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%5C%7D%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%288%29)

4. We store `set_seqs` in the root of the tree we want to build and the probability of reaching the root is set to 1.

5. Let `L` be the set of current leaf nodes in the tree which initially contains only the root node. For each node `lj` in `L`, find the predictor variable `Xi` (i = 1, 2, 3, ... m) and index `k` (k = 1, 2, 3, ... n) of a set `Sk` from (7) which minimizes the average conditional entropy at `lj`, which is modified from (3) as
   ![Modified Average Conditional Entropy](https://latex.codecogs.com/gif.latex?%5Cdpi%7B150%7D%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5Cmid%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%3F%22%29%3D%20%5Cnewline%20-%5CPr%5C%7BX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%3D%20k%5E%7Bl_%7Bj%7D%7D%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%2CX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%20%5Cnewline%20%5Ccdot%5Clog_%7B2%7D%5CPr%5C%7BTarget%3Ds%5Cmid%20l_%7Bj%7D%2C%20X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%3Dk%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%5Cnewline%20-%20%5CPr%5C%7BX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5Cmid%20l_%7Bj%7D%5C%7D%5Ccdot%20%5Csum_%7Bs%3D1%7D%5E%7Bn%7D%5CPr%20%5C%7BTarget%20%3D%20s%5Cmid%20l_%7Bj%7D%2CX_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%20%5Cnewline%20%5Ccdot%5Clog_%7B2%7D%5CPr%5C%7BTarget%20%3D%20s%5Cmid%20l_%7Bj%7D%2C%20X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%5Cneq%20k%5E%7Bl_%7Bj%7D%7D%5C%20%5C%7D%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%289%29)

6. Determine the leaf node `lsplit` at which the question asked leads to lowest average conditional entropy.
    ![Modified argmin](https://latex.codecogs.com/png.latex?%5Cdpi%7B150%7D%20l_%7Bsplit%7D%20%3D%20%5Cunderset%7Bj%7D%7Bargmin%7D%5C%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5C%20%7C%5C%20%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%5C%20%3D%5C%20k%5E%7Bl_%7Bj%7D%7D%3F%22%29%5C%20%5C%20%5C%20%2810%29)

7. Partition `set_seqs` at `lsplit` into sample sequences where `Xi = k` and `Xi != k`<br>
   * **if** both these partitions contain more than a particular number of sample sequences that we call `min_samples`, 
       * Make two child nodes of lsplit, lsplit1 and lsplit2 and store the respective partitions of set_seqs in lsplit into them.
       * Store the question `Xi ∈ Sk` into `lsplit`.
       * Remove `lsplit` from `L`, add `lsplit1` and `lsplit2` into `L`
       * Go to step 5 
   * **else** 
       * stop growing the tree.

8. Since we have stored questions of the form `Xi ∈ Sk` in the internal nodes of the tree thus built, we can traverse the tree with the sample sequences in `word_seqs` obtained in step 2 of the implementation and reach different leaf nodes. In doing so, we can measure the relative frequencies of the `Target` word of the sample sequences that reach their respective leaf nodes and consequently obtain a probability distribution on the vocabulary at each leaf node which serves as our prediction.  
<!--6. The reduction at lj because of a question Xi = k ? is given as

    ![Modified Reduction](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20R_%7Bl_%7Bj%7D%7D%28X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%2C%20k%5E%7Bl_%7Bj%7D%7D%29%3D%20H_%7Bl_%7Bj%7D%7D%28Y%29%20-%20%5Cbar%7BH%7D_%7Bl_%7Bj%7D%7D%28Y%5Cmid%22X_%7Bi%7D%5E%7Bl_%7Bj%7D%7D%20%3D%20k%5E%7Bl_%7Bj%7D%7D%3F%22%5C%20%29%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%2810%29)
--> 

----

# Additionally
## Set construction options
* We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 
* So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec)

## Stopping Criteria options
* Reduction from parent [ not utilized now ]
  If the child node has a reduction greater than a certain reduction threshold, then the node is split, else
  the node is not split.
* Reduction from root - If the difference of the entropy of the root and the sum of all probabilistic entropy of all leaf nodes is greater than a certain reduction threshold then the leaf node with the highest reduction is chosen and split.
* Number of Samples - If the node has greater than a certain number of samples, only then split to child nodes is allowed. Number of samples is the frequency of occurrences of all the words in the ngram table, for a predictor variable `Xi` that satisfies the question (`Xi belongs to Si`) and likewise for the ones that do not satisfy the question (`Xi does not belong to Si`)

## Word space vs Set space
### Word space
* Utilization of word space for the algorithm will produce a probability distribution of the probable target word at the leaf node, this causes the predictions and tree walk to start mirroring the corpus, this requires the corpus to be really large to produce any feasible generic predictions, besides higher the predictor variable size utilized, lower the no of target variables which are actually followed by all those predictor variables.

### Set space
* Utilization of set space for the same algorithm, causes the trsl to predict at the end of traversal, the set which is most probable rather than a specific word. This incorporates a lot of generality for the prediction  however this is a feasible solution if only the sets are homogeneous, and the words in the set can be used interchangeably without violating the grammatical structure of the sentence.
* Possibly the set space utilization of the algorithm might help us detect grammatical structure of the language if the sets are tagged by their respective parts of speech.

### Set space and Word space
* Utilization of the set space for the same algorithm causing the trsl to produce a probability distribution of sets over the leaf node, selecting the set and traversing through the corpus again to produce a word probability over this set will probably give us the advantages of both the techniques, incorporating generality for obtaining a homogeneous generic set at the leaf node, and computing the word probability over this set, to obtain the word probability based on any corpus not necessarily the same to obtain word predictions
* Building the tree over a large generic corpus using set space, and applying word space over the set achieved based on a specific domain can improve the results of predictions for that domain while maintaining some amount of generality.

