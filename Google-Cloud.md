# Training

ResOps training course by David Yuan: [bit.ly/resops-2020](bit.ly/resops-2020)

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
1. Set up up data store.
1. Enter PowerShell.
1. Build and push Docker container.
1. Create VM instance.
1. SSH into VM instance.
1. Set up `gcloud` on VM instance.
1. Run docker image on VM instance.

# Run process on cluster with Kubernetes

A cluster consists of at least one cluster master machine and multiple worker machines called nodes. Nodes are Compute Engine virtual machine (VM) instances that run the Kubernetes processes necessary to make them part of the cluster.

## Create cluster

### Set compute zone
```bash
gcloud config set compute/zone us-central1-a
```

### Create cluster
```bash
gcloud container clusters create [CLUSTER-NAME]
```

### Authenticate cluster
```bash
gcloud container clusters get-credentials [CLUSTER-NAME]
```

### Deploy

```bash
kubectl create deployment hello-server \
  --image=gcr.io/google-samples/hello-app:1.0
```

### Create Kubernetes service

Kubernetes Service is a Kubernetes resource that lets you expose your application to external traffic.
```bash
kubectl expose deployment hello-server --type=LoadBalancer --port 8080
```
Where:
* `--port` specifies the port that the container exposes.
* `type="LoadBalancer"` creates a Compute Engine load balancer for your container.


### Delete the cluster

```bash
gcloud container clusters delete [CLUSTER-NAME]
```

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

### List running containers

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