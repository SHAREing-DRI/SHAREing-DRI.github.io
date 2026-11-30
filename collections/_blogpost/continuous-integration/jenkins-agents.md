---
layout: blog
permalink: /blogpost/continuous-integration/jenkins-agents/
title: "Running Jenkins agents on additional nodes"
category: Tutorial
subtitle: "A quickstart guide for configuring Jenkins to run jobs on nodes using the SLURM scheduler aimed at Durham based researchers developing and using software with continuous integration requirements."
author: "Andrew Naden"
author_image: ""
hero_image: "https://ftp.halifax.rwth-aachen.de/jenkins/art/jenkins-logo/logo.svg" 
hero_alt: "The Jenkins Logo - Jenkins Quickstart Guide"
date: 2026-10-20
social_links:
  - title: LinkedIn
    url: "https://www.linkedin.com/company/shareing/"
  - title: Bluesky
    url: "https://bsky.app/profile/shareing.bsky.social"
  - title: Email
    url: "mailto:shareing@durham.ac.uk"
id: 20261020125410
---
<style type="text/css">
  div.blog-hero-image {
    max-width:400px;
    float:right;
  }
</style>
# Running Jenkins agents on additional nodes

<!--toc:start-->
- [Running Jenkins agents on additional nodes](#running-jenkins-agents-on-additional-nodes)
  - [Prerequisites](#prerequisites)
  - [Overview of where we are and next steps](#overview-of-where-we-are-and-next-steps)
  - [A note about ssh](#a-note-about-ssh)
  - [srun - scheduling with SLURM](#srun-scheduling-with-slurm)
<!--toc:end-->

> [!Note]
> Care has been taken to provide alt text for images for screen readers. If there is an accessibility concern regarding these web pages, please contact [this SHAREing email address](mailto:shareing@durham.ac.uk).



## Prerequisites
Please ensure you have followed the steps located at [this link to the Jenkins quickstart blog article](/blogpost/continuous-integration/jenkins-quickstart) or otherwise have a functioning Jenkins instance running on your machine. 

## Overview of where we are and next steps
Currently, we have a functioning Jenkins instance, with a Basic Pipeline which checks the references to a GitHub repository for changes, and if there are changes, checks out the new files, and runs a simple test with grep on the files. 
Currently, the Pipeline runs on any agent, and as we haven't defined any additional agent, the agent that runs the pipeline is the agent built into the Jenkins controller. This agent runs on the node which the Jenkins controller is running on, and has all of the privileges of the user who started the Jenkins controller. 

## A note about ssh
Usually, Jenkins can be configured to authenticate an ssh connection with a public-private key pair, as you may not have access to the ssh config of the cluster you are running code on, we will assume that you are running Jenkins on a node in the cluster.


## srun - scheduling with SLURM
SLURM and Jenkins are both capable of scheduling work, but without administrator access to compute nodes, we will need to operate both systems together to make use of additional compute resources. 

Given that the Jenkins controller is running on the cluster, the Pipeline can be configured to submit jobs using the srun SLURM command. This is the simplest way to use a pipeline on a compute node, as the srun command will not return until the compute is complete, at which point the return code will match the highest return code of all the tasks executed. This corresponds exactly to what Jenkins will expect from a stage in a pipeline.

We can modify the steps section inside the 'Test' stage of our pipeline script to run a simple `srun` command. Provided that our Jenkins folder (.jenkins in the user's home directory by default) is accessible from the compute nodes we do not need to change the 'Preparation' phase of the pipeline.

Our new script looks like this:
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
                    // Run the test on a compute node using srun.
                    // Simple pass/fail grep command
                    sh 'srun --time=00:10:00 --mem=1G  grep -q "SHAREing" LICENSE'
                }
            }
        }
    }
```
###


## Moving forward
For information regarding OpenOnDemand and the Hamilton portal for continuous integration, stay tuned for the next blog post [link to new blog post TBD](/blogpost/continuous-integration/openondemand)

> [!Note]
> SFTC have previously provided a SLURM plugin for Jenkins as part of Technical Report RAL-TR-2019-007, however, this has not been updated in some time. Its functionality is very similar to individual srun commands inside a pipeline. 
