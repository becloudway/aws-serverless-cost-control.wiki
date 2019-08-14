Hard limit monitoring may be sufficient for small stacks, but in most cases it is more relevant to receive alerting and start throttling resources based on anomalies in the whole stack. The current iteration of SCC only monitors, but does not send out alerts nor throttles resources.

SCC has built in anomaly detection and will start assessing all your resources as soon as the stack is deployed. In order for the dataset to be relevant, SCC should be running at least a week against a given stack.

The anomaly detection is based on the [Random Cut Forest algorithm](https://docs.aws.amazon.com/kinesisanalytics/latest/sqlref/sqlrf-random-cut-forest.html) and requires a Kinesis application. If you are not planning on using this feature, we recommend turning the application off in order not to incur unnecessary costs.
 
### "Normal" behaviour includes regular peaks

![Anomaly Graph](https://media.githubusercontent.com/media/becloudway/aws-serverless-cost-control/assets/anomaly-graph.png)

### "Abnormal" behaviour

![Anomaly Graph - abnormal](https://media.githubusercontent.com/media/becloudway/aws-serverless-cost-control/assets/cost-anomalies.png)

## Roadmap

- Enable/disable anomaly detection on deployment
- Alert and throttle resources based on anomalies