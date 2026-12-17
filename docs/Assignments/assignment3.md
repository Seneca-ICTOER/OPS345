---
id: assignment3
title: Assignment 3
sidebar_position: 3
sidebar_class_name: hidden
description: OPS345 Assignment 3
---

# Assignment 2

## Overview / Notes

In lab 4 you created the Clickit game container and ran it locally on your mint-client and your win-client VMs.

In assignment 2 you are going to create your own game, run it locally on mint-client, and then upload it to AWS to run it and access it on the internet.

Assignment 2 is broken up into 3 parts:

- Building and running a container
- Uploading the container image to AWS
- Running the container in Elastic Beanstalk

Much of what is required in this assignment will use aspects from the labs you have already completed, though certain parts will differ slightly.

Due to the nature of the AWS Learner Lab, some aspects of this assignment are given to you. However, as this is an assignment, your professor will not be able to help you like in the labs. You are expected to read AWS documentation to fully understand how to accomplish specific tasks. In particular, the process of getting your container image into AWS may be challenging and may require some research and/or trial and error on your part.

If something isn't working as you expect, it may simply be best to wipe what you have done so far and start from scratch. This goes for the mint-client VM, the container image you will be building, the S3 bucket you will create, and the Elastic Beanstalk application/environment you will create.

While technically possible, it is strongly recommended that you do not start this assignment until you have completed all 8 labs in the course.

You will be asked to take screenshots along the way in Assignment 2. Be sure to take the screenshots when told to do so and name them accordingly. Failure to do so will result in lost marks.

## PART 1: Creating Your Game and Running It Locally

Begin by opening up your mint-client. You should still have Docker and VSCode installed from lab 4. If not, install them both.

Before you get into it, let's do a quick refresh and go through some background.

Recall that in Lab 4, you needed 2 files to create the Clickit container - the "Dockerfile" file and the "index.html" file.

The "Dockerfile" file was very simple. It ran a basic Nginx web server and then copied your "index.html" file into the Nginx root directory so that it could be accessed in a web browser. You can use this exact same Dockerfile for Assignment 2.

The "index.html" file is what contained the actual game. Recall that the code for that file looked fairly complex. You will not be expected to code an html game from scratch. You are going to use AI to create your game. As a Seneca student you have access to a basic version of Microsoft Copilot. You can access this from your Seneca Email - just click on the 9 dots in the top left of your inbox and then click on "Microsoft 365 Copilot". You can also use another AI platform if you wish. What's important is what you actually generate.

There are several prompts you can use to generate your game but there is one very specific and important criteria: the game code must be entirely contained inside the index.html file without the need for external plugins or tools.

At the most basic, you can use something like this:

"I am doing some basic containerization using Docker in Linux Mint. I want to create a container that launches a game in the web browser. I already have the Dockerfile I need but I need to create a simple game using the index.html file. I want the game to be a really simple side scrolling platformer (like super mario). The visuals can be very basic but I want it to feature a single level where a small character runs and jumps over little holes. The controls will only have 3 button inputs - the "a" key to move left, the "d" key to move right, and the space bar to jump. Please make this index.html file for me."

**Do NOT just use that prompt**, it is just a simple example to help you think of your own. Part of the mark for assignment 2 is to create something **UNIQUE**. You can use that prompt as a starting point if you'd like but you will have to change it to make it unique. The game doesn't have to be a side-scroller, it can be whatever you'd like. Just don't make it too complicated... it all needs to work inside the index.html file without the need for external plugins or tools.

To get the container running, use the instructions from Lab 4. Everything you need to get your container running is in that lab but follow these guidelines:

- you should still have a directory in mint-client called "Containers". Create a directory inside "Containers" called "username-a2-game" in which you will store your Dockerfile and index.html file (use your actual username instead of "username", ex. hheim-a2-game)
- name the image you create "username-a2-game" (again, use your actual user name)
- remember that if your image or container fails, you can always delete them and start over

You must name your game container: "username-a2-game"
(Example: hheim-a2-game)

Before moving onto the next part of Assignment 2 you need to:

- create your game container
- run your game container
- successfully open your game in your browser on mint-client and play it

Do not move on to Part 2 until you have successfully completed these three items.

**SCREENSHOT ALERT!!** Take a screenshot showing your game successfully running in the web browser on mint-client. Make sure to show the URL field in the screenshot. Name this screenshot: **A2localcontainer**

## PART 2: Uploading Your Game to AWS ECR

You will be using 3 services in AWS to get your game up and running on the Internet:

- Amazon Elastic Container Registry
- S3
- Elastic Beanstalk

You already know about S3 and Elastic Beanstalk from Lab 8. We will come back to those in Part 3. The Elastic Container Registry is a space that allows you to upload your own containers for use in AWS.

Creating your container repository will be the easy part.

Navigate to the Amazon Elastic Container Registry and create a repository called: "username-a2-game"
(Ex. hheim-a2-game)

You can leave all settings for the repo as their default selections.

Once your repo has been created, click on it. In the top right of the screen you will see a button: "View Push Commands".
Click this button and examine the information it presents to you. These are the commands you will need to get your container uploaded to your newly created repository.

There is also a link at the top of the window: "Getting Started with Amazon ECR" with will bring you to:
https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html

This page and the links it contains provide a wealth of knowledge on uploading, maintaining, and using containers in ECR.
There is a lot of information to parse through, much of which you have already accomplished at this point such as:

- installing Docker
- creating an image
- creating a container
- testing your container
- creating a container repository

From this point there are 5 steps to get your image uploaded into AWS ECR:

1. Install AWS CLI on your mint-client (be sure to reboot mint-client after you do so)
2. set up the credentials for AWS CLI on your mint-client
3. Retrieve an authentication token and authenticate your Docker client to your registry
4. Tag your container image so you can push the image to this repository
5. Run the command to push this image to your newly created AWS repository

You will be able to figure out steps 1, 3, 4, and 5 using the AWS ECR documentation and the instructions listed in the "Push Commands" window.

Step 2 will be a little more complicated due to the nature of the AWS learner lab.

AWS generates credentials for AWS CLI when you log into that environment. You can find those credentials here:

![AWS CLI Credentials](/img/AWSCLICredentials.png)

<!--
It is very important to note that these credentials change every time you log in. This means that it is best to try and accomplish the 5 steps listed above all in one sitting. This is because
-->

You will need to insert those credentials into a special file on your mint-client and those credentials will be used when you perform steps 3, 4, and 5.

The file noted above is:

```bash
/home/USER/.aws/credentials
```

(where USER is your actual user name on mint-client).

You will have to create both the ".aws" directory and the "credentials" file inside it.

This file MUST be created and populated correctly with the AWS CLI credentials of your current active learner lab session. Steps 3, 4, and 5 will simply not work without it.

Another matter is _how_ you will get those credentials into that file. There are several ways to accomplish this but the simplest is to use a tool you learned about in OPS145 that allows you to securely transfer files from one system to another. (Pro Tip: You will need to install openssh-server onto mint-client to make this work!)

**SCREENSHOT ALERT!** Take a screenshot of the output of the commands successfully running in steps 3, 4, and 5.

- For the screenshot of step 3, name the screenshot: **A2authtoken**
- For the screenshot of step 4, name the screenshot: **A2imagetag**
- For the screenshot of step 5, name the screenshot: **A2imageupload**

Either way, once you have properly populated the "/home/USER/.aws/credentials" file, you will be able to complete steps 3, 4, and 5 and you will have your "username-a2-game" image uploaded to your "username-a2-game" container repository. You can check this by navigating to your "username-a2-game" repository in Amazon Elastic Container Registry. You should see the "latest" image listed there.

**SCREENSHOT ALERT!** Take a screenshot of your "username-a2-game" repository showing the "latest" image inside it. Name this screenshot: **A2repoimagelatest**

## PART 3: Launching Your Game to the Internet!

At this point you have your "latest" image of your game stored in your "username-a2-game" repository in ECR.

You almost have everything you need to launch your game onto the Internet for all to enjoy.

You have already used S3 and Elastic Beanstalk in Lab 8. You will be using them again.

First we are going to create a deployment zip file. This will function similarly to the wordpress zip file you created in Lab 8 in that it will provide instructions to the Elastic Beanstalk environment you will be setting up. This file will be much simpler, however. Unlike the wordpress zip that contained the entire wordpress application and all its configurations, this zip will simply contain instructions to start a container that uses the image we uploaded.

On your ubuntu-host (not mint-client), create a file called "Dockerrun.aws.json". Open the file and place the following inside:

```bash
{
  "AWSEBDockerrunVersion": "1",
  "Image": {
    "Name": "12345789123.dkr.ecr.us-east-1.amazonaws.com/username-a2-game:latest",
    "Update": "true"
  },
  "Ports": [
    {
      "ContainerPort": "80"
    }
  ]
}
```

- **IMPORTANT NOTE** REPLACE "12345789123" WITH YOUR SPECIFIC ID. THIS IS THE 12-DIGIT NUMBER YOU FIND IN THE PUSH COMMANDS WINDOW
- **IMPORTANT NOTE** REPLACE "username-a2-game:latest" WITH YOUR USERNAME (ex. hheim-a2-game:latest)

Save the file.

Open the file browser in Ubuntu and navigate to your "Dockerrun.aws.json" file.

Right click the file and click "Compress".

Save the file as "username-a2-game-deploy" using the "zip" compression method.

You should not have a file called "username-a2-game-deploy.zip"

Go back into AWS and navigate to S3.

Create a new bucket called "username-a2-game" and then upload your "username-a2-game-deploy.zip" file into that bucket.

Now it's time to launch an Elastic Beanstalk environment that will run your game.

Create a new Elastic Beanstalk application called "username-a2-game" (use your actual user name)

Create an environment for your game. You will need to use your existing Wordpress VPC. You will also need to use:

- Service Role: LabRole
- EC2 instance profile: LabInstanceProfile
- EC2 key pair: vockey

The rest you will have to figure out on your own.

When you have completed the configuration, create/launch your environment.

If you configured it correctly, you will get a success message in green at the top of your screen (just like in Lab 8) and you will be able to use the link listed under "Domain" to access your game in the web browser.

You're not done yet, though.

That link is ugly so you are going to give it a nice clean name. Using the My Custom Domain website from Lab 6, create a record so that you can access your game via:

a2game.yourusername.mystudentproject.ca

(replacing "yourusername" with your actual user name)

You will now be able to access your game using your custom URL.

**SCREENSHOT ALERT!** Take a screenshot that shows you playing your game in the web browser using your custom URL. Name this screenshot: **A2gameonline**

## Assignment 2 Submission

1. Create a Word Document and name it "OPS345A2".
2. Add your name, student ID, and student number to the top of the document.
3. Cleanly add all the screenshots you took during the assignment to the document in the same order in which they were taken.
4. Save the file as a PDF and upload it to the "Assignment 2 Submission" page in Blackboard.
