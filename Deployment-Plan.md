# This was my original plan for deployment. I ended up using EC2 instead of S3, so the process listed here is completely different from what I did.

**In the case that the Deployment Manager (Jun Lim) is unable to deploy, the chronological list of people that are in charge of deploying are:**

**1) Danny**

**2) Lucas**

**3) Rithwikh**

**4) Everitt**

**The hardware we are using is AWS, or Amazon Web Services**

**The frequency of our changes after deployment will vary depending on the additions we make. However, we plan on continuing to add changes to improve the website whenever possible.**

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

**The code above is formatted correctly only when entering editing for this wiki.**
# Uploading Files
* Take the files from the website and go back to the S3 bucket, where all files from earlier can be uploaded.
* After the files are uploaded, go to "Actions" -> "Make Public"
* The bucket's resources that are available to public access can be seen on the "Permissions" tab

**Guide to downloading files from IntelliJ:** https://www.jetbrains.com/help/idea/uploading-and-downloading-files.html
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

**This last process will probably take around 24 hours, so take that into consideration.**