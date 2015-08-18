The original paper talks about a couple of flaws in the trigram model for predicting the next word in a speech recognition task. It assumes that the probability distribution of the next word mostly depends on
the previous two words.
![Trigram assumption equation.](http://i.imgur.com/LhPjv1V.png)
 
This assumption is flawed. As we can see from the image below. We lose a lot of useful information
about the context by limiting the memory to only a very few previous words.
![Google Search Prediction using a short memory.](http://i.imgur.com/1kK1cZb.png)
Also, sentences that are functionally equivalent can fall into different equivalence classes with this approach. Trying to increase the memory can reduce the number of samples in each equivalence class because a longer sequence of words may not occur very frequently. Thus the model will start mirroring the 
training text.
