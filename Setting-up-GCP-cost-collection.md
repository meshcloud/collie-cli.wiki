# How to set up GCP Cost Collection with GCP

If you are reading this, there is a good chance you're right in the middle of setting up GCP cost collection with our CLI. This page will help you through that process. To make Collie able to query cost collection data, it needs three things from you to make this work:

1. A BigQuery Billing Export
2. The project ID where the BigQuery Billing Export is located
3. The name of the dataset of the BigQuery Billing Export
4. The name of the table of the BigQuery Billing Export

If you have never configured a GCP billing export, you will need to go to step 1. If you have a GCP BigQuery Billing Export already, you can head to [step 2](#step-2-getting-the-necessary-bigquery-configuration).

### Step 1: Setting up the BigQuery Billing Export

To set up a BigQuery Billing Export, follow [this guide](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup) from the Google Cloud documentation.

### Step 2: Getting the necessary BigQuery configuration

Once your GCP Billing Export is working, we can connect it to Collie. When you still have your Collie CLI configuration procedure open, you will see that Collie asks for a project ID (and more afterward). Collie needs the following information, which is the easiest to find in BigQuery itself in Google Cloud. See the picture below and enter these three configuration pieces in Collie CLI.

![how-to-view-big-query-config](https://i.ibb.co/0JnDKmz/Screenshot-2021-09-20-at-14-06-26.png)

1. The Project ID
2. The Dataset Name
3. The Table Name

Go ahead and enter the right values for these configuration options. Once you did so, you can run a cost collection with Collie! Read the instructions in our CLI or on this Wiki to get started!