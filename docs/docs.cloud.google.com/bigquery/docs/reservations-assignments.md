---
name: documents/docs.cloud.google.com/bigquery/docs/reservations-assignments
uri: https://docs.cloud.google.com/bigquery/docs/reservations-assignments
title: Manage workload assignments
description: Learn how to work with capacity commitments, reservations, and assignments in BigQuery. It includes tasks such as purchasing and deleting commitments; and creating, assigning, and deleting reservations.
data_source: docs.cloud.google.com
---

# Manage workload assignments

The BigQuery Reservation API lets you purchase dedicated slots (called [*commitments*](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#slot_commitments) ), create pools of slots (called [*reservations*](https://docs.cloud.google.com/bigquery/docs/reservations-intro#reservations) ), and assign projects, folders, and organizations to those reservations.

This document explains how to create, find, update, move, and delete reservation assignments for organizations, folders, projects, and individual principals. It also shows how to route jobs using [conditional assignments and precedence](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#conditional-assignments) , and how to configure project caps and scheduling policy overrides. For conceptual details, see [Understand reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management) .

## Create reservation assignments

To use the slots that you purchase, you create an *assignment* which assigns a project, folder, organization, or principal to a slot reservation. You can't assign or allocate a specific number of slots at the assignment level; slots are managed and assigned at the reservation level.

> **Caution:** The assignee and the reservation must be in the same organization and in the same location. If you move the assignee to a different organization after the assignment is created, [reservations monitoring](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring) will be inaccurate.

### Assignment logic and criteria

When a job starts, BigQuery selects a reservation from matching assignments across the resource hierarchy by using the following evaluation order, unless the job specifies an explicit [job-level reservation override](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#reservation) :

1.  **Assignment precedence and conditions ( [Preview](https://docs.cloud.google.com/products#product-launch-stages) ):** Every assignment has a numeric `precedence` and can include an optional `condition` expression that matches jobs by label or job ID. Among all matching assignments across the project, parent folders, and organization, BigQuery applies the assignment with the highest `precedence` value, regardless of the resource hierarchy level. For more information, see [Conditional assignments and precedence](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#conditional-assignments) .

2.  **Resource hierarchy priority:** When matching assignments have the same precedence, BigQuery evaluates assignments based on their position in the resource hierarchy (project \> folder \> organization). [Standard edition](https://docs.cloud.google.com/bigquery/docs/editions-intro) reservations support only project-level assignments.

3.  **User-specific assignments using the `principal` property:** BigQuery reservation assignments support an optional `principal` property, which lets administrators route queries to specific reservations based on the identity of the user or service account running the job. If assignments for a resource have the same precedence value, a conditional assignment takes priority over an unconditional assignment, and an assignment with a matching `principal` takes priority over an assignment without a `principal` .

    The default per-project limit of user-specific assignments is 100. For help changing the default limit, contact <bigquery-wlm-feedback@google.com> .

To create an assignment on a reservation, the reservation must fulfill at least one of the following criteria:

- It is configured with a non-zero amount of assigned baseline slots.

- It is configured with a non-zero amount of autoscaling slots.

- It is configured to use idle slots, and there are available idle slots within the project.

If you attempt to assign a resource to a reservation that doesn't meet at least one of these criteria, you receive the following message: `Assignment is pending, your project will be executed as on-demand.`

You can assign a resource to a [failover reservation](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery) , but the assignment pends in the secondary location.

### Required permissions

To create a reservation assignment, you need the following Identity and Access Management (IAM) permission:

- `bigquery.reservationAssignments.create` on the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) and the assignee.

Each of the following predefined IAM roles includes this permission:

- `BigQuery Admin`
- `BigQuery Resource Admin`
- `BigQuery Resource Editor`

For more information about IAM roles in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### Assign an organization to a reservation

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, go to **Administration** \> **Workload management** .

3.  Open the **Create assignment rule** pane using either of the following methods:

    - On the **Capacity management** tab, click the **Slot Reservations** sub-tab, find the reservation, click **Actions** , and then click **Create assignment** .
    - Click the **Assignment rules** tab, and then click **Create assignment rule** .

4.  In the **Rule type** list, verify that **Job Routing (Assignment)** is selected.

5.  In the **Assignee** section, configure the following fields:

    - In the **Select an organization, folder or project** field, click **Browse** , select the organization, and then click **Select** .

    - In the **Job Type** list, select a job type to assign for this reservation (for example, `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL` ; the default is `QUERY` ).

      For more information about job types, see [Reservation assignments](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) .

      To learn more about allowing users to use Gemini with Enterprise Plus edition assignments, see [Enable Gemini](https://docs.cloud.google.com/bigquery/docs/gemini-set-up) .

    - Optional: In the **User (optional)** field, enter the email address of the user, service account, or third-party identity.

6.  Click **Continue** .

7.  In the **Reservation** list, verify or select the reservation.

8.  Click **Create** .

### SQL

To assign an organization to a reservation, use the [`CREATE ASSIGNMENT` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_assignment_statement) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    CREATE ASSIGNMENT
      `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
    OPTIONS (
      assignee = 'organizations/ORGANIZATION_ID',
      job_type = 'JOB_TYPE',
      principal = 'PRINCIPAL');
    ```

    Replace the following:

    - `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource

    - `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

    - `RESERVATION_NAME` : the name of the reservation

    - `ASSIGNMENT_ID` : the ID of the assignment

      The ID must be unique to the project and location, start and end with a lowercase letter or a number, and contain only lowercase letters, numbers, and dashes.

    - `ORGANIZATION_ID` : the [organization ID](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization#retrieving_your_organization_id)

    - `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

    - Optional: `PRINCIPAL` : the identity format specifying the user, service account, or third-party identity

      The `principal` field supports only the following [IAM Principal identifier](https://docs.cloud.google.com/iam/docs/principal-identifiers) formats:

      - Google Account
      - Service account
      - Single identity in a workforce identity pool
      - Single identity in a workload identity pool

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

To assign an organization's jobs to a reservation, use the `bq mk` command with the `--reservation_assignment` flag:

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=RESERVATION_NAME \
    --assignee_type=ORGANIZATION \
    --assignee_id=ORGANIZATION_ID \
    --job_type=JOB_TYPE \
    --principal=PRINCIPAL
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource

- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

- `RESERVATION_NAME` : the name of the reservation

- `ORGANIZATION_ID` : the [organization ID](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization#retrieving_your_organization_id)

- `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

- Optional: `PRINCIPAL` : the identity format specifying the user, service account, or third-party identity.

  The `--principal` flag supports only the following [IAM principal identifier](https://docs.cloud.google.com/iam/docs/principal-identifiers) formats:

  - Google Account
  - Service account
  - Single identity in a workforce identity pool
  - Single identity in a workload identity pool

When you create a reservation assignment, wait at least 5 minutes before running a query. Otherwise the query might be billed using on-demand pricing.

### Configure project caps and scheduling policy overrides

You can create project caps, which are a type of assignment rule, to configure project-specific overrides for a reservation's default [scheduling policies](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#scheduling-policies) . For example, you can limit the slot consumption and the number of concurrent queries for the project.

Unlike other kinds of reservation assignments that determine which reservation a project uses, project caps are assignment resources that control only the scheduling behavior for a specific project.

When you create a project cap, the following limitations apply:

- The *assignee* must be a Google Cloud project. Folders and organizations aren't supported.
- The *job type* must be unset or explicitly set to `JOB_TYPE_UNSPECIFIED` .
- Changes to the `max_slots` policy value require a new query to start before the update takes effect.
- Project-level slot consumption caps aren't enforced on the training phase of `ML_EXTERNAL` jobs. See [Assign slots to BigQuery ML workloads](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#assign-ml-workload) for more details.

To create project caps through these scheduling policy assignments, select one of the following options:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, go to **Administration** \> **Workload management** .

3.  Click the **Assignment rules** tab.

4.  Click **Create assignment rule** .

5.  In the **Rule type** list, select **Project Cap** .

6.  In the **Job Scope** section, configure the following fields:

    - In the **Select a project** field, click **Browse** , select a project, and then click **Select** .
    - In the **Reservation** list, select a reservation.

7.  Click **Continue** .

8.  In the **Project Override** section, keep the **Override** checkboxes selected as needed and enter values in the **Max slots** and **Max concurrency** fields.

9.  Click **Create** .

### SQL

To create a project scheduling policy assignment, use the `CREATE ASSIGNMENT` DDL statement with the `scheduling_policy_max_slots` and `scheduling_policy_concurrency` options.

```sql
CREATE ASSIGNMENT
  `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
OPTIONS (
  assignee = 'projects/PROJECT_ID',
  scheduling_policy_max_slots = MAX_SLOTS,
  scheduling_policy_concurrency = MAX_CONCURRENCY);
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation
- `RESERVATION_NAME` : the name of the reservation
- `ASSIGNMENT_ID` : the ID of the assignment
- `PROJECT_ID` : the Google Cloud project identifier being assigned
- `MAX_SLOTS` : the maximum limit on the slot consumption of queries running in the project
- `MAX_CONCURRENCY` : the upper bound on the number of simultaneous queries admitted for the project

### bq

To create a scheduling policy assignment using the `bq` command-line tool, use the `bq mk` command with the `--scheduling_policy_max_slots` and `--scheduling_policy_concurrency` flags.

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=RESERVATION_NAME \
    --assignee_id=PROJECT_ID \
    --assignee_type=PROJECT \
    --scheduling_policy_max_slots=MAX_SLOTS \
    --scheduling_policy_concurrency=MAX_CONCURRENCY
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation
- `RESERVATION_NAME` : the name of the reservation
- `PROJECT_ID` : the Google Cloud project identifier being assigned
- `MAX_SLOTS` : the maximum limit on the slot consumption of queries running in the project
- `MAX_CONCURRENCY` : the upper bound on the number of simultaneous queries admitted for the project

To modify or remove an existing scheduling policy assignment, use the `ALTER ASSIGNMENT` DDL statement:

```sql
ALTER ASSIGNMENT
  `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
SET OPTIONS (
  scheduling_policy_max_slots = NEW_MAX_SLOTS,
  scheduling_policy_concurrency = NEW_MAX_CONCURRENCY);
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation
- `RESERVATION_NAME` : the name of the reservation
- `ASSIGNMENT_ID` : the ID of the assignment
- `NEW_MAX_SLOTS` : the maximum limit on the slot consumption of queries running in the project
- `NEW_MAX_CONCURRENCY` : the upper bound on the number of simultaneous queries admitted for the project

To remove a scheduling policy setting, set its value to `NULL` . To remove all scheduling policy settings, delete the assignment.

To view active scheduling policy overrides, check the `scheduling_policy` and `assignment_type` columns in the `INFORMATION_SCHEMA.ASSIGNMENTS` view.

### Assign a project or folder to a reservation

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, go to **Administration** \> **Workload management** .

3.  Open the **Create assignment rule** pane using either of the following methods:

    - On the **Capacity management** tab, click the **Slot Reservations** sub-tab, find the reservation, click **Actions** , and then click **Create assignment** .
    - Click the **Assignment rules** tab, and then click **Create assignment rule** .

4.  In the **Rule type** list, verify that **Job Routing (Assignment)** is selected.

5.  In the **Assignee** section, configure the following fields:

    - In the **Select an organization, folder or project** field, click **Browse** , select the project or folder, and then click **Select** .

    - In the **Job Type** list, select a job type to assign for this reservation (for example, `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL` ; the default is `QUERY` ).

      For more information about job types, see [reservation assignments](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) .

    - Optional: In the **User (optional)** field, enter the email address of the user, service account, or third-party identity.

6.  Click **Continue** .

7.  In the **Reservation** list, verify or select the reservation.

8.  Click **Create** .

### SQL

To assign a project to a reservation, use the [`CREATE ASSIGNMENT` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_assignment_statement) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    CREATE ASSIGNMENT
      `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
    OPTIONS(
      assignee="projects/PROJECT_ID",
      job_type="JOB_TYPE",
      principal="PRINCIPAL");
    ```

    Replace the following:

    - `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource

    - `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

    - `RESERVATION_NAME` : the name of the reservation

    - `ASSIGNMENT_ID` : the ID of the assignment

      The ID must be unique to the project and location, start and end with a lowercase letter or a number, and contain only lowercase letters, numbers, and dashes.

    - `PROJECT_ID` : the ID of the project to assign to the reservation

    - `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

    - Optional: `PRINCIPAL` : the identity format specifying the user, service account, or third-party identity. The `principal` field supports only the following [IAM principal identifier](https://docs.cloud.google.com/iam/docs/principal-identifiers) formats:

      - Google Account
      - Service account
      - Single identity in a workforce identity pool
      - Single identity in a workload identity pool

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

To assign jobs to a reservation, use the `bq mk` command with the `--reservation_assignment` flag:

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=RESERVATION_NAME \
    --assignee_type=PROJECT \
    --assignee_id=PROJECT_ID \
    --job_type=JOB_TYPE \
    --principal=PRINCIPAL
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource

- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

- `RESERVATION_NAME` : the name of the reservation

- `PROJECT_ID` : the ID of the project to assign to this reservation

- `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

- Optional: `PRINCIPAL` : the identity format specifying the user, service account, or third-party identity.

  The `--principal` flag supports only the following [IAM principal identifier](https://docs.cloud.google.com/iam/docs/principal-identifiers) formats:

  - Google Account
  - Service account
  - Single identity in a workforce identity pool
  - Single identity in a workload identity pool

### Terraform

Use the [`google_bigquery_reservation_assignment`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_reservation_assignment) resource.

> **Note:** To create BigQuery objects using Terraform, you must enable the [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

The following example assigns a project to the reservation named `my-reservation` :

```terraform
resource "google_bigquery_reservation" "default" {
  name              = "my-reservation"
  location          = "us-central1"
  slot_capacity     = 100
  edition           = "ENTERPRISE"
  ignore_idle_slots = false # Use idle slots from other reservations
  concurrency       = 0     # Automatically adjust query concurrency based on available resources
  autoscale {
    max_slots = 200 # Allow the reservation to scale up to 300 slots (slot_capacity + max_slots) if needed
  }
}

data "google_project" "project" {}

resource "google_bigquery_reservation_assignment" "default" {
  assignee    = "projects/${data.google_project.project.project_id}"
  job_type    = "QUERY"
  reservation = google_bigquery_reservation.default.id
}
```

To apply your Terraform configuration in a Google Cloud project, complete the steps in the following sections.

## Prepare Cloud Shell

1.  Launch [Cloud Shell](https://shell.cloud.google.com/) .

2.  Set the default Google Cloud project where you want to apply your Terraform configurations.

    You only need to run this command once per project, and you can run it in any directory.

    ```
    export GOOGLE_CLOUD_PROJECT=PROJECT_ID
    ```

    Environment variables are overridden if you set explicit values in the Terraform configuration file.

## Prepare the directory

Each Terraform configuration file must have its own directory (also called a *root module* ).

1.  In [Cloud Shell](https://shell.cloud.google.com/) , create a directory and a new file within that directory. The filename must have the `.tf` extension—for example `main.tf` . In this tutorial, the file is referred to as `main.tf` .

    ```
    mkdir DIRECTORY && cd DIRECTORY && touch main.tf
    ```

2.  If you are following a tutorial, you can copy the sample code in each section or step.

    Copy the sample code into the newly created `main.tf` .

    Optionally, copy the code from GitHub. This is recommended when the Terraform snippet is part of an end-to-end solution.

3.  Review and modify the sample parameters to apply to your environment.

4.  Save your changes.

5.  Initialize Terraform. You only need to do this once per directory.

    ```
    terraform init
    ```

    Optionally, to use the latest Google provider version, include the `-upgrade` option:

    ```
    terraform init -upgrade
    ```

## Apply the changes

1.  Review the configuration and verify that the resources that Terraform is going to create or update match your expectations:

    ```
    terraform plan
    ```

    Make corrections to the configuration as necessary.

2.  Apply the Terraform configuration by running the following command and entering `yes` at the prompt:

    ```
    terraform apply
    ```

    Wait until Terraform displays the "Apply complete!" message.

3.  [Open your Google Cloud project](https://console.cloud.google.com/) to view the results. In the Google Cloud console, navigate to your resources in the UI to make sure that Terraform has created or updated them.

> **Note:** Terraform samples typically assume that the required APIs are enabled in your Google Cloud project.

When you create a reservation assignment, wait at least 5 minutes before running a query. Otherwise the query might be billed using on-demand pricing.

To make a project that only uses [idle slots](https://docs.cloud.google.com/bigquery/docs/slots#idle_slots) , [create a reservation](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#create_reservations) with `0` slots assigned to it, then follow the prior steps to assign the project to that reservation.

> **Note:** A project can be assigned to at most one reservation in a single region.

### User-specific assignments

You can assign a reservation to a specific principal such as a user or service account within a project, folder, or organization. This is useful for routing specific users' workloads to dedicated reservations.

When resolving which reservation to use for a job, BigQuery evaluates assignments in the following order:

1.  Evaluate the resource hierarchy, starting with the project, then parent folders, and then the organization.
2.  At each level of the hierarchy, BigQuery first checks for an assignment that matches the principal that is running the job.
3.  If no assignment matches the principal at that level, check for a general assignment without a principal at the same level.
4.  If no assignment is found, move to the next level in the hierarchy.

By default, a project-level assignment without a principal takes priority over a folder-level assignment with a principal. To give a folder-level or organization-level assignment priority over a project-level assignment, assign a higher [precedence](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#routing-and-precedence) value to the folder-level or organization-level assignment.

#### Supported principal formats

The `principal` option supports the following [IAM v2 principal](https://docs.cloud.google.com/iam/docs/principal-identifiers) formats:

| Identity type                      | Principal format                                                                                                                               |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Users                              | `principal://goog/subject/ `` EMAIL_ADDRESS`                                                                                                   |
| Service accounts                   | `principal://iam.googleapis.com/projects/-/serviceAccounts/ `` EMAIL_ADDRESS`                                                                  |
| Workforce identity pool identities | `principal://iam.googleapis.com/locations/global/workforcePools/ `` POOL_ID `` /subject/ `` SUBJECT_ID`                                        |
| Workload identity pool identities  | `principal://iam.googleapis.com/projects/ `` PROJECT_NUMBER `` /locations/global/workloadIdentityPools/ `` POOL_ID `` /subject/ `` SUBJECT_ID` |

> **Note:** The value `unknown_or_deleted_user` is a sentinel value used by the system to represent a deleted or disabled user account. You can't assign reservations using this value.

#### Assign a principal to a reservation

### SQL

To create a user-specific assignment, use the `CREATE ASSIGNMENT` DDL statement with the `principal` option.

```sql
CREATE ASSIGNMENT
  `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
OPTIONS (
  assignee = 'projects/PROJECT_ID',
  principal = 'principal://goog/subject/EMAIL_ADDRESS',
  job_type = 'QUERY');
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation
- `RESERVATION_NAME` : the name of the reservation
- `ASSIGNMENT_ID` : the assignment ID
- `PROJECT_ID` : the project ID
- \` ` EMAIL_ADDRESS ` : the user's email address
- `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

### bq

To create a user-specific assignment, use the `bq mk` command with the `--principal` flag:

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=RESERVATION_NAME \
    --assignee_id=PROJECT_ID \
    --assignee_type=PROJECT \
    --principal=PRINCIPAL \
    --job_type=JOB_TYPE
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation
- `RESERVATION_NAME` : the name of the reservation
- `ASSIGNMENT_ID` : the assignment ID
- `PROJECT_ID` : the project ID
- `PRINCIPAL: the principal identifier, for example,` principal://goog/subject/ ` EMAIL_ADDRESS ` \`
- `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

### Assign a project to `none`

Assignments to `none` represent the absence of an assignment. Projects assigned to `none` use on-demand pricing.

> **Note:** Assignments to `none` are supported for QUERY jobs only.

### SQL

To assign a project to `none` , use the [`CREATE ASSIGNMENT` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_assignment_statement) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    CREATE ASSIGNMENT
      `ADMIN_PROJECT_ID.region-LOCATION.none.ASSIGNMENT_ID`
    OPTIONS(
      assignee="projects/PROJECT_ID",
      job_type="QUERY");
    ```

    Replace the following:

    - `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of jobs that should use on-demand pricing

    - `ASSIGNMENT_ID` : the ID of the assignment

      The ID must be unique to the project and location, start and end with a lowercase letter or a number, and contain only lowercase letters, numbers, and dashes.

    - `PROJECT_ID` : the ID of the project to assign to the reservation

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

To assign a project to `none` , use the `bq mk` command with the `--reservation_assignment` flag:

```
bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=none \
    --job_type=QUERY \
    --assignee_id=PROJECT_ID \
    --assignee_type=PROJECT
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of jobs that should use on-demand pricing
- `PROJECT_ID` : the ID of the project to assign to `none`

### Terraform

Use the [`google_bigquery_reservation_assignment`](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_reservation_assignment) resource.

> **Note:** To create BigQuery objects using Terraform, you must enable the [Cloud Resource Manager API](https://docs.cloud.google.com/resource-manager/reference/rest) .

To authenticate to BigQuery, set up Application Default Credentials. For more information, see [Set up authentication for client libraries](https://docs.cloud.google.com/bigquery/docs/authentication#client-libs) .

The following example assigns a project to `none` :

```terraform
resource "google_bigquery_reservation_assignment" "default" {
  assignee    = "projects/PROJECT_ID"
  job_type    = "QUERY"
  reservation = "projects/ADMIN_PROJECT_ID/locations/LOCATION/reservations/none"
}
```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of jobs that should use on-demand pricing
- `PROJECT_ID` : the ID of the project to assign to `none`

To apply your Terraform configuration in a Google Cloud project, complete the steps in the following sections.

## Prepare Cloud Shell

1.  Launch [Cloud Shell](https://shell.cloud.google.com/) .

2.  Set the default Google Cloud project where you want to apply your Terraform configurations.

    You only need to run this command once per project, and you can run it in any directory.

    ```
    export GOOGLE_CLOUD_PROJECT=PROJECT_ID
    ```

    Environment variables are overridden if you set explicit values in the Terraform configuration file.

## Prepare the directory

Each Terraform configuration file must have its own directory (also called a *root module* ).

1.  In [Cloud Shell](https://shell.cloud.google.com/) , create a directory and a new file within that directory. The filename must have the `.tf` extension—for example `main.tf` . In this tutorial, the file is referred to as `main.tf` .

    ```
    mkdir DIRECTORY && cd DIRECTORY && touch main.tf
    ```

2.  If you are following a tutorial, you can copy the sample code in each section or step.

    Copy the sample code into the newly created `main.tf` .

    Optionally, copy the code from GitHub. This is recommended when the Terraform snippet is part of an end-to-end solution.

3.  Review and modify the sample parameters to apply to your environment.

4.  Save your changes.

5.  Initialize Terraform. You only need to do this once per directory.

    ```
    terraform init
    ```

    Optionally, to use the latest Google provider version, include the `-upgrade` option:

    ```
    terraform init -upgrade
    ```

## Apply the changes

1.  Review the configuration and verify that the resources that Terraform is going to create or update match your expectations:

    ```
    terraform plan
    ```

    Make corrections to the configuration as necessary.

2.  Apply the Terraform configuration by running the following command and entering `yes` at the prompt:

    ```
    terraform apply
    ```

    Wait until Terraform displays the "Apply complete!" message.

3.  [Open your Google Cloud project](https://console.cloud.google.com/) to view the results. In the Google Cloud console, navigate to your resources in the UI to make sure that Terraform has created or updated them.

> **Note:** Terraform samples typically assume that the required APIs are enabled in your Google Cloud project.

If there are no reservations in the administration project, then you must use the bq command-line tool to view projects assigned to `none` .

### Override a reservation on a query

To use a specific reservation in a query, you need the following Identity and Access Management (IAM) permission:

- `bigquery.reservations.use` on the reservation or its [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) .

To assign a query to run in a specific reservation, do one of the following:

### Console

1.  Go to the **BigQuery** page.

2.  Click **SQL query** .

3.  In the query editor, enter a valid GoogleSQL query.

4.  Click **Edit** \> **Query settings** .

5.  Clear the **Automatic location selection** checkbox, and then select the location the reservation is in.

6.  In the **Reservation** list, select the reservation you want the query to run in.

7.  Click **Save** .

8.  [Write a query in the editor tab and run it](https://docs.cloud.google.com/bigquery/docs/running-queries) . The query runs in the reservation you specified.

### SQL

Set the `@@reservation` system variable in the session to assign the reservation your query runs in:

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    SET @@reservation='RESERVATION';
    SELECT QUERY;
    ```

    Replace the following:

    - `RESERVATION` : the reservation you want the query to run in.

    - `QUERY` : the query you want to run.

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

For example, the following query uses the [`SET`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/procedural-language#set) statement to set the reservation to the `test-reservation` in the `US` multi-region, then calls a basic query:

```sql
SET @@reservation='projects/project1/locations/US/reservations/test-reservation';
SELECT 42;
```

### bq

1.  In the Google Cloud console, activate Cloud Shell.

    At the bottom of the Google Cloud console, a [Cloud Shell](https://docs.cloud.google.com/shell/docs/how-cloud-shell-works) session starts and displays a command-line prompt. Cloud Shell is a shell environment with the Google Cloud CLI already installed and with values already set for your current project. It can take a few seconds for the session to initialize.

2.  In Cloud Shell, run the query by using the [`bq query` command](https://docs.cloud.google.com/bigquery/docs/reference/bq-cli-reference#bq_query) with the `--reservation_id` flag:

    ```bash
    bq query --use_legacy_sql=false --reservation_id=RESERVATION_ID
    'QUERY'
    ```

    Replace the following:

    - `RESERVATION_ID` : the reservation you want to run the query in.

    - `QUERY` : the SQL statement for the query.

    For example, the following query runs in the `test-reservation` reservation in the `US` multi-region:

    ```bash
    bq query --reservation_id=project1.US:test-reservation 'SELECT 42;'
    ```

### Python

Set the `reservation` property on a [`QueryJobConfig`](https://docs.cloud.google.com/python/docs/reference/bigquery/latest/google.cloud.bigquery.job.QueryJobConfig#google_cloud_bigquery_job_QueryJobConfig_reservation) object:

```python
from google.cloud import bigquery

# Construct a BigQuery client object.
client = bigquery.Client()

reservation = "projects/PROJECT_ID/locations/LOCATION/reservations/RESERVATION_NAME"

# Set the job configuration.
job_config = bigquery.QueryJobConfig(reservation=reservation)

# Submit the query.
query_job = client.query("SELECT 42;", job_config=job_config)

# Wait for the query to finish.
query_job.result()

print(f"Job {query_job.job_id} executed in reservation {query_job.reservation_id}.")
```

Replace the following:

- `PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation.
- `RESERVATION_NAME` : the name of the reservation.

### API

To specify a reservation using the API, [insert a new job](https://docs.cloud.google.com/bigquery/docs/reference/rest/v2/jobs/insert) and populate the `query` job configuration property. Specify your reservation in the `reservation` field.

> **Caution:** A query can use a reservation declared in another project. However, the query and the reservation must be in the same organization and in the same location.

#### VPC Service Controls considerations

When you override a reservation on a query, BigQuery runs a [VPC Service Controls](https://docs.cloud.google.com/bigquery/docs/vpc-sc) check for the `bigquery.reservations.use` permission against the reservation's [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) . This check uses the BigQuery API ( `bigquery.googleapis.com` ), not the BigQuery Reservation API ( `bigqueryreservation.googleapis.com` ).

When a query uses a standard project, folder, organization, or principal assignment, or when the assignment is to `none` , BigQuery doesn't run a VPC Service Controls check against the administration project.

If you use VPC Service Controls to protect `bigquery.googleapis.com` , the following requirements apply when you override a reservation on a query:

- If the query project, any data projects accessed by the query, and the administration project are in the same service perimeter, no additional [ingress or egress rules](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules) are required between them.
- If the caller's network, the query project, or a data project is inside a service perimeter that doesn't include the administration project, configure an egress rule on that perimeter to allow outbound access to `bigquery.googleapis.com` targeting the administration project.
- If the administration project is inside a service perimeter, configure an ingress rule for callers outside that perimeter to access `bigquery.googleapis.com` on the administration project. If the query project or a data project is outside that perimeter, also configure an egress rule on the administration project's perimeter to allow outbound access to `bigquery.googleapis.com` targeting those projects.

Because the `bigquery.reservations.use` permission isn't listed in [Supported service method restrictions](https://docs.cloud.google.com/vpc-service-controls/docs/supported-method-restrictions) , `operations` -based ingress and egress rules that target the administration project must allow all methods ( `method: '*'` ) on the `bigquery.googleapis.com` service. Alternatively, you can use [IAM roles in ingress and egress rules](https://docs.cloud.google.com/vpc-service-controls/docs/configure-iam-roles) ( `roles:` ) with a predefined or organization-level custom role that includes the `bigquery.reservations.use` permission, subject to the [limitations](https://docs.cloud.google.com/vpc-service-controls/docs/configure-iam-roles#limitations) . Egress rules on the administration project's perimeter that target query or data projects evaluate those projects' query and data permissions, such as `bigquery.jobs.create` and `bigquery.tables.getData` , which you can restrict without allowing all methods.

### Assign slots to BigQuery ML workloads

The following sections provide information on reservation assignment requirements for BigQuery ML models. You can create these reservation assignments by following the procedures in [Assign an organization to a reservation](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#assign-organization) or [Assign a project or folder to a reservation](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#assign_my_prod_project_to_prod_reservation) .

#### External models

The following BigQuery ML model types use external services:

- [Autoencoder](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-autoencoder)
- [AutoML](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-automl)
- [Boosted tree](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-boosted-tree)
- [Deep Neural Network (DNN)](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-dnn-models)
- [Random forest](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-random-forest)
- [Wide-and-Deep Network](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-wnd-models)

You can assign reserved slots to queries using these services by creating a reservation assignment that uses the `ML_EXTERNAL` job type. If no reservation assignment with an `ML_EXTERNAL` job type is found, the query job runs using [on-demand pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing) .

For external model training jobs, the slots in the reservation assignment are used for preprocessing, training, and postprocessing steps. During training, the slots aren't preemptible, but during preprocessing and postprocessing, idle slots can be used.

#### Matrix factorization models

To create a matrix factorization model you must [create a reservation](https://docs.cloud.google.com/bigquery/docs/reservations-tasks#create_reservations) that uses the BigQuery [Enterprise or Enterprise Plus edition](https://docs.cloud.google.com/bigquery/docs/editions-intro) , and then create a reservation assignment that uses the `QUERY` job type.

#### Other model types

For BigQuery ML models that aren't external models or matrix factorization models, you can assign reserved slots to queries using these services by creating a reservation assignment that uses the `QUERY` job type. If no reservation assignment with a `QUERY` job type is found, the query job runs using [on-demand pricing](https://cloud.google.com/bigquery/pricing#on_demand_pricing) .

## Conditional assignments and precedence

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Note:** To get support or provide feedback for this feature, contact <bigquery-wlm-feedback@google.com> .

BigQuery reservation assignments let you route jobs using *conditions* and *precedence* :

**Conditions**  
Match jobs based on their [labels](https://docs.cloud.google.com/bigquery/docs/labels-intro) or job IDs using short boolean expressions written in [Common Expression Language (CEL)](https://cel.dev/) .

**Precedence**  
Assigns a numeric priority ( `0` by default) so you can control which assignment applies when multiple rules match the same job.

When multiple teams, pipelines, or business intelligence (BI) tools share a single Google Cloud project, conditional assignments and precedence let you route workloads centrally without splitting projects or modifying client code. You can match job labels and job IDs configured through the bq command-line tool, SQL, the BigQuery API, or other client tools.

Common use cases include the following:

- Route production pipeline jobs to a dedicated reservation and ad hoc queries to a shared reservation within one project.
- Isolate batch workloads from interactive queries by matching job ID prefixes (such as Airflow DAGs versus BigQuery Studio queries).
- Enforce organization-level or folder-level routing for labeled workloads over project-level default assignments.
- Send selected batch or backfill jobs to [on-demand pricing](https://docs.cloud.google.com/bigquery/pricing#on_demand_pricing) while keeping other project workloads on reserved slots.

### How routing and precedence work

When a BigQuery job starts, BigQuery selects a reservation by evaluating the following criteria in order:

- **Job-level overrides:** If the job specifies an explicit [reservation override](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#reservation) , BigQuery routes the job to that reservation.
- **Highest precedence:** Among all matching assignments across the project, folders, and organization, BigQuery applies the assignment with the highest numeric `precedence` value.
- **Resource hierarchy:** If multiple matching assignments have the same `precedence` value, BigQuery applies the assignment closest to the job in the resource hierarchy (project takes priority over folder, which takes priority over organization).
- **Specificity:** If matching assignments at the same hierarchy level have the same `precedence` value, conditional assignments take priority over unconditional assignments, and assignments matching a specific `principal` take priority over generic assignments.

> **Tip:** Leave default catch-all assignments at precedence `0` , and number conditional rules in increments of `10` or `100` (such as `10` , `20` , or `100` ) so you can insert new rules later without renumbering existing ones. Negative numbers (such as `-10` ) also work for low-priority fallback rules. If a conditional rule and an unconditional user-specific rule have the same precedence value, the conditional rule takes priority; assign a higher precedence value to the user-specific rule if you want it to apply first.

#### Route selected jobs to on-demand billing

You can set conditions and precedence on [`none` assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#assign-project-to-none) (for `QUERY` jobs) to route matching jobs to on-demand billing instead of reserved slots:

- Because precedence is evaluated before the project, folder, and organization hierarchy, a project-level `none` assignment at precedence `0` doesn't override a matching folder or organization rule with a positive precedence (such as `50` ). Set a higher precedence (such as `60` ) on the `none` assignment when it needs to take priority.
- You can't update `none` assignments in place. To change the condition or precedence on a `none` assignment, delete it and create a new one.

### Write condition expressions

Condition expressions use a boolean subset of [Common Expression Language (CEL)](https://cel.dev/) to match jobs based on their labels and job IDs.

#### Supported fields

You can reference the following fields in a condition expression:

| Field        | Description                                                                                                                                                                                                                                                                |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `job.labels` | Key-value [labels](https://docs.cloud.google.com/bigquery/docs/adding-labels) attached to the BigQuery job (using SQL `SET @@query_label` , `--label` in the bq command-line tool, or the job configuration API). Label keys and values in BigQuery are lowercase strings. |
| `job.id`     | The short BigQuery job ID, without any project or location prefix.                                                                                                                                                                                                         |

#### Supported operators and string functions

The following table lists the supported operators and string functions for condition expressions:

| Operation                | Syntax                                        | Example                                                    |
|--------------------------|-----------------------------------------------|------------------------------------------------------------|
| Equals or not equals     | `==` , `!=`                                   | `job.labels['env'] == 'prod'`                              |
| Label key exists         | `'key' in job.labels` , `has(job.labels.key)` | `'env' in job.labels && job.labels['env'] == 'prod'`       |
| Prefix or suffix match   | `startsWith(...)` , `endsWith(...)`           | `job.id.startsWith('airflow_etl_')`                        |
| Substring match          | `contains(...)`                               | `job.id.contains('_backfill_')`                            |
| Regular expression (RE2) | `matches(...)`                                | `job.id.matches('^dbt_(prod|staging)_.*')`                 |
| Boolean logic            | `&&` , `||` , `!` , `()`                      | `job.labels['team'] == 'fin' && !job.id.contains('adhoc')` |

#### Condition examples

The following table provides examples of condition expressions for common routing scenarios:

| Goal                                        | Condition expression                                                                     |
|---------------------------------------------|------------------------------------------------------------------------------------------|
| Match a single label value                  | `job.labels['env'] == 'prod'`                                                            |
| Match either of two label values            | `'env' in job.labels && (job.labels['env'] == 'prod' || job.labels['env'] == 'staging')` |
| Match any job that has a specific label key | `'cost_center' in job.labels`                                                            |
| Match unlabeled or non-prod jobs            | `!('env' in job.labels) || job.labels['env'] != 'prod'`                                  |
| Match interactive BigQuery Studio queries   | `job.id.startsWith('bquxjob_')`                                                          |
| Match BigQuery scheduled queries            | `job.id.startsWith('scheduled_query_')`                                                  |
| Combine a label and a job ID prefix         | `job.labels['pipeline'] == 'nightly' && job.id.startsWith('airflow_')`                   |

#### Guidelines for condition expressions

BigQuery validates every condition expression when you create or update an assignment:

- **Keep expressions simple and boolean:** every condition must evaluate to `true` or `false` , use literal string label keys (such as `job.labels['env']` ), and reference only `job.labels` and `job.id` . Loops and comprehension macros (such as `all` and `exists` ) and Resource Manager tags aren't supported. If you set a condition `title` or `description` , the `expression` can't be empty.
- **Check whether a label exists when using `!=` or `!` :** if a job doesn't have an `env` label, `job.labels['env'] != 'prod'` evaluates to `false` (not matching) rather than `true` , because BigQuery treats missing-key lookups as non-matching instead of failing the job.
  - To match jobs where `env` is either missing or not `prod` , write: `!('env' in job.labels) || job.labels['env'] != 'prod'`
  - To match jobs that have an `env` label set to anything except `prod` , write: `'env' in job.labels && job.labels['env'] != 'prod'`
- **Omit project and location prefixes from `job.id` :** tools and logs often display full job identifiers such as `my-project:US.my_job_id` , but inside a condition `job.id` holds only `my_job_id` . BigQuery generates a random UUID for `job.id` unless your client or orchestration tool sets a custom job ID or prefix.

### Required roles

To get the permissions that you need to create, update, list, or delete conditional assignments, ask your administrator to grant you the [BigQuery Resource Editor](https://docs.cloud.google.com/iam/docs/roles-permissions/bigquery#bigquery.resourceEditor) ( `roles/bigquery.resourceEditor` ) IAM role on the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) and the assignee (for create, update, and delete operations). For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

This predefined role contains the permissions required to create, update, list, or delete conditional assignments. To see the exact permissions that are required, expand the **Required permissions** section:

#### Required permissions

The following permissions are required to create, update, list, or delete conditional assignments:

- `bigquery.reservationAssignments.create`
- `bigquery.reservationAssignments.update`
- `bigquery.reservationAssignments.list`
- `bigquery.reservationAssignments.delete`

You might also be able to get these permissions with [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

For more information about IAM roles in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### Create, update, and manage conditional assignments

Select one of the following options to create, update, list, or delete conditional assignments:

### Console

You can create, view, and delete conditional assignments in the Google Cloud console. Updating an existing conditional assignment in place in the Google Cloud console isn't supported during Preview. The **Condition** and **Precedence** controls and columns also aren't available when you sign in to the Google Cloud console by using [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) , use the [jurisdictional Google Cloud console](https://docs.cloud.google.com/assured-workloads/docs/jurisdictional-console) , or work in Google Cloud Dedicated universes. Use SQL DDL, the bq command-line tool, or the BigQuery Reservation API to manage conditional assignments in those cases or to update or clear conditions and precedence on an existing assignment.

- **Create a conditional assignment:**

  1.  In the Google Cloud console, go to the **BigQuery** page.

  2.  In the navigation menu, go to **Administration** \> **Workload management** .

  3.  Click the **Assignment rules** tab.

  4.  In the **Location** list, select the location of the reservation.

  5.  Click **Create assignment rule** .

  6.  In the **Rule type** section, verify that **Job routing** is selected.

  7.  In the **Scope** section, in the **Select an organization, folder or project** field, click **Browse** , select the project, folder, or organization, and then click **Select** .

  8.  In the **Routing configuration** section, configure the following:

      - In the **Job Type** list, select a job type (such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL` ; the default is `QUERY` ).
      - In the **Reservation** list, select the target reservation.
      - Optional: In the **User (optional)** field, enter the email address of a user or service account, or the `principal://` [IAM principal identifier](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#supported_principal_formats) of a third-party identity.
      - In the **Precedence** field, enter an integer priority value ( `0` by default; higher numbers take priority).
      - Under **Condition** , in the **Expression** field, enter a boolean CEL expression (for example, `job.labels['env'] == 'prod' && job.id.startsWith('airflow_')` ). A visual condition builder isn't available during Preview.

  9.  Click **Create rule** .

- **View conditional assignments:**

  1.  In the Google Cloud console, go to **BigQuery** \> **Administration** \> **Workload management** .
  2.  Click the **Assignment rules** tab.
  3.  In the **Location** list, select the location of the reservation.
  4.  To view the **Precedence** and **Condition** columns in the assignment rules table, select **All rules** or **Job routing** .

- **Delete an assignment:**

  1.  In the Google Cloud console, go to **BigQuery** \> **Administration** \> **Workload management** .
  2.  Click the **Assignment rules** tab.
  3.  In the **Location** list, select the location of the reservation.
  4.  For the assignment rule that you want to delete, click **More options** , and then click **Delete** .
  5.  In the **Delete assignment rule?** dialog, click **Delete** to confirm.

### SQL

You can create, update, and delete conditional assignments using the [`CREATE ASSIGNMENT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_assignment_statement) , [`ALTER ASSIGNMENT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#alter_assignment_statement) , and [`DROP ASSIGNMENT`](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_assignment_statement) DDL statements. Pass the condition as a JSON value (for example, using `JSON_OBJECT` ).

- **Create a conditional assignment:**

  ```sql
  CREATE ASSIGNMENT `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
  OPTIONS (
    assignee = 'projects/PROJECT_ID',
    job_type = 'QUERY',
    precedence = 20,
    condition = JSON_OBJECT(
      'expression', "job.labels['env'] == 'prod' && job.id.startsWith('airflow_')",
      'title', 'Prod Airflow Queries',
      'description', 'Routes production Airflow queries to the ETL reservation'
    )
  );
  ```

- **Update an assignment:**

  ```sql
  ALTER ASSIGNMENT `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
  SET OPTIONS (
    precedence = 30,
    condition = JSON_OBJECT(
      'expression', "job.labels['env'] == 'prod'",
      'title', 'All Prod Queries'
    )
  );
  ```

- **Clear a condition:**

  ```sql
  ALTER ASSIGNMENT `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`
  SET OPTIONS (
    condition = NULL
  );
  ```

- **Delete an assignment:**

  ```sql
  DROP ASSIGNMENT `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`;
  ```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation.
- `RESERVATION_NAME` : the name of the reservation.
- `ASSIGNMENT_ID` : the ID of the assignment.
- `PROJECT_ID` : the ID of the project assigned to the reservation.

### bq

The `--condition` and `--precedence` flags require the [Google Cloud CLI](https://docs.cloud.google.com/sdk/docs/install) version `583.0.0` or later, and the individual condition flags ( `--condition_expression` , `--condition_title` , and `--condition_description` ) require version `593.0.0` or later (check your version with `gcloud version` ). You can specify condition fields individually or pass a single JSON string with `--condition` . You can't combine `--condition` with the individual condition flags.

- **Create a conditional assignment:**

  ```bash
  bq mk \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --reservation_id=RESERVATION_NAME \
    --job_type=QUERY \
    --assignee_type=PROJECT \
    --assignee_id=PROJECT_ID \
    --precedence=20 \
    --condition_expression="job.labels['env'] == 'prod' && job.id.startsWith('airflow_')" \
    --condition_title="Prod Airflow Queries" \
    --condition_description="Routes production Airflow queries to the ETL reservation"
  ```

- **Update an assignment:**

  ```bash
  bq update \
    --reservation_assignment \
    --precedence=30 \
    --condition_expression="job.labels['env'] == 'prod'" \
    --condition_title="All Prod Queries" \
    ADMIN_PROJECT_ID:LOCATION.RESERVATION_NAME.ASSIGNMENT_ID
  ```

- **Clear a condition:**

  ```bash
  bq update \
    --reservation_assignment \
    --condition="" \
    ADMIN_PROJECT_ID:LOCATION.RESERVATION_NAME.ASSIGNMENT_ID
  ```

- **List or delete assignments:**

  ```bash
  bq ls \
    --reservation_assignment \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --format=prettyjson

  bq rm \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment RESERVATION_NAME.ASSIGNMENT_ID
  ```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation.
- `RESERVATION_NAME` : the name of the reservation.
- `PROJECT_ID` : the ID of the project assigned to the reservation.
- `ASSIGNMENT_ID` : the ID of the assignment.

### API

Use the [BigQuery Reservation API](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations.reservations.assignments) to create, update, and search conditional assignments:

- **Create a conditional assignment:** Use the [`assignments.create`](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations.reservations.assignments/create) method:

  ```bash
  curl -X POST \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    "https://bigqueryreservation.googleapis.com/v1/projects/ADMIN_PROJECT_ID/locations/LOCATION/reservations/RESERVATION_NAME/assignments" \
    -d '{
      "assignee": "projects/PROJECT_ID",
      "jobType": "QUERY",
      "precedence": "20",
      "condition": {
        "expression": "job.labels[\"env\"] == \"prod\"",
        "title": "Prod Queries",
        "description": "Routes env:prod queries to the ETL reservation"
      }
    }'
  ```

- **Update an assignment:** Use the [`assignments.patch`](https://docs.cloud.google.com/bigquery/docs/reference/reservations/rest/v1/projects.locations.reservations.assignments/patch) method to update `precedence` and `condition` :

  ```bash
  curl -X PATCH \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    -H "Content-Type: application/json" \
    "https://bigqueryreservation.googleapis.com/v1/projects/ADMIN_PROJECT_ID/locations/LOCATION/reservations/RESERVATION_NAME/assignments/ASSIGNMENT_ID?updateMask=precedence,condition" \
    -d '{
      "precedence": "50",
      "condition": {
        "expression": "job.labels[\"env\"] == \"prod\" && job.labels[\"tier\"] == \"gold\"",
        "title": "Gold Prod Queries"
      }
    }'
  ```

  To clear a condition and make the assignment unconditional again, send a `PATCH` request with `?updateMask=condition` and an empty JSON body ( `-d '{}'` ), omitting the `condition` field.

- **List assignments across the resource hierarchy:** List all assignments that apply to a project across its folders and organization:

  ```bash
  curl -X GET \
    -H "Authorization: Bearer $(gcloud auth print-access-token)" \
    "https://bigqueryreservation.googleapis.com/v1/projects/ADMIN_PROJECT_ID/locations/LOCATION:searchAllAssignments?query=assignee%3Dprojects%2FPROJECT_ID"
  ```

Replace the following:

- `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation.
- `RESERVATION_NAME` : the name of the reservation.
- `PROJECT_ID` : the ID of the project assigned to the reservation.
- `ASSIGNMENT_ID` : the ID of the assignment.

### Verify which reservation ran a job

Run a test query with a label or custom job ID, then confirm which reservation ran it:

```bash
bq query \
  --use_legacy_sql=false \
  --location=LOCATION \
  --label=env:prod \
  --job_id="airflow_smoke_test_$(date +%s)" \
  'SELECT 1'
```

You can confirm the assigned reservation in three places:

- **Google Cloud console:**
  - In **BigQuery \> Studio** , open **Personal history** or **Project history** , click the job, and view the **Reservation** field in the **Query job details** pane.
  - In **BigQuery \> Administration \> Jobs explorer** , view the **Reservation ID** column in the jobs table, or click a job and view the **Reservation** field on the **Job information** tab.

- **bq command-line tool:** Run `bq show --format=prettyjson -j `` PROJECT_ID `` : `` LOCATION `` . `` JOB_ID` and check `statistics.reservation_id` .

- **[`INFORMATION_SCHEMA.JOBS`](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs) :**

  ```sql
  SELECT
    creation_time,
    job_id,
    job_type,
    reservation_id,
    labels
  FROM
    `PROJECT_ID`.`region-LOCATION`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
  WHERE
    creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
  ORDER BY
    creation_time DESC
  LIMIT 20;
  ```

Replace the following:

- `PROJECT_ID` : the ID of the project where the job ran.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) where the job ran.
- `JOB_ID` : the short ID of the job.

### Surface support and limitations

Conditional assignments and precedence support a subset of interfaces during Preview and are subject to default limits and edition requirements.

#### Surface support

The following table summarizes surface support during Preview:

| Surface                                                                                                                             | Preview status | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SQL DDL                                                                                                                             | Supported      | Create, update, clear, and drop conditional or prioritized assignments using `CREATE ASSIGNMENT` , `ALTER ASSIGNMENT` , and `DROP ASSIGNMENT` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| bq command-line tool ( `583.0.0` or later)                                                                                          | Supported      | Create, update, list, and delete conditional or prioritized assignments. Requires Google Cloud CLI version `583.0.0` or later for `--condition` and `--precedence` , or version `593.0.0` or later for `--condition_expression` , `--condition_title` , and `--condition_description` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| BigQuery Reservation API ( `v1` )                                                                                                   | Supported      | Create, list, search across the hierarchy, move, update, and delete assignments with conditions and precedence.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Google Cloud console                                                                                                                | Partial        | Create conditional assignments with a CEL expression and precedence, view the **Condition** and **Precedence** columns on the **Assignment rules** tab, and delete assignments. Updating existing conditional assignments in place and the visual condition builder aren't supported during Preview. The **Condition** and **Precedence** controls and columns also aren't available when you sign in by using [Workforce Identity Federation](https://docs.cloud.google.com/iam/docs/workforce-identity-federation) , use the [jurisdictional Google Cloud console](https://docs.cloud.google.com/assured-workloads/docs/jurisdictional-console) , or work in Google Cloud Dedicated universes. Use SQL DDL, the bq command-line tool, or the BigQuery Reservation API in those cases or to update existing conditional assignments. |
| Job history ( `INFORMATION_SCHEMA.JOBS` )                                                                                           | Supported      | Shows the resolved reservation and labels for every completed or running job.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assignment views ( [`INFORMATION_SCHEMA.ASSIGNMENTS`](https://docs.cloud.google.com/bigquery/docs/information-schema-assignments) ) | Not in Preview | Condition and precedence columns aren't exposed in assignment or assignment-change views during Preview. Use `bq ls` or the BigQuery Reservation API to inspect rule definitions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Terraform                                                                                                                           | Not in Preview | Use SQL DDL, the bq command-line tool, or the BigQuery Reservation API during Preview.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

#### Limitations of conditional assignments

- **Up to 100 conditional assignments per assignee:** Each project, folder, or organization can have up to 100 conditional assignments per location by default.
- **No duplicate conditions on the same assignee:** Two assignments on the same assignee, job type, and principal scope can't have the exact same condition expression.
- **Up to 2 minutes to take effect:** Creating, updating, moving, or deleting an assignment can take up to about 2 minutes to apply to new jobs in that location.
- **Supported editions and reservations:** Available across all BigQuery regions and multi-regions on Enterprise and Enterprise Plus editions and flat-rate commitments. Not available on the Standard edition, latency-optimized reservations, or assignments that set a per-assignment scheduling policy.
- **System-managed background jobs:** Internal BigQuery maintenance jobs (such as automatic materialized view refreshes, change data capture, search index refreshes, and metadata indexing) don't carry user job labels or custom job IDs. Route those workloads with unconditional assignments scoped to their job type instead of conditions.

## Find reservation assignments

### Required permissions

To search for a reservation assignment for a given project, folder, or organization, you need the following Identity and Access Management (IAM) permission:

- `bigquery.reservationAssignments.list` on the administration project.

Each of the following predefined IAM roles includes this permission:

- `BigQuery Admin`
- `BigQuery Resource Admin`
- `BigQuery Resource Editor`
- `BigQuery Resource Viewer`
- `BigQuery User`

For more information about IAM roles in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

### Find a project's reservation assignment

You can find out if your project, folder, or organization is assigned to a reservation by doing the following:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, go to **Administration** \> **Workload management** .

3.  Find the assignment using either of the following methods:

    - On the **Capacity management** tab, click the **Slot Reservations** sub-tab, expand a reservation to see its assigned resources, or use the **Filter** field to filter by resource name.
    - Click the **Assignment rules** tab to view all assignment rules in the selected location, and use the **Filters** pane to filter them (if the pane is hidden, click **Show filters** ).

### SQL

To find which reservation your project's query jobs are assigned to, query the [`INFORMATION_SCHEMA.ASSIGNMENTS_BY_PROJECT` view](https://docs.cloud.google.com/bigquery/docs/information-schema-reservations#schema) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    SELECT
        assignment_id
      FROM `region-LOCATION`.INFORMATION_SCHEMA.ASSIGNMENTS_BY_PROJECT
      WHERE
        assignee_id = 'PROJECT_ID'
        AND job_type = 'JOB_TYPE';
    ```

    Replace the following:

    - `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of reservations to view
    - `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource
    - `PROJECT_ID` : the ID of the project to assign to the reservation
    - `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

> **Caution:** This command does not work in Cloud Shell. To use this command, run it from a local command line.

To find which reservation your project's query jobs are assigned to, use the `bq show` command with the `--reservation_assignment` flag:

```
bq show \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --job_type=JOB_TYPE \
    --assignee_id=PROJECT_ID \
    --assignee_type=PROJECT
```

To find a user-specific assignment, include the `--principal` flag:

```
bq show \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --job_type=JOB_TYPE \
    --assignee_id=PROJECT_ID \
    --assignee_type=PROJECT \
    --principal=PRINCIPAL
```

Replace the following:

- `ADMIN_PROJECT_ID` : the ID of the project that owns the reservation resource
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of reservations to view
- `JOB_TYPE` : the [type of job](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#assignments) to assign to this reservation, such as `QUERY` , `CONTINUOUS` , `PIPELINE` , `BACKGROUND` , or `ML_EXTERNAL`
- `PROJECT_ID` : the ID of the project
- `PRINCIPAL` : the principal identifier, for example, `principal://goog/subject/ `` EMAIL_ADDRESS`

To view active user-specific assignment rules, check the `principal` column in the `INFORMATION_SCHEMA.ASSIGNMENTS` view or execute `bq ls --reservation_assignment` . Additionally, you can verify which reservation executed a specific job by querying the `INFORMATION_SCHEMA.JOBS` view. When using the `bq show --reservation_assignment` command, you can include the optional `--principal` flag to filter for a specific user assignment.

## Update reservation assignments

You can update a reservation assignment by moving it to another reservation, or by modifying its [precedence or condition expressions](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#manage-conditional-assignments) ( [Preview](https://docs.cloud.google.com/products#product-launch-stages) ).

### Move an assignment to a different reservation

You can move an assignment from one reservation to another reservation within the same region or multi-region location.

You can move an assignment in the following scenarios:

- **Same project and location** : you can move an assignment between reservations in the same administration project and location.
- **Different project, same location** : you can move an assignment to a reservation in a different administration project, provided both reservations are in the same location and the destination administration project is in the same organization as the assignee.

Moving an assignment between reservations in different locations isn't supported because reservations and assignments are scoped to a single location. To move workloads to a reservation in a different location, create a new assignment in the target location for the workloads running there, and delete the existing assignment only after it's no longer needed in the source location. Deleting the existing assignment first causes new jobs in the source location to inherit any parent folder or organization assignment, or to use on-demand pricing if there are no parent assignments ( `CONTINUOUS` jobs fail without a reservation assignment).

To move a reservation assignment, you need the following Identity and Access Management (IAM) permissions:

- On the source administration project: `bigquery.reservationAssignments.delete`
- On the destination administration project: `bigquery.reservationAssignments.create`
- On the assignee: `bigquery.reservationAssignments.create` and `bigquery.reservationAssignments.delete`

If both reservations are in the same administration project, you need these permissions on that administration project and on the assignee.

Each of the following predefined IAM roles includes these permissions:

- `BigQuery Admin`
- `BigQuery Resource Admin`
- `BigQuery Resource Editor`

For more information about IAM roles in BigQuery, see [Predefined roles and permissions](https://docs.cloud.google.com/bigquery/docs/access-control) .

To move an assignment, use the `bq update` command:

```
bq update \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment \
    --destination_reservation_id=DESTINATION_RESERVATION \
    ADMIN_PROJECT_ID:LOCATION.RESERVATION_NAME.ASSIGNMENT_ID
```

Replace the following:

- `ADMIN_PROJECT_ID` : the ID of the administration project that owns the source reservation resource.
- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservations. Both the source and destination reservations must be in the same location.
- `DESTINATION_RESERVATION` : the reservation to move the assignment to. If the destination reservation is in the same administration project, specify the destination reservation name. If the destination reservation is in a different administration project in the same location, specify `DESTINATION_ADMIN_PROJECT_ID `` : `` LOCATION `` . `` DESTINATION_RESERVATION_NAME` .
- `RESERVATION_NAME` : the reservation to move the assignment from.
- `ASSIGNMENT_ID` : the ID of the assignment. To get the assignment ID, see [Find a project's reservation assignment](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#list-assignment) .

> **Note:** Updated reservation assignments only apply to new jobs. Existing jobs continue to use their original reservation assignment.

## Delete reservation assignments

You can remove a project from a reservation by deleting the reservation assignment. If a project is not assigned to any reservations, it inherits any assignments in its parent folders or organizations, or else uses on-demand pricing if there are no parent assignments.

When you delete a reservation assignment, the jobs executing with slots from that reservation continue to run until completion.

### Required permissions

To delete a reservation assignment, you need the following Identity and Access Management (IAM) permission:

- `bigquery.reservationAssignments.delete` on the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) and the assignee.

Each of the following predefined IAM roles includes this permission:

- `BigQuery Admin`
- `BigQuery Resource Admin`
- `BigQuery Resource Editor`

### Remove a project from a reservation

To remove a project from a reservation:

### Console

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the navigation menu, go to **Administration** \> **Workload management** .

3.  Delete the assignment using either of the following methods:

    - On the **Capacity management** tab, click the **Slot Reservations** sub-tab, expand the reservation to find the project, click **Actions** , and then click **Delete** .
    - Click the **Assignment rules** tab, find the assignment rule, click **More options** , and then click **Delete** . In the **Delete assignment rule?** dialog, click **Delete** to confirm.

### SQL

Use the [`DROP ASSIGNMENT` DDL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#drop_assignment_statement) .

1.  In the Google Cloud console, go to the **BigQuery** page.

2.  In the query editor, enter the following statement:

    ```googlesql
    DROP ASSIGNMENT
      `ADMIN_PROJECT_ID.region-LOCATION.RESERVATION_NAME.ASSIGNMENT_ID`;
    ```

    Replace the following:

    - `ADMIN_PROJECT_ID` : the project ID of the [administration project](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management#admin-project) that owns the reservation resource

    - `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

    - `RESERVATION_NAME` : the name of the reservation

    - `ASSIGNMENT_ID` : the ID of the assignment

      To find the assignment ID, see [List a project's reservation assignment](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#list-assignment) .

3.  Click **Run** .

For more information about how to run queries, see [Run an interactive query](https://docs.cloud.google.com/bigquery/docs/running-queries#queries) .

### bq

To remove a project from a reservation, use the `bq rm` command with the `--reservation_assignment` flag:

```
bq rm \
    --project_id=ADMIN_PROJECT_ID \
    --location=LOCATION \
    --reservation_assignment RESERVATION_NAME.ASSIGNMENT_ID
```

Replace the following:

- `ADMIN_PROJECT_ID` : the ID of the project that owns the reservation resource

- `LOCATION` : the [location](https://docs.cloud.google.com/bigquery/docs/locations) of the reservation

- `RESERVATION_NAME` : the name of the reservation

- `ASSIGNMENT_ID` : the ID of the assignment

  To get the assignment ID, see [Find a project's reservation assignment](https://docs.cloud.google.com/bigquery/docs/reservations-assignments#list-assignment) .
