# HPC cluster instructions

*Dalila Rendon, last updated Jun 7 2024* 

This how-to describes how to run model training jobs on the cluster. The workflow is (usually) as follows, using *swd_tracking* as an example.

## Workflow for running jobs on the HPC cluster

1. Set all the initial tasks, such as environments, job requirements, data upload, etc. 
2. Make relevant changes to files in the `scripts` folder, such as `train.py`, `default.yaml`, `dataset.yaml`, `submit.sh`.
3. Copy them over to the `hpc-share` on the HPC cluster (the space with 1TB storage).
4. Connect to the *submit host* (see *Concepts* down below) to submit your batch job.
5. Later, reconnect to the submit host to
    * Check the status of the batch job (when will it start? Is it still running?)
    * Check the logs of the batch job (the console output).
    * Check the location of the trained model checkpoint and other outputs from the training job (evaluation results etc.).
6. Copy trained model checkpoint and other outputs from the training job back to the lab machine.

### Concepts

* Submit host: A machine in the cluster that you can connect to from inside VSCode connected to the lab computer via SSH, copy files to your HPC share, and submit batch jobs from.
* Cluster node: A machine in the cluster that runs your batch job. You generally cannot directly connect to this machine, only via SLURM from a submit host (or the HPC portal).
* SLURM: Cluster management system. It receives submitted jobs and schedules them on the cluster, depending on different shares/partitions, resources (such as GPUs), etc.


## Setup tasks to do only once at the beginning:

### - Request HPC access and attend workshop

Arrange with Rob Yelle, HPC manager for COE. During this workshop, you will create a `hpc-share` folder on your name.  

### - Setting up the conda environment

Make sure you are connected to the lab machine with VSCode if working remotely. 

1. On the lab machine, open the terminal in VSCode.
2. Copy the `environment.yml` file that describes the packages in your conda environment on the lab machine over to the `hpc-share` on the HPC cluster.
Run the following command:
    ```sh
    scp environment.yml rendonda@submit-a.hpc.engr.oregonstate.edu:~/hpc-share/
    ```
    You need to enter your ONID password when asked.

3. Connect to the *submit host*
    Run the command below to connect from the lab machine to the submit host:
    ```sh
    ssh rendonda@submit-a.hpc.engr.oregonstate.edu
    ```
    You need to enter your ONID password when asked.

    It looks something like this:
    ```
    rendonda@submit-a.hpc.engr.oregonstate.edu's password: 
    Last login: Thu May 16 08:04:29 2024 from ag-als4072.biossys.oregonstate.edu
    ========================================================================
    This system is strictly for use by faculty, students, and staff of
        the College of Engineering, Oregon State University.

        Unauthorized access is prohibited - violators will be prosecuted

        Use should be consistent with the OSU Acceptable Use Policy
        as well as College of Engineering policies and guidelines.
    Refer to http://it.engineering.oregonstate.edu

    ========================================================================
    Quotas are used for home directories, incoming email, and printing.
                        For details, check:
            http://it.engineering.oregonstate.edu
    ------------------------------------------------------------------------
    If you have any problems with this machine, please mail support@engr.orst.edu
    ========================================================================

    **************************************************************************
    To see the latest status or news on the cluster, see:

    http://it.engineering.oregonstate.edu/hpc/hpc-cluster-status-and-news
    **************************************************************************

    (base) submit-a ~ 144$
    ```

4. Download Miniconda3:
    ```
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
    ```
5. Create the `miniconda3` folder on the `hpc-share`:
    ```
    mkdir /nfs/stak/users/rendonda/hpc-share/miniconda3
    ```
6. Create a symbolic link in your home directory:
    ```
    ln -s /nfs/stak/users/rendonda/hpc-share/miniconda3
    ```
7. Install miniconda3:
    ```
    bash Miniconda3-latest-Linux-x86_64.sh -b -u -p ~/miniconda3
    ```
8. Remove miniconda3 installer file:
    ```
    rm Miniconda3-latest-Linux-x86_64.sh
    ```
9. Initialize conda:
    ```
    ~/miniconda3/bin/conda init bash
    ```
10. Create conda environment for yolov8 using the `environment.yml` file from the lab machine:
    ```
    conda env create -f environment.yml
    ```
    This will take some time as it downloads all the packages and installs them.
11. Test conda environment:
    ```
    conda activate yolov8
    ```
    Instead of "(base)" at the beginning of the command line it should now say "(yolov8)".

### - Create bash script for command line job submision:

* The `submit.sh` bash script contains the instructions to run the training job, including whether it needs a GPU, how much memory or time it requires to run, etc.
The different arguments can be found at https://it.engineering.oregonstate.edu/hpc/slurm-howto

    ```bash
    #!/bin/bash
    #SBATCH -t 2-12:30:00
    #SBATCH -J swdTrackingYOLO
    #SBATCH -p share
    #SBATCH -o train.log
    #SBATCH -N 1
    #SBATCH -c 4
    #SBATCH --mem=50G
    #SBATCH --gres=gpu:1
    . /nfs/stak/users/rendonda/miniconda3/etc/profile.d/conda.sh
    conda init

    conda activate yolov8
    cd ~/hpc-share/scripts
    python3 train.py
    ```

    * `#SBATCH -t 2-12:30:00` defines the max. time your job can run (this example: 2 days, 12 hours, and 30 min)
    * `#SBATCH -J swdTrackingYOLO` defines the name of your job in the cluster. Can be anything (without spaces and special characters).
    * `#SBATCH -p share` defines the partition.
    * `#SBATCH -o train.log` sets the files in which the console output is written to. Useful to debug when a job crashes or to monitor progress etc.
    * `#SBATCH -N 1` defines how many nodes on the cluster your job uses. Usually 1.
    * `#SBATCH -c 4` defines how many CPU cores your job uses. Can make it faster.
    * `#SBATCH --mem=50G` defines how much memory (RAM, not disk storage) your job uses. 
    * `#SBATCH --gres=gpu:1` defines how many GPUs your job uses.
    
    The rest of the script activates the `yolov8` *conda* environment, changes directory to the `scripts` folder, and runs the `train.py` Python script

    This can also be done through a GUI at https://submit-a.hpc.engr.oregonstate.edu/pun/sys/dashboard (you need to request access, and use onid credentials as username and password)


### Copying datasets to the HPC share

Make sure you are connected to the lab machine with VSCode.

1. On the lab machine, open the terminal in VSCode.
2. Navigate to the location of the dataset:
    ```
    cd /mnt/datdsk/swd_tracking/data/datasets/
    ```
3. Run the following command to copy a folder with a dataset to the HPC share:
    ```
    rsync -az --info=progress2 fly_classify_v4jpg rendonda@submit-a.hpc.engr.oregonstate.edu:/nfs/stak/users/rendonda/hpc-share/datasets
    ```

To check which datasets are currently in the cluster, connect to submit host:
```sh
ssh rendonda@submit-a.hpc.engr.oregonstate.edu
```
Navigate to the folder with the datasets:
```sh
cd ~/hpc-share/datasets
```
check the files available
```
(base) submit-a ~/hpc-share/datasets 242$ ls
fly_classify_v7_jpg
```

### Uploading the model to the cluster

#### YOLO:
* Option 1 -- Upload from lab machine. Run the following command **on the lab machine** to change to the location where the pretrained YOLO model checkpoints are and copy them to a folder on the HPC share:
    ```
    cd ~/repos/swd_tracking
    rsync -az --info=progress2 yolov*.pt rendonda@submit-a.hpc.engr.oregonstate.edu:/nfs/stak/users/rendonda/hpc-share/
    ```
* Option 2 -- Download YOLO model checkpoints directly from the Ultralytics Github. **On the HPC submit host (after connecting to it via SSH)**, run the following commands.
    ```
    cd ~/hpc-share
    curl -LO https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8n.pt
    curl -LO https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8s.pt
    curl -LO https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8m.pt
    curl -LO https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8l.pt
    curl -LO https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8x.pt
    ```

#### Huggingface Transformers models (train_classification.py):
The model checkpoint (if specified not as full path, but as e.g. "google/efficientnet-b0") is automatically downloaded by the script, and no manual upload of the model to the cluster is required.

## Workflow for submitting jobs after initial setup:

### 1. If working remotely, check that you are connected to the OSU VPN (Cisco AnyConnect), and connect to the lab machine using VSCode (IP: 10.129.94.215)

### 2. Make and save relevant changes to files in `scripts` folder (`train.py`, `default.yaml`, `dataset.yaml`, `submit.sh`, etc.) in VSCode in the local machine

Modify hyperparameters, paths, etc...

For example, the paths to the datasets (from the dataset.yaml script) will be different when training on a local machine than in the HPC, so make sure to uncomment the correct path

```
# Use this when running on the lab machine
# path: swd_tracking/data/datasets/fly_classify_v4
# Use this when running on the HPC cluster
path: /nfs/hpc/share/rendonda/datasets/fly_classify_v4jpg/
```

### 3. Copy files over to the `hpc-share` on the HPC cluster.

On the lab machine, open the terminal in VSCode. Navigate to the path where the scripts are stored:
```sh
cd /home/tim/repos/swd_tracking/scripts
```
Then, run this command, adding the relevant files to the list (right before `rendonda@` separated by spaces) as needed:
```sh
scp -r submit.sh train.py default.yaml dataset.yaml rendonda@submit-a.hpc.engr.oregonstate.edu:~/hpc-share/scripts/
```
You need to enter your ONID password when asked.

NOTE: to replace old scripts with new ones with the same name (e.g., when changing hyperparameters in default.yaml), simply save the changes in the local machine, run the command above, and the scripts in the cluster will be overwritten. 

### 4. Connect to the *submit host*
Run the command below to connect from the lab machine to the submit host:
```sh
ssh rendonda@submit-a.hpc.engr.oregonstate.edu
```
You need to enter your ONID password when asked.

It looks something like this:
```
rendonda@submit-a.hpc.engr.oregonstate.edu's password: 
Last login: Thu May 16 08:04:29 2024 from ag-als4072.biossys.oregonstate.edu
========================================================================
This system is strictly for use by faculty, students, and staff of
       the College of Engineering, Oregon State University.

    Unauthorized access is prohibited - violators will be prosecuted

      Use should be consistent with the OSU Acceptable Use Policy
       as well as College of Engineering policies and guidelines.
  Refer to http://it.engineering.oregonstate.edu

========================================================================
   Quotas are used for home directories, incoming email, and printing.
                    For details, check:
           http://it.engineering.oregonstate.edu
------------------------------------------------------------------------
If you have any problems with this machine, please mail support@engr.orst.edu
========================================================================

**************************************************************************
To see the latest status or news on the cluster, see:

http://it.engineering.oregonstate.edu/hpc/hpc-cluster-status-and-news
**************************************************************************

(base) submit-a ~ 144$
```


### 5. Check `scripts` folder
Run the command below to change the current directory to the `scripts` folder:
```sh
cd ~/hpc-share/scripts
```
Run `ls` to check that all the files you expect are there:
```sh
ls
```
It might look something like this:
```sh
dataset.yaml  default.yaml  fly_classify_v4  submit.sh  train.err  train.log  train.py  train.sh  wandb
```

### 6. Submit a training job as batch job
Navigate to the scripts folder:
```sh
cd ~/hpc-share/scripts/
```
Run the command below to submit a batch job on SLURM:
```sh
sbatch submit.sh
```
This will schedule to run your `submit.sh` script on a node on the HPC cluster. It should say
```
Submitted batch job 2008133
```

### 7. Check the status of your job(s)
Run the command below to check the status of your job(s):
```sh
squeue -u rendonda
```
The output should look something like this:
```
     JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
   1991940     share swdTrack rendonda PD       0:00      1 (ReqNodeNotAvail, UnavailableNodes:cn-a-7,cn-f-5,cn-r-[1-6])
```

### 8. Check when the job is scheduled to run
To check when a job is scheduled to run, first get the JOBID number from your job using the previous step (Check the status of your job) and insert it in the command below where it says `JOBID`
```sh
showjob JOBID
```
This produces a lot of output, but the relevant line is this:
```
   StartTime=2024-05-17T18:00:01 EndTime=2024-05-20T06:30:01 Deadline=N/A
```
This tells you when your job is scheduled to start (and the max. end time, if it does not finish sooner).

### 9. Check output of job
Once your job is running, the console output (the tqdm progress bar, ultralytics output, etc.) is written to a file. You can check these logs while the job is still running or after.

The location of the log file is defined in `submit.sh` in the line with `#SBATCH -o train.log` (in this case, the log file is called `train.log` and should be in your `scripts` folder).

1. Go to `scripts` folder: `cd ~/hpc-share/scripts`
2. Run this command: `less train.log`

This should display the log output and you can navigate using the up/down keys on the keyboard.

### 10. Check the location of the trained model checkpoint and other outputs from the training job
Once the training job is finished, you can check the trained model checkpoint(s) and other outputs from the training job (evaluation results etc.).

1. Find the outputs: The weights and other output metrics should be in the `scripts` folder with the project name designated in `default.yaml`. Go to the project folder: 
```
cd ~/hpc-share/scripts/fly_classify_v8
```
2. Check which folders are there by running: `ls` . This will show the multiple runs. Selecte the appropriate one `cd defaults_noaug_jpg7` . Type `ls` to list the files. It will look something like
```
args.yaml  results.csv  weights
```

### 11. Copy results from the HPC share to the lab machine
Once the training job is finished, the trained model checkpoint and other outputs from the training job (evaluation results etc.) can be copied back to the lab machine.

1. First, find what folders they are in inside the proyect folder (see above for example `fly_classify_v7`)
2. Open the terminal on the lab machine (if you're currently connected to the *submit host* on the HPC cluster, you may need to start a new terminal in VSCode by clicking the little "+" button next to the three-dots button, the hachet button, and the "close" button on the bottom left).
3. Go to the folder on the lab machine where you want to copy the training results to. Go to the corresponding experiment in the `model_train_metrics` folder on the lab machine: 
```
cd ~/repos/swd_tracking/scripts/model_train_metrics/fly_classify_v8
```
4. You may want to create a new folder here, so that local files don't get overwritten if the runs are named the same. Run: `mkdir from_HPC` followed by `cd from_HPC` to go to the new folder.
4. To copy the runs from the HPC share, run the following command:
   ```
   rsync -az --info=progress2 rendonda@submit-a.hpc.engr.oregonstate.edu:~/hpc-share/scripts/fly_classify_v8/ .
   ```
   This will create a `fly_classify_v8` folder, and paste and copy the contents of the runs folder on the HPC share to the lab machine.
If the folder with the experiment already exists locally (e.g., `fly_classify_v8`) and want to sync the contents, then omit the / at the end
   ```
   rsync -az --info=progress2 rendonda@submit-a.hpc.engr.oregonstate.edu:~/hpc-share/scripts/fly_classify_v8/ .
   ```


## Additional tasks

### Removing datasets or scripts

The space in the cluster is meant only as temporary storage. Do not use it as a permanent home for your data!

**On the HPC submit host (after connecting to it via SSH)**, run the following commands:
1. Navigate to the location of your script/dataset
    ```
    cd ~/hpc-share/datasets
    ```
2. Check what's currently there with `ls`. This will then show the contents of the location, e.g.:
    ```
    fly_classify_v4jpg
    ```
3. To fully remove a dataset folder, run the following. WARNING: Be careful, as this recursively removes everything in the specified folder. It's easy to accidentally remove the wrong thing!
    ```
    rm -rf fly_classify_v4jpg
    ```

### Stopping a job in the queue or running

1. First, get the JOB ID for the job you want to stop:
    ```sh
    squeue -u rendonda
    ```
    The output should look something like this:
    ```
        JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
    1991940     share swdTrack rendonda PD       0:00      1 (ReqNodeNotAvail, UnavailableNodes:cn-a-7,cn-f-5,cn-r-[1-6])
    ```
2. Delete the job. This will stop it, if it is already running, or delete it if it is in the queue.
    ```
    scancel JOBID
    ```