Instructions on this page assume you have write access to the repositories in the Hollowverse organization on GitHub as well as administrator access in AWS.

## Going from Day 1 architecture to the new architecture
1. Deploy the following CloudFormation stacks using the Serverless framework:

    a. `hollowverse/hollowverse` (both `beta` and `master` branches):
	  1. Checkout the `master` branch and perform `NODE_ENV=production yarn sls deploy --stage master`.
	  2. Checkout the `beta` branch and perform `NODE_ENV=production yarn sls deploy --stage beta`.

    b. `hollowverse/process-image` using `NODE_ENV=production yarn sls deploy --stage production`

    c. `hollowverse/track-performance` using `NODE_ENV=production yarn sls deploy --stage production`.
  
    Alternatively, you can trigger the deployments from the respective Travis CI pages (assuming you have write access to these repos).

2. In the AWS web console, go to Route 53 and temporarily change the DNS record of `hollowverse.com` to point to the IP of `live.hollowverse.com` (the IP should be in the DNS record list). This is to avoid any downtime.
3. Now go to CloudFront and de-associate _all the aliases_ in the CloudFront distribution whose origin is `live.hollowverse.com` except `static.legacy.hollowverse.com`. These aliases need to be de-associated before performing the next step.
4. Deploy `hollowverse/route-request` using `NODE_ENV=production yarn sls deploy --stage production` or by triggering a new build from Travis.
5. Now clone `hollowverse/infrastructure` and revert [this commit](https://github.com/hollowverse/infrastructure/commit/953bb2f3d3151e1be94ecc0f4bc063b6a5f077ea) and apply the changes to restore the necessary infrastructure resources:
  1. Run `terraform init`
  2. When asked for the bucket name, use `hollowverse-terraform-state-production`.
  3. Run `terraform apply`.
  4. When asked for inputs, use the following:
     * for `stage`, use `production`
     * for `public_ssh_key`, use the value of `id_rsa.pub` stored in our secrets repository on GitHub.
     * for `db_password`, use the value stored in our secrets repository too
  5. Review the changes and type `yes` to start applying the changes.
6. After the new infrastructure is up, deploy `hollowverse/api` using using `NODE_ENV=production yarn sls deploy --stage production` or by triggering a new build from Travis.
7. After the API is up, revert [this commit](https://github.com/hollowverse/hollowverse/commit/287b603b7d349a66920d73a0f674044b5472bc01) and redeploy `master` and `beta`.
8. Point the DNS record to the new CloudFront distribution created by `route-request` whose origin is `static.legacy.hollowverse.com`.

## Going from the new architecture to Day 1 architecture
