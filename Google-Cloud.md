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

