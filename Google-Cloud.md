## Copy data from Google Drive to Google Cloud Storage

In Google Colab notebook:

### Mount Drive

```python
from google.colab import drive
drive.mount('/gdrive')
# Change directory to wherever you saved target directory (e.g. `medaka_cloud_pilot`)
%cd /gdrive/MyDrive/medaka_cloud_pilot
```

### Connect to GCS

```python
from google.colab import auth
auth.authenticate_user()

project_id = 'medaka-cloud-pilot'
!gcloud config set project {project_id}
!gsutil ls
```
### Copy recursively

```python
bucket_name = 'medaka-video-store'

!gsutil -m cp -r <target_dir> gs://{bucket_name}/
```

## Interact with GCS via Cloud Shell

```bash
# The link to the bucket can be found under the bucket's 'Configuration' tab
gsutil ls gs://medaka-video-store/videos
```

# Steps to run jobs on Google Cloud

1. Create project.
2. Set up up data store.
2. Enter PowerShell.
3. Build and push Docker container.
4. Create VM instance.
2. SSH into VM instance.
3. Set up `gcloud` on VM instance.
4. Run docker image on VM instance.

## Run process with Kubernetes

### Get basic information

#### Project info
```bash
gcloud compute project-info
```
#### Instances
```bash
gcloud compute instances list
```

### Download data from GCS
```bash
gsutil -m cp -r gs://<storage_name>/<path> <destination>
```

### Get code

```bash
git clone \
    https://github.com/brettellebi/pilot_paper.git
```

### Set up gcloud and kubectl credentials
```bash
gcloud container clusters \
    get-credentials [cluster-name] \
    --zone [cluster-zone]
# Replace [cluster-name] and [cluster-zone] with the name and zone of the instance.
```

### Build and push the container
Build
```bash
docker build -t \
    eu.gcr.io/medaka-cloud-pilot/hello-app:v1 \
    pilot_paper/envs/google_cloud
```
Push
```bash
gcloud docker -- push \
    eu.gcr.io/medaka-cloud-pilot/idtrackerai:v1
```

Check

<http://eu.gcr.io/medaka-cloud-pilot>

### Run the application
```bash
kubectl create deployment \
    hello-app \
    --image=gcr.io/medaka-cloud-pilot/idtrackerai:v1
```

### List running containers
```bash
# Currently running
docker ps 
# Previously run
docker ps -a
```

### Interactive session inside container
```bash
# start running
## `-d` lets it run in the background
docker run -td --runtime=nvidia eu.gcr.io/medaka-cloud-pilot/idtrackerai:v1
# run `docker ps` to get CONTAINER ID
docker exec -it <container_id> bash
```