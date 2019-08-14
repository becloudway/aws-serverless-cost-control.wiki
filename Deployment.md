These steps are for a manual deployment to your stack. In the future, an AWS Marketplace solution will be made available.

```bash
# Clone repository
$ git clone git@github.com:becloudway/aws-serverless-cost-control.git

# Install dependencies
$ npm install

# Build SCC
$ npm run build

# Package build
$ npm run package

# Upload build artifacts to S3 (public-read)
$ aws s3 cp s3://my-deployment-bucket/build ./build/functions.zip

# Deploy monitoring stack to your AWS account
$ aws cloudformation deploy --template-file cloudformation/monitoring-stack.yaml --stack-name STACK_NAME --profile AWS_PROFILE --region AWS_REGION --parameter-overrides PARAMETER_OVERRIDES --capabilities=CAPABILITY_NAMED_IA
```




