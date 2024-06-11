## Installing _brefito_

To install _brefito_, you will first want to install _conda_ and _mamba_. You will also need _git_ installed in your environment.

To begin, navigate to a location where you permanently store downloaded code on your machine. Then, clone the _brefito_ repository and change into the new code directory:
```bash
git clone https://github.com/barricklab/brefito.git
cd brefito
```

Next, create a new _conda_ environment for _brefito_ that includes its requirements.

```bash
mamba env create -f environment.yml
conda activate brefito
```

Finally install _brefito_ in this environment.
```bash
pip install .
```

Now you should be able to run the _brefito_ script and see the help like this!
```bash
brefito
```

## Keeping _brefito_ up to data with an editable install

If you are developing for _brefito_ (editing its code) or a just a user who always wants access to the newest version for the latest features and bug-fixes, it's easiest to do an **editable install**. 

If you set things up this way then, you won't need to keep running `pip install` each time you edit or update the code!

To set things up this way, add the `--editable` flag to your `pip install` command. 
```bash
pip install --editable .
```

You can then update the code to the latest version anytime by running this command from inside the `brefito` directory created by `git clone`.
```bash
git pull
```

## Snakemake Conda environment management

If you are on a machine with limited hard drive space or internet connectivity, you may want to set up a common location for _snakemake_ to store conda environments. Otherwise it will re-install each environment in each working directory in which you run _brefito_, which can be slow and waste disk space! To do so, set this environment variable in your startup script (`~/.bashrc`, `~/.zshrc`, etc.) to something like this:
```bash
export SNAKEMAKE_CONDA_PREFIX=$HOME/snakemake_conda_envs
```
