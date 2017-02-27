## Python (with boto3)
* Subscription from SQS queue to SNS topic
  * Once the subscription is up, need to also ensure SNS has right access to forward messages to the queue. Need to attach the below policy statement to the queue.
    * See [this link](https://github.com/boto/boto3-sample/blob/master/transcoder.py) for actual example
```python
    queue_policy_statement = {
        "Sid": "auto-transcode",
        "Effect": "Allow",
        "Principal": {
            "AWS": "*"
        },
        "Action": "SQS:SendMessage",
        "Resource": "<SQS QUEUE ARN>",
        "Condition": {
            "StringLike": {
                "aws:SourceArn": "<SNS TOPIC ARN>"
            }
        }
    }
```