EXP-4  Risk Assesment


Step 1: Login to AWS
1.	Open the AWS Management Console. 
2.	Sign in using your AWS account. 
3.	Search for S3. 
4.	Select Amazon S3. 

Step 2: Select the S3 Bucket
1.	Click Buckets. 
2.	Select the S3 bucket created in the previous experiment. 
3.	Record: 
o	Bucket name 
o	AWS Region 
o	Number/type of objects 
Screenshot: S3 bucket overview.

<img width="1920" height="1200" alt="Screenshot (362)" src="https://github.com/user-attachments/assets/48d8aa69-57ab-4aaa-a90b-fc10ec01d772" />


Step 3: Check Block Public Access
1.	Open the S3 bucket. 
2.	Select Permissions. 
3.	Locate Block public access (bucket settings). 
4.	Check Block all public access. 
Record:
•	ON → Secure configuration 
•	OFF → Potential public-access risk 
Screenshot: Block Public Access settings.

<img width="1920" height="1200" alt="Screenshot (363)" src="https://github.com/user-attachments/assets/78491a2b-882c-42ce-b204-335a88cc6167" />


Step 4: Check Bucket Versioning
1.	Select the Properties tab. 
2.	Locate Bucket Versioning. 
3.	Record whether it is: 
o	Enabled 
o	Disabled 
Security purpose
Versioning helps recover previous versions of objects after accidental deletion or modification.
Screenshot: Bucket Versioning.

<img width="1920" height="1200" alt="Screenshot (364)" src="https://github.com/user-attachments/assets/eb111536-59ac-44b8-b2dc-c431d0fac83f" />


Step 5: Check Default Encryption
1.	Stay in the Properties tab. 
2.	Locate Default encryption. 
3.	Record the encryption type. 
Possible configurations include:
•	SSE-S3 
•	SSE-KMS 
•	DSSE-KMS 
Security purpose
Encryption protects stored data from unauthorized disclosure.
Screenshot: Default Encryption.

<img width="1920" height="1200" alt="Screenshot (365)" src="https://github.com/user-attachments/assets/3439fad2-85b7-4c4c-99e9-b4c95faae299" />


Step 6: Check Bucket Policy
1.	Select Permissions. 
2.	Locate Bucket policy. 
3.	Check whether a bucket policy exists. 
Record:
•	Policy exists 
•	No policy 
Note
A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.
Screenshot: Bucket Policy section.

<img width="1920" height="1200" alt="Screenshot (365)" src="https://github.com/user-attachments/assets/4714c004-5970-4e83-807c-879fd4e6b57d" />



Step 7: Check Object Ownership and ACL
1.	In Permissions, locate Object Ownership. 
2.	Record the current configuration. 
A common secure configuration is:
Bucket owner enforced
This means:
•	ACLs are disabled. 
•	Objects are owned by the bucket owner. 
•	Access is controlled using policies. 
Screenshot: Object Ownership.

<img width="1920" height="1200" alt="Screenshot (366)" src="https://github.com/user-attachments/assets/8dd03a1f-b5c2-436f-b242-9836bf6e2b66" />


Step 8: Check Server Access Logging
1.	Go to Properties. 
2.	Locate Server access logging. 
3.	Record whether it is: 
o	Enabled 
o	Disabled 
Security purpose
Logging helps investigate suspicious or unauthorized access to the bucket.
Screenshot: Server Access Logging.
<img width="1920" height="1200" alt="Screenshot (367)" src="https://github.com/user-attachments/assets/cc4e966b-2850-4f35-a8fd-791973dd10ba" />

Result:

Thus the image of the respective steps have taken .

