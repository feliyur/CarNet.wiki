# Installing (Windows)
TensorFlow on windows requires Python 3.5 (and an IDE to work with python e.g. [Spyder](https://pythonhosted.org/spyder/installation.html#installing-on-windows-vista-7-8-10)), plus CUDA 8.0 and CuDNN 5.1 if GPU support is desired. 

TensorFlow official installation instructions: https://www.tensorflow.org/install/install_windows

Can either install everything manually from scratch, or install a scientific python distribution, e.g. [Anaconda](https://anaconda.org/) or [Python(x,y)](https://python-xy.github.io/) (windows only) - which include Spyder IDE (similar to MATLAB) and various numerical packages.  

Installing from scratch was more intuitive for me (after experimenting with Anaconda and Python(x,y) installations several times.. ), and this is covered below. 

Python(x,y) seems to be the original first version of a scientific Python distribution and has been around for longer, while Anaconda is available for platforms other than windows, but is a commercial (though free) distribution. 

If using Anaconda - make sure to follow TensorFlow installation instructions, as while usually `conda` program is used for package management (instead of the native python `pip` program), recommended way to install TensorFlow might differ. 

## Installing manually
* [Get python 3.5.x](https://www.python.org/downloads/release/python-352/)
    * At the time of this writing TensorFlow does not (officially) support the available Python 3.6, did not want to experiment
* Get PyQt5 (run `pip3 install PyQt5` in the cmd)
* ~~[Get Spyder](https://pythonhosted.org/spyder/installation.html#installing-on-windows-vista-7-8-10) - using pip ("the hard way")~~ 
    * Edit: using [jupiter notebook](http://jupyter.org/install.html) might be more stable, flexible and productive, although does not feature built-in step-by-step debugging, although might want to look [into this](https://stackoverflow.com/questions/4929251/can-you-step-through-python-code-to-help-debug-issues)
    * ~~Might want to add desktop shortcut to <Python 3.5 root>\Scripts\spyder3.exe~~

### Without GPU support
Just follow official instructions 

### With GPU support
Make sure you have a [CUDA-compatible GPU](https://developer.nvidia.com/cuda-gpus) with compute capability 3.0 or higher. Might need to install NVIDIA display drivers if they are not already installed. 
* [Download and install CUDA 8.0](https://developer.nvidia.com/cuda-downloads) 
* [Download CuDNN 5.1](https://developer.nvidia.com/rdp/form/cudnn-download-survey). Extract the zip and merge it with CUDA directory tree. Alternatively, can add the bin directory in the extracted folder to windows Path (e.g. My Computer ==> Properties ==> Advanced ==> Environment Variables ==> Edit PATH variable for System (lower list))
    * Need to register in order to download - but it's free
    * At the time of this writing will not work with the newer CuDNN 6.0

Continue with the official instructions, including sanity check. If a problem arises [this is a great thread](https://github.com/tensorflow/tensorflow/issues/8107#issuecomment-285843603) covering several issues, including a diagnostic script which someone made. 


# Starting out
* A great explanation of the TensorFlow paradigm, good place to start: https://www.tensorflow.org/get_started/get_started#the_computational_graph
    * Perhaps would skip the last part tf.contrib.learn just for now
* Two full learning examples using MNIST standard dataset: https://www.tensorflow.org/get_started/mnist/pros 
    * one by linear regression, the other by building a small Convolutional Neural Network
* [A nice post](https://indico.io/blog/tensorflow-data-inputs-part1-placeholders-protobufs-queues/) on ways to train on own, nonstandard database

