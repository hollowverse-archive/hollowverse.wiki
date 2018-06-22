The entire Hollowverse infrastructure is run on [Amazon Web Services](https://aws.amazon.com/) (AWS). We use [infrastructure as code](https://en.wikipedia.org/wiki/Infrastructure_as_Code) to define almost all of the resources that make up the Hollowverse infrastructure.

While this guide is not intended to be as a comprehensive learning resource to the Infrastructure as Code concept, the following is a quick introduction to the concept:

* Instead of creating the compute and storage resources via a web UI or via a CLI tool, the resources are defined via declarative code that can be tracked under version control systems like git.
* A tool (like [Terraform](https://terraform.io/)) or a service (like [CloudFormation](https://aws.amazon.com/cloudformation/)) is used to create the resources defined in that code.
* The tool or the service keeps track of the managed resources by keeping an internal state.
* When the code is updated to change a resource, remove one, or add a new one, the service or the tool handle the updates to the actual infrastructure by looking at the previous state and making the necessary changes.

Having compute and storage resources defined as code makes it easy to:

* inspect and understand how everything is wired up by just reading the code
* make updates to infrastructure by simply updating the code
* rollback undesired changes to the infrastructure by checking out an older version of the infrastructure (provided that a version control system like git is used for this)

In Hollowverse, the code that manages the infrastructure can be split into two groups:

* [Terraform](https://terraform.io/) configuration files:

  * used to define the basic networking components
  * manage the DNS records for hollowverse.com and subdomains
  * define storage resources for storing public files like photos

  These configuration files are in [`hollowverse/infrastructure`](https://github.com/hollowverse/infrastructure).

* [CloudFormation](https://aws.amazon.com/cloudformation/) stacks that deploy Lambda functions along with some other types of resources required to run these functions. These stacks are managed by [the Serverless framework](https://serverless.com/) and their definitions can be found in the `serverless.yml` file of the respective repos, like: [`hollowverse/hollowverse`](https://github.com/hollowverse/hollowverse), [`hollowverse/api`](https://github.com/hollowverse/api) and [`hollowverse/route-request`](https://github.com/hollowverse/route-request).
