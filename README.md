# AWS CloudTrail Security Monitoring Lab

## Project Overview

This is a hands-on AWS cloud security project focused on monitoring, investigating, and auditing AWS account activity using **AWS CloudTrail**.

The project demonstrates how AWS CloudTrail records management events, how to investigate activities through Event History, and how to configure a trail to deliver log files to Amazon S3 for further inspection.

The lab was conducted in the AWS Europe (Stockholm) region (`eu-north-1`).

## Project Objectives

- Understand how AWS CloudTrail records account activity.
- Investigate AWS management events using Event History.
- Examine event details, identities, timestamps, and request parameters.
- Monitor EC2 and security group activities.
- Create and configure a CloudTrail trail.
- Deliver CloudTrail logs to Amazon S3.
- Download and inspect compressed JSON log files.
- Verify recorded events in both Event History and S3 log files.

## AWS Services and Tools Used

- **AWS CloudTrail** – Monitoring and recording AWS account activity.
- **Amazon S3** – Storing delivered CloudTrail log files.
- **Amazon EC2** – Investigating instance start and stop activities.
- **AWS IAM** – Understanding identities and assumed-role activity.
- **CloudTrail Event History** – Searching and investigating management events.
- **JSON** – Inspecting recorded CloudTrail events.

---

## 1. Exploring CloudTrail Event History

I started by opening CloudTrail Event History in the Stockholm region.

Event History provides visibility into recorded management events and allows activities to be searched by attributes such as event name.

### Screenshots

![CloudTrail Event History](screenshot/01-cloudtrail-event-history.png)

## 2. Investigating AWS Management Events

I investigated several recorded events to understand how AWS captures account activity.

The events examined included:

- `AssumeRole`
- `CreateSecurityGroup`
- `AuthorizeSecurityGroupIngress`
- `AuthorizeSecurityGroupEgress`
- `RevokeSecurityGroupIngress`
- `StopInstances`
- `StartInstances`

During the investigation, I examined important fields such as:

- `eventName` – The name of the action.
- `eventSource` – The AWS service associated with the event.
- `eventTime` – When the event occurred.
- `userIdentity` – The identity associated with the request.
- `requestParameters` – Details of the request.
- `responseElements` – Information returned by the service.
- `errorCode` – Error information, when present.

### Screenshots

![AssumeRole Event Details](screenshot/02-assume-role-event-details.png)

![Create Security Group Event](screenshot/04-create-security-group-event.png)

![Create Security Group Event json](screenshot/04-create-security-group-event-json.png)

![Authorize Security Group Ingress](screenshot/05-authorize-security-group-ingress.png)

![Authorize Security Group Egress](screenshot/06-authorize-security-group-egress.png)

![Revoke Security Group Ingress](screenshot/07-revoke-security-group-ingress.png)

## 3. Monitoring EC2 Instance Activities

I also investigated EC2 management events.

I examined `StopInstances` and `StartInstances` to understand how CloudTrail records changes to EC2 instance states.

These events contain request and response information that helps identify the operation performed and the resources involved.

### Screenshots

![Stop EC2 Instances](screenshot/08-stop-instances-event.png)

![Start EC2 Instances](screenshot/09-start-instances-event.png)

## 4. Creating and Configuring a CloudTrail Trail

After investigating Event History, I created a trail named:

`oyin-cloudtrail-security-monitoring`

I configured the trail to deliver its log files to a newly created Amazon S3 bucket.

The configuration included:

- A new S3 bucket as the log destination.
- SSE-KMS encryption disabled.
- Log file validation enabled.
- SNS notifications disabled.
- CloudWatch Logs integration disabled.
- Management events enabled.
- Read and write management events selected.

I then created the trail and verified that logging was enabled.

### Screenshots

![CloudTrail Trail Configuration](screenshot/10-cloudtrail-trail-configuration.png)

![CloudTrail Trail Created](screenshot/11-cloudtrail-trail-created.png)

## 5. Configuring Amazon S3 Log Delivery

After creating the trail, I opened the destination S3 bucket and located the CloudTrail log directory.

The log files were organised under the AWS log structure, including the `AWSLogs` folder and the regional CloudTrail directory.

The logs were delivered in compressed `.json.gz` format.

### Screenshots

![CloudTrail S3 Log Destination](screenshot/12-cloudtrail-s3-log-destination.png)

![CloudTrail Delivered Log Files](screenshot/13-cloudtrail-delivered-log-files.png)

## 6. Downloading and Inspecting CloudTrail JSON Logs

I downloaded a compressed CloudTrail log file from the S3 bucket and extracted it to inspect its JSON contents.

The extracted log contained a `Records` array with information about recorded AWS events.

One of the events I identified was:

`PutBucketEncryption`

The record included information such as:

- `eventName`: `PutBucketEncryption`
- `eventSource`: `s3.amazonaws.com`
- `awsRegion`: `eu-north-1`
- `eventTime`
- `requestParameters`

The request parameters contained details relating to the S3 bucket encryption configuration.

This exercise helped me understand how CloudTrail stores detailed records of AWS management activity.

### Screenshot

![CloudTrail JSON Log Event](screenshot/14-cloudtrail-log-event.png)

## 7. Verifying CloudTrail Event Records

To verify the downloaded log, I returned to CloudTrail Event History and searched for `PutBucketEncryption`.

I found the corresponding event in Event History, allowing me to compare the recorded activity with the event stored in the S3 log file.

I also confirmed that:

- The CloudTrail trail was still logging.
- Read management events were enabled.
- Write management events were enabled.
- S3 log delivery was working.

### Screenshots

![Event History Log Verification](screenshot/15-event-history-log-verification.png)

![Management Event Selectors](screenshot/16-management-event-selectors.png)

---

## Security Considerations

- CloudTrail provides visibility into activities performed within an AWS environment.
- Event History supports the investigation of recent management events.
- Delivering logs to S3 provides records for further security analysis.
- Log file validation helps detect modification or deletion of delivered log files.
- CloudTrail logs may contain sensitive account, identity, IP address, and resource information.
- Log access should be restricted, and retention should be managed appropriately.

## What I Learned

Through this project, I gained practical experience with AWS CloudTrail and its role in cloud security monitoring.

I learned how to investigate management events, understand assumed-role activity, examine request parameters, and identify the AWS service associated with an action.

I also gained experience creating a CloudTrail trail, configuring management event selectors, delivering logs to Amazon S3, downloading compressed log files, and inspecting JSON event records.

Most importantly, I learned how CloudTrail can help security analysts maintain visibility into activities taking place within an AWS environment.

## Future Improvements

- Configure CloudTrail monitoring and alerting.
- Integrate CloudTrail with Amazon CloudWatch.
- Explore automated detection of suspicious account activity.
- Investigate how CloudTrail findings can support incident response.

## Conclusion

This project strengthened my practical understanding of AWS cloud monitoring and auditing.

It demonstrated how AWS CloudTrail can be used to investigate account activity, maintain management event records, and preserve logs in Amazon S3 for security analysis.

**Project:** AWS CloudTrail Security Monitoring Lab  
**Region:** Europe (Stockholm) – `eu-north-1`  
**Repository:** `aws-cloudtrail-security-monitoring`
