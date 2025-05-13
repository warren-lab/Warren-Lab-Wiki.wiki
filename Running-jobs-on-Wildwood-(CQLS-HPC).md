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
    - Be sure to point to your dataset (in `/scratch`) in your `dataset.yaml`
    - You may have to adjust the Ultralytics data paths in `~/.config/Ultralytics/settings`
- Set up a `submit.sh` script that will launch your training script as a distributed run. Example:
```
BATCH_SIZE=128
export BATCH_SIZE

LOG_DIR="logs"

mkdir -p "${LOG_DIR}"

RUN_NUMBER=$(ls "${LOG_DIR}" | grep -Eo 'run[0-9]+' | grep -Eo '[0-9]+' | sort -n | tail -1)

if [ -z "${RUN_NUMBER}" ]; then
	    RUN_NUMBER=1
    else
	        RUN_NUMBER=$((RUN_NUMBER + 1))
fi

RUN_DIR="${LOG_DIR}/run${RUN_NUMBER}"
mkdir -p "${RUN_DIR}"
export RUN_DIR

NUM_GPUS=4
export NUM_GPUS

export RUN_DIR
cp -v default.yaml dataset.yaml submit.sh train.py "${RUN_DIR}/"

echo 'execute python distr run'
python -m torch.distributed.run --nproc_per_node=${NUM_GPUS} --master_port=50000 train.py --cfg default.yaml 2>> "${RUN_DIR}/error.log"
```
- Here's an example training script:
```
from ultralytics import YOLO
import ultralytics
from datetime import datetime
import wandb
import os
import yaml
import torch.distributed as dist
import torch

os.environ["CUDA_VISIBLE_DEVICES"] = "0,1,2,3"
# torch.cuda.empty_cache()

print(f"Detected GPUs: {torch.cuda.device_count()}")

is_ddp = dist.is_initialized()
rank = dist.get_rank() if is_ddp else 0 
os.environ["WANDB_MODE"] = "online" if rank == 0 else "offline"

batch_size = int(os.environ.get('BATCH_SIZE', '100'))
model_name = "yolo11s.pt"

run_dir = os.environ.get('RUN_DIR', 'logs/run1')
os.makedirs(run_dir, exist_ok=True)
num_gpus = int(os.environ.get('NUM_GPUS', '1'))
gpu_idxs = ','.join(map(str, range(0, num_gpus)))

now = datetime.now()
formatted_now = now.strftime('%Y-%m-%d_%H-%M-%S')
name = f"training_run_{formatted_now}"

cfg = ultralytics.cfg.get_cfg(cfg='default.yaml')
cfg.name = name
cfg.model = model_name
#cfg.project = hpc
if num_gpus == 1:
    cfg.batch = -1
else:
    cfg.batch = batch_size
cfg.device = gpu_idxs

wandb_cfg = ultralytics.cfg.cfg2dict(cfg)
exp_name = wandb_cfg["name"]
if rank == 0:
    run = wandb.init(project='bee_cam', config=wandb_cfg)
    artifact = wandb.Artifact(name="2025_tiling", type="dataset")
    artifact.add_dir(run_dir)
    wandb.log_artifact(artifact)
else:
    run = None

with open('temp_config.yaml', 'w') as f:
    yaml.dump(vars(cfg), f, allow_unicode=True)

model = YOLO(model_name)
#run.watch(model, log="all", log_freq=5, log_graph=(True))
results = model.train(cfg='temp_config.yaml')
metrics = model.val()

if rank == 0 and run is not None:
    wandb.log(metrics.results_dict)
```
- Start persistent shell with tmux
```
tmux
```
- Run training script
```
conda activate [yolo_env] # CONFIRM DON'T HAVE TO SET UP MINICONDA ON PARTITION
./submit.sh
```
- Make sure job gets started, occasionally monitor GPU effort with `nvidia-smi`
- Wait for results, cry a little because the model is still garbage, try again