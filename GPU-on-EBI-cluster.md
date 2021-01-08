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
