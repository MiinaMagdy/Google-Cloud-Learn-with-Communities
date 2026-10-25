# Configuring IAM Permissions with gcloud

- **Official lab:** https://www.skills.google/course_templates/702/labs/568120
- **Status:** Complete

## Objectives
In this lab, you do the following:
- Review IAM and using the `gcloud` client
- Create and switch between multiple IAM configurations
- Identify and assign correct IAM permissions
- Create and use a service account

## Notes and commands

- A role is a collection of permissions 

- To authenticate in gcloud inside the VM instance (using ssh session):
```bash
gcloud auth login
```

- list current gcloud configuration:
```bash
gcloud config list
```

- list all the zones available to use:
```bash
gcloud compute zones list
```

- Change configurations using:
```bash
gcloud config set
```

- To view all the roles:
```bash
gcloud iam roles list | grep "name:"
```

- To view the permissions:
```bash
gcloud iam roles describe <roles/compute.instanceAdmin>
```

To review the full list of roles and the permissions assigned, refer to the [IAM permissions reference Guide](https://cloud.google.com/iam/docs/permissions-reference).


- switch gcloud configuration to the second user:
```bash
gcloud config configuration activate user2
```

- bind the role of viewer to the second user onto the second project
```bash
gcloud projects add-iam-policy-binding $PROJECTID2 --member user:$USERID2 --role=roles/viewer
```

- Create an instance with the devops service account attached. You also have to specify an access scope that defines the API calls that the instance can make
```bash
gcloud compute instances create lab-3 --zone us-west1-b --machine-type=e2-standard-2 --service-account $SA --scopes "https://www.googleapis.com/auth/compute"
```



## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
  - we want to understand why we bind this role iam.serviceAccountUser to the second user
  - What is the meaning of: A best practice is to set the full cloud-platform access scope on the instance, then securely limit the service account's API access with IAM roles.
  - Access scopes are the legacy method of specifying permissions for your instance. Access scopes are not a security mechanism. Instead, they define the default OAuth scopes used in requests from the gcloud tool or the client libraries. They have no effect when making requests not authenticated through OAuth, such as gRPC or the SignBlob APIs.



