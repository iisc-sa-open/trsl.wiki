### What is this?
**trsl**, pronounced `tre-sell`, is an implementation of the paper [Tree based statistical language model](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278): 
> A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer

This implementation is based on Python, and we intend to contribute the finished work to one of the open-source natural language toolkits. The [NLTK project](http://www.nltk.org/) is a good space to put this in.

## Table of Contents
* [Introduction to the paper](https://github.com/iisc-sa-open/trsl/wiki/Introduction)
  * Why this algorithm? (Trigrams and their limitation, in text prediction)
  * The need for decision trees
* [The primary steps in the algorithm](https://github.com/iisc-sa-open/trsl/wiki/The-Algorithm)
* [Set Construction](https://github.com/iisc-sa-open/trsl/wiki/Set-Construction)
    * Why it is a problem, mechanism suggested in the paper
    * What we did, and why
    * Demo
      * [Word2Vec](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec) (relatedness)
      * Word2Vec (synonyms)
* [Tweaks to the algorithm](https://github.com/iisc-sa-open/trsl/wiki/Tweaks-to-the-algorithm)
    * The need to make the tree NOT mirror the text
    * Entropy on the set space
    * Stopping criterion
* [Results](https://github.com/iisc-sa-open/trsl/wiki/Results/)
   * Demo Tree walk
   * Graphs and observations
* Future work
   * Build Word2Vec training datasets and pre-computed models for Indian languages
   * Pylons
   * Smoothing word probabilities on leaf nodes
   * Non-disjoint sets 
      * Using Agglomerative clustering on Word Vectors
      * Using [UnsuPOS](http://wortschatz.uni-leipzig.de/~cbiemann/software/unsupos/)
* [Development Process based on github](https://github.com/iisc-sa-open/trsl/wiki/Libraries,-Links,-and-References)
  * Code
  * Wiki
  * Discussions on [Gitter](https://gitter.im/iisc-sa-open)
* [Libraries, links and references](https://github.com/iisc-sa-open/trsl/wiki/Libraries,-Links,-and-References)
* Open up for questions / discussions