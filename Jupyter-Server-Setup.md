## Server Requirements
- Ubuntu 14.04
## Setup SSH
- Follow directions [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) 
## Setup Jupyter
### Installation
- Jupyter Notebook
    - Download and Install python3 `$ apt-get install python3`
    - Download and Install pip3 `$ apt-get install pip3`
    - Download and Install jupyter `$ pip install jupyter`
- Kernels
    - To install different kernels in your jupyter notebook follow the [link](https://github.com/ipython/ipython/wiki/IPython-kernels-for-other-languages)
    - Download and Install bash_kernel
        1. `$ sudo -H pip3 install bash_kernel`
        2. `$ python3 -m bash_kernel.install`
    - Follow the guide for the programming language kernel you want to add
### Configuration
- Script Dependencies
    - bc
    - collectl
    - collectl-utils
    - gnuplot
    - `$ sudo apt-get install bc collectl collectl-utils gnuplot`
- [General Configuration Options](http://jupyter-notebook.readthedocs.io/en/latest/config.html#config)
- Setting up a public server for remote access follow the [link](http://jupyter-notebook.readthedocs.io/en/latest/public_server.html)
### Running Jupyter
- To run a jupyter notebook instance `$ jupyter notebook`
- To run a jupyter notebook instance in the background even when you logout `$ nohup jupyter notebook &`