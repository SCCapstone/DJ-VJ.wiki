### Apr 23, 2019
- Joseph Martin [@jcm5](https://github.com/jcm5)
- Abby Holdeman [@aholdeman](https://github.com/aholdeman)

Working on closing remaining open Issues.

### Apr 9, 2019
- Joseph Martin [@jcm5](https://github.com/jcm5)
- Timothy Dyar [@TMike1996](https://github.com/TMike1996)
- Lothrop Richards [@LothropRO](https://github.com/LothropRO)

Work first on fixing major bugs, or bugs reported. Then try to add more features around editing of existing djvj programs.



### Mar 26, 2019

Todo:
- Move all open issues to RC1
- @-mention me when RC1 issues are ready

For next meeting:
- demo

### Mar 5, 2019

Group has talked. Everyone has assigned issue.

Beta .app won't run on other computers. We will likely need to run it by running `python Main.py`

RC1:

The .djvj:
primitives: if-then, and, or
inputs: pitches, time, tempo, volume
output: play video, 

Moments: if-then-rule

User can give moments priority.

TODO:
- Add RC1 Issues and @-mention me when done so I can approve.


### Feb 19, 2019
- Joseph Martin [@jcm5](https://github.com/jcm5)
- Timothy Dyar [@TMike1996](https://github.com/TMike1996)


Demo:
- Update language to support playing videos: user can choose video from HD
- can detect tempo,  working on recognizing chords
- another way of editing the show-program
- work on show-program interpreter


Beta Features approved:

[#116 Fixed PitchAveraging and UnitTest for Pitch Averaging](../issues/116)  
[#111 create video identifier class](../issues/111)  
[#102 create/update visual class to just a video player class](../issues/102)  
[#87 create decision making function](../issues/87)  
[#84 add ability to edit .djvj file](../issues/84)  
[#83 create "sampling" or "average pitch/chord" class](../issues/83)  
[#75 add chord analysis feature](../issues/75)  
[#106 Abby/choose video](../issues/106)  
[#105 Abby/choose video](../issues/105)  
[#95 Added descriptive messages to back button](../issues/95)  
[#82 add "show" class](../issues/82)  
[#78 add ability to navigate to different screens within GUI](../issues/78)  
[#74 refactor audio analysis code](../issues/74)  
[#73 tempo analysis ](../issues/73)  
[#39 Let users add videos to parameters](../issues/39)  



### Feb 5, 2019

Working on back button safety, re-design. Work on creating show GUI, attributes.

Demo looks good. Good progress is being made. Keep the good work!

For next meeting:
- Talk about Beta Issues: @-mention me if you get them done earlier
- demo

### Jan 22, 2019

Asked about installer. Add an Issue about creating .exe to keep track of progress in getting it to work. The top-priority for this class is implementing the app, not building the distributable .exe. However, it would be a nice thing to have, most projects that get an "A" would have it.

Looking into using cython.

For next meeting:

Testing: look into:
- unittest
- Do some research into behavioral testing library for python. ex tkinter testing library.

Also
- add Beta Release Issues 


### Dec 4, 2018

Demo:
- can listen to pitch and change video
- can create, save and load a program.

For POC team will either provide a Pipfile and instructions or build a stand-alone binary using [PyInstaller](https://www.pyinstaller.org/downloads.html) or similar.



### Nov 13, 2018
Did not attend:
- Joseph Martin [@jcm5](https://github.com/jcm5)

Demo: splash screen, load a show, can listen on microphone and detect pitch.

Good progress 👍 

Checkout [Pipenv: Python Dev Workflow for Humans](https://pipenv.readthedocs.io/en/latest/)

### Oct 30, 2018
Did not attend:
- Timothy Dyar [@TMike1996](https://github.com/TMike1996)

Can do live pitch detection via microphone. Library has a confidence value.

User can launch program, create a file, save file. Gui comes up. Showed a demo.

Good progress. Keep it up! 👍 

For next meeting:
- demo

### Oct 17, 2018

POC Issues approved:

[#9 Load Show / Playback of Show](../issues/9)  
[#8 Displaying Video](../issues/8)  
[#7 Audio Input](../issues/7)  
[#6 Audio Detection](../issues/6)  
[#5 Main screen gives users options to create or load show.](../issues/5)  
[#4 Display the splash-screen while the program loads](../issues/4)

### Oct 16, 2018
- Lothrop Richards [@LothropRO](https://github.com/LothropRO)
- Timothy Dyar [@TMike1996](https://github.com/TMike1996)

POC issues look good, but are more than what we need. Added [#13](../issues/13) so they will simplify, then I will approve.

For next meeting:
- start coding
- demo

### Oct 2, 2018

Have been talking to client but not met with him. Have slack with him.

[Design](https://github.com/SCCapstone/DJ-VJ/wiki/Design) looks good. Good feature set.

Using [TkInter - Python Wiki](https://wiki.python.org/moin/TkInter) for GUI.

There will be a command-line interpreter for running the .djvj programs, will run on Pis.  Put this in Requirements.

For next meeting:
- look into python library for listening to microphone
- requirements and research milestones

### Sep 18, 2018
Did not atttend:
- Joseph Martin [@jcm5](https://github.com/jcm5)

Client is Simor Tarr.

Looking into [aubio, a library for audio labeling](https://aubio.org/). 

Will build a Python desktop app, that runs on Linux. Use virtualbox to test on a Linux vm.  

For next meeting:
- Meet client, figure out UI, figure out functionality
- Look into video display with Python

# Members

- Joseph Martin [@jcm5](https://github.com/jcm5)
- Abby Holdeman [@aholdeman](https://github.com/aholdeman)
- Timothy Dyar [@TMike1996](https://github.com/TMike1996)
- Matthew Smith [@mattsmith803](https://github.com/mattsmith803)
- Lothrop Richards [@LothropRO](https://github.com/LothropRO)