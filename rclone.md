# Syncing files to Google Drive

## Get `rclone`
```
conda install -c hcc rclone
```
## Attach Google Drive
### Personal
Follow instructions here: [https://rclone.org/googlecloudstorage/](https://rclone.org/googlecloudstorage/)
Name it `google_drive_ebi`.
#### Options:
* `Storage> 12` (Google Drive)
* Use auto config
### Indigene
Name it `google_drive_indigene`
#### Options
* Same as above, but configure as team drive. Now it shows the folders in the shared Indigene drive.

## List directories
```
# Personal
rclone lsd google_drive_ebi:
# Indigene
rclone lsd
```
## Find files matching string
```
rclone lsf --include '*pickle'  google_drive_ebi:pilot_paper/pp_proj-ian_brettell-2020-12-03/videos 
```