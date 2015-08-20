## Libraries
* [Word2Vec](http://code.google.com/p/word2vec/) - useful for set building, because of its relatedness properties
* [WordNet from NLTK](http://www.nltk.org/howto/wordnet.html) - considered for its synsets (synonyms, and semantic similarity properties), but later dropped because we found Word2Vec to be more effective; Word2Vec is language agnostic.
* ~~[NetworkX](https://networkx.github.io/)~~ - Used to construct spanning tree of words.
* [KMeans from SKLearn](http://scikit-learn.org/stable/modules/clustering.html) - Used for clustering word vectors.

## Links
+ [numpy histogram](http://docs.scipy.org/doc/numpy/reference/generated/numpy.histogram.html) to calculate the probability distribution of words in the target column
+ [Scikit learn's feature extraction](http://scikit-learn.org/stable/modules/feature_extraction.html) could be useful in counting the number of occurences of words and also tokenizing the vocabulary into numbers.
+ [Numpy select](http://docs.scipy.org/doc/numpy/reference/generated/numpy.select.html) and [Numpy where](http://docs.scipy.org/doc/numpy/reference/generated/numpy.where.html) for querying arrays.
+ [Requests Docs](http://docs.python-requests.org/en/latest/) A great example of nice and clear documentation.
+ [Time it](https://docs.python.org/2/library/timeit.html) Useful Python module to measure execution time of code 
+ [A very interesting application of Word2Vec](http://multithreaded.stitchfix.com/blog/2015/03/11/word-is-worth-a-thousand-vectors/)
+ [Hellinger Distance](https://en.wikipedia.org/wiki/Hellinger_distance) used to quantify similarity between probability distributions. Might come in handy.

## References
+ [A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278) 
+ [Efficient Estimation of Word Representations in
Vector Space](http://arxiv.org/pdf/1301.3781.pdf)
+ [Distributed Representations of Words and Phrases
and their Compositionality](http://papers.nips.cc/paper/5021-distributed-representations-of-words-and-phrases-and-their-compositionality.pdf)
+ [Word2Vec Parameter Learning Explained - Xin Rong](http://www-personal.umich.edu/~ronxin/pdf/w2vexp.pdf) - An explanation of continuous bag of words and skip-gram models used in Word2Vec