### Target word prediction:

> The user inputs the predictor variables of ngram window size,

> the program then outputs the probable target words with their respective probability.

#### Description

    usage: predict.py [-h] [-v] [-s] -m MODEL

    Example script for target word prediction based on the input predictor
    variables of ngram window size

    optional arguments:
      -h, --help               show this help message and exit
      -v, --verbose            increase output verbosity
      -s, --silent             silence all logging
      -m MODEL, --model MODEL  pre-computed model file path

### Tree Walk:

> The user inputs the predictor variables of ngram window size and amount of text to be generated.

> the program then outputs text generated from the seed input for the specified amount of text.

#### Description

    usage: tree_walk.py [-h] [-v] [-s] -m MODEL

    Example script for random tree walk based on the input predictor variables of
    ngram window size and the no of words to be generated

    optional arguments:
      -h, --help               show this help message and exit
      -v, --verbose            increase output verbosity
      -s, --silent             silence all logging
      -m MODEL, --model MODEL  pre-computed model file path


### Model Generation

> * Script which generates a model from the following methods

>    * Text Corpus and config file
>          * Config file

>              `[Trsl]`

>              `ngram_window_size   =      < no of predictor variables considered >`

>              `samples             =      < no of samples at each leaf node >`

>              `reduction_threshold =      < reduction threshold at which tree growth should be stopped >`

>              `set_filename        =      None`

>              `[Set]`

>              `no_of_clusters      =      < no of clusters to be formed from the vectors >`

>              `no_of_words         =      < no of words to be utilized for word vectorization >`

>              `word2vec_model_path =      < google binary news vector for word2vec >`


>    * Text Corpus and pre-computed sets

> * Script which loads pre-computed model

> * Menu driven program, which allows user to perform the following operations

>    * Target word prediction

>    * Random tree walk

#### Description

    usage: main.py [-h] [-v] [-s] [-m MODEL] [-c CONFIG] [-t CORPUS] [-g GROUP]

    Script used to generate models

    optional arguments:
      -h,        --help           show this help message and exit
      -v,        --verbose        increase output verbosity
      -s,        --silent         silence all logging
      -m MODEL,  --model MODEL    pre-computed model file path
      -c CONFIG, --config CONFIG  config file for the model generation
      -t CORPUS, --text CORPUS    text corpus for model generation
      -g GROUP,  --group GROUP    groups of words, pre-clustered words based on vectors [ sets ]