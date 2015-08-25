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
![Binary decision tree](http://i.imgur.com/7PXPpMQ.png)<br>
> <small>[Binary Decision Tree. Source: Tree based statistical language model paper](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278)</small> 

---

## Walk through the paper


* [The algorithm, as listed in the paper](https://github.com/iisc-sa-open/trsl/wiki/The-Algorithm)
    * [Set Construction](https://github.com/iisc-sa-open/trsl/wiki/Set-Construction) - the mechanism suggested in the paper, and why it is computationally intensive.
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