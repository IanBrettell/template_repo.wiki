## Codon

This cluster is provided with:

    NVIDIA Quadro M6000 GPU nodes
    NVIDIA Tesla V100 nodes, each with 8 GPUs

If you want to use them, you need to submit your jobs into the gpu queue and specify GPU options. For example:

```bash
bsub -q gpu -gpu "num=1:gmem=1000" <YOUR_JOBS>
```

With num being the number of GPUs required and gmem being the required GPU memory.

More requirements for GPU jobs can be found on the LSF documentation page here:
Cuda Libraries

By default Red Hat does not add the binaries and libraries in the default path.

If you want your environment to find it, you will have to edit your .bashrc file and add at the bottom the below 2 lines:

```bash
export PATH=$PATH:/usr/local/cuda/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64/
```


## EBI

```
bsub -P gpu -gpu -
```
Interactive session

```
bsub -q research-rh74 -P gpu -gpu - -Is bash
```

Two exclusive nodes

```
bsub -gpu "num=2:j_exclusive=yes" -q research-rh74 -P gpu <cmd>
```

## Cuda Libraries

By default red hat do not add the binaries and libraries in the default path. If you want your environment to find it edit your `.bashrc` and add at the bottom the below 2 lines:

```
export PATH=$PATH:/usr/local/cuda/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64/
```

**NOTE**: There are other versions of cuda available. If you need an alternate version, change the path to the required version in `/usr/local/`.
