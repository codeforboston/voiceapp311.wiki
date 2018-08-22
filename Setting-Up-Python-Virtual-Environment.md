Setting up a virtual environment makes it easier for managing packages and runtime. A virtual environment is an isolated runtime environment where users can upgrade and install distribution packages without interfering with the behavior of other Python applications running on the system.

The two preferred ways to create virtual environments are [Anaconda](https://conda.io/docs/user-guide/overview.html) and [Python Venv](https://docs.python.org/3/tutorial/venv.html).

### Using Anaconda

#### Linux
```bash
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
bash Anaconda-latest-Linux-x86_64.sh
```
Follow the installation instructions. Once done, restart the terminal so the changes make effect.

Test your installation by running
```bash
conda list
```

Then you can create your virtual environment, activate the environment to work, and deactivate when done.
```bash
# to create a new environment
conda create -n myenv python=3.6

# to activate and do work
conda activate myenv

# to deactivate when done
conda deactivate myenv

```


#### Mac-OS

#### Windows

### Using Python Virtual Environment

#### Linux

#### Mac-OS

#### Windows