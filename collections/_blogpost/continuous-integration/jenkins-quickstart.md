---
layout: blog
permalink: /blogpost/continuous-integration/jenkins-quickstart/
title: "Jenkins Continuous Integration Quick start guide for researchers"
category: Tutorial
subtitle: "A quickstart guide for downloading, running, and configuring Jenkins aimed at Durham based researchers developing and using software with continuous integration requirements."
author: "Andrew Naden"
author_image: ""
hero_image: "https://ftp.halifax.rwth-aachen.de/jenkins/art/jenkins-logo/logo.svg" 
hero_alt: "The Jenkins Logo - Jenkins Quickstart Guide"
date: 2026-10-19
social_links:
  - title: LinkedIn
    url: "https://www.linkedin.com/company/shareing/"
  - title: Bluesky
    url: "https://bsky.app/profile/shareing.bsky.social"
  - title: Email
    url: "mailto:shareing@durham.ac.uk"
id: 20261019115409
---
<style type="text/css">
  div.blog-hero-image {
    max-width:400px;
    float:right;
  }
</style>
# Jenkins Continuous Integration Quick start guide for researchers

<!--toc:start-->
- [Jenkins Continuous Integration Quick start guide for researchers](#jenkins-continuous-integration-quick-start-guide-for-researchers)
  - [What is Jenkins? Why do I need Continuous Integration?](#what-is-jenkins-why-do-i-need-continuous-integration)
    - [Why do I need Continuous Integration?](#why-do-i-need-continuous-integration)
  - [Getting Jenkins up and running](#getting-jenkins-up-and-running)
    - [Setting up your environment](#setting-up-your-environment)
    - [Java requirements](#java-requirements)
    - [Downloading Jenkins](#downloading-jenkins)
    - [Setting up Jenkins](#setting-up-jenkins)
  - [Creating a pipeline for Jenkins](#creating-a-pipeline-for-jenkins)
    - [The General Section of the Pipeline](#the-general-section-of-the-pipeline)
    - [Pipeline Triggers](#pipeline-triggers)
    - [The Pipeline Section](#the-pipeline-section)
    - [The first script](#the-first-script)
    - [The dashboard](#the-dashboard)
  - [Moving forward](#moving-forward)
  - [Footnotes](#footnotes)
<!--toc:end-->

> [!Note]
> Care has been taken to provide alt text for images for screen readers. If there is an accessibility concern regarding these web pages, please contact [this SHAREing email address](mailto:shareing@durham.ac.uk).

> [!ALERT]
> This document serves as a bare bones, quickstart for Jenkins CI on Durham compute hardware.
> It does not require administrator privileges, or sudo, and it can run indefinitely if allowed to do so, although this is not guaranteed on Hamilton, Bede or Cosma. 
> It should not be taken as a robust example of using Jenkins to faciliate CI; especially for large teams or complicated workflows. The default result for following this guide is similar to a `cron` job, repeatedly checking a github repository, checking out the main branch, building the program and runnning a basic test.
>Similarly, this workflow does not address multiple agents for building, or how to design tests or implement a testing matrix. The related documents can be found at the following links:
>  [Link to the running agents on additional nodes continuous integration article](/blogpost/continuous-integration/jenkins-agents) and [Link to the test matrix continuous integration article](/blogpost/continuous-integration/test-matrix).


## What is Jenkins? Why do I need Continuous Integration?
Jenkins <sup id="a1">[1](#f1)</sup> is an open source automation server. This means that Jenkins can be used to automate parts of software development and testing, including building software; running unit and integration tests; and deploying software. There is a plugin ecosystem for interfacing with various source control management systems (this means things like git based GitHub and GitLab).

### Why do I need Continuous Integration?
In short, you might not. Continuous Integration is a tool that can automate and help to enforce various rules regarding software you are developing. For example, encouraging testing a build whenever the source code changes. There are many benefits to engaging with Continuous integration, for example, automated assurances around builds passing tests before being disseminated widely via your source control system. For an in depth exploration of if Continuous integration would benefit your team, please [follow this link to see the blog article describing continuous integration.](/blogpost/continuous-integration/continuous-integration) 

## Getting Jenkins up and running
This section details downloading the Jenkins executable, a suitable Java versions, and running the executable on your machine.
### Setting up your environment
 In order to keep things organised; this blogpost assumes that you have a `ci`, `ci/java` and `ci/jenkins` directory on your machine. In order to create these; from a terminal run:
1. `mkdir -p ci ci/java/ ci/jenkins`
> [!NOTE] 
> switch to the java folder - > `cd ci/java`

### Java requirements
Jenkins is written in Java, so an up to date version of Java is required. The [Jenkins Project](https://www.jenkins.io/) currently support Java 21 and Java 25, and a current list of supported versions can be found at this [link to the Jenkins Java requirements page](https://www.jenkins.io/doc/book/platform-information/support-policy-java/)

2. If you already have a Java installation, or can install Java using a package management system (such as apt, brew or pacman), then you can check the version of Java using the follwoing command:
   `java --version`
   
    > [!NOTE]
    > If your version of Java is newer than the version the Jenkins project supports, then you must use the `--enable-future-java` flag when running the Jenkins .war file.

2. If you don't have Java installed, or can only access an older version from your package management system, the newest version can be downloaded from the internet. Download [openjdk 27](https://jdk.java.net/27/) [e.g. java 27 for Linux/x64](https://download.java.net/java/GA/jdk27/55ce5470a6294008af0057ff4626d0e5/35/GPL/openjdk-27_linux-x64_bin.tar.gz) and the corresponding sha256 sum file.
 
- a. check sha256sum of downloaded archive; append the archive name after 2 spaces after the sum. (This matches the expected format of the sha256sum check subcommand).
![Download page for openjdk](img/java-download.png)
  ```bash
  sed -i 's/$/  openjdk-27_linux-x64_bin.tar.gz/' openjdk-27_linux-x64_bin.tar.gz.sha256
  sha256sum -c openjdk-27_linux-x64_bin.tar.gz.sha256'
  ```
- b. unpack the archive
  ```bash
  tar -xvf openjdk-27_linux-x64_bin.tar.gz
  ```
  
>[!NOTE] 
> In the jenkins folder -> `cd ../jenkins`

### Downloading Jenkins
Jenkins is available as a downloadable .war universal Java executable. It can also be installed from your package management system. This article assumes that you do not have administrator privileges on your machine, so, we will download the executable from the Jenkins project website.
3. Download and unpack Jenkins, repeating the sha256sum check.
-   a. [Download the standalone jenkins.war file at this link](https://www.jenkins.io/doc/book/installing/war-file/)
     ![The download page from the jenkins manual](img/jenkins-download.png)
-  b. copy the corresponding sha256 from [this website link to the Jenkins project download page](https://www.jenkins.io/download/) into a file (jenkins.sha256)
      ```bash
      sed -i 's/$/  jenkins.war/' jenkins.sha256
      sha256sum -c jenkins.sha256'
      ```


### Setting up Jenkins
Jenkins runs as a local process on your machine, and will continue to run indefinitely if there is no automated culling of processes enabled on your system, and you don't log out.

> [!ALERT]
> Many system administrators will automatically kill processes which run for very long periods, especially unattended. Jenkins should be resilient to this, in that it won't damage the configuration, but the server that Jenkins is running will need to be restarted in this case.

The first stage of setting up Jenkins is starting the Jenkins universal .war executable, and following the Graphical setup instructions. The graphical setup is visible through a browser, so it is important to have a graphical link to the machine you are using. A future blog article will explore the Jenkinsfile and non-graphical setup. For now, begin the graphical setup process:
  1. Run the executable by executing Java and giving it the executable with the `-jar` flag
       ```bash java/jdk-27/bin/java -jar ../jenkins/jenkins.war --enable-future-java```
  3. The initial configuation will generate an initial admin password. Take note of the admin password presented in the command line output (also present in ~/.jenkins/secrets/initialAdminPassword)![Output from terminal command, including a default admin password](img/jenkins-default-password.png)
  7. Open a browser and navigate to [http://localhost:8080](http://localhost:8080)![The login page of jenkins in browser](img/jenkins-login.png)
  8. Install suggested plugins![Jenkins install plugin menu, the install suggested plugins button is on the left and highlighted in blue. The select plugins to install button is grey and on the right.](img/jenkins-install-plugins-menu-1.png)![Jenkins install plugin menu, there are several boxes some of which are highlighted in green, corresponding to the stages of setup. On the right hand side is a list of outputs from the setup, including for example dependency information.](img/jenkins-install-plugins-menu-2.png)
  10. Create an admin user   ![Jenkins' create an admin user page, the sections are Username, Password, Confirm password, Fulle Name and Email, they are blank.](img/jenkins-create-admin-user.png) ![Jenkins' create an admin user page, the sections are Username: Admin1, Password:****, Confirm password:****, Full Name:Test User and Email:test.user@testdomain.com.](img/jenkins-create-admin-user-2.png)
  10. (Optional) Add a URL for the instance. This is the internal URL that Jenkins will use to point to things inside the instance such as result links in emails. If you aren't sure about this, just leave it as default for now.![Jenkins add a url for instance screen](img/jenkins-url.png)
  11. Jenkins is ready!           ![The jenkins ready screen.](img/jenkins-ready.png "The jenkins ready screen.")
  13. The main page will be presented.![Jenkins setup complete window](img/jenkins-mainpage.png "Jenkins setup complete window")
   
## Creating a pipeline for Jenkins
The next section describes setting up a pipeline for Jenkins.  A pipeline is a series of stages that the Jenkins controller requests an agent to perform. For example, this could involved polling a Source Control Management server (SCM), checking for changes to the local copy, building the local copy, and then requesting a series of tests are run on another machine.
### The General Section of the Pipeline
First the general information of the pipeline is established. This section includes things like a description, a GitHub URL (option provided the GitHub plugin), deciding when to delete job data, and how aggresssively to write job progress to disk. Most of these settings will be left blank in this tutorial.

3. Create a job from the Jenkins main page.
5. Select Pipeline and give it a name (e.g. "Basic pipeline")![The new item page. The new item name section is filled in with Basic pipeline. The Pipeline option is selected and highlighted in blue. Other unhighlighted options include Freestyle project, Multi configuration project, Folder, Multibranch pipeline and Organization folder](img/jenkins-new-item.png)
6. Give your pipeline a description.![The pipeline configuration page of Jenkins, the description box is filled with "A basic continuous integration pipeline."](img/jenkins-pipeline-description.png)
7. (Optional) Here you can select to discard old builds, in order to save disk space. The small question mark next to this option explains the two strategies for deleting builds, either age, or total number of builds. These can be used in tandem. ![The jenkins discard builds dialog. The strategy box is set to log rotation, Days to keep builds and Max # of builds to keep are empty](img/jenkins-discard-old-builds.png)

8. (Optional) Add a GitHub URL for the GitHub plugin.

### Pipeline Triggers
The triggers section of the pipeline describe when a Jenkins pipeline should run. Broadly, the options describe the automatic ways that Jenkins run a pipeline based on some predefined conditions. These do not override the `Build now` button to trigger a manual run of a pipeline, which will be available on the main page after the pipeline has been defined. 

11. Choose build conditions; for this tutorial we will be using the Poll SCM option to regularly check for changes to the source control repository.
    1. Build periodically (with a cron<sup id="a2">[2](#f2)</sup> equivalent expression e.g. every 30 minutes -> `*/30 * * * * ` ).
    2. Poll SCM (Source Control Management) to check for changes in the repository repeatedly ( with a cron<sup id="a3">[2](#f2)</sup> equivalent expression e.g. every 30 minutes -> `*/30 * * * * ` ). 
    3. GitHub hook trigger (provided by the GitHub plugin). This trigger listens for a GitHub push hook pointed at the address of the Jenkins controller. This URL must be accessible through the machine's firewall, and as such, is generally not possible on managed University machines such as Hamilton and Bede.
       > [!ALERT]
       > Many source control management services will have limits on the amount of polling they accept, generally, don't set this polling interval too low in order to prevent running into limits. If you need less latency between changes in SCM and builds then you would benefit from using a post commit hook trigger, but this will require an endpoint that the Jenkins controller can listen to, and this is beyond the scope of this article for HPC systems.
12. Add the schedule to the Poll SCM field. The H in the cron expression refers to Hash, meaning that all of the builds will not happen at exactly :00 and :30 minutes past the hour but at a random point within the expected window, evening out load on a system with many pipelines.![The Poll SCM field is filled with "TZ=Europe/London\n H/30 * * * *"](img/jenkins-schedule.png)
13. Note that underneath the field, Jenkins tells you when you last would have run, and will next run the pipeline, so you can check your cron expression is doing what you expect.
### The Pipeline Section
This section of the configuration control what your pipeline does when it is triggered. The first field lets you decide to either input a script manually or to fetch a `Jenkinsfile` from source control. For this tutorial, we will be entering a script manually. There are a series of example pipelines in the drop down titled `try Sample Pipeline`![A highlighted drop down menu for the script section of the Pipeline configuration, containing Hello world, Github + Maven, and Scripted Pipeline](img/jenkins-sample-scripts-dropdown.png)
The script will be written in Groovy, a Java syntax compatible language. For this example, we will be fetching the repository for this website, and checking if the LICENSE file contains the string "SHAREing". A more in depth example, involving pulling a repository, building and testing will be available in the next blogpost. 
The syntax for a pipeline is presented in [this link to the Jenkins Project's Pipeline Syntax manual page](https://www.jenkins.io/doc/book/pipeline/syntax/)

13. Every script will contain a pipeline scope or "block".
    ```java
    pipeline {
    }
    ```
14. Inside this block, we must define the agents we wish to run the pipeline on, for this example, we want to run on any available agent.
    ```java 
    pipeline{
        agent any
    }
    ```
15. We next want to separate our pipeline into stages, to keep things organised. These stages could for example separate the SCM, Build, Test, and Deploy sections of the pipeline.
    
    ```java 
    pipeline{
        agent any
        stages{
            stage('Preparation'){
            }
            stage('Test'){
            }
        }
    }
    ```
16. In each stage, we must give a `steps` directive, detailing the steps for the agent to take. Here, we will add a gitSCM step inside the Preparation stage. This will checkout the main branch of the website repository. Adding this step to the 'Preparation' stage:
    ```java 
    ......
            stage('Preparation'){
                steps{
                    // Get some code from a GitHub repository, for this example, the website repository from SHAREing
                    checkout scmGit(
                    branches: [[name: 'main']],
                    userRemoteConfigs: [[url: 'https://github.com/SHAREing-DRI/SHAREing-DRI.github.io']])
                }
            }
    ......
    ```
    
16. Next, we will define the actions to take on the code we've just checked out; in this example, checking if the LICENSE file contains a particular string, using grep. This will return a 0 (a success) if the string is found. Adding this step into the 'Test' stage:
    ```java 
    ......
            stage('Test'){
                steps{
                    // Run the test on a Unix agent.
                    // Simple pass/fail grep command
                    sh 'grep -q "SHAREing" LICENSE'
                }
            }
    ......
    ```
    
### The first script

Finally the completed script looks like this:

```java
    pipeline {
        agent any
    
        stages {
            stage('Preparation'){
                steps {
                    // Get some code from a GitHub repository, for this example, the website repository from SHAREing
                    checkout scmGit(
                    branches: [[name: 'main']],
                    userRemoteConfigs: [[url: 'https://github.com/SHAREing-DRI/SHAREing-DRI.github.io']])
                }
            }
            stage('Test') {
                steps {
                    // Run the test on a Unix agent.
                    // Simple pass/fail grep command
                    sh 'grep -q "SHAREing" LICENSE'
                }
            }
        }
    }
```
This can be saved by pressing the blue save button at the bottom of the configuration.
>[!NOTE]
>This quick configuration will run local to the Jenkins instance, other agents should be added for consistency. (Agents are the runners for each job, they are not related to agents in the Large Language Model sense.)

### The dashboard
Now that we have defined a simple pipeline, we will be redirected to the Basic Pipeline job page. ![The Job page for the Basic Pipeline we have defined, on the left is a series of links, and on the right there is an empty section labelled Permalinks.](img/jenkins-blank-job-page.png)
Here we have a list of links on the left, which allow us to interact with the pipeline we have defined. 
For example, if we click on the "Build Now" button, the Pipeline will run, and this can be seen in the "Builds" section on the bottom left.![The job page for the Basic Pipeline, after pressing the Build Now button, there are two builds in the Builds section on the left, one is completed, with a green Checkmark, and one is in prgoress with a partially filled progress bar](img/jenkins-job-page-build-in-progress.png) 
Clicking on any individual Build allows you to view information about the Build, including who ran the build, whether it passed or failed, and output from the log. For example, the separate stages of the Pipeline are visible under Stages:![The stages view of a job, Output from each of the stages can be seen indivdually.](img/jenkins-job-stages.png)

By clicking on the Jenkins logo in the top left, we can return to the main Jenkins dashboard, showing the Pipeline we have created, as well as information such as last failure, last success, and a link to the last build.![The main dashboard of Jenkins, There is a table with the Basic Pipeline occupying a row, the S column shows a Success Green tick, the W column shows a cloud symbol, which is a link to the last build of this pipeline, Last Success, Last Failure and Last Duration are also listed.](img/jenkins-dashboard-basic-pipeline.png)
This pipeline will now run every 30 minutes, as long as Jenkins continues to run, this doesn't necessitate the Jenkins UI being left open, so we can close that now. To review results of builds, you can reopen the Jenkins dashboard at any time at [http://localhost:8080](http://localhost:8080).

## Moving forward
Now that Jenkins is running locally, and we have explored automating a simple pipeline, we will move onto running our agents on a different node to the controller, including using SLURM job scheduling.
That information will be presented at this [link to the next blog article.](/blogpost/continuous-integration/jenkins-agents)






## Footnotes
<b id="f1">1</b> Jenkins Logo is available to be linked to from [The Jenkins Project Press page](https://www.jenkins.io/press/) and directly at [an ftp link to the svg version of the logo](https://ftp.halifax.rwth-aachen.de/jenkins/art/jenkins-logo/logo.svg). The Jenkins Project is located at [the main Jenkins Project Site] (https://www.jenkins.io) [↩](#a1)

<b id="f2">2</b> cron syntax is defined in terms of Minutes, Hours, Day of Month, Month and Day of the week, for more information see [a copy of the cron manpage](https://manpages.debian.org/unstable/cron/cron.8.en.html), or an interactive cron helper such as [cron.help site](https://cron.help/#*/30__2_2_2). [↩](#a2)

