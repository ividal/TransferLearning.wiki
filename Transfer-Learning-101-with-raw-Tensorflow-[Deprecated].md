# Welcome to the Transfer Learning 101 workshop.

It is meant to get you started with two tools: a functional retraining script and Tensorboard to observe what that training is doing.

Follow these steps... or tinker as you will and ask away. Up to you!

## 1. Checkout the tag 1.0: 
```sh
git checkout 1.0
```
## 2. Check your paths

* You have cloned (or downloaded and unzipped) the code in this repo. Notice the root folder will be TransferLearning (i.e. the parent of tf_files).

* You have downloaded a compressed [Mobilenets](https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet_v1.md) model into tf_files/models. We can work with the highest accuracy one: [this one](http://download.tensorflow.org/models/mobilenet_v1_1.0_224_2017_06_14.tar.gz). **No need to extract it.**

* You have downloaded a new dataset: [flowers](http://download.tensorflow.org/example_images/flower_photos.tgz) 
* You have extracted the tar file into tf_files/, so now you have the following "one-folder-per-class" structure:

```
tf_files/
   flower_photos/
     daisy/
        image97999.jpg
        ... 
     dandelion/
     ...
```

***

## 3. Check the code and installed dependencies

### Linux and Mac users

Launch a first retraining with: 
`sh/retrain.sh`


### Windows users:
Do not launch sh/retrain.sh. Instead:
* if you are using Windows 10 or Windows + cygwin, launch `sh\retrain.bat` (thanks to [onomatopeia](https://github.com/onomatopeia/TransferLearning/wiki) for this).
* for any other Windows setup, if sh\retrain.bat fails, try the following instead:

:warning: Assuming you downloaded the repo code into C:\TransferLearning (modify according to your real path):

```
python -m retrain \
--bottleneck_dir="C:\\TransferLearning\\tf_files\\bottlenecks" \
--model_dir="C:\\TransferLearning\\tf_files\\models" \
--summaries_dir="C:\\TransferLearning\\tf_files\\training_summaries"/"label" \
--output_graph="C:\\TransferLearning\\tf_files\\retrained_graph_1.0.pb" \
--output_labels="C:\\TransferLearning\\tf_files\\retrained_labels.txt" \
--architecture="mobilenet_1.0_224" \
--image_dir="C:\\TransferLearning\\tf_files\\flower_photos" \
--testing_percentage=10 \
--how_many_training_steps=500 \
--learning_rate=0.01 \
--train_batch_size=128 \
--optimizer_name="sgd"
```

In any case, you will want to modify the parameters (e.g. value for learning_rate of how_many_training_steps) on this command for every experiment and use it directly to launch the training.


### Continuation for all Linux, Mac and Windows:

2) Start up Tensorboard from another terminal with: 
`tensorboard --logdir=tf_files/training_summaries`
3) Open your browser and go to http://localhost:6006 and you'll see what your training looks like. We'll go over the interesting bits together. Keep it open for the rest of the workshop.


## 4. Test this initial training against a new image

Sanity check: does your new model recognize images that were in its own training set?
```sh
python -m scripts.label_image \            
    --graph=tf_files/retrained_graph.pb  \
    --image=tf_files/flower_photos/daisy/21652746_cc379e0eea_m.jpg
```

You should see:

```
Evaluation time (1-image): 0.105s

tulips 0.997504
roses 0.00142864
dandelion 0.000997444
daisy 6.52707e-05
sunflowers 4.72481e-06
```

Better yet, let's check you didn't overfit on your training set: search online for new images and try your new model on them.

```sh
python -m scripts.label_image \            
    --graph=tf_files/retrained_graph.pb  \
    --image=path_to_new_image
```

Try to break it: what happens with a plush flower? Does it still count? There are a few edge cases in `tf_files/unseen_data` to get you started - do look for your own!

Let's mess with our model with this hideous thing:

![all_shades_of_kitsch](https://github.com/ividal/TransferLearning/blob/master/tf_files/unseen_data/plastic_kitsch_daisy_thing.jpg)

```sh
python -m scripts.label_image \
    --graph=tf_files/retrained_graph.pb  \
    --image=tf_files/unseen_data/plastic_kitsch_daisy_thing.jpg

Evaluation time (1-image): 0.100s

dandelion 0.999247
tulips 0.000625113
daisy 7.10829e-05
sunflowers 5.60435e-05
roses 9.38218e-07
```

**Boo**, that was *not* a dandelion. More like a cologne bottle with a... flower thing. But that wasn't in our classes and Transfer Learning isn't magic.

## 5. The fun begins: tweaking and getting a better retrained model

Change parameters (including the name of your output) in `sh/retrain.sh`. 
Observe your progress on Tensorboard, which usually you can see with your browser in [http://localhost:6006](http://localhost:6006)

:warning: **Remember:**
* Change one parameter at a time, so you have a baseline.
* Perhaps name your model with each experiment, so you'll be able to find it in Tensorboard.

### Tweak what and how?

#### [Linux/Mac users]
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

#### [Windows users] 
Edit directly the parameters (--learning_rate=..., --batch_size=...) in either:

* `sh\retrain.bat` 
* or the command from above (that python -m script.retrain...).

**Windows retrain.bat option**

If you are using [onomatopeia](https://github.com/onomatopeia/TransferLearning/wiki)'s `sh\retrain.bat`:

Open `sh/retrain.bat`  You should see several parameters you can pass the retraining script. `REM` command starts the comment. `SET VARIABLE=VALUE` is used to set `VARIABLE` with the `VALUE`.
```
REM 224, 192, 160 or 128
SET IMAGE_SIZE=224

REM 1.0, 0.75, 0.50 or 0.25
SET WIDTH=1.0

REM adam or sgd
SET "OPTIMIZER=sgd"
SET LEARNING_RATE=0.01
SET BATCH_SIZE=128
SET TEST_PERC=5
SET STEPS=500
SET LABEL="bs_%BATCH_SIZE%-lr_%LEARNING_RATE%-opt_%OPTIMIZER%"

```


### Training steps ###
A sensible value is 400.
See what your training and validation loss looks like after 10, 200 and 1000 steps. 

### Learning rate ##
You will see that good learning rate values also depend on the optimizer you choose. For the default one (SGD), 0.01 and 0.001 are good values.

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