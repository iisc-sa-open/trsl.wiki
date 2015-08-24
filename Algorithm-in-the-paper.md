## As defined in the Paper
The central idea of the algorithm is to ask questions of the form 'Is the previous word a verb?' or 'Is the 5th previous word a noun?' at the internal nodes of the tree and arrive at a probability distribution on the vocabulary for the next word that is going to be uttered. More formally, questions of the form Xi ∈ Si? Where Xi (i = 1,2,3,4...,m) called the predictor variables indicate the random discrete variable being questioned and m is the size of the memory(number of previous words) with which we decide to build our model and Si denotes a set of words. The paper reasons that this model will be atleast as good as the trigram model, because the trigram model can be also be represented in the form of a tree with questions like 'Is the previous word wi?' or 'Is the second to last word wj?' 

The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes *`li`* in the decision tree which can be computed as <br>
![Average Entropy](http://i.imgur.com/aAzCXCc.png) --- (1) <br>
where Hi(Y) is the entropy of the distribution associated with leaf li and Pr{li} is the probability of visiting leaf li.

The entropy at each of the leaf nodes can be computed as <br>
![Leaf entropy](http://i.imgur.com/ClbCjrF.png) --- (2)<br>
where V is the size of the vocabulary, and Pr { wj | li } is the probability that word wj will be the next word spoken given that the immediate word history leads to leaf li.

The tree-growing algorithm given by the paper is as follows<br>
>1. Let c be the current node of the tree. Initially, c is the root.
2. For each predictor variable Xi , ( i = 1, 2, ... m ) ,
find the set Si which minimizes the average conditional
entropy at node c <br>
![Average conditional entropy](http://i.imgur.com/T64fH9Z.png) -- (3)<br>
3. Determine which of the m questions derived in Step
2 leads to the lowest entropy. Let this be question k , i.e.,<br>
![](http://i.imgur.com/qqZV0cM.png) -- (4)<br>
4. The reduction at node c due to question k is <br>
![](http://i.imgur.com/0kJGsTg.png) -- (5)<br>
where <br>
![](http://i.imgur.com/NDpEeXu.png) -- (6)<br>
If this reduction is "significant" store question k, create two descendant nodes, c1 and c2,  corresponding to the conditions Xi ∈ Si and Xi ∉ Si and repeat Steps 2-4 for each of the new nodes separately.

The original paper suggests a simple greedy approach to constructing the sets to be used for asking questions in step 2 of the algorithm above (Si) 

>1. Let S be empty.
2. Insert into S the x ∈ X which leads to the greatest
reduction in the average conditional entropy. If no x
∈ X leads to a reduction, make no insertion.
3. Delete from S any member x, if so doing leads to a
reduction in the average conditional entropy.
4. If any insertions or deletions were made to S , return
to Step 2.

The computation of average conditional entropy for a question is in itself a computationally intensive task. Therefore, computing this every time a new word is inserted doesn't seem feasible for large vocabularies. Later, the paper suggests inserting and deleting hand made groups of words instead of words in the set construction algorithm.

>The sets were predefined to represent grammatical classes such as days of the week, months, nouns, verbs, etc. The classes were of differing coarseness and overlapped; many words belonged to several classes. For example, “July” belonged to the class of months, the class of nouns, as well as its own class, the class of “July,” which contained only that one word. Adding groups of words simultaneously allows set construction to proceed more rapidly.

But constructing sets this way still seemed like a computationally hard task for a large vocabulary and also building word groups by hand would require a lot of man hours and linguistic expertise which our team lacked.

We considered [Word Net](https://wordnet.princeton.edu/) a curated web of words which can be used to retrieve Syn sets (Synonym sets) of words. But Wordnet ignores functional categories such as prepositions and also, we thought that this would make this process of getting groups of words language dependent, as Wordnet isn't available for many languages. 

So we had a need for constructing word groups in a language agnostic way, computationally. We found a solution in [Word2Vec](https://code.google.com/p/word2vec/) which gives us word vectors with interesting properties which we experimented with. We finally arrived at a process to find disjoint(non overlapping) groups of semantically similar words from a given vocabulary. Our experiments and the process we decided to use can be found [here](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec).