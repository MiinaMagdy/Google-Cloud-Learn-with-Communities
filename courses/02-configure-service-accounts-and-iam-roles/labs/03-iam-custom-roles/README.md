# IAM Custom Roles

- **Official lab:** https://www.skills.google/course_templates/702/labs/568121
- **Status:** Not started

## Objectives
- View the available permissions and grantable roles for a resource.
- Create custom IAM roles using YAML definitions and CLI flags.
- Update existing custom IAM roles with least-privilege permissions.
- Disable, delete, and restore custom IAM roles.
## Notes and commands
```text
Record useful commands, configuration choices, and observations here.
```
- Custom roles enable you to enforce the principle of least privilege

- permissions are represented in the form:
```
<service>.<resource>.<verb>

# for example
compute.instances.list
```

- To create a custom role, a caller must have the `iam.roles.create` permission.

- Roles that can create custome roles:
  - the Organization Role Administrator role (`roles/iam.organizationRoleAdmin`).
  - the IAM Role Administrator role (`roles/iam.roleAdmin`).

- Run the following command to get the list of permissions available for your project:
```bash
gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/projects/
```

-  To view the role metadata:
```bash
gcloud iam roles describe [ROLE_NAME]
```

- to create custom role with yaml:
yaml file structure:
```text
title: [ROLE_TITLE]
description: [ROLE_DESCRIPTION]
stage: [LAUNCH_STAGE]
includedPermissions:
- [PERMISSION_1]
- [PERMISSION_2]
```
- then run:
```bash
gcloud iam roles create editor --project $DEVSHELL_PROJECT_ID --file role-definition.yaml
``` 

- to create custom role with flags:
```bash
gcloud iam roles create viewer --project $DEVSHELL_PROJECT_ID \
--title "Role Viewer" --description "Custom role description." \
--permissions compute.instances.get,compute.instances.list --stage ALPHA
```

- to list custom roles at the project level:
```bash
gcloud iam roles list --project $DEVSHELL_PROJECT_ID
```

## Evidence
-
## Reflection
- What did I learn?
- What would I repeat or improve?
