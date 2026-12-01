EXPERIMENT 5: Auditing Cloud Activity Using AWS CloudTrail
Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

Requirements
AWS Account
Web Browser
Internet Connection
Amazon S3 Access
AWS CloudTrail
PART A — ACCESS AWS CLOUDTRAIL
Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
In the AWS search bar, type CloudTrail.
Select AWS CloudTrail.
Screenshot 1: AWS CloudTrail Dashboard image

<img width="932" height="499" alt="image" src="https://github.com/user-attachments/assets/15b76aeb-7bc2-4620-b2be-c454cdbea47d" />



Step 2: Open Event History
In the CloudTrail navigation menu, select Event history.
CloudTrail displays recent AWS activity.
Review the available events.
The Event History page may display the following information:

Event Time
Username
Event Name
Event Source
Resource Type
Resource Name
Screenshot 2: CloudTrail Event History

image
PART B — ANALYZE A CLOUDTRAIL EVENT


Step 3: Select an Event
From the Event History list, select an S3-related event.
Click the event to open its details.
Examine the event information and event record (JSON).
For this experiment, a CreateBucket event can be used.

Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

<img width="410" height="284" alt="image" src="https://github.com/user-attachments/assets/6b23f03f-be84-42bc-9752-fa080102dcd6" />


Observation Table 1: CreateBucket Event

Parameter	Observation
<img width="394" height="280" alt="image" src="https://github.com/user-attachments/assets/b998ebd2-7d3a-4cb6-b5c6-168460a7a46e" />

Meaning of Important Fields
<img width="599" height="248" alt="image" src="https://github.com/user-attachments/assets/e26b1c48-ade9-4646-8f91-ff58d8a3bef8" />


image
PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT
Step 5: Select Another Event
Return to CloudTrail → Event history.
Select another event.
Open its details.
Record the important fields.
For example, an event such as AuthorizeSecurityGroupIngress may be present.

This event is associated with Amazon EC2.

Step 6: Analyze the Second Event
Observation Table 2: AuthorizeSecurityGroupIngress Event

<img width="384" height="253" alt="image" src="https://github.com/user-attachments/assets/de1251e2-9a3c-4591-93b5-082a341f24a9" />

PART D — COMPARE THE EVENTS
Step 7: Prepare the Audit Comparison
Compare the two CloudTrail events based on their audit information.

<img width="629" height="281" alt="image" src="https://github.com/user-attachments/assets/8151ea24-dddd-49d0-ab60-8a1c5a2ed98a" />

PART E — SECURITY AUDIT ANALYSIS
Step 8: Identify Who, What, When and Where
For each event, identify the following:

WHO?

Who or which identity performed or generated the activity?

WHAT?

What AWS operation was performed?

WHEN?

At what date and time did the activity occur?

WHERE?

In which AWS Region did the activity occur?

RESULT?

Was the operation successful or did it generate an error?

Step 9: Prepare the Final Audit Table
<img width="2414" height="412" alt="image" src="https://github.com/user-attachments/assets/436da4bd-8f35-43d6-8d13-9dc853b98f3f" />
