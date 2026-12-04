# Configure Service Accounts and IAM Roles: Challenge Lab

- **Official lab:** https://www.skills.google/course_templates/702/labs/568122
- **Status:** Not started

## Objectives
- Configure a service account using the gcloud CLI.
- Grant IAM permissions to a service account using the gcloud CLI.
- Create a compute instance using the service account.
- Create a custom role using a YAML file.
- Use the client libraries to access BigQuery from a service account.
## Notes and commands

- Create a service account using the gcloud cli:
```bash
gcloud iam service-accounts create devops --display-name "DevOps"
```

- Export zone, project id and service account:
```bash
gcloud config set compute/zone us-east1-c
export ZONE=$(gcloud config get compute/zone)
export SA=$(gcloud iam service-accounts list --format="value(email)" --filter "displayName=devops")
export DEVSHELL_PROJECT_ID=qwiklabs-gcp-01-608f8ec55ad8
```

- Grant IAM permissions to a service account using the gcloud CLI:
```bash
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:$SA --role=roles/iam.serviceAccountUser

gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:$SA --role=roles/compute.instanceAdmin
```

- Create a compute instance with a service account attached using gcloud
```bash
gcloud compute instances create vm-2 --zone $ZONE --service-account $SA
```

- ssh into vm-2
```bash
gcloud compute ssh vm-2 --zone $ZONE
```

- try to create and list an instance from vm-2
```bash
gcloud compute instances list

gcloud compute instances create vm-3 --zone $ZONE --service-account $SA

exit
```

- Create a custom role using a yaml file
```bash
vim role-definition.yaml

title: Role sql connector
description: Custom Role to connect and get cloudsql instances
stage: ALPHA
includedPermissions:
- cloudsql.instances.connect
- cloudsql.instances.get
```

- Create a custom role at the project level using YAML file:
```bash
gcloud iam roles create editor --project $DEVSHELL_PROJECT_ID --file role-definition.yaml
```

- Create service account named bigquery-qwiklab
```bash
gcloud iam service-accounts create bigquery-qwiklab --display-name "bigquery-qwiklab"

export SA=$(gcloud iam service-accounts list --format="value(email)" --filter "displayName=bigquery-qwiklab")

```

- grant roles `BigQuery Data Viewer` and `BigQuery User`
```bash
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:$SA --role=roles/bigquery.dataViewer
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID --member serviceAccount:$SA --role=roles/bigquery.user
```

- Create vm named `bigquery-instance` using service account `bigquery-qwiklab`:
```bash
gcloud compute instances create bigquery-instance --zone $ZONE --service-account $SA

gcloud compute ssh bigquery-instance --zone $ZONE
```

- install dependencies

```bash
sudo apt-get update
sudo apt-get install -y git python3-pip
pip3 install --upgrade pip
pip3 install google-cloud-bigquery
pip3 install pyarrow
pip3 install pandas
pip3 install db-dtypes
```

- create a python script 
```bash
cat << 'EOF' > query.py
from google.auth import compute_engine
from google.cloud import bigquery
credentials = compute_engine.Credentials(
    service_account_email='YOUR_SERVICE_ACCOUNT')
query = '''
SELECT name, SUM(number) as total_people
FROM `bigquery-public-data.usa_names.usa_1910_2013`
WHERE state = 'TX'
GROUP BY name, state
ORDER BY total_people DESC
LIMIT 20
'''
client = bigquery.Client(
    project='YOUR_PROJECT_ID',
    credentials=credentials)
print(client.query(query).to_dataframe())
EOF

sed -i -e "s/YOUR_PROJECT_ID/$(gcloud config get-value project)/g" query.py

sed -i -e "s/YOUR_SERVICE_ACCOUNT/$(echo $SA)/g" query.py

cat query.py

python3 query.py
```

## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
