## Overview
Tensorflow(TF) within Peloton can be used to create and use Deep Learning models for miscellaneous learning tasks. Currently it is being used for the Workload forecasting modules(`brain/workload`). The diagram below summarized the process involved in setting up and running a TF model:
![](https://i.imgur.com/vP56Eyb.png)
An important point to keep in mind is that there is a multi-language TF dependency. The actual TF models need to be written in Python(Why - because the most stable and easy to use API is offered within Python), after which they are serialized to Protobuf. This serialized export can now be imported into C++ and used for training and prediction.

## Steps
### Packages and Installation
We need both the C and Python Tensorflow APIs:
1. **Python(3.6)**:`pip install --upgrade tensorflow`.
2. **C API**: The TF C API can be installed as explained [here](https://www.tensorflow.org/install/install_c). It is a native API described as *suitable for building bindings for other languages* on the TF website.<br> Since Google offers prebuilt binaries for the C API, its intallation is relatively lightweight and fast. 

#### Quirks in Setup
Getting TF to work within Travis/Jenkins is a bit tricky. This is mainly because of the prebuilt binaries often put constraints on the OS environment. 
1. Protobuf 3.4.0+ is needed for the newest versions of Tensorflow which are available on Mac's `brew` but not Ubuntu `apt-get`. So it has to be built from source on Ubuntu. For Ubuntu 18.04 onwards, [Maarten Fonwille's PPA](https://launchpad.net/~maarten-fonville/+archive/ubuntu/protobuf) can be used. 
2. Newer versions of TF(>= 1.5.0) don't work correctly on Ubuntu 14.04 so TF 1.4.0 needs to be used for that.
 
One alternative explored by us(and worth exploring in the future) is the **[TF C++ API](https://www.tensorflow.org/api_guides/cc/guide)**. It traditionally requires a long bazel installation, build and additional setup. An easier way of installing is described [here](https://github.com/cjweeks/tensorflow-cmake). But this still requires installing bazel and building tensorflow with it. The overall process is a bit tricky to get right and time consuming. 

### Python Model Setup
### C++ Model Import and Control
#### TF Session Entity
#### BaseTFModel
