* What | How `command line sample`, and `-args` | What you can expect to see
* Prediction example: `$ python2 examples/predict.py`

* Tree Walk example:
> python2 examples/tree_walk.py

* Precomputed model execution with verbosity
> python2 main.py -m model/model -v

* Generating a trsl instance model with no verbosity and default configuration
> python2 main.py -t ./datasets/last_question -s

* Generating a trsl instance model with configuration specified
> python2 main.py -t ./datasets/last_question -c ./datasets/config.cfg
