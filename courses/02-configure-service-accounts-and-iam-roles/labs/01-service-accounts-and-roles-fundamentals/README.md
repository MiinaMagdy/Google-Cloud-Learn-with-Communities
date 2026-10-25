# Service Accounts and Roles: Fundamentals

- **Official lab:** https://www.skills.google/course_templates/702/labs/568119
- **Status:** Complete

## Objectives

#### What you'll learn
- Create and manage service accounts.
- Create a virtual machine and associate it with a service account.
- Use client libraries to access BigQuery from a service account.
- Run a query on a BigQuery public dataset from a Compute Engine instance.

## Notes and commands


> [!IMPORTANT] Service accounts
> are a special accounts that grant permissions to VM instead of end users
> - This way the service account is the identity of the service
> - Your app uses the service account to call the Google API of a service
> - The Service Account's permissions control which resources the service can access
> - A service account is identified by its email address

#### Types of Service Accounts
| Type | Description |
|---|---|
| User-managed service accounts | Compute Engine Service account (if Compute Engine API is enabled in your project); identifiable using the emailPROJECT_NUMBER-compute@developer.gserviceaccount.com \| App Engine application; identifiable using the email PROJECT_ID@appspot.gserviceaccount.com |
| Google-managed service accounts | Owned by Google, they represent different Google services and each is automatically granted IAM roles to access your Google Cloud Project |
| Google APIs service account | is an example of Google-managed service account identifiable using the email: PROJECT_NUMBER@cloudservices.gserviceaccount.com; this Service Account is designed specifically to run internal Google processes on your behalf. By default, the account is automatically granted the project editor role |

#### IAM Roles

> [!IMPORTANT] Identity and Access Management (IAM)
> requires the identity to have the appropriate permissions to use the resource

- You can grant permissions by granting roles to a user, a group or a service account

- A role has a list of permissions
- A permission is the ability to complete a specific actions on a resource

| Types | Description |
|---|---|
| **Primitive roles** | Owner, Editor, and Viewer roles |
| **Predefined roles** | provide granular access for a specific service and are managed by Google Cloud |
| **Custom roles** | provide granular access according to a user-specified list of permissions |

- create a service account
```bash
gcloud iam service-accounts create my-sa-123 --display-name "my service account"
```

- grant roles to the service account:
```bash
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
    --member serviceAccount:my-sa-123@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com \
    --role roles/storage.admin \
    --condition=None
```

## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
