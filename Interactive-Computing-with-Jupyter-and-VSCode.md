Steps 

# On local machine

1. Install [VSCode](https://code.visualstudio.com/)
2. Install [Jupyter Extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

# On remote server

* Install [Anaconda]
* Create and activate environement

```
conda create -n live-server python=3.8
conda activate live-server
```

List available kernels

```
jupyter kernelspec list
```

### Setup C++ Kernel

* Install [xeus-cling](https://github.com/jupyter-xeus/xeus-cling)

Known Issue:

We cannot define vector<int> as return type of function [1](https://github.com/jupyter-xeus/xeus-cling/issues/40)

```
vector<int> f(){
    return vector<int>{1, 2, 3};
}

input_line_42:2:17: error: function definition is not allowed here
 vector<int> f(){
                ^
Interpreter Error: 
```

We must use `typedef` to walkthrough

```
#include <vector>

using namespace std;

typedef vector<int> vi;

vi f(){
  return vector<int>{1, 2, 3};
}
```

### Setup Rust Kernel

### Setup Java Kernel 

* Install [Java](https://www.java.com/en/)
* Install [IJava](https://github.com/SpencerPark/IJava)

```
wget https://github.com/SpencerPark/IJava/releases/download/v1.3.0/ijava-1.3.0.zip
unzip ijava-1.3.0.zip 
sudo ~/anaconda3/envs/live-server/bin/python install.py
```

# References

* https://github.com/jupyter/jupyter/wiki/Jupyter-kernels - all jupyter kernels
* [Get started with Jupyter Notebooks in less than 4 minutes](https://www.youtube.com/watch?v=h1sAzPojKMg&ab_channel=VisualStudioCode), Visual Studio Code