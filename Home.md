During development and testing stage of serverless solutions, it is paramount to keep the number of utilised resources and their costs under control. Due to the scaling model of a serverless architecture, it happens that the number of resources increases uncontrolled, due, for example, to a software bug. Default AWS monitoring is more often than not insufficient, and precious time is lost before the problem is noticed, diagnosed and remedied.

To solve this problem we have developed Serverless Cost Control (SCC). SCC captures metrics for a real-time reflection of the serverless costs and adds anomaly detection to your serverless resources on which one can configure alerts. SCC can take automatic action when a threshold is reached, e.g. throttling of a lambda function.

SCC gives an almost immediate insight in the serverless costs you are incurring as opposed to AWS Billing which can take up to 24hrs. The costs in the graph below are what you would pay if the current load were maintained for a month.

![Estimated Charges](https://media.githubusercontent.com/media/becloudway/aws-serverless-cost-control/assets/montly-estimated-charges.png)

With SCC you can also have an overview of your exact serverless costs (free tier not included) month by month.

![Monthly Cost](https://media.githubusercontent.com/media/becloudway/aws-serverless-cost-control/assets/monthly-cost.png)

## Configuration

### Stack
Configuration happens in the form of Cloudformation Parameters:

* _MetricNameSpace_ (default: Cloudway/Serverless/Monitoring)
* _Environment_ (default: dev)
* _ApplicationName_ (default: cloudway-scc)
* _MonitorEmail_: will receive alerts and throttle notifications

By default all serverless resources (Lambda, DynamoDB, Aurora) will be monitored. You can specify which resources to exclude and include using tags. By default the resources created by SCC are excluded.

* _IncludeTags_: if provided, only resources with given tags with value "true" will be included (comma separated list).
* _ExcludeTags_: exclude resources with given tag(s)

### Individual resources

Two extra tags can be used for further configuring single serverless resources:

* _scc-cost-limit_: specifies the threshold at which an alert will be issued (default: _10_)
* _scc-actionable_: specifies whether a resource may be throttled automatically by SCC (default: _false_)

## Deployment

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