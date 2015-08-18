* Introduction to the paper or the ideas in the paper
  * Why this paper/algo (Trigrams and their limitation, in text prediction)
  * The need for decision trees
  * The primary steps or equations in the paper (enumerate 6 steps, with some description)
  * Set construction
    * Why it is a problem, mechanism suggested in the paper
    * What we did, and why
    * Demo
      * Word2Vec (relatedness)
      * Word2Vec (synonyms)
  * Tree construction
    * The need to make the tree NOT mirror the text
    * Stopping criterion
    * Demo
      * Tree walk (word probability mirroring text when using word prob, whereas with set prob the mirroring is reduced)
* Future work
* Development Process, based on Github
  * Code
  * Wiki
  * Discussion on Gitter
* Open up for questions / discussions

***



Tree based statistical language model

* Trigram
	* Assumption: Pr {wi | w1, w2, w3 .... wi} ~= Pr {wi | wi -1, wi - 2}
	* Weaknesses: 
		* Loss of useful information before wi-2,
			* Google search prediction screenshot demonstrating this weakness 
		* Functionally equivalent histories are fragmented into different equivalence classes

***

* Decision trees
	* TV Show - What's My line? Guess a person's aoccupation by asking only yes/no questions like 'Do you interact with many people on a daily basis?'
	* Questions of the form Xi belongs to Si are asked at each node and the data is fragmented on a yes/no basis which gives a binary tree
	* Atleast as good as Trigram, since a trigram model can be represented as a tree.
	* Seeks to minimize the average entropy across the leaf nodes. [ Exquation 5 from paper   ] 
	* Entropy at a leaf node. [Equation 6 from paper ]
	* Tree growing algorithm.
	* Set construction algorithm.
		* Combinatorial Explosion
	* The paper uses hand made sets for their implementation[  requires a lot of man hours]
		* Alternative: Word net [ restricted to english, curated list that doesn't include a lot of words ] [ Sets based on semantic relatedness  - words to replace a word while still keeping the meaning of the sentence ]
	* Determination of sets in a language agnostic way
		* Word2Vec [ sets based on semantic relatedness - cut & knife, words that occur in the same context]
			* Skipgram
			* Demo Analogy task [King - Queen]
			* Demo odd one out using cosine similarity
			* Minimum Spanning tree using (1 - cosine similarity) as distance measure
				* Show images
			* K-means using scikit-learn [number of random centroid inits = 20, Euclidean distance measure]
				* Show a few sets
	* The move from Entropy on words to Entropy on sets
		* Change in the Equation 
		* Word entropy captures probabilities only for words seen in training. Set entropy gives us flexibility to add new similar words into the sets after training.
		* There is a limitation in the decision tree that it needs to be re-trained to fit a different topic.
		* Working with set entropies could be a solution to this.
		* Observation from graphs. More number of sets -> Faster reduction in entropy [show graph] because there is more homogeneity in sets in terms of being able to replace a word in a set with another word in the set in a sentence and not change the meaning
	* Stopping criterion [ number of samples to prevent overfitting ]
	* Results
		* Random tree walk
* Future Work
	* Build Word2Vec training datasets and pre-computed models for Indian languages
	* Pylons
	* Smoothing word probabilities on leaf nodes
	* non-disjoint sets 
		* Using Agglomerative clustering
		* Using Unsupos
