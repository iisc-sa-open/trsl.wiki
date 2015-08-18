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
For the reasons stated in the previous section, the original paper suggests a language model that is based on decision trees. Decision trees are a way of minimizing the entropy (the uncertainty in predicting an event ) through asking a series of questions on some data that is available.
 
![Binary decision tree](http://i.imgur.com/7PXPpMQ.png)

### The Original Algorithm
