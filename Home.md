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
* Tweak to the algorithm - Entropy on set distribution
* Tree construction
    * The need to make the tree NOT mirror the text
    * Stopping criterion
    * Demo
      * Tree walk (word probability mirroring text when using word prob, whereas with set prob the mirroring is reduced)
* Future work
    	* Build Word2Vec training datasets and pre-computed models for Indian languages
	* Pylons
	* Smoothing word probabilities on leaf nodes
	* Non-disjoint sets 
		* Using Agglomerative clustering
		* Using Unsupos
* Development Process, based on Github
  * Code
  * Wiki
  * Discussion on Gitter
* Open up for questions / discussions

***
	* Set construction algorithm.
		* Combinatorial Explosion
	* The move from Entropy on words to Entropy on sets
		* Change in the Equation 
		* Word entropy captures probabilities only for words seen in training. Set entropy gives us flexibility to add new similar words into the sets after training.
		* There is a limitation in the decision tree that it needs to be re-trained to fit a different topic.
		* Working with set entropies could be a solution to this.
		* Observation from graphs. More number of sets -> Faster reduction in entropy [show graph] because there is more homogeneity in sets in terms of being able to replace a word in a set with another word in the set in a sentence and not change the meaning
	* Stopping criterion [ number of samples to prevent overfitting ]
	* Results
		* Random tree walk