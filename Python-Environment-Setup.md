This page is based on Abhiskek's excellent [Machine Learning Demystified](https://github.com/shekit/machine-learning-demystified).

### Setup Environment

#### 1) Install miniconda 
   - Go to https://conda.io/miniconda.html 
   - Choose Python 3.6 Mac OSX 64-bit (bash installer) and download
   
#### 2) Open Terminal
   - Type: `bash /path/to/the/file/you/just/downloaded`
   - You can just drag the bash file you download into your terminal window from where you installed it
   - Press `Enter` to continue
   - Review the license and approve the license terms - type in `yes` and press enter
   - Press `Enter` again to confirm the location of install
   - Type `yes` when it asks you if the install location should be prepended to PATH
   - Restart Terminal for changes to take effect
   - Type: `conda info`
   - If it prints out some stuff then it has installed correctly
   
#### 3) Create an environment
   - Open Terminal
   - Type: `conda create -n tensor python=3.5.2` (you can name it something other than 'tensor' if you prefer.)
   - Type: `y` (and press Enter)
   - This will create a conda environment with the name 'tensor' and python version 3.5.2

#### 4) Activate environment
   - Open Terminal
   - Type: `source activate tensor`
   - You should see (tensor) prepended before your terminal prompt

#### 5) Install Jupyter
   - Make sure you can see (tensor) prepended before the terminal prompt before proceeding
   - Type: `conda install jupyter`
   - Type: `y` (and press Enter)

#### 6) Install python packages
   - Create a file called `requirements.txt` and paste the following into it. You can also grab this[requirements.txt](https://github.com/shiffman/NOC-S17-2-Intelligence-Learning/blob/master/week5-cnn-rnn-tensorflow/requirements.txt) 
```
Flask==0.12.1
matplotlib==2.0.0
numpy==1.10.4
scipy==0.17.0
Pillow==4.1.0
keras==2.0.3
image==1.5.5
tensorflow==1.0.0
h5py==2.7.0
```
  - Make sure you `tensor` environment is activated -- you should see (tensor) prepended before your terminal prompt -- and use:

```
pip install -r requirements.txt
```

To open the Jupyter notebook files:

```
jupyter notebook
```

To run one of the flask server examples:

```
python server.py
```

Then navigate to `localhost:8080` in the browser.
