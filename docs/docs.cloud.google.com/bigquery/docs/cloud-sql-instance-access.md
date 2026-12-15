---
name: documents/docs.cloud.google.com/bigquery/docs/cloud-sql-instance-access
uri: https://docs.cloud.google.com/bigquery/docs/cloud-sql-instance-access
title: Configure Cloud SQL instance access
description: Learn how to set up Virtual Private Cloud peering, install the Cloud SQL Auth Proxy, and connect to an internal Cloud SQL IP across different projects.
data_source: docs.cloud.google.com
---

# Configure Cloud SQL instance access

BigQuery Data Transfer Service lets you transfer data from a private Cloud SQL instance across different Google Cloud projects over an internal IP address. To establish this private connection for the [BigQuery Data Transfer Service MySQL connector](https://docs.cloud.google.com/bigquery/docs/mysql-transfer) or the [BigQuery Data Transfer Service PostgreSQL connector](https://docs.cloud.google.com/bigquery/docs/postgresql-transfer) , you configure Virtual Private Cloud peering, a Cloud SQL Auth Proxy, and a network attachment.

## Architecture overview

To transfer data from a private Cloud SQL instance in one project to BigQuery in another project, BigQuery Data Transfer Service requires a connector network to bridge private network connectivity.

VPC Network Peering supports communication only between directly peered networks and doesn't forward traffic from other connections. Therefore, traffic that enters a VPC network through a Private Service Connect network attachment can't cross a peering connection to reach a peered Cloud SQL network. To establish this connection, a Compute Engine VM in the connector network runs the Cloud SQL Auth Proxy. The proxy terminates the incoming connection from the network attachment and establishes an authenticated connection to the Cloud SQL instance over the peered network.

The following diagram illustrates the network components and data path between BigQuery Data Transfer Service and a private Cloud SQL instance:

![BigQuery Data Transfer Service to Cloud SQL network architecture.](https://docs.cloud.google.com/static/bigquery/images/cloud-sql-dts-architecture.png)

## Before you begin

Ensure you have the following:

- Access to a Google Cloud project with the BigQuery Data Transfer Service connector and another Google Cloud project with the Cloud SQL instance.
- An existing MySQL or PostgreSQL database in a Google Cloud project.
- The appropriate permissions to [create a VPC network](https://docs.cloud.google.com/vpc/docs/create-modify-vpc-networks) , [create firewall rules](https://docs.cloud.google.com/network-connectivity/docs/vpn/how-to/configuring-firewall-rules) , and install software.
- A [virtual machine (VM) instance](https://docs.cloud.google.com/compute/docs/instances/create-start-instance) .

## Set up VPC peering

To set up VPC peering, you must create VPC peering from the BigQuery Data Transfer Service connector project, create VPC peering in the Cloud SQL database project to the BigQuery Data Transfer Service project, and configure the routes and firewall rules.

### Create VPC peering from the BigQuery Data Transfer Service connector project

1.  In the Google Cloud console, go to the **VPC Network Peering** page for your BigQuery Data Transfer Service connector project.

2.  Click **Create peering connection** .

3.  In the **Name** field, enter a name for your peering configuration.

4.  For **Your VPC network** , select the VPC network that you want to peer in the BigQuery Data Transfer Service connector project.

5.  For **Peered VPC network** , select the **In another project** option.

6.  For **Project ID** , enter the project ID of the Cloud SQL project.

7.  For **VPC network name** , enter the name of the VPC network in the Cloud SQL project.

8.  Click **Create** .

### Create VPC peering in the Cloud SQL database project

To create VPC peering in the Cloud SQL database project to the BigQuery Data Transfer Service project, do the following:

1.  In the Google Cloud console, go to the **VPC Network Peering** page for your Cloud SQL database project.

2.  Click **Create peering connection** .

3.  In the **Name** field, enter a name for your peering configuration.

4.  Select the VPC network that you want to peer in the Cloud SQL database project.

5.  For **Peer project ID** , enter the project ID of the BigQuery Data Transfer Service project.

6.  For **Peered VPC network** , enter the name of the VPC network in the BigQuery Data Transfer Service connector project.

7.  Click **Create** .

### Configure routes and firewall rules

If you didn't select import-export routes while configuring the peering connections earlier, follow these steps to do so now:

1.  Go to the **Routes** page for your BigQuery Data Transfer Service connector project.

2.  Ensure the routes exist to allow traffic between the peered VPC environments.

3.  Go to the **Firewall policies** page.

4.  Create firewall rules to allow for traffic on the necessary ports (for example, port 3306 for MySQL and port 5432 for PostgreSQL) between the peered networks.

5.  Add the custom firewall rules that are required from the BigQuery Data Transfer Service connector project to the Cloud SQL database-hosted project.

6.  Configure routes and firewall rules for your project with the Cloud SQL instance as you did in the previous steps.

## Set up the Cloud SQL Auth Proxy

1.  Use SSH to connect to a virtual machine (VM) instance in the BigQuery Data Transfer Service connector project.

2.  In the terminal, download the Cloud SQL Auth Proxy:

    ```bash
    wget https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.26.2/cloud-sql-proxy.linux.amd64 -O cloud-sql-proxy
    ```

3.  Update the permissions for the downloaded file:

    ```bash
    chmod +x cloud-sql-proxy
    ```

4.  Run the Cloud SQL Auth Proxy:

    ```bash
    ./cloud-sql-proxy --address 0.0.0.0 --port PORT NAME &
    ```

    Replace the following:

    - `PORT` : the port number ( `3306` for MySQL or `5432` for PostgreSQL)
    - `NAME` : the connection name of your Cloud SQL instance

## Connect to the internal Cloud SQL IP address

1.  Use the internal IP address of the Cloud SQL instance for connections.
2.  Configure your application or tool to connect to the internal IP address, specifying the appropriate credentials and database details.

When connecting from a different Google Cloud project, use the internal IP address of the proxy VM that you deployed earlier. This solution resolves transitive peering issues.

## Create the network attachment

To create the network attachment in the BigQuery Data Transfer Service connector project, follow these steps:

1.  In the Google Cloud console, go to the **Network attachments** page.

2.  Click **Create network attachment** .

3.  Provide a name for the network attachment.

4.  Select the appropriate VPC network.

5.  For **Region** , specify the region where your BigQuery Data Transfer Service connector is located.

6.  For **Subnetwork** , select the appropriate option that matches your setup.

7.  Click **Create network attachment** .

## Test the connection

1.  Verify that the VM with the Cloud SQL Auth Proxy can connect to the Cloud SQL instance:

    ```bash
    mysql -u USERNAME -p -h IP_ADDRESS
    ```

    Replace the following:

    - `USERNAME` : the username of the database user
    - `IP_ADDRESS` : the IP address of the Cloud SQL instance

2.  Ensure that applications in the BigQuery Data Transfer Service connector project can connect to the Cloud SQL instance using the internal IP.

## Troubleshoot

If you're having issues setting up your network configuration, do the following:

- Ensure that VPC peering is established and that routes are correctly configured.
- Verify that the firewall rules allow for traffic on the required ports.
- Check the Cloud SQL proxy logs for errors and ensure that it's running correctly.
- Ensure that the network attachment is correctly configured and connected.
