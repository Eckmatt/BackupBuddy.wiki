# Sprint 3: Deliverables, Objectives, Tasks Assignment


### Deliverable Statement
The goal of this sprint is to finish creating a useful user interface that gives the user a series of useful options for interacting with the program, such as data entry, deletion, setting up automated backup tasks, manually running backups, etcetera. These will leverage previously created utilities that have existed in the project. Other than that, I will further hone my vcenter utilities and create a working "cloner" function, that functions the way my program will work in the finished product.

### Objectives
* Create Data Entry and Deletion
* Manual Backup Script
* Cloner function

### Task Assignment
* Create Data Entry
* Create Data Deletion
* Manual Backup
* Finishes "cloner"


### Week 8 Reflection
This week was spring break, and forgetting my laptop charger prevented me from working on my capstone project while I was home. I now have a bunch of VMs at my disposal in cyber.local, which does mean that I should be able to accurately test my "cloner" function. That being said, my cloner function will now become my priority for completing this week.


### Week 9 Reflection
Worked on some finishing touches for the cloner function. The cloner by itself appears to work, which is great. I'll perform some more comprehensive tests next week, make sure this part of the project is finished. This is probably the most involved part of the script, as other than this, the rest of the functions of the project are small scripts that should be easy to write up, coordinate between, and test.

# Sprint 3 Report/Demonstration
For this sprint, my goal was to finish my cloner function, and I can say happily that I did in fact accomplish that task. Although I cannot accurately test it given my currently provisioned access on vcenter01.cyber.local, I am confident that the script works as intended. Now that this is completed, I'll have to begin crunching to finish the rest of the project. I have a basic blueprint for data entry and data deletion, and for next sprint, I will iron out those scripts. The manual backup was not created, but is very easy to build and deploy. Building my user interface and "shell" for the scripts is my next and final task for this project.

### Week 10 Reflection
This week I completed my cloner function. During this week testing the function, I encountered many issues with my programming, and learned a lot about Powercli and Powershell. I learned how to correctly format json files, which was the source of much confusion initially, and correctly referencing and getting the correct vSphere resources was a rewarding challenge. I know what needs to happen for the next sprint, and I am to determine to complete the tasks quickly.


#### Sources
Good Site for a simple cloning feature that I took some information from: [here](https://www.simonlong.co.uk/blog/2010/05/05/powercli-a-simple-vm-backup-script/)