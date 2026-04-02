<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate how to use S3 to host a static website. I'm doing this project to learn about AWS and Cloud services, how they can be used to store objects in the cloud and even host websites.

### Tools and concepts

Services I used were. Amazon S3. 
Key concepts I learnt include bucket policies, uploading static website files, index.html, bucket endpoint URLs and ACLs and how they control access to the bucket's objects.

### Time, challenges, and wins

This project took me approximately 11 mins minus demo time, quiz time, and secret mission time. The most challenging part was resolving the 403 Forbidden error. 
It was most rewarding to see the webpage go live and public to the world.

---

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will open up S3 and create a storage space inside to start storing website files.

### How long it took to create the bucket

Creating an S3 bucket took me less than 5 mins.

### Region selection

I picked Ireland (eu-west-1) for my S3 bucket because Africa (af-south-1) took forever to enable, and eu-west-1 is the closest major AWS region after South Africa, thus lower latency, and is one of the most reliable and widely used AWS regions with strong support for almost all AWS services.

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means no 2 S3  buckets can have the same name. They have to be completely unique regardless of the region or the account.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step, I will upload the website files into my S3 bucket.
This is important because no files = no website.

### Files I uploaded

I uploaded two files to my S3 bucket - they were an index.html file, which determines the structure of the website, and a folder of images and assets to fill in the websites with things to look at.

### How the files work together

Both files are necessary for this project, as index.html determines the structure, but that alone does not illustrate the contents of the website. Thus, the folder containing the images will fill in the images as directed by the index.html file for the website to display.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, I will make the website public and available to the world. It's called a static website and it's important because the website files will stay as just files and not turn into a website if we don't do this step.

### Understanding website hosting

Website hosting means putting the website files on a web server, which is a special computer designed to turn files into a website page that people can visit.

### How I enabled website hosting

To enable website hosting with my S3 bucket, I went into the Properties tab, enabled static website hosting and also labelled "index.html" as the index document (the document I'm trying to host.)

### Access Control Lists (ACLs)

An ACL is a way to configure permission settings inside a bucket. I enabled ACLs so that I can control access to the website files later. There was a popup recommending that I disable ACLs and use bucket policies but I need to control access for each object individually so I'll keep it on and compare it to bucket policies later.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is a URL that leads to the website I'm hosting.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw a 403 Forbidden error. The reason for this error was that the objects in a bucket are public by default even though I've switched off "Block all Public Access", the website files themselves are still completely private. 
So I had to manage their access settings separately. They need to be public files too for the public to see the contents of the website.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, I will go into the files uploaded into the bucket and make them public too, as this will enable us actually view the contents of the website.
After this, the website will be officially live.

### How I resolved the 403 error

To resolve this 403 Forbidden error, I updated the access settings of the files inside my bucket too.
Using ACLs, I made my bucket's files public.
Once I checked the S3 bucket endpoint, I could see a a live webpage.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

In this project extension I'm about to use bucket policies to control access to the bucket files. I'm doing this so that I can stop people from deleting the objects in the file.

### Understanding bucket policies

An alternative to ACLs are bucket policies, which are rules that determine who is allowed (or NOT allowed) to do something. 
The benefit of using bucket policies is that you can have even greater control of the ACTIONS that people can/cannot take, while ACLs are useful for controlling public access to individual objects inside the bucket.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My bucket policy denies everyone from deleting the index.html file in the bucket. 
I tested this by trying to delete the index.html file and saw a permission denied error. 
This means the bucket policy worked. It successfully stopped me from deleting the object I wanted to protect.

---

---
