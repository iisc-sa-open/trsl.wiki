**trsl**, pronounced `tre-sell`, is an implementation of the paper [Tree based statistical language model](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278): 
> A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer

This implementation is based on Python, and we intend to contribute the finished work to one of the open-source natural language toolkits. The [NLTK project](http://www.nltk.org/) is a good space to put this in.

----

## Table of Contents
* Background [context](https://github.com/iisc-sa-open/trsl/wiki/Introduction) - Trigrams and their limitation in text prediction, and the need for decision trees. This is described in the paper too.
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