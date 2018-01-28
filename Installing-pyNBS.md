### What Python dependencies do I need to install to run pyNBS?
Currently, pyNBS requires any version of Python 2.7 and the following dependencies:
  - [Lifelines][lifelines] v0.9.1+
  - [NetworkX](https://networkx.github.io/documentation/latest/index.html) v1.11+
  - [Numpy](http://www.numpy.org/) v1.11.0+
  - [Matplotlib](https://matplotlib.org/) v1.5.1+
  - [Pandas](https://pandas.pydata.org/) v0.19.0+
  - [Scipy](http://www.scipy.org/) v0.17.0+
  - [Scikit-learn](http://scikit-learn.org/stable/) v0.17.1+
  - [Seaborn](https://seaborn.pydata.org/) v0.7.1+

### How do I install Python and the dependencies needed to run pyNBS?
If you do not already have Python 2.7 installed, we recommend that you **_download and install the Anaconda Distribution of Python 2.7_**. Installing this Python distribution will also install 7 of the 8 dependencies of this package mentioned above. Instructions for installing the latest Anaconda Python 2.7 distribution can be found [**here**][anaconda]. The only missing dependency from this Python distribution is the Lifelines package, and instructions for Lifelines can be found on their documentation page [**here**][lifelines].

If you already have Python 2.7 installed, but are missing some of the dependencies described above, we recommend that you visit the the documentation pages linked above and follow their instructions to install the individual packages you are missing. If you have challenges installing the packages above, we recommend re-installing Python 2.7 using the [Anaconda distribution][anaconda].

### Will pyNBS run in Python 3?
Unfortunately, we do not believe that pyNBS will work with Python 3 at this time. As the dependencies of pyNBS begin to no longer support Python 2.7 or deprecate old functions, we will attempt to migrate the code base to support Python 3.

### How do I install the pyNBS package?
In order to install the pyNBS package from this repository, please follow these steps:
1. Clone the repository to your local drive.
2. Navigate into the root folder of the pyNBS directory on your local drive
3. Execute following command:  
```python setup.py install```

### How do I use the pyNBS package?
There are two ways to perform the NBS algorithm with the pyNBS package:  
#### 1. From a Jupyter notebook 
In folder [Example_Notebooks](https://github.com/huangger/pyNBS/tree/master/Example_Notebooks), We provide 6 example notebooks. ```OV_run_pyNBS_Hofree.ipynb``` and ```UCEC_run_pyNBS_Hofree.ipynb```are 2 Jyputer Notebooks that use Ovarian cancer and Uterine cancer data same as [Nature Methods Hofree et al 2013 paper](https://www.nature.com/nmeth/journal/v10/n11/full/nmeth.2651.html) and successfully replicate the paper result using pyNBS. Data can be found in ```data/``` folder. See the ```OV_run_pyNBS_Hofree.ipynb``` and ```UCEC_run_pyNBS_Hofree.ipynb``` jupyter notebook for algorithmic details.
#### 2. From a command line script
In folder [Example_Command_Line_Tools](https://github.com/huangger/pyNBS/tree/master/Example_Command_Line_Tools), We provide python script to run pyNBS from terminal. We also provide a bash script templete that runs ```run_pyNBS.py```. <br>
Execute the following command to view parameter/option documentation:<br>
```Python run_pyNBS.py -h``` <br>
Run ```Python run_pyNBS.py``` with desired parameters and options in documentation.<br>
Or modify  ```example_runpyNBS.sh``` with desired parameters and options and run ```bash example_runpyNBS.sh```. 

[anaconda]: https://www.anaconda.com/download/
[lifelines]: http://lifelines.readthedocs.io/en/latest/