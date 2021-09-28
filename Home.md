Hi and welcome to the Collie CLI Wiki!

This is where you can find important resources for your journey with Collie. Either as a user or as a contributor.

## Before Using Collie

### Neutral Terminology

To make it easier and more uniform to work with all the supported cloud platforms (Azure, AWS & GCP), there is a need for a neutral language.
This section explains what neutral language Collie uses, and what it stands for in each individual cloud platform.

| Collie Term | Azure | AWS | GCP |
| ----------- | ----- | --- | --- |
| Tenants      | [Subscriptions](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/decision-guides/subscriptions/) | [Accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts.html) | [Projects](https://cloud.google.com/resource-manager/docs/creating-managing-projects) |
| Tags         | [Tags](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources?tabs=json) | [Tags](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_tagging.html) | [Labels](https://cloud.google.com/resource-manager/docs/creating-managing-labels)
| Role Assignments | [Role Assignments](https://docs.microsoft.com/en-us/azure/role-based-access-control/overview#role-assignments) | Not supported ([#41](https://github.com/meshcloud/collie-cli/issues/41)) | [IAM policies](https://cloud.google.com/iam/docs/granting-changing-revoking-access#policy-overview)
| Ancestors | [Management Groups](https://docs.microsoft.com/en-us/azure/governance/management-groups/overview) | Not supported ([#41](https://github.com/meshcloud/collie-cli/issues/41)) | [Folders](https://cloud.google.com/resource-manager/docs/creating-managing-folders)
| Organization | [Root Scope](https://cloud.google.com/resource-manager/docs/creating-managing-organization) | Not supported ([#41](https://github.com/meshcloud/collie-cli/issues/41)) | [Organization](https://cloud.google.com/resource-manager/docs/creating-managing-organization)

### Cloud CLIs

To use Collie, you need to have the Cloud CLIs installed and be logged in to them. 
Upon running `collie` the first time in the command line, Collie will detect which cloud CLIs you have installed and automatically connect these. It might be possible that you do not have access to certain tenants, or do not have access to execute certain actions. Collie CLI will tell you this by logging a warning message.

## How to Use Collie

### Listing tenants

The most simple, but also very important functionality of Collie is listing all tenants across Azure, AWS & GCP. To do so, run the following command:

```
collie tenant list
```

This should result in a table view with all tenants, including their platform, platform ID, platform name, and tags. You can also change the output format (more on that below).

The output of this command should look something like this:

![](https://raw.github.com/meshcloud/collie-cli/develop/.github/wiki-images/collie-tenant-list.png)

### Listing costs per tenant

To enrich the information per tenant, you can list the cost per month, per tenant. To do so, run the following command (this will list costs for the first quarter of 2021)

```
collie tenant costs --from 2021-01-01 --to 2021-03-31
```

This will give you a table view with all tenants, with the costs made per month. **Tip:** when exporting this information as CSV, you will get the tags of a tenant as columns. This makes it very handy to import and analyze in a dashboard tool such as PowerBI or Google Data Studio to see the costs per tag, and answering questions such as e.g. what did I spend on development environments in the last month?

An example output of this command should look something like this:

![](https://raw.github.com/meshcloud/collie-cli/develop/.github/wiki-images/collie-tenant-costs.png)

### Listing IAM setup per tenant

To see who or what has access to a tenant, you can use the IAM listing functionality of Collie. You can do so by running this command:

```
collie tenant iam
```

After running this command, it will show you the IAM role assignments that are directly applied to the tenant. You can see what roles are assigned and to whom.

It is also possible to see the inherited IAM from ancestors, such as Azure Management Groups & GCP Folders. To do so, add the following flag to the command:

```
collie tenant iam --include-ancestors
```

An example output of this command should look something like this:

![](https://raw.github.com/meshcloud/collie-cli/develop/.github/wiki-images/collie-tenant-iam.png)

### Identifying inconsistencies in the use of tags

To get a better grip on the consistency of the use of tags, Collie also offers the ability to see what percentage of tags is used by all cloud tenants. You can do so by running the following command:

```
collie tenant analyze-tags 
```

When curious about which tenants are missing a particular tag, it is possible to view more details of one or more tags. You can do so by running the following command: (in this case for the `CostCenter` tag)

```
collie tenant analyze-tags --details --tags CostCenter
```

An example output of this command should look something like this:

![](https://raw.github.com/meshcloud/collie-cli/develop/.github/wiki-images/collie-tenant-analyze-tags.png)

### Changing output formats

Every command mentioned above supports changing the output format of the command. By default, it will always be shown in a command line-friendly table, but there are also other options. The supported output formats are `table` (default), `csv`, `json`, and `yaml`. For example:
```
collie tenant list --output <format>
or
collie tenant list -o <format>
```
### Configuration

Depending on your situation you'll want to configure Collie. Upon installing, the configuration will be done automatically, but you might want to alter it here and there later.

You can configure the following:

```
collie config --connect <platform-name> (Connect a Cloud CLI to Collie)
collie config --disconnect <platform-name> (Disconnect a Cloud CLI from Collie)
```

### Cache

As Collie will deal with a lot of data, it supports caching to make requests faster. By default, the cache is valid for 24 hours and will invalidate itself upon a new request after 24 hours have expired. There are some ways to tweak how the cache works:

Change the hours after which the cache will be invalidated.
```
collie cache set-eviction-delay <hours> (default = 24)
```

Fully clear the cache
```
collie cache clear
```

***

## Contributing

### How to release new code

We are using GitHub Action as CI/CD solution for Collie. The definition of releasing pipeline can be found here: `.github/workflows/releases.yml`. The versions have this format `va.b.c`, e.g. `v0.1.0`. The first number (`a`) representing a breaking change, the second (`b`) indicates new features and the third (`c`) indicates patches. As of right now, the release pipeline increases only the feature indicator (`b`) by one on each release. It does this automatically. In case there is a breaking change, manual intervention is required by the Collie team to ensure that the first number (`a`) is increased.

The release will be triggered on each push on `develop` with a new version tag. The triggered process makes sure that `main` always contains the code up to the tagged release version. Direct pushes to `main` are prevented. The full workflow from forth to back is as follows:

- For changes on code a new branch must be created from `develop`. E.g. you create a new great feature that is ready for review. You create a branch `feature/something-really-great`. After approval ✅,  you merge this branch into `develop`.
- You want to release this code as a new feature release (e.g. going from `v0.2.0` to `v0.3.0`), so add a 

- **Important: Don't forget to change the version number in `version.ts` to the version you are about to tag. This process is sadly not automated at the moment.**
- Tag your new release PR with e.g. `git tag -a v1.4.0`
- You open a pull request that merges `feature/something-really-great` into `develop`. **Make sure to use the merge strategy 'Rebase and Merge' and NOT Squash**. You will need at least one approval from someone for this.
- After merging the PR into `develop`, a new release is created shortly after. This is all automatic. The install script also always works with the latest version, so you're done. Nice! 🎉 