# Sprint 4: Deliverables, Objectives, Tasks Assignment


### Deliverable Statement
The Goal of this sprint is to finish the project for real. This requires a lot of desperate tasks to be completed, but I believe that this is viable for completion. I have ideas to fix and streamline data entry and the user experience, and I am confident in my ability to deploy my last set of deliverables - a local directory backup system, data entry, the menu system, and finally, the scheduling system.

### Objectives
* FINISH PROJECT

### Task Assignment
* Create Local Directory Backup
* Data Entry
* Finish Menu
* Set Up Scheduling

### Week 11 Reflection
This week I was working on data entry, and I think I have come up with a better system - entering data into a json is a bit taxing, and requires a lot of code. Entering and reading data from a text file is significantly easier. Therefore, since most users may have to change directory or VM targets for backup way more frequently than changing, say, where they want to store their credential files or the FQDN of their vCenter server, this information can be segmented off. So far, this is working in my favor.

### Week 12 Reflection
This week I have finished data entry, and that's about it. There is still much work to be done, and I definitely wanted to start creating some of the other tasks that I need to still complete this week. End-of-semester tasks have been giving me some stress, but with the next few days I should have time to devote to capstone exclusively. My work around described in Week 11 proved nonsensical - JSON files can be converted to objects in Powershell, meaning that their values can be changed very easily. This solution worked and made it so that I didn't have to do as much work. It seems like every day I learn a little more about Powershell, and I'm still impressed with its utility.

# Sprint 4 Report/Demonstration
For this sprint, my goal was to finish the project. Unfortunately, I have not done that, however, I have set myself up to do so. There are a series of small systems that need to be completed for the capstone project to be finished - initial configuration, scheduling, and the actual backup script all need to be created. These scripts are mostly simple - the "actual backup script" is actually just a very simple process that draws on the already completed scripts to actually perform the intended function of the Backup Buddy. After that, the next process is to make sure the menu and interfaces are working, although this is mostly a matter of formatting the menu to work correctly with the scripts. I look forward to presenting you the finished product during the presentation!

### Week 13 Reflection
This week I completed my delete functions as well as the directory utilities, which is the function that I'll be using to backup whatever directories the user wished to back up. These functions were actually fairly simple, although the delete functions did cause me some trouble as well as several learning moments about how Powershell stores and manages objects. Unfortunately, I was not able to complete as much as I would have liked to - tech rehearsal for our show which happened this weekend took up all of my weekend as well as all of my evenings this week, so I was unable to spend as much time on my project as I would have liked. I will have the project done and ready for you to present in another weeks time, and I look forward to showing it off.

#### Sources
Some things that helped me out:
* [Removing Objects from Arrays](https://info.sapien.com/index.php/scripting/scripting-tips-tricks/removing-objects-from-arrays-in-powershell)
* [Compress-Archive] (https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/compress-archive?view=powershell-7.2)