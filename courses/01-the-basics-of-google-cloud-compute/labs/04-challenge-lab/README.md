# The Basics of Google Cloud Compute: Challenge Lab

- **Official lab:** https://www.skills.google/course_templates/754/labs/597890
- **Status:** Not started

## Objectives
-
## Notes and commands
- Setup
```bash
gcloud config set compute/region us-central1
export REGION=us-central1

gcloud config set compute/zone us-central1-f
export ZONE=us-central1-f
```

- Task 1. Create a Cloud Storage bucket:
```bash
gcloud storage buckets create gs://[PROJECT_ID]-bucket
```

- Task 2. Create and attach a persistent disk to a Compute Engine instance:
1. Create Compute Engine VM instance from Google Cloud Console navigation
   ```bash
   gcloud compute instances create my-instance --zone=$ZONE --machine-type=e2-medium --image-family=debian-12 --image-project=debian-cloud
   ```
2. Create persistent disk 
   ```bash
   gcloud compute disks create mydisk --size=200GB --zone=$ZONE
   ```
3. Attach the persistent disk to the instance:
   ```bash
   gcloud compute instances attach-disk my-instance --disk=mydisk --zone=$ZONE
   ```
- Task 3. Install a NGINX web server
```bash
gcloud compute ssh my-instance --zone $ZONE
```

## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
