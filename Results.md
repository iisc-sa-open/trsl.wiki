# Results & Observations
We captured some metrics to see if we can spot a pattern, and also captured the actual output of the algorithm. These are list below

## Set-entropy based algorithm.
For details on this topic, refer to https://github.com/iisc-sa-open/trsl/wiki/Algorithm-in-the-implementation#word-space-vs-set-space

* Mapping Average Entropy <-> Level or Depth of the tree - the tree is constructed by asking questions based on sets ( does a word belong to a set of adjectives ). The [sets are constructed](https://github.com/iisc-sa-open/trsl/wiki/Word2Vec), keeping a cluster size in mind. The intention was to understand if there is a correlation between the number of clusters, the depth of the tree, and the average entropy. 

  * 50 clusters, 70 reduction, 8851 vocabulary

    ![setspace-8851w-50c-70red](https://github.com/iisc-sa-open/trsl/wiki/images/50c.png)

  * 100 clusters, 70 reduction, 8851 vocabulary

    ![setspace-8851w-100c-70red](https://github.com/iisc-sa-open/trsl/wiki/images/100c.png)

  * 500 clusters, 8851 vocabulary

    ![setspace-8851w-500c-100red](https://github.com/iisc-sa-open/trsl/wiki/images/500c.png)


* Depth v/s No of Fragment Indices

  * 500 clusters, 100 reduction, 8851 vocabulary, 10 samples

    ![10sam-setspace-8851w-500c-100red](http://i.imgur.com/ouHBhqH.png)

* No of Nodes v/s Level

  * 50 clusters, 70 reduction, 8851 vocabulary

    ![setspace-8851w-50c-70red](http://i.imgur.com/QglaNWz.png)

  * 100 clusters, 70 reduction, 8851 vocabulary

    ![setspace-8851w-100c-70red](http://i.imgur.com/GCuNKMk.png)

* Random Tree Walk
  
  Corpus utilized is a collection of all the inaugural speeches given by the US President since the 1700's

  ![Tree Walk1](http://i.imgur.com/BF1Ob24.png)

  ![Tree Walk2](http://i.imgur.com/U9gXEMc.png)

* Prediction

  Corpus utilized is a collection of all the inaugural speeches given by the US President since the 1700's

  ![Predict](http://i.imgur.com/A1qXZpJ.png)