# Activate `conda` env on opening terminal
1. Create an init script in the workspace, e.g. `init.sh` with the follwing lines:
```bash
#!/bin/bash
source ~/.bashrc
echo "init"
conda activate <env_name>
export conda_env=<env_name> # to send variable to `~/.bashrc`
# otherwise it will only automatically activate the env on the login node
```
2. Include the following line under `settings` in the `<workspace>.code-workspace` file:
```json
"terminal.integrated.shellArgs.linux": ["--init-file", "init.sh"]
```
3. Add this to `~/.bashrc`:
```bash
if [[ -v conda_env ]]; then 
  conda activate $conda_env
fi
```