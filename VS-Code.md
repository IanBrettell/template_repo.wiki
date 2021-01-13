# Activate `conda` env on opening terminal
1. Create an init script in the workspace, e.g. `_init.sh` with the follwing lines:
```bash
#!/bin/bash
source ~/.bashrc
echo "init"
conda activate <env_name>
```
2. Include the following line under `settings` in the `<workspace>.code-workspace` file:
```json
"terminal.integrated.shellArgs.linux": ["--init-file", "_init.sh"]
```