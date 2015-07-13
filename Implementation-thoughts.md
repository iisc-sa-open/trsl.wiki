### Thoughts regarding the implementation specifics, which are still unclear
* parent probability distribution becomes child distribution, partitioned data considered only down the level
* check leaf distribution and determine if significant or not [ threshold -> statistical? how many levels ] [ if less than 0.5 bit stop there ]
* nouns, verbs, -> grammar classification
* htk grammar specific [ certain seq, word group -> fixed finite state machine [ CFG ] ]
* sphinx [ allows grammar spec ] -> english predefined Heuris[ probably multiple ]
* topic model -> document structuring [ classify documents ] [ LDA ]
* stemming is necessary [ look at them uniquely  [removal of word]]
* Smoothing -> [less freq so prob dist might not be computed] [ smooth current level based on root level probability (convex combination) ]

* 2 levels of clustering [ accuracy  as you go down the level ]
  * level1 broad categories [verb, adverb, adjective?]
  * level2 tree spanning in words used in past or future tense

###Libraries we might need to use
* [Word2Vec](http://code.google.com/p/word2vec/)
* [WordNet from NLTK](http://www.nltk.org/howto/wordnet.html)
* [NetworkX](https://networkx.github.io/) 