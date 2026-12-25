# Cluster Quick Start

This guide contains the minimal steps to get started running computational workflows, with links to further reading included. If you're a first time user, please follow the links and review the full documentation.

Need help getting started? Send us an email at {{ support_email }}.

## Prerequisites

To start using the cluster, you will need:

- an active MCW NetID
- a Research Computing account (see [Getting an Account](accounts.md))
- a good understanding of the cluster documentation
- some familiarity with Linux

## Logging in

Login is available both on and off campus via SSH and Open OnDemand. Please see the [Login guide](access/login.md) for details.

!!! warning "Clusters are shared resources."
    Please be respectful of all other users. Do not start resource-intensive scripts on a login node. Do not request more resources than your job can use. For more info see [User Etiquette](etiquette.md).

## Cluster Storage

Your account has access to a set of storage directories by default. You can easily find your available storage paths and current utilization on the cluster with the `mydisks` command. Please see the [storage guide](../storage/rcc-storage.md) for details.

```txt
$ mydisks
===== My Lab =====
Size     Used       Avail      Use%     File
100GB    5GB        95GB       5%       /home/user/
1TB      100GB      900GB      10%      /group/pi/
25TB     5TB        25TB       20%      /scratch/g/pi/
```

### Create a workspace

Jobs read and write their files in scratch storage, because `/group` is not available on compute nodes. Scratch is organized into [workspaces](../storage/workspaces.md), folders with an expiration date ({{ ws_max_days }} days by default). Create a workspace on a login node and copy your input data into it:

```bash
ws_allocate myproject
cp -r /group/PI_NetID/work/mydata "$(ws_find myproject)"/
```

`ws_find myproject` prints the workspace path, for example `/scratch/g/PI_NetID/NetID-myproject`.

## Transferring Files

Most users will need to transfer files to cluster storage. Several methods are available depending on your need. These include Open OnDemand, SSH (command-line), and desktop client software. Please see the [file transfer guide](../storage/file-transfer.md) for details.

## Using Software

Software is managed by modules using [Lmod](https://lmod.readthedocs.io/en/latest/){:target="_blank"}. The modules contain information about an application's version, executable, libraries, and documentation. Using module commands, users can add, remove, or switch versions of a application. Please see the [cluster software guide](../software/modules.md) for more information.

## Running a SLURM Job

The clusters use SLURM to manage jobs. Most jobs are scheduled using batch job scripts. A batch job script includes a request for cluster resources, and the commands to run in the job. Each batch job is submitted by the user for remote execution on a compute node. The SLURM scheduler decides where the job should run, based on the requested and available resources. Please see the [SLURM job guide](jobs/running-jobs.md) for details.

### Write a job script

The SLURM job script syntax is shown below. Just like previous clusters, every job needs a job script, which tells the scheduler how and when to run your workload. The following is a simple SLURM batch job script example.

=== "test-job.slurm"

```txt
#!/bin/bash
#SBATCH --job-name=test-job
#SBATCH --ntasks=1
#SBATCH --mem-per-cpu=1gb
#SBATCH --time=00:01:00
#SBATCH --account=PI_NetID
#SBATCH --output=%x-%j.out
#SBATCH --mail-type=ALL
#SBATCH --mail-user=NetID@mcw.edu # NetID is your username

# run the job in your workspace
W=$(ws_find -F lab_PI_NetID myproject) || exit 1
cd "$W" || exit 1

echo "Starting at $(date)"
echo "Job name: ${SLURM_JOB_NAME}, Job ID: ${SLURM_JOB_ID}"
echo "I have ${SLURM_CPUS_ON_NODE} CPUs on compute node $(hostname -s)"
```

### Submit the job

Now I can submit my example job from the login node:

```bash
sbatch test-job.slurm
```

Replace `PI_NetID` with your PI's username in both places. If you type the workspace or lab name wrong, the job stops right away and says so. The workspace must last longer than the job. See [Workspaces](../storage/workspaces.md#using-workspaces-in-jobs).

Then I can check my job status:

```bash
squeue
```

## More info

This guide has links to additional information about each topic. We strongly recommend to review all documentation.

Need help getting started? Send us an email at {{ support_email }}.

--8<-- "includes/abbreviations.md"
