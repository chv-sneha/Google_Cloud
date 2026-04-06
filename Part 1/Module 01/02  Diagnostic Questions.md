# GOOGLE CLOUD ENGINEERING CERTIFICATE  
## Preparing for Your Associate Cloud Engineer Journey  
### Diagnostic Questions

**Score:** 100%  
**Passing Score:** 80%  
**Status:** PASSED  

**Current Points:** 120  
**Current Streak Count:** 2  

---

# 1. VM Monitoring Permissions

### Scenario
Stella is a new member of a team in your company who has been put in charge of monitoring VM instances in the organization. Stella will need the required permissions to perform this role.

### Question
How should you grant her those permissions?

### Options
```
A. Add Stella to a Google Group in your organization. Bind that group to roles/compute.viewer.
B. Assign Stella compute.instances.get permissions on all of the projects she needs to monitor.
C. Assign Stella a roles/compute.viewer role.
D. Assign the “viewer” policy to Stella.
```

### Correct Answer
```
Add Stella to a Google Group in your organization.
Bind that group to roles/compute.viewer.
```

### Explanation
```
Best practice is to manage role assignment by groups,
not by individual users.
```

---

# 2. Cloud Storage Object Management

### Scenario
Jane will manage objects in Cloud Storage for the Cymbal Superstore. She needs to have access to the proper permissions for every project across the organization.

### Question
What should you do?

### Options
```
A. Assign Jane the roles/storage.objectCreator on every project.
B. Assign Jane the roles/editor at the organizational level.
C. Add Jane to a group that has the roles/storage.objectAdmin role assigned at the organizational level.
D. Assign Jane the roles/viewer on each project and the roles/storage.objectCreator for each bucket.
```

### Correct Answer
```
Add Jane to a group that has the roles/storage.objectAdmin
role assigned at the organizational level.
```

### Explanation
```
This gives Jane the appropriate level of access
across all projects in the organization.
```

---

# 3. Google Cloud Project Attributes

### Question
What Google Cloud project attributes can be changed?

### Options
```
A. The Project Category
B. The Project Number
C. The Project Name
D. The Project ID
```

### Correct Answer
```
The Project Name
```

### Explanation
```
The project name is set by the user during creation.
It does not have to be unique and can be changed later.
```

---

# 4. Least Privilege Principle

### Scenario
You need to add new groups of employees in Cymbal Superstore’s production environment and follow Google's recommendation of least privilege.

### Question
What should you do?

### Options
```
A. Grant predefined and custom roles that provide necessary permissions
   and grant basic roles only where needed.

B. Grant the least restrictive basic roles to most services and grant
   predefined and custom roles only when necessary.

C. Grant the most restrictive basic role to most services and grant
   predefined or custom roles as necessary.

D. Grant custom roles to individual users and implement basic roles
   at the resource level.
```

### Correct Answer
```
Grant predefined and custom roles that provide necessary permissions
and grant basic roles only where needed.
```

### Explanation
```
Basic roles are broad and do not follow the
least privilege principle.
```

---

# 5. Google Cloud Resource Hierarchy

### Question
How are resource hierarchies organized in Google Cloud?

### Options
```
A. Organization → Project → Resource → Folder
B. Project → Organization → Folder → Resource
C. Resource → Folder → Organization → Project
D. Organization → Folder → Project → Resource
```

### Correct Answer
```
Organization → Folder → Project → Resource
```

### Explanation
```
Organization is the top level.
Folders are optional.
Projects are inside folders.
Resources are created inside projects.
```

---

# 6. Billing Accounts in Google Cloud

### Question
How are billing accounts applied to projects in Google Cloud? (Pick two)

### Correct Answers
```
1. A billing account can be linked to one or more projects.
2. A project and its resources can only be tied to one billing account.
```

### Explanation
```
One billing account can manage multiple projects,
but each project can only have one billing account attached.
```

---

# 7. Compute Engine Viewer Permissions

### Scenario
Managers need to view VM usage without making changes. You assign them the Compute Engine Viewer role.

### Question
Which two permissions will they receive?

### Options
```
A. compute.images.create
B. compute.images.get
C. compute.images.setIAM
D. compute.images.list
E. compute.images.update
```

### Correct Answers
```
compute.images.get
compute.images.list
```

### Explanation
```
These permissions allow read-only access
without modifying the state.
```

---

# 8. Budget Alert Notifications

### Scenario
Fiona is the billing administrator for the project associated with Cymbal Superstore’s eCommerce application. Jeffrey (Marketing Lead) wants to receive email alerts for budget notifications but should not access other billing information.

### Question
What should you do?

### Options
```
A. Use Cloud Monitoring notification channels to send Jeffrey an email alert.
B. Add Jeffrey and Fiona to the budget scope custom email delivery dialog.
C. Send alerts to a Pub/Sub topic that Jeffrey is subscribed to.
D. Change the budget alert default threshold rules to include Jeffrey as a recipient.
```

### Correct Answer
```
Use Cloud Monitoring notification channels
to send Jeffrey an email alert.
```

### Explanation
```
Cloud Monitoring notification channels allow sending
budget alerts without granting billing access.
```

---

# END OF DIAGNOSTIC QUESTIONS