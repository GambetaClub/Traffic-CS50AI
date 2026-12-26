<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Traffic-CS50AI icon"></p>

<div align="center">

# Traffic sign classifier

**A neural network that identifies which traffic sign appears in a photograph.**

</div>

Coursework: the *Traffic* project of Harvard's [CS50 AI](https://cs50.harvard.edu/ai/).

## What it does

A TensorFlow convolutional network learns 43 kinds of road sign from labelled images, resized to 30 by 30. The best accuracy it has reached so far is 98.87%, training a saved model several times.

## How to run

```sh
pip install -r requirements.txt
python traffic.py gtsrb
```

`python traffic.py gtsrb model.h5` loads the saved model, trains it further and saves it again. The file must already exist.

## Improving accuracy: the experiments

I have tried first with the following settings:

Convolutional layer with 32 filters using 3x3 kernel

A max-pooling layer using 2x2 pool size

Then flattening the unit's filters.

Finally, added a hidden layer with 128 cells additionally with a dropout of 0.5

The final result of this test was accuracy of 0.3161 with a loss of 2.9216

Then, I decided I should add more filters to the first convolutional layer. So I changed 32 filters for 64 filters. Apart from that, I tried changing the number of cells in the hidden layer from 128 to 256 with a dropout of 0.3.

The result of this test was an accuracy of 0.0576 and a loss of 3.4988

The last changes resulted in a worse result. Therefore, I thought about changing the settings again. In this case, I proved with only ten filters with a kernel of 3x3, a max-pooling layer with a grain of 3x3, 400 cells in the hidden layer, and a dropout of 0.4.

The result of this test was an accuracy of 0.9225 and a loss of 0.3172.

Lastly, I tried with a configuration that gave me the best result of them all. I added an extra convolutional layer and a max-pooling layer, identical to the first two. I set 36 filters with a 3x3 kernel for the convolutional layers. On the other side, 2x2 kernel for the max-pooling layers. In the end, A hidden layer with 128 cells and a dropout of 0.2.

The result of this test was an accuracy of 0.9697 and a loss of 0.1224.

The dropout rate at the beginning was too high, which influenced the number of total cells used in the hidden layer. Also, adding extra layers to the Network improved the results dramatically. However, it took more time for the machine to finish the process. The latency was a little bit higher, but the accuracy improved.

The code now uses a dropout of 0.4 in the final configuration.

## Credits

- Course starter code: the program skeleton, the data split in `main` and the GTSRB images (German Traffic Sign Recognition Benchmark) in `gtsrb/`.
- Mine: `load_data`, `get_model` and the option to reload a saved model.
