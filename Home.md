* [Introduction](#introduction)
 * [Trigram Model](#trigram-model)
 * [Decision Tree](#decision-tree)
* [Walk through the paper](#walk-through-the-paper)
 * [Set construction implications](#set-construction-implications)
* [Implementing the algorithm](#implementing-the-algorithm)
 * [Additional considerations](#additionally)
    * [Set construction options](#set-construction-options)
    * [Stopping Criteria options](#stopping-criteria-options)
    * [Word based entropy](#word-based-entropy)
    * [Set based entropy](#set-based-entropy)
    * [Set and Word based entropy](#set-and-word-based-entropy)
* [Results](#results)
* [Future Work](#future-work)
* [References](#references)

---

## Introduction
**trsl**, pronounced `tre-sell`, is an implementation of the paper [Tree based statistical language model](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278). This is referred to as _the paper_ through this wiki.
> A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer

This implementation is based on the [Python](http://python.org/) programming language.

#### Trigram model
The original paper talks about a couple of flaws in the trigram model for predicting the next word in a speech recognition task. The trigram model assumes that the probability distribution of the next word mostly depends on the previous two words.
![Trigram assumption equation.](https://github.com/iisc-sa-open/trsl/wiki/images/trigram-equation.png)<br>
> [Trigram equation. Source: Tree based statistical language model paper](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278) 

This trigram model assumption is flawed. As we can see from the image below. We lose a lot of useful information
about the context by limiting the memory to only a very few previous words.
![Google Search Prediction using a short memory.](https://github.com/iisc-sa-open/trsl/wiki/images/trigram-issue.png)
> Google Search Prediction using a short memory model

Also, sentences that are functionally equivalent can fall into different equivalence classes with this approach. Trying to increase the memory can reduce the number of samples in each equivalence class because a longer sequence of words may not occur very frequently. Thus the model will start mirroring the 
training text.

#### Decision Tree
For the reasons stated above, the paper suggests a language model that is based on decision trees. Decision trees are a way of minimizing the entropy (a measure of the uncertainty in deciding on an event ) through asking a series of questions on some data that is available. An intuitive explanation about entropy can be found [here.](http://danielwilkerson.com/)

A Decision tree where the answers are always binary is shown here. <br>
![Binary decision tree](https://github.com/iisc-sa-open/trsl/wiki/images/decision-tree.png)<br>
> [Binary Decision Tree. Source: Tree based statistical language model paper](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278) 

---

## Walk through the paper
The central idea of the algorithm is to ask questions of the form 'Is the previous word a verb?' or 'Is the 5th previous word a noun?' at the internal nodes of the tree and arrive at a probability distribution on the vocabulary for the next word that is going to be uttered. More formally, questions of the form `Xi ∈ Si`? Where `Xi (i = 1,2,3,4...,m)` called the predictor variables indicate the random discrete variable being questioned and `m` is the size of the memory (number of previous words) with which we decide to build our model and `Si` denotes a set of words. The paper reasons that this model will be at least as good as the trigram model, because the trigram model can be also be represented in the form of a tree with questions like 'Is the previous word `wi`?' or 'Is the second to last word `wj`?' 

* **Step 1: Average Entropy**: The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes `li` in the decision tree which can be computed as in the equation below. `Hi(Y)` is the entropy of the distribution associated with leaf `li` and `Pr{li}` is the probability of visiting leaf `li`. <br>
![Average Entropy](https://github.com/iisc-sa-open/trsl/wiki/images/step-1-avg-entropy.png)<br>

* **Step 2: Leaf Entropy**: The entropy at each of the leaf nodes can be computed as below. `V` is the size of the vocabulary, and `Pr { wj | li }` is the probability that word `wj` will be the next word spoken given that the immediate word history leads to leaf `li`. <br>
![Leaf entropy](https://github.com/iisc-sa-open/trsl/wiki/images/leaf-entropy-eqn-2.png) 

* **Step 3: Tree construction**: The tree construction algorithm, as in the paper, is as follows:
    * Let `c` be the current node of the tree. Initially, `c` is the root.
    * For each predictor variable `Xi , ( i = 1, 2, ... m )`, find the set `Si` which minimizes the average conditional entropy at node `c` <br>
      ![Average conditional entropy](https://github.com/iisc-sa-open/trsl/wiki/images/step-3.png)
    * __Step 4__: Determine which of the `m` questions derived in Equation 3 leads to the lowest entropy. Let this be question `k`<br>
    ![Step 4](https://github.com/iisc-sa-open/trsl/wiki/images/step-4.png)
    * __Step 5 & 6__: The reduction at node `c` due to question `k` is listed below. If this reduction is "significant" store question `k`, create two descendant nodes, `c1` and `c2`,  corresponding to the conditions `Xi ∈ Si` and `Xi ∉ Si` and repeat _Step 2 to 4_ for each of the new nodes separately. <br>
    ![Step 5](https://github.com/iisc-sa-open/trsl/wiki/images/step-5.png)<br>
    ![Step 6](https://github.com/iisc-sa-open/trsl/wiki/images/step-6.png)
    
* **Set construction**: The original paper suggests a simple greedy approach to constructing the sets to be used for asking questions in Equation 2 of the algorithm above - `Si` 
    1. Let `S` be empty.
    2. Insert into `S` the `x ∈ X` which leads to the greatest reduction in the average conditional entropy. If no `x∈ X` leads to a reduction, make no insertion.
    3. Delete from `S` any member `x`, if doing so leads to a reduction in the average conditional entropy.
    4. If any insertions or deletions were made to `S` , return to _Step ii_.

### Set construction implications
The computation of average conditional entropy for a question is in itself a computationally intensive task. Therefore, computing this every time a new word is inserted doesn't seem feasible for large vocabularies. Later, the paper suggests inserting and deleting hand made groups of words instead of words in the set construction algorithm.

>The sets were predefined to represent grammatical classes such as days of the week, months, nouns, verbs, etc. The classes were of differing coarseness and overlapped; many words belonged to several classes. For example, “July” belonged to the class of months, the class of nouns, as well as its own class, the class of “July,” which contained only that one word. Adding groups of words simultaneously allows set construction to proceed more rapidly.

But constructing sets this way still seemed like a computationally hard task for a large vocabulary and also building word groups by hand would require a lot of man hours and linguistic expertise which our team lacked.

We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 

So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://code.google.com/p/word2vec/) which gives us word vectors with interesting properties which we experimented with. We finally arrived at a process to find disjoint (non-overlapping) groups of semantically similar words from a given vocabulary. Our experiments and the process we decided to use listed in the following section.

----

## Implementing the algorithm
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

#### Set construction based on Word2Vec
* __Why Word2Vec?__<br>
* Helps achieve semantic relatedness, which is a metric defined over a set of documents or terms, where the idea of distance between them is based on the likeness of their meaning or semantic content as opposed to similarity which can be estimated regarding their syntactical representation, i.e [ cut & knife, words that occur in the same context ]
* It is language agnostic, but requires a large corpus to be trained on to achieve good results

* __Skip gram__: Skip gram is a neural network model, which takes one word and gives the context around this word. It works using back propagation, and as a side effect produces word vectors which we can cluster to obtain semantically similar groups of words.<br>
![Skip gram](https://github.com/iisc-sa-open/trsl/wiki/images/skip-gram_NNLM_architecture.150216.jpg) <br>
> [Source: Gabor Melli's Research Knowledge Base](http://www.gabormelli.com/RKB/File:skip-gram_NNLM_architecture.150216.jpg)

* __Word Vector properties__
![Word2Vec King & Queen Analogy](https://github.com/iisc-sa-open/trsl/wiki/images/king-queen.gif) <br>
> [Source: 'A Word is Worth a Thousand Vectors', by Chris Moody](http://multithreaded.stitchfix.com/blog/2015/03/11/word-is-worth-a-thousand-vectors/)

#### Clustering word vectors
* __K-Means based clustering__: We resorted to K-Means to form groups of words from the word vectors.
* K-means from scikit-learn [number of random centroid inits = 20, Euclidean distance measure]
* Many cluster sizes were tried (50, 75, 100, 150, 500), results were better when the sets were more homogeneous (semantically), comparatively larger sets performed better in reducing entropy faster as we step down the levels in the tree.
* Here a couple of interesting word clusters generated by clustering Word2Vec vectors using K-means
```
cluster1 = "fabric, leather, fleece, velvet, silk, fabrics, 
            wool, satin, cloth"
cluster2 = "coleman, miller, ellis, gilbert, bradford, rick, 
            greene, dave, lucas, bobby, sox, joseph..."
```

##### Minimum Spanning tree based clustering (abandoned approach)
We took 800 most common words from [here](https://github.com/first20hours/google-10000-english) and constructed a complete graph using `1-cosine similarity` distance measure between each pair of word vectors. We computed a minimum spanning tree for this complete graph and then chose a threshold and removed all edges that had a distance measure more than this threshold. The connected components in the graph were now considered as a word groups.
We abandoned this approach, because of the following:
* There were only few connected components formed, with only few nodes in them.
* Obtaining the threshold was a problem.
* Most of the nodes were clustered in 1 component, rest of the components were very small size.

The images below are a few interesting parts of the minimum spanning tree formed.
![Word2Vec [Semantic Relatedness]](https://github.com/iisc-sa-open/trsl/wiki/images/mst-1.png)
> Semantic relatedness - nodes represent words

![Word2Vec[Semantic-Relatedness]](https://github.com/iisc-sa-open/trsl/wiki/images/mst-2.png)
> Semantic relatedness - nodes represent words

#### Additionally
##### Set construction options
* We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 
* So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec)

##### Stopping Criteria options
* Reduction from parent [ not utilized now ]
  If the child node has a reduction greater than a certain reduction threshold, then the node is split, else
  the node is not split.
* Reduction from root - If the difference of the entropy of the root and the sum of all probabilistic entropy of all leaf nodes is greater than a certain reduction threshold then the leaf node with the highest reduction is chosen and split.
* Number of Samples - If the node has greater than a certain number of samples, only then split to child nodes is allowed. Number of samples is the frequency of occurrences of all the words in the ngram table, for a predictor variable `Xi` that satisfies the question (`Xi belongs to Si`) and likewise for the ones that do not satisfy the question (`Xi does not belong to Si`)

### Set and Word based entropy
##### Word based entropy
* Utilization of word space for the algorithm will produce a probability distribution of the probable target word at the leaf node, this causes the predictions and tree walk to start mirroring the corpus, this requires the corpus to be really large to produce any feasible generic predictions, besides higher the predictor variable size utilized, lower the no of target variables which are actually followed by all those predictor variables.

##### Set based entropy
* Utilization of set space for the same algorithm, causes the trsl to predict at the end of traversal, the set which is most probable rather than a specific word. This incorporates a lot of generality for the prediction  however this is a feasible solution if only the sets are homogeneous, and the words in the set can be used interchangeably without violating the grammatical structure of the sentence.
* Possibly the set space utilization of the algorithm might help us detect grammatical structure of the language if the sets are tagged by their respective parts of speech.

##### Set and Word based entropy
* Utilization of the set space for the same algorithm causing the trsl to produce a probability distribution of sets over the leaf node, selecting the set and traversing through the corpus again to produce a word probability over this set will probably give us the advantages of both the techniques, incorporating generality for obtaining a homogeneous generic set at the leaf node, and computing the word probability over this set, to obtain the word probability based on any corpus not necessarily the same to obtain word predictions
* Building the tree over a large generic corpus using set space, and applying word space over the set achieved based on a specific domain can improve the results of predictions for that domain while maintaining some amount of generality.

----
## Results
### Measurements, and Heuristics
We measured, and tuned the following:
* Input parameters – number sentences in the corpus, ngram, number of sets, size of vocabulary
* Measurements – number of leaf nodes in the tree, entropy at root node, Depth at which there is a 30%, and 60% reduction in entropy from the root node

![Explore Trsl Data](https://github.com/iisc-sa-open/trsl/wiki/images/trsl_pc.png)
To make sense of the data, we used a data exploration tool called ['Parallel Coordinates'](http://bl.ocks.org/jasondavies/1341281). 
[Explore the data here](https://cdn.rawgit.com/iisc-sa-open/trsl/master/visualization/index.html)


### Random Tree Walk
Corpus: Collection of all the inaugural speeches given by the US President since the 1700's

> 2015-08-03 05:49:14,255 INFO Depth Reached: 87
u'humanity never brought this upon as constitution found them the the direction and discipline of the church if state authorities acknowledged by which several religious societies which aborginal inhabitants of these countries i may regarded with the commiseration their history inspires endowed with the faculties and the rights of men breathing an ardent love of'

> 2015-08-03 05:52:10,558 INFO Depth Reached: 33
u'one day we shall not try to placate an aggressor by the false and wicked bargain of trading honor the security of americans have just free men remember that from the final choice a soldier's pack is neither heavy a burden as a prisoner's chains 3 knowing and not a united states be is strong'
```

### Prediction
Corpus: Collection of all the inaugural speeches given by the US President since the 1700's

```
Enter predictor words to predict the next:
but you must look within
Ten most likely words:[(u'the', 0.15789473), (u'them', 0.0526315), (u'men', 0.0526315), 
(u'accession', 0.0526315), (u'accession', 0.0526315), (u'it', 0.0526315), (u'normalcy', 0.0526315), 
(u'soverenignty', 0.0526315), (u'aspect', 0.0526315), (u'beseems', 0.0526315), (u'one', 0.0526315)]

Enter predictor words to predict the next:
our enemies have always made
Ten most likely words:[(u'.', 0.2058823), (u'the', 0.0882352), (u'to', 0.0735294), (u'is', 0.0441176), 
(u'of', 0.0441176), (u'as', 0.0294117), (u'are', 0.0294117), (u'have', 0.0294117), (u'we', 0.0294117), 
(u'u that', 0.0294117)]

```

----

## Future work
* Build Word2Vec training datasets and pre-computed models for Indian languages
* Pylons - the paper suggests the need for asking composite questions, at every node in the decision tree, and how Pylons can help there.
* Smoothing word probabilities on leaf nodes - again, as suggested by the paper
* Non-disjoint sets - build sets which have some intersection, vs the current implementation's disjoint sets. We believe this may improve the prediction of the target event. The means to be adopted to build such sets are:
    * Using Agglomerative clustering on Word Vectors
    * Using [UnsuPOS](http://wortschatz.uni-leipzig.de/~cbiemann/software/unsupos/)

-----
  
## References
#### Libraries
* [Word2Vec](http://code.google.com/p/word2vec/) - useful for set building, because of its relatedness properties
* [WordNet from NLTK](http://www.nltk.org/howto/wordnet.html) - considered for its synsets (synonyms, and semantic similarity properties), but later dropped because we found Word2Vec to be more effective; Word2Vec is language agnostic.
* ~~[NetworkX](https://networkx.github.io/)~~ - Used to construct spanning tree of words.
* [KMeans from SKLearn](http://scikit-learn.org/stable/modules/clustering.html) - Used for clustering word vectors.

#### Links
+ [numpy histogram](http://docs.scipy.org/doc/numpy/reference/generated/numpy.histogram.html) to calculate the probability distribution of words in the target column
+ [Scikit learn's feature extraction](http://scikit-learn.org/stable/modules/feature_extraction.html) could be useful in counting the number of occurences of words and also tokenizing the vocabulary into numbers.
+ [Numpy select](http://docs.scipy.org/doc/numpy/reference/generated/numpy.select.html) and [Numpy where](http://docs.scipy.org/doc/numpy/reference/generated/numpy.where.html) for querying arrays.
+ [Requests Docs](http://docs.python-requests.org/en/latest/) A great example of nice and clear documentation.
+ [Time it](https://docs.python.org/2/library/timeit.html) Useful Python module to measure execution time of code 
+ [A very interesting application of Word2Vec](http://multithreaded.stitchfix.com/blog/2015/03/11/word-is-worth-a-thousand-vectors/)
+ [Hellinger Distance](https://en.wikipedia.org/wiki/Hellinger_distance) used to quantify similarity between probability distributions. Might come in handy.

#### References
+ [A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278) 
+ [Efficient Estimation of Word Representations in
Vector Space](http://arxiv.org/pdf/1301.3781.pdf)
+ [Distributed Representations of Words and Phrases
and their Compositionality](http://papers.nips.cc/paper/5021-distributed-representations-of-words-and-phrases-and-their-compositionality.pdf)
+ [Word2Vec Parameter Learning Explained - Xin Rong](http://www-personal.umich.edu/~ronxin/pdf/w2vexp.pdf) - An explanation of continuous bag of words and skip-gram models used in Word2Vec