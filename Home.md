* [Introduction](#introduction)
* [Walk through the paper](#walk-through-the-paper)
    * Set Construction
* Implementing the algorithm
* Results
* Future Work
* Development process
* References

---

## Introduction
**trsl**, pronounced `tre-sell`, is an implementation of the paper [Tree based statistical language model](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278). This is referred to as _the paper_ through this wiki.
> A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer

This implementation is based on the [Python](http://python.org/) programming language.

### Trigram model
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

* **Average Entropy**: The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes `li` in the decision tree which can be computed as in the equation below. `Hi(Y)` is the entropy of the distribution associated with leaf `li` and `Pr{li}` is the probability of visiting leaf `li`. <br>
![Average Entropy](http://i.imgur.com/aAzCXCc.png)<br>
> Equation 1: Calculate Average Entropy

* **Leaf Entropy**: The entropy at each of the leaf nodes can be computed as below. `V` is the size of the vocabulary, and `Pr { wj | li }` is the probability that word `wj` will be the next word spoken given that the immediate word history leads to leaf `li`. <br>
![Leaf entropy](https://github.com/iisc-sa-open/trsl/wiki/images/leaf-entropy-eqn-2.png) 
> Equation 2: Calculate leaf entropy

* **Tree construction**: The tree construction algorithm, as in the paper, is as follows:
    * Let `c` be the current node of the tree. Initially, `c` is the root.
    * For each predictor variable `Xi , ( i = 1, 2, ... m )`, find the set `Si` which minimizes the average conditional entropy at node `c` <br>
      ![Average conditional entropy](http://i.imgur.com/T64fH9Z.png)<br>
      > Equation 3: Average conditional entropy
    * Determine which of the `m` questions derived in Equation 3 leads to the lowest entropy. Let this be question `k`<br>
    ![Equation 4](http://i.imgur.com/qqZV0cM.png)<br>
    > Equation 4: Lowest entropy questions
    * The reduction at node `c` due to question `k` is listed below. If this reduction is "significant" store question `k`, create two descendant nodes, `c1` and `c2`,  corresponding to the conditions `Xi ∈ Si` and `Xi ∉ Si` and repeat Equations 2 to 4 for each of the new nodes separately. <br>
    ![Equation 5](http://i.imgur.com/0kJGsTg.png)<br>
    > Equation 5
    ![](http://i.imgur.com/NDpEeXu.png)<br>
    > Equation 6
    
* **Set construction**: The original paper suggests a simple greedy approach to constructing the sets to be used for asking questions in Equation 2 of the algorithm above - `Si` 
    1. Let `S` be empty.
    2. Insert into `S` the `x ∈ X` which leads to the greatest reduction in the average conditional entropy. If no `x∈ X` leads to a reduction, make no insertion.
    3. Delete from `S` any member `x`, if doing so leads to a reduction in the average conditional entropy.
    4. If any insertions or deletions were made to `S` , return to Step 2.

### Set construction implications
The computation of average conditional entropy for a question is in itself a computationally intensive task. Therefore, computing this every time a new word is inserted doesn't seem feasible for large vocabularies. Later, the paper suggests inserting and deleting hand made groups of words instead of words in the set construction algorithm.

>The sets were predefined to represent grammatical classes such as days of the week, months, nouns, verbs, etc. The classes were of differing coarseness and overlapped; many words belonged to several classes. For example, “July” belonged to the class of months, the class of nouns, as well as its own class, the class of “July,” which contained only that one word. Adding groups of words simultaneously allows set construction to proceed more rapidly.

But constructing sets this way still seemed like a computationally hard task for a large vocabulary and also building word groups by hand would require a lot of man hours and linguistic expertise which our team lacked.

We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 

So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://code.google.com/p/word2vec/) which gives us word vectors with interesting properties which we experimented with. We finally arrived at a process to find disjoint(non overlapping) groups of semantically similar words from a given vocabulary. Our experiments and the process we decided to use can be found [here](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec).


----





* [Tweaks to the algorithm](https://github.com/iisc-sa-open/trsl/wiki/Tweaks-to-the-algorithm)
    * Set construction OR [What we did to obtain word groups, and why](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec)
    * The need to make the tree NOT mirror the training corpus
    * Implement 'Entropy on the set space', versus dealing with the entropy of the word space (as suggested by the paper)
    * Stopping criterion - at what point do we stop constructing the tree? 
* [Results](https://github.com/iisc-sa-open/trsl/wiki/Results/)
* Future work
   * Build Word2Vec training datasets and pre-computed models for Indian languages
   * Pylons - the paper suggests the need for asking composite questions, at every node in the decision tree, and how Pylons can help there.
   * Smoothing word probabilities on leaf nodes - again, as suggested by the paper
   * Non-disjoint sets - build sets which have some intersection, vs the current implementation's disjoint sets. We believe this may improve the prediction of the target event. The means to be adopted to build such sets are:
      * Using Agglomerative clustering on Word Vectors
      * Using [UnsuPOS](http://wortschatz.uni-leipzig.de/~cbiemann/software/unsupos/)
* [Development Process is centred around github](https://github.com/iisc-sa-open/trsl/wiki/Libraries,-Links,-and-References)
  * Code - is contained in this [repository](https://github.com/iisc-sa-open/trsl)
  * Wiki - to capture work in progress, and usable documentation
  * Discussions on [Gitter](https://gitter.im/iisc-sa-open) - this helped with communication, and working remotely.
* [Libraries, links and references](https://github.com/iisc-sa-open/trsl/wiki/Libraries,-Links,-and-References)