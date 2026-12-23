# AlphaFold

[AlphaFold](https://deepmind.google/technologies/alphafold/){:target="_blank"} is an AI system developed by Google DeepMind that predicts a protein’s 3D structure from its amino acid sequence.

<!-- markdownlint-disable MD024 -->

## AlphaFold 3

AlphaFold 3 predicts the structure of proteins and their complexes with DNA, RNA, ligands and ions. The workflow has two parts: the MSA search, which is CPU based, and model inference, which is GPU based. To maximize resources, split your workflow into two jobs.

### Model Parameters

Research Computing provides the AlphaFold 3 model parameters on the cluster. When you load the `alphafold/3.0.5` module, `$MODEL_DIR` points to them. Pass `--model_dir=$MODEL_DIR`, as the examples on this page do. You do not need to download or request anything.

!!! note
    Google no longer uses a request form to provide the AlphaFold 3 model parameters. They are now a direct download. The Terms of Use have not changed and still apply to everyone who uses AlphaFold 3 on the cluster.

If you have downloaded your own copy of the model parameters, pass the directory that contains it instead, e.g. `--model_dir=$HOME/af3`.

### Terms of Use

The AlphaFold 3 model parameters and output are subject to Google's terms of use. By using AlphaFold 3 on the cluster, you agree to them. In summary:

- **Non-commercial use only.** AlphaFold 3 may only be used by, or on behalf of, non-commercial organizations such as universities and research institutes. Work for, or sponsored by, a commercial organization is not allowed.
- **Do not copy or share the model parameters.** Use the copy provided on the cluster. Do not copy it to other locations or share it with anyone.
- **Do not train models on the output.** You must not use AlphaFold 3 output to train machine learning models for biomolecular structure prediction.
- **You may publish and share output.** When you do, cite the AlphaFold 3 paper and keep the terms of use notice that comes with the output.
- **Not for clinical use.** Output is not validated for clinical purposes or medical decisions.

This is a summary, not legal advice. The full terms apply:

- [Model Parameters Terms of Use](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_TERMS_OF_USE.md){:target="_blank"}
- [Model Parameters Prohibited Use Policy](https://github.com/google-deepmind/alphafold3/blob/main/WEIGHTS_PROHIBITED_USE_POLICY.md){:target="_blank"}
- [Output Terms of Use](https://github.com/google-deepmind/alphafold3/blob/main/OUTPUT_TERMS_OF_USE.md){:target="_blank"}

Please cite AlphaFold 3 in any publication that uses its output:

> Abramson, J., Adler, J., Dunger, J. et al. Accurate structure prediction of biomolecular interactions with AlphaFold 3. *Nature* 630, 493–500 (2024). [https://doi.org/10.1038/s41586-024-07487-w](https://doi.org/10.1038/s41586-024-07487-w){:target="_blank"}

### Input JSON

AlphaFold 3 requires a JSON format input file. Use the following example from DeepMind to test the software.

=== "fold_input.json"

```json
{
  "name": "2PV7",
  "sequences": [
    {
      "protein": {
        "id": ["A", "B"],
        "sequence": "GMRESYANENQFGFKTINSDIHKIVIVGGYGKLGGLFARYLRASGYPISILDREDWAVAESILANADVVIVSVPINLTLETIERLKPYLTENMLLADLTSVKREPLAKMLEVHTGAVLGLHPMFGADIASMAKQVVVRCDGRFPERYEWLLEQIQIWGAKIYQTNATEHDHNMTYIQALRHFSTFANGLHLSKQPINLANLLALSSPIYRLELAMIGRLFAQDAELYADIIMDKSENLAVIETLKQTYDEALTFFENNDRQGFIDAFHKVRDWFGDYSEQFLKESRQLLQQANDLKQG"
      }
    }
  ],
  "modelSeeds": [1],
  "dialect": "alphafold3",
  "version": 1
}
```

Please review the [AlphaFold 3 documentation](https://github.com/google-deepmind/alphafold3/blob/main/docs/input.md){:target="_blank"} for more info.

### Options

- `--model_dir=$MODEL_DIR` uses the model parameters provided on the cluster.
- `--db_dir=$DATABASES_DIR` uses the databases provided on the cluster. Do not change it.
- `--json_path` is your input file. For the GPU step, use the `<name>/<name>_data.json` file that the MSA step writes, where `<name>` is the `"name"` in your input file, e.g. `2PV7/2PV7_data.json`.
- `--output_dir` is where results are written. The examples use the current directory.
- `--norun_inference` runs the MSA search only. `--norun_data_pipeline` runs model inference only.
- `--flash_attention_implementation=xla` is required on V100 GPUs. The `gpu` partition includes V100s, so the examples always use it.

!!! note
    On V100 GPUs, the log shows a few `Not supported on Tesla V100` errors at startup. These are expected and harmless: AlphaFold switches to a version that works on V100.

### Interactive Job

You should only use interactive jobs for testing/debugging.  Please submit batch jobs otherwise.

Start a CPU job for MSA:

```bash
# start interactive job
srun --job-name=alphafold_test --ntasks=1 --cpus-per-task=12 --time=8:00:00 --pty bash

# load required modules
module purge
module load alphafold/3.0.5

# run the MSA search
apptainer exec /hpc/containers/alphafold_3.0.5.sif python /app/alphafold/run_alphafold.py --model_dir=$MODEL_DIR --db_dir=$DATABASES_DIR --json_path=fold_input.json --output_dir=$PWD --norun_inference
```

Start a GPU job for model inference:

```bash
# start interactive job
srun --job-name=alphafold_test --ntasks=1 --cpus-per-task=12 --time=8:00:00 --partition=gpu --gres=gpu:1 --gpu_cmode=shared --pty bash

# load required modules
module purge
module load alphafold/3.0.5

# run model inference on the MSA output
apptainer exec --nv /hpc/containers/alphafold_3.0.5.sif python /app/alphafold/run_alphafold.py --model_dir=$MODEL_DIR --db_dir=$DATABASES_DIR --json_path=2PV7/2PV7_data.json --output_dir=$PWD --flash_attention_implementation=xla --norun_data_pipeline
```

### Batch Job

Start a CPU job for MSA:

=== "alphafold_step1.slurm"

```txt
#!/bin/bash
#SBATCH --job-name=alphafold3_msa
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=12
#SBATCH --time=08:00:00
#SBATCH --output=%x-%j.out

# load required modules
module purge
module load alphafold/3.0.5

apptainer exec /hpc/containers/alphafold_3.0.5.sif python /app/alphafold/run_alphafold.py \
    --model_dir=$MODEL_DIR \
    --db_dir=$DATABASES_DIR \
    --json_path=fold_input.json \
    --output_dir=$PWD \
    --norun_inference
```

Start a GPU job for model inference:

=== "alphafold_step2.slurm"

```txt
#!/bin/bash
#SBATCH --job-name=alphafold3_inference
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=12
#SBATCH --time=08:00:00
#SBATCH --output=%x-%j.out
#SBATCH --gres=gpu:1
#SBATCH --gpu_cmode=shared
#SBATCH --partition=gpu

# load required modules
module purge
module load alphafold/3.0.5

apptainer exec --nv /hpc/containers/alphafold_3.0.5.sif python /app/alphafold/run_alphafold.py \
    --model_dir=$MODEL_DIR \
    --db_dir=$DATABASES_DIR \
    --json_path=2PV7/2PV7_data.json \
    --output_dir=$PWD \
    --flash_attention_implementation=xla \
    --norun_data_pipeline
```

To run both steps with one command, submit the GPU job so that it starts after the MSA job succeeds:

```bash
msa=$(sbatch --parsable alphafold_step1.slurm)
sbatch --dependency=afterok:$msa alphafold_step2.slurm
```

## AlphaFold 2

AlphaFold 2 (`alphafold/2.3.2`) is still available for existing workflows. For new work, use AlphaFold 3.

The AlphaFold 2 workflow has two parts, MSA search which is CPU based, and inference/MD which is GPU based. To maximize resources, split your workflow into two jobs.

The examples below keep their files in a [workspace](../storage/workspaces.md) named `alphatest`. Create it once before you start, and put your `.fasta` file in it:

```bash
ws_allocate alphatest
```

The workspace path is `/scratch/g/PI_NetID/NetID-alphatest`, where `PI_NetID` is your PI's username and `NetID` is yours. `ws_find alphatest` prints it.

### Interactive Job

You should only use interactive jobs for testing/debugging.  Please submit batch jobs otherwise.

Start a CPU job for MSA:

```bash
# start interactive job
srun --job-name=alphafold_test --ntasks=1 --cpus-per-task=12 --time=8:00:00 --pty bash

# load required modules on the gpu node
module load alphafold/2.3.2
module load python/3.9.1

# start alphafold software, replace PI_NetID with your PI's username and NetID with yours
run_alphafold.py -d $DOWNLOAD_DIR --cpus 12 -f /scratch/g/PI_NetID/NetID-alphatest/some.fasta -t 2020-05-14 -o /scratch/g/PI_NetID/NetID-alphatest/output --run_feature=1
```

The alphafold software environment is loaded using `module load alphafold/2.3.2` command. AlphaFold 2 reference files are located at `/hpc/refdata/alphafold/2.3`. This is set automatically by the module, so do not change `-d $DOWNLOAD_DIR`. Please make sure to edit `PI_NetID` and `NetID`. The `--run_feature=1` flag causes AlphaFold to run the MSA search only.

Start a GPU job for model inference and MD:

```bash
# start interactive job
srun --job-name=alphafold_test --ntasks=1 --cpus-per-task=12 --time=8:00:00 --partition=gpu --gres=gpu:1 --gpu_cmode=shared --pty bash

# load required modules on the gpu node
module load alphafold/2.3.2
module load python/3.9.1

# tell alphafold about the GPU
export NVIDIA_VISIBLE_DEVICES=$CUDA_VISIBLE_DEVICES

# start alphafold software, replace netid with your username
run_alphafold.py -d $DOWNLOAD_DIR --cpus 12 -f /scratch/g/PI_NetID/NetID-alphatest/some.fasta -t 2020-05-14 -o /scratch/g/PI_NetID/NetID-alphatest/output --use_gpu_relax
```

This second job will use the results of first step. The `--use_gpu_relax` flag will ensure that MD uses the GPU.

!!! info "GPU Compute Mode"
    The `#SBATCH --gpu_cmode=shared` slurm header is required or your job will fail halfway through. Alphafold 2.3.2 doesn't parallelize on GPUs so you should only run on 1 GPU.

### Batch Job

Create a file `/scratch/g/PI_NetID/NetID-alphatest/alphafold_step1.slurm` for the MSA step. Replace `PI_NetID` with your PI's username and `NetID` with yours.

=== "alphafold_step1.slurm"

```txt
#!/bin/bash
#SBATCH --job-name=alphafold_test
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=12
#SBATCH --time=08:00:00
#SBATCH --output=%x-%j.out
  
module load alphafold/2.3.2
module load python/3.9.1
  
export NVIDIA_VISIBLE_DEVICES=$CUDA_VISIBLE_DEVICES
run_alphafold.py -d $DOWNLOAD_DIR --cpus 12 -f /scratch/g/PI_NetID/NetID-alphatest/some.fasta -t 2020-05-14 -o /scratch/g/PI_NetID/NetID-alphatest/output --run_feature=1
```

Submit the job:

```bash
cd /scratch/g/PI_NetID/NetID-alphatest && sbatch alphafold_step1.slurm
```

Create a file `/scratch/g/PI_NetID/NetID-alphatest/alphafold_step2.slurm` for the inference/MD step.

=== "alphafold_step2.slurm"

```txt
#!/bin/bash
#SBATCH --job-name=alphafold_test
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=12
#SBATCH --time=08:00:00
#SBATCH --output=%x-%j.out
#SBATCH --gres=gpu:1
#SBATCH --gpu_cmode=shared  
#SBATCH --partition=gpu
  
module load alphafold/2.3.2
module load python/3.9.1
  
export NVIDIA_VISIBLE_DEVICES=$CUDA_VISIBLE_DEVICES
run_alphafold.py -d $DOWNLOAD_DIR --cpus 12 -f /scratch/g/PI_NetID/NetID-alphatest/some.fasta -t 2020-05-14 -o /scratch/g/PI_NetID/NetID-alphatest/output --use_gpu_relax
```

Submit the job:

```bash
cd /scratch/g/PI_NetID/NetID-alphatest && sbatch alphafold_step2.slurm
```
