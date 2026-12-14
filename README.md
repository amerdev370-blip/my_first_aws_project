Static website architecture

Project overview

In this project I have deployed a static website using amazon s3. The website is stored in private s3 bucket and amazon cloud front will act as CDN to deliver website to users.
Origin access control is configured to allows cloud front to securely access s3 bucket private contents without making it public.

Architecture consists of following services

1)	Amazon s3: Website is stored securely inside the s3 bucket.
2)	Cloud front: cloud front acts as CDN for delivering content.
3)	OAC (origin access control): Allows secure connection between S3 bucket and cloud front
4)	S3 bucket policy: Grants cloud front to retrieve objects from s3 bucket.

How it works

1)	A user accesses the website using cloud front url.
2)	Cloud front retrieves the https/http request.
3)	Cloud front checks its cached contents, if not found it sends signed request to s3 using oac.
4)	S3 verifies the request according to s3 bucket policy.
5)	If verification is successful, the s3 returns the requested file to cloud front and cloud front serves that to user.
   
Implementation

Step 1: create s3 bucket with following configurations:
Create bucket, upload website in the bucket and keep block public access enabled.
Step 2: Create cloud front distribution:
Create distribution, select s3 bucket rest endpoint as origin and configure OAC by setting sign in request.
Step 3 Configure s3 bucket policy:
Allow cloud front to GetObject and ensure all other details are correct including distribution and s3 bucket objects.
Step 4 deploy and test for any errors:
After cloud front distribution is deployed, test using cloudfront distribution url if website is accessible.
Security configurations

1)	Public access to s3 objects remains blocked.
2)	S3 bucket policy restricts access to only specific cloud front distributions.
3)	Cloud front uses origin access control.

   
Troubleshooting

During deployment I faced one issue which was “403 access denied”.
Problem number 1: Cloud front distribution was not configured to serve test.html when users accessed root URL. Problem was with root object configuration.
Solution: Configured the root object as test.html in cloud front distribution settings.

Problem number 2: Accidentally website endpoint was selected as origin.
Solution: Changed website endpoint with S3 REST endpoint.

After fixing the two problems the cloud front distribution was serving content to users.


Cost optimization


CloudFront is integrated with Amazon S3 to cache static content closer to users. This reduces direct requests to the S3 bucket, improving performance and providing a more cost-efficient solution for high-traffic scenarios.


What I learned throughout the project

1)	How to serve static website using s3 and cloud front.
2)	How to make s3 bucket private.
3)	How to use OAC to establish safe connection with s3.
4)	How to configure bucket policy and allow only authorized distribution to access objects.
5)	How to troubleshoot 403 forbidden issues. 
  


