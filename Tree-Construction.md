## Tree Construction

### Stopping Criteria

* Reduction from parent [ not utilized now ]

  If the child node has a reduction greater than a certain reduction threshold, then the node is split, else
  the node is not split.

* Reduction from root

  If the difference of the entropy of the root and the sum of all probabilistic entropy of all leaf nodes
  is greater than a certain reduction threshold then the leaf node with the highest reduction is chosen
  and split.

* No of Samples

  If the node has greater than a certain number of samples, only then the split forming this node is allowed.
  No of samples is given by the frequency of occurrences of all the words in the ngram table under Xi
  that satisfy the question asked (Xi belongs to Si) and likewise for the ones that do not satisfy the same


## Word space vs Set space

### Word space

* Utilization of word space for the algorithm will produce a probability distribution of the probable target word at the leaf node, this causes the predictions and tree walk to start mirroring the corpus, this requires the corpus to be really large to produce any feasible generic predictions, besides higher the predictor variable size utilized, lower the no of target variables which are actually followed by all those predictor variables.

### Set space

* Utilization of set space for the same algorithm, causes the trsl to predict at the end of traversal, the set which is most probable rather than a specific word. This incorporates a lot of generality for the prediction  however this is a feasible solution if only the sets are homogeneous, and the words in the set can be used interchangeably without violating the grammatical structure of the sentence.

* Possibly the set space utilization of the algorithm might help us detect grammatical structure of the language if the sets are tagged by their respective parts of speech.

### Set space and Word space

* Utilization of the set space for the same algorithm causing the trsl to produce a probability distribution of sets over the leaf node, selecting the set and traversing through the corpus again to produce a word probability over this set will probably give us the advantages of both the techniques, incorporating generality for obtaining a homogeneous generic set at the leaf node, and computing the word probability over this set, to obtain the word probability based on any corpus not necessarily the same to obtain word predictions

* Building the tree over a large generic corpus using set space, and applying word space over the set achieved based on a specific domain can improve the results of predictions for that domain while maintaining some amount of generality.