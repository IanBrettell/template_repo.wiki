## Check what kind of GPU is being used

```bash
nvidia-smi --query-gpu=gpu_name,driver_version,memory.total --format=csv
```

## Get Linux version

```bash
cat /etc/os-release
```

## Get OS architecture (AMD or ARM etc)
```bash
uname -m
```

## Get CUDA version

```bash
nvcc --version
```

## Get cuDNN version

```bash
function lib_installed() { /sbin/ldconfig -N -v $(sed 's/:/ /' <<< $LD_LIBRARY_PATH) 2>/dev/null | grep $1; }
function check() { lib_installed $1 && echo "$1 is installed" || echo "ERROR: $1 is NOT installed"; }
check libcudnn 
```