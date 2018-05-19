Many of the services in the [Hollowverse architecture](https://github.com/hollowverse/architecture#readme) require access to some sensitive data that cannot be exposed publicly (things like database passwords, private keys, API tokens and secret URLs).

We store these secrets in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/), which is a safe, centralized store for different types of sensitive data. A service in Hollowverse will usually fetch the secrets it needs from Secrets Manager on startup and store them in memory.

Restricting a certain service's access to only the secrets it needs is [a good practice security-wise](https://en.wikipedia.org/wiki/Principle_of_least_privilege).

The integration between AWS Secrets Manager and [AWS IAM service](https://aws.amazon.com/iam/) makes it easy to restrict the service access to specific secrets by limiting the list of resources that service can access in the [IAM role policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html).

This policy is defined in the Serverless framework configuration file, `serverless.yml`, of each repository in the Hollowverse organization.

For an example of an IAM role policy that lists the secrets required for a specific service, see [`serverlesss.yml`](https://github.com/hollowverse/track-performance/blob/99768457f442768dff73bdc1dfc243c6ea1c03e0/serverless.yml#L24) in [hollowverse/track-performance](https://github.com/hollowverse/track-performance).

The secret names stored in AWS Secrets Manager follow a convention: each secret name must start with `<stage>/` where `<stage>` is usually either `production` or `development`. This creates a clear separation between the development and production environments and helps avoid any unintended access to secrets designated for production which could negatively impact the live production services.

The helper functions `readAwsSecretStringForStage` and `readAwsSecretStringsForStage` provided by [`@hollowverse/utils`](https://github.com/hollowverse/utils) help enforce this convention. They also provide a way to pass an alternative value for local development workflows where the developer cannot access the secrets.
