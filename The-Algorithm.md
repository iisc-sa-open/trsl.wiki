The central idea of the algorithm is to ask questions of the form 'Is the previous word a verb?' or 'Is the 5th previous word a noun?' at the internal nodes of the tree and arrive at a probability distribution for the next word. More formally, questions of the form Xi ∈ Si? Where Xi (i = 1,2,3,4...,m) called the predictor variables indicate the random discrete variable being questioned and m is the size of the memory with which we decide to build our model and Si denotes a set of words. The paper reasons that this model will be atleast as good as the trigram model, because the trigram model can be also be represented in the form of a tree with questions like 'Is the previous word wi?' or 'Is the second to last word wj?' 

The Algorithm seeks to minimize the probabilistic average entropy across all the leaf nodes *`li`* in the decision tree which can be computed as <br>
![Average Entropy](http://i.imgur.com/aAzCXCc.png) <br>
[source](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278)<br>
where Hi(Y) is the entropy of the distribution associated with leaf li and Pr{li} is the probability of visiting leaf li.

The entropy at each of the leaf nodes can be computed as <br>
![Leaf entropy](http://i.imgur.com/ClbCjrF.png) <br>
[source](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=32278)<br>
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
