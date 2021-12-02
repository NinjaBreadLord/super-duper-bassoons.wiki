# Get a domain name
* freenom.com is a valid option, but I'm not sure if it works for me
* This step does not necessarily need to be first, but it probably should be because I need to input the domain name into the AWS Amplify Console.
# Make AWS account
* Go to "Host a static web app - With AWS Amplify Console"
* Go to "Route 53" and click on "Create Hosted Zone"
    * Then fill in the domain from freenom.com and choose a "Public Hosted Zone"
* Once the hosted zone is created, find the list of NS (name servers)
    * The website that the domain is from should have a section for NS, so replace that with the one copied from AWS.
# AWS
* Make account and navigate to "S3" on services
# S3 Buckets
**Buckets are used to store objects and data**
**After creating a bucket, the name and region cannot be changed**
* Navigate to S3 in the AWS Console.
    * Click into your bucket.
    * Click the “Properties” section.
    * Click the “Static website hosting” option.
    * Select “Use this bucket to host a website”.
    * Enter “index.html” as the Index document.
* Make sure that when creating the bucket, remove the checked box from "block all public access" in order to allow people to access the website itself.

**Now the bucket is configured for hosting a static website and the S3 website url is available, but complex.**
# Bucket Policy
* Open the bucket and go to "Permissions" -> "Bucket Policy"
* The bucket policy editor is open now. Specify the policy in the JSON format. The website URL goes under "Resource":

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::example.com/*"
            ]
        }
    ]
}
# Uploading Files
* Take the files from the website and go back to the S3 bucket, where all files from earlier can be uploaded.
* After the files are uploaded, go to "Actions" -> "Make Public"
* The bucket's resources that are available to public access can be seen on the "Permissions" tab
**Guide to downloading files from Intellij:** https://www.jetbrains.com/help/idea/uploading-and-downloading-files.html
# Static Website Hosting
* Open the bucket and go to "Properties"
* Since static website hosting is disabled by default, click on the box and change the following things:
    * Select option – Use this bucket to host a website
    * Specify the index document name. index.html
    * Specify the error document name. error.html
* Now the static website is running, but has no server and technically no proper URL.
# Implementing a user-friendly domain
* Go to "Route 53" from the Homepage and click "Create Hosted Zone"
    * Fill in the domain used and choose "Public Hosted Zone" for the type dropdown.
* After the hosted zone has been made, find the NS (Name Servers) records.
* Go back to the website where you got your domain name and find a section called "Name Servers." 
    * Copy the AWS NS records and change the existing NS records in your domain settings.
**DO NOT COPY THE PERIOD AFTER THE NS RECORD**

**This last process will probably take around an hour, so take that into consideration.**