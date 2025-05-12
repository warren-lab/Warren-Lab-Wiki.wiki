## This is a Quick-Start guide

### Assumptions:
- You have access to the CQLS cluster and R/W permissions on the Warren Lab server

### Suggested training workflow:
- Load dataset onto Warren Lab server
- Set up working environment 
- Check out CQLS machine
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
Transfer the .yml to the remote machine (`scp `or `rsync`) and install env:
```
conda env create -f environment.yml
```
### 3. Check out CQLS Machine
- First identify which machines with gpus are available to you:
```
sinfo | grep gpu
```
- You can get info about the jobs that are currently running on a partition with:
```
squeue -p [partition_name]
```
- You can see what GPU resources are available on a particular partition with:
```
srun -p cqls_gpu-1080 nvidia-smi
```
- To get info about all available resources on a particular partition, use:
```
sinfo -p [partition_name] -o "%N %c %m %G %e %T %A"
```
- Check out the machine you want with sufficient resources for your intended job
    - choose num GPUs with `--gres=gpu:#`
    - allocate CPU RAM with `--mem=###G` (should be at least 2-4x GPU VRAM)
    - allocate CPU cores with `--cpus-per-task=##` (4-6 cores per GPU)
    - `--pty bash` starts a pseudoterminal on the machine you're checking out
    - example:
```
srun -p [partition_name] --gres=gpu:4 --mem=200G --cpus-per-task=24 --pty bash
```
- Transfer dataset to /scratch on new machine
```
rsync -avz [/path/to/my_dataset.tar] [/scratch/my_scratch_dir]
```
### 4. Run job
- Configure your job with your parameters, dataset, and training script, e.g. `default.yaml`, `dataset.yaml`, `train.py`
- Start persistent shell with tmux
```
tmux
```
- Run training script
```
conda activate [yolo_env] # CONFIRM DON'T HAVE TO SET UP MINICONDA ON PARTITION
python train.py
```
- Make sure job gets started, 