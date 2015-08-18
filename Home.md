### What?
**trsl**, pronounced `tre-sell`, is an implementation of the paper [Tree based statistical language model](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278): 
> A Tree-Based Statistical Language Model for Natural Language Speech Recognition (1989) by L R Bahl, P F Brown, P V de Souza, R L Mercer

This implementation is based on Python, and we intend to contribute the finished work to one of the open-source natural language toolkits. The [NLTK project](http://www.nltk.org/) is a good space to put this in.

### Why?

The original paper talks about a couple of flaws in the trigram model for predicting the next word in a speech recognition task. It assumes that the probability distribution of the next word mostly depends on
the previous two words.
![Trigram assumption equation.](http://i.imgur.com/LhPjv1V.png)
 
This assumption is flawed. As we can see from the image below. We lose a lot of useful information
about the context by limiting the memory to only a very few previous words.
![Google Search Prediction using a short memory.](http://i.imgur.com/1kK1cZb.png)
Also, sentences that are functionally equivalent can fall into different equivalence classes with this approach. Trying to increase the memory can reduce the number of samples in each equivalence class because a longer sequence of words may not occur very frequently. Thus the model will start mirroring the 
training text.

### Decision Tree
For the reasons stated in the previous section, the original paper suggests a language model that is based on decision trees. Decision trees are a way of minimizing the entropy (a measure of the uncertainty in deciding on an event ) through asking a series of questions on some data that is available. An intuitive explanation about entropy can be found [here.](http://danielwilkerson.com/)

A Decision tree where the answers are always binary is shown here. <br>
![Binary decision tree](http://i.imgur.com/7PXPpMQ.png)


### The Original Algorithm
The central idea is to ask questions of the form 'Is the previous word a verb?' or 'Is the 5th previous word a noun?' at the internal nodes of the tree and arrive at a probability distribution for the next word. More formally, questions of the form Xi ∈ Si? Where Xi (i = 1,2,3,4...,m) called the predictor variables indicate the word being questioned (Xm is the previous word.), m is the size of the memory with which we decide to build our model and Si denotes a set of words.

The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes *`li`* in the decision tree which can be computed as <br>
![Average Entropy](http://i.imgur.com/aAzCXCc.png) <br>
where Hi(Y) is the entropy of the distribution associated with leaf li and Pr{li} is the probability of visiting leaf li.

The entropy at each of the leaf nodes can be computed as ![Leaf entropy](http://i.imgur.com/ClbCjrF.png)
where V is the size of the vocabulary, and Pr { wj | li } is the probability that word wj will be the next word spoken given that the immediate word history leads to leaf li.

#### Steps from the original paper
1. Let c be the current node of the tree. Initially, c is the root which contains the entire training text.
2. For each predictor variable Xi , ( i = 1, 2, ... m ) ,
find the set Si which minimizes the average conditional
entropy at node c <br>
![Average conditional entropy](http://i.imgur.com/T64fH9Z.png)<br>
3. Determine which of the m questions derived in Step
2 leads to the lowest entropy. Let this be question k , i.e.,
<br>![](http://i.imgur.com/qqZV0cM.png)<br>
4. The reduction at node c due to question k is <br>
![](http://i.imgur.com/0kJGsTg.png) <br>
where <br>
![](http://i.imgur.com/NDpEeXu.png)<br>
If this reduction is "significant" store question k, create two descendant nodes, c1 and c2,  corresponding to the conditions of the answer to the question being Yes or no. The training data is also fragmented accordingly for further questions that will be asked on c1 and c2.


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