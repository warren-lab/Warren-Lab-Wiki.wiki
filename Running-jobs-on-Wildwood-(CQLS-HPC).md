### Assumptions:
- You have access to the CQLS cluster and permissions to R/W to the Warren Lab server

### Suggested training workflow:
- Load dataset onto Warren Lab server
- Set up working environment in CQLS home
- Check out CQLS machine with max GPUs and RAM available
- Copy your dataset to the scratch directory on the machine you checked out
- Run test train on small subset to confirm config setup
- 🚂🚂🚂🚂🚂🚂

### 1. Load dataset onto Warren Lab server
- When transferring files, be sure you're using `files.cqls.oregonstate.edu`, not `shell.cqls` or `hpc.cqls`

### 2. Set up working env in CQLS home
- Log in to `hpc.cqls.oregonstate.edu`
- Download and install miniconda3 in home dir:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
```
bash Miniconda3-latest-Linux-x86_64.sh
```
```
conda init bash
```
```
rm -f Miniconda3-latest-Linux-x86_64.sh
```
- Make a dir for your project, transfer your conda environment.yml to project dir

On local machine, activate conda env and run:
```
conda env export --from-history > environment.yml
```
On remote machine, install env:
```
conda env create -f environment.yml
```

