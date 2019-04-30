### April 29th - END 

Squashed 3 more bugs, created the presentation for our demo, helped clean up repo for final release.

### April 22nd - April 28th, 2019

This week I squashed SO many bugs with a GREAT pull request, helped triage the remaining bugs and issues, and helped another teammate with his feature. Also created and designed the website for the project.

### April 15th - April 21st, 2019

This week I found more bugs for the Slicer team, helped a teammate with his issues, reviewed and merged a pull request, and assigned myself to 3 of the bugs in our issue list and created a pull request for their fixes.

### April 8th - April 14th, 2019

This week, we met with Vidal and discussed upcoming milestones after the RC1 deadline. I also met with a team member to help work on debugging his code. In addition, I worked on finding bugs for the Slicer team and wrote a quick user guide for the other team doing QA for our project.

### March 25th - March 31st, 2019

Met with Vidal, discussed RC1 Milestone issues, touched base with other group members about work still left to be done, tinkered with tkinter.
### March 18th - March 24th, 2019

Consolidated duplicate issues, removed old branch, closed issues that have been completed. Worked on stabilizing GUI so that it remains constant throughout platforms and operating systems.

### March 11th - March 17th, 2019

Spring break!

### March 4th - March 10th, 2019

Met with Vidal, demoed latest work, finally finished PR for "Moments" and merged into master. Worked on getting executable to work for Beta release, and tested group members' progress on that issue and other issues.

### February 25th - March 3rd, 2019

This week, I reviewed pull requests and helped team members debug their programs. I changed the way .djvj files were created so that they could handle spaces and special characters in file paths. I also added "Moments" to shows, so that users could group different parameters together to be evaluated at the same time.

### February 18th - February 24th, 2019

This week, we met with Vidal and I demoed the added GUI features that had been completed since the last time we met. I also began to work on fixing an async threading error that happens sometimes, and am having to do more research about possible fixes.

### February 11th - February 17th, 2019

This week, we had a team meeting and discussed what needed to be finished for the beta release and how to get those issues completed. I tried to refactor more of the GUI, but it became more trouble than it was worth.

### February 4th - February 10th, 2019

This week, we met with Vidal and showed him our progress so far. We met as a team and discussed what needed to be done for the Beta Release. I chose a GUI issue to complete by our next meeting, and assigned another team member a GUI issue to complete. I added the ability to specify what video should play when a parameter is met, and made changes to the way the parameters were passed to the main file so that they could more easily be split up and disseminated to the other files. I made changes to the gui file to fix issues raised in PR #105, and began refactoring the gui file so that it was cleaner and more streamlined. I also reviewed/merged pull requests.

### January 28th - February 3rd, 2019

This week we met as a team and determined what we wanted to test for the testing milestone due on Sunday. I worked on automating tests for the behavioral test, but settled on just loading the main screen for our test. I also reviewed pull requests, and suggested changes to be made before they could be approved

### January 21st - January 27th, 2019

This week, we met with Vidal, and then had a team meeting to discuss upcoming deadlines, including testing and beta release. I created issues related to testing and some repo clean-up, and then created the milestones for all our upcoming deadlines. I also reviewed a pull request, and created a unit-test, which will most likely morph into a behavioral test. 

### December 3rd - December 9th, 2018

This week, I had to completely overhaul the video player code to get it to actually run for our meeting on Monday, when we had planned to finish our proof of concept. With the new video code and the threading implementations that Matt had finished, we were able to get the program to run and change videos based on the pitch it heard. I helped make finishing touches to the code, including getting the videos to play more smoothly and fixing some UI design issues. I tried to get py2exe and other executable creators to work but ran into many issues because of PortAudio, one of the programs we used to analyze audio. I created the powerpoint presentation for our presentation day and assigned people to the slides they should talk about.

### November 26th - December 2nd, 2018

This week, we had two meetings, one on Tuesday to discuss what still needed to be done for our proof of concept presentation and to assign group members to work on those tasks, and one on Friday to see their progress and hopefully integrate it into the system. We discovered where our errors were, and figured out what still needed to be done. I volunteered to start fixing the video player code that was created this week, as it was throwing many errors.

### November 19th - November 25th, 2018

This week, I worked on figuring out what still needed to be done to reach our proof of concept.

### November 12th - November 18th, 2018

This week, we demo-ed our project so far to Dr. Vidal to show him our progress towards reaching our proof of concept. I also help[ed another team-member edit code submitted in a pull request. 

### November 5th - November 11th, 2018

This week, we had a team meeting to discuss next steps for our project. During the meeting I suggested a restructuring of our code repo, which we did. I updated the README and main.py to call the GUI, which can later be expanded to call the audio/video as well. I added items to the .gitignore. I also submitted new additions to the code so that when a user loads a show, attributes get passed to the audio listener and to the video player. I made plans for the demo on Tuesday and created tasks that would get us ready for the demo. 

### October 29th - November 4th, 2018

I didn't do much this week on the project, but I did begin to work on implementing the load-file element of the GUI.

### October 21st - October 28th, 2018

This week, I finished the "create file" portion of the GUI, and started working on the load-file if-statement portion. I merged my code into master through a pull request, and reviewed and approved Matt's PR also. I also chose a style guide for our code, deciding on Pylint, and created guidelines for how to format our code and how to submit pull requests, [which can be found here.](https://github.com/SCCapstone/DJ-VJ/wiki/PR-and-Style-Guidelines) I created a PR template so that all our pull requests follow the same format.


### October 14th - October 20th, 2018

This week, I created the architecture diagram for the GUI portion of the DJ-VJ app. I also made a lot of headway on the “Create File” portion of the app, where the user can add parameters based on tempo, pitch, and others. The user can delete parameters if they change their mind, and view what’s parameters they have created. The user can also now choose a location to save the file, and name the file. All of this is on a branch of the repo, and I will create a PR to merge to master soon. Up next is deciphering the parameters to create if statements for them.
 
### October 7th - October 13th, 2018
[Abby Holdeman Python GUI repo](https://github.com/SCCapstone/m3-aholdeman)

This week, I finished my research project for Milestone 3, creating a python GUI that will hopefully serve as the main screen for our GUI later in the project. To do this, I used tkinter. As a group, we met with our client, Simon Tarr, which gave us a better idea of what we needed to do. He mentioned that an app would be nice, so I began to do research about python development for iOS apps, specifically looking at kivy. I used the notes taken from our meeting with Simon to formulate our requirements page. 
### October 1st - October 6th, 2018
This week, I started researching how to create GUI interfaces in Python for Milestone 3, in which I will create a basic GUI interface for the main screen of the DJ-VJ app, allowing a user to create a show, load a show, or use the default show. If a user chooses to load a show, the file explorer will expand. Right now, I'm looking at using Tkinter, but this may change.
### September 24th - September 30th, 2018
This week, I created the detailed designs for the "Load Show/Create Show Options" screen design, as well as the alt design for the "Create Show" screen, using the mockflow website.
### September 17th - September 23rd, 2018
This week, I created some rough sketches to bring to our group meeting so we could decide what we wanted the screens of our app to look like. Once we talked about them during the group meeting, I made the "Load Show/Create Show Options" screen design, as well as the alt design for the "Create Show" screen.
### September 10th - September 16th, 2018
This week, I began work for Milestone 4. I created the persona for Linda Timmons, and helped other team members figure out how to create their personas. I also edited the project description page to add more detail, and formatted the DJ-VJ github wiki sidebar so that it was easier to navigate. Finally, I began to read the documentation for aubio, a library that extracts musical meaning from audio signals, in order to determine it's feasibility for use in our project. 
### September 3rd - September 9th, 2018
After deciding on a meeting time, our team met on Friday to introduce ourselves, determine basic team roles, and come up with a team name. I submitted the meeting times with Vidal that worked best for us, and our chosen team name, DJ-VJ. I updated the GitHub repo with the milestones for the Fall 2018 semester. I also created a list of requirements based on the basic proposal that Simon Tarr submitted, in hopes that we could add onto it after meeting with him, and use that list to help us determine what features our finished product would have.
### August 27th - September 2nd, 2018
This week, I read through the project proposals, picked my top 5, and submitted my request for which projects I wanted to work on. On Saturday, we were assigned our groups, and I reached out to the DJ-VJ team through email so that we could introduce ourselves.