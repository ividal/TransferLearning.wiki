# Welcome to the Transfer Learning 101 workshop.

It is meant to get you started with two tools: a functional retraining script and Tensorboard to observe what that training is doing.

Follow these steps... or tinker as you will and ask away. Up to you!

## 1. Check your paths

* You have cloned (or downloaded and unzipped) the code in this repo. Notice the root folder will be TransferLearning (i.e. the parent of tf_files).

* You have downloaded a compressed [Mobilenets](https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet_v1.md) model into your $HOME/.keras/models directory, which is where tk.keras (Tensorflow's high-level API & framework will look for it). We can work with the highest accuracy one: [this one](https://github.com/fchollet/deep-learning-models/releases/download/v0.6/mobilenet_1_0_224_tf_no_top.h5).

* You have downloaded a new dataset: [flowers](https://www.dropbox.com/s/n257xs7qvnlfik8/split_flowers.tgz?dl=0) 
* You have extracted the tar file into tf_files/, so now you have the following "one-folder-per-class" structure:

```
tf_files/
   split_flowers/
     train/
       daisy/
          image97999.jpg
          ... 
       dandelion/
       ...
     val/
       daisy/
         image324.jpg
         ...
```

***

## 2. Check the code and installed dependencies

1) Launch a first retraining with: 
`sh/retrain.sh`

2) Start up Tensorboard from another terminal with: 
`tensorboard --logdir=tf_files/training_summaries`
3) Open your browser and go to http://localhost:6006 and you'll see what your training looks like. We'll go over the interesting bits together. Keep it open for the rest of the workshop.


## 3. The fun begins: tweaking and getting a better retrained model

Change parameters (including the name of your output) in `sh/retrain.sh`. 
Observe your progress on Tensorboard, which usually you can see with your browser in [http://localhost:6006](http://localhost:6006)

You will see how it performs on unseen data after every training (look for the accuracy of the **re-trained** model).

:warning: **Remember:**
* Change one parameter at a time, so you have a baseline.
* Perhaps name your model with each experiment, so you'll be able to find it in Tensorboard.

### Tweak what and how?

Open `sh/retrain.sh`  You should see several parameters you can pass the retraining script. 

```sh
# 224, 192, 160 or 128
IMAGE_SIZE=224

# 1.0, 0.75, 0.50 or 0.25
WIDTH=1.0

# adam or sgd
OPTIMIZER="sgd"
LEARNING_RATE=0.01
BATCH_SIZE=128
TEST_PERC=5
STEPS=500
LABEL="baseline"#"bs_$BATCH_SIZE-lr_$LEARNING_RATE-opt_$OPTIMIZER"

```

### Training steps ###
A sensible value is 400.
See what your training and validation loss looks like after 10, 200 and 1000 steps. 

### Learning rate ##
You will see that good learning rate values also depend on the optimizer you choose. For the default one (SGD), good values lie between 0.001 and 0.005: but try out much bigger (and much smaller) values to see how it affects training!

Try using 10: you should see something like the loss function below.

### Training batch size
A huge size in a huge network would make you run out of GPU memory. But see how very small values (8) makes the loss function bounces when you reduce its value to the absurd.

### Training dataset size
Make your network overfit like crazy by cranking TEST_PERCENTAGE up to 90%. That means you're training over... the leftovers.

### Network parameters
Try an extra-wide network (for Mobilenets standards): WIDTH=1.0 is the bestest.
Combine it with TEST_PERCENTAGE to see how training and validation accuracies change when you train with more or less data.

### Image resolution
The bigger, the better. We have a choice of 4 resolutions for Mobilenets: 224, 192, 160, 128

Have fun... and don't forget to check what the loss function ("Cross-entropy") looks like and how validation and training loss compare for each experiment!