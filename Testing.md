## Testing strategies
+ A language modelling challenge set of almost complete senences from [Microsoft](http://research.microsoft.com/apps/pubs/default.aspx?id=164170)

## Running the currently existing test
python2 tests/tests.py
with argument 
-v - Verbose logging
-s - No logging

The ngram window size and the the corpus to train on 
is specified in tests.py

After training, the test takes (ngram window size - 1) number of words and gives the 
probability distribution of the next word in a loop

## External files used for generating sets
+ [Vocabulary file](https://drive.google.com/file/d/0B08EScGNCpQpSU1FSzBLekJOLUU/view?usp=sharing)
+ [Vector file](https://drive.google.com/file/d/0B08EScGNCpQpQ0RMV2hzNy1xa00/view?usp=sharing)