Service Name            | Use
------------------------|------------------
[Aurora](https://aws.amazon.com/rds/aurora/)  | Managed SQL Database for [the API](https://api.hollowverse.com)
[Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) | Hosts the [website](https://github.com/hollowverse/holowverse), [Release Manager](https://github.com/hollowverse/release-manager) and [API servers](https://github.com/hollowverse/api) servers in a Docker runtime
[Lambda](https://aws.amazon.com/lambda/) | Used for various JavaScript functions, including [`track-performance`](https://github.com/hollowverse/track-performance) and [`process-image`](https://github.com/hollowverse/process-image)
[Lambda@Edge](https://docs.aws.amazon.com/lambda/latest/dg/lambda-edge.html) | Used for [`lambda-assign-env`](https://github.com/hollowverse/lambda-assign-env), which assigns a random environment (master or beta) to new visitors of hollowverse.com
[S3](https://aws.amazon.com/s3/) | Stores images of notable people on hollowverse.com as well as build artifacts
[CloudFront](https://aws.amazon.com/cloudfront/) | [CDN](https://en.wikipedia.org/wiki/Content_delivery_network) used to cache and speed up the website and the API servers as well as static images, scripts and stylesheets
[Route 53](https://aws.amazon.com/route53/) | Manages DNS for all Hollowverse domains (`hollowverse.com`, `api.hollowverse.com`, ...etc.)