## 29 April
* reviewed PRs
* created unit tests
* prepared for presentation

## 28 April
* fixed video not playing bug
* fixed video looping bug
* updated pitch measurement
* reviewed pull requests
* create music, videos, and djvj files for demo
* recorded demo, added to webpage

## 21 April
* reviewed and merged pull requests
* found bugs for QA milestone

## 14 April
* met with professor to discuss issues post RC1, Quality Assurance Milestone
* got Quality Assurance Milestone project working

## 7 April
* met with team to discuss issues, check in on progress, and set deadlines
* updated audio volume calculation to use aubio's dB measurement function
* improved kill signal responsiveness, restructured some code to reflect logic
* added pyinstaller to pipfile, updated readme
* figured out building assets into executables
* improved video resizing to screen for full screen playback
* fixed creating/destroying windows bug

## 31 March
* met with professor to discuss progress
* met with team to discussed progress
* worked teammates on issues they were having
* researched stopping threading solutions
* reviewed, gave feedback, and merged pull requests

## 24 March
* met with team to check in on progress and assign tasks
* checked in on teams progress throughout the week

## 17 March
* spring break-ed

## 10 March
* coordinated meeting times
* created issues
* met with professor to discuss goals for RC1
* met with team to discuss new issues and create assignment to issues
* reviewed pull requests
* worked on project executable

## 3 March
* reviewed, tested, and gave feedback on pull request
* met with team to check in on progress, answered questions as needed
* got video playing features to work on Windows 10. PyAudio apparently has bugs on Windows 10 when using Python 3.7, but works with Python 3.6.8. Currently having issues installing aubio with Python 3.6.8.
* got project working on Ubuntu 18.04 
* created backup video_player if not completed by team
* created backup interpreter if not completed by team
* created test shows
* experimented with creating show logic in order to figure out how to speed up interpreter
* created executable 
* tagged repo for Beta Release

## 24 February
* came up with solution for python to c++ type
* cython code building, but currently not getting expected results from chromagram
* reviewed several pull requests
* researched running python on Windows
* experimented with more open source chord analysis libraries. Haven't been able to get any to work. See [#75](https://github.com/SCCapstone/DJ-VJ/issues/75) for updates. 

## 17 February
* met with team to discuss progress, address issues, talk through ideas, and set deadlines
* researched statistical analysis of data sets for identifying true average of data
* updated audio code and how it updates curr_param_values
* began implementing [chord analysis](https://github.com/adamstark/Chord-Detector-and-Chromagram) with cython, currently building, but having issues with python to c++ types

## 10 February
* recreated Pipfiles, created pull request
* worked with pyinstaller, researched tkinter issues, created executable file - program runs but needs a new feature to work properly, see [#71](https://github.com/SCCapstone/DJ-VJ/issues/71)
* finished refactoring code
* added tempo, time, and volume features
* updated unit tests
* met with professor to discuss progress
* met with team to discuss goals for Beta Release, helped teammates think through ideas for issues they have been assigned
* reviewed pull requests, gave feedback, merged when necessary

## 3 February
* met with client to get feedback on Proof of Concept, desired features
* created issues based on client feedback
* met with team to discuss progress on testing, discussed ideas, delegated tasks
* attempted to connect with team members who didn't come to meeting 
* worked on program design / architecture, trying to figure out how to best structure classes and pass data to the different components, more easily add new features
* started to code new coding structure. still need to get audio sending data to video. see [here](https://github.com/SCCapstone/DJ-VJ/tree/matt/tempo)

## 27 January
* met with professor, discussed upcoming deadlines, next steps
* met with team, talked through testing, beta release, assigned tasks
* reviewed pull requests
* researched testing
* added basic tempo analysis capabilities, needs more testing
* created issues

## 20 January 
* read through 492 deadlines
* researched cython

## 9 Dec (3 Dec - 9 Dec)
* met with team to finish proof of concept logic code on Monday
* met with manager to present demo
* researched and experimented with deployment (pipenv and pyinstaller) see [issue](https://github.com/SCCapstone/DJ-VJ/issues/46)
* created Pipfiles
* tagged project for Proof of Concept release
* presented proof of concept

## 2 Dec (26 Nov - 2 Dec)
* met with team on Tuesday to evaluate progress and set deadlines on code that had not yet been completed
* met with team on Friday to evaluate progress on code with deadline
* worked with team on Friday on integrating code into other components of project and testing
* assigned tasks to be completed by team by Monday
* I added multithreading capabilities to project

## 25 November (19 Nov - 25 Nov)
* did not work on project, got much needed break during holiday

## 18 November (12 Nov - 18 Nov)
* Met with project manager to review project progress
* defined proof of concept

## 11 November (5 Nov - 11 Nov)
* met with team to firm up coding plans, define proof of concept
* helped restructure github code to reflect project architecture
* reviewed and merged pull requests

* updated main.py and pitch.py so that the audio listener instance is created from the main.py file so that it can use the parameters from the gui. See [Pull Request](https://github.com/SCCapstone/DJ-VJ/pull/44)
* lots of code linting. See [Pull Request](https://github.com/SCCapstone/DJ-VJ/pull/44)
* experimented with aubio confidence value for possibly helping with not analyzing random noise (ie clapping). Currently not working as expected. See [Pull Request](https://github.com/SCCapstone/DJ-VJ/pull/44)

## 4 November (29 Oct - 4 Nov)
* met with project manager to discuss project progress
* scheduled team meeting
* restructured pitch.py code

## 28 October (22 Oct - 28 Oct)
* met with team to discuss milestone 9
* added code for pitch detection
* set up repo to require PRs to merge to master

## 21 October (15 Oct - 21 Oct)
* designed architecture for Audio Listener
* communicated with team manager about Github issues
* combined team diagrams and descriptions, organized architecture wiki page

## 14 October (8 Oct - 14 Oct)
* set up research github repo: [Matthew Smith Milestone 3 Repo](https://github.com/SCCapstone/m3-mattsmith803)
* committed research code
* able to read wav files with aubio
* able to get sample frequencies with aubio
* able to convert those frequencies to pitches
* aubio seems to be able to do pitch, tempo, possibly amplitude (with onset?)
* aubio is quite complicated to use. Need more understanding of digital audio theory to fully grasp. Documentation is not great.
* experimented with pyaudio - good for basic playback, audio routing, not really processing. Okay documentation.
* experimented with pydub - can do some processing (like amplitude), but seems to have to load a wav file. Good documentation
* resource for future live processing with aubio [resource1](https://github.com/aubio/aubio/issues/78)
* 2nd resource for future live processing with aubio [resource2](https://github.com/aubio/aubio/blob/master/python/demos/demo_pyaudio.py)
* upon further testing, it seems aubio is not ideal for analyzing musical chords, its pitch detection is best for individual notes
* took meeting notes during meeting with team and client meeting
* share notes with team to help create requirements
* assisted with requirements creation

## 7 October 2018 (1 Oct - 7 Oct)
* team met with professor to discuss project updates
* met with team to plan requirements and research

## 30 Septmeber 2018 (24 Sept - 30 Sept)
* experimented with draw.io
* created Designs page in wiki
* added headers to Design page
* updated wiki side bar with Design page
* created detailed design for "create show" screen using mockflow.com
* created color scheme graphic

## 23 September 2018 (17 Sept - 23 Sept)
* got JetBrains education license
* installed PyCharm
* made rough designs drafts
* met with team to discuss rough designs
* made rough design for "Create Show"

## 16 September 2018 (10 Sept - 16 Sept)
* set up wiki pages for Milestone 4
* watched design process lecture
* completed project description
* coordinated tasks for team for milestone 4
* corresponded with professor about questions from the team
* worked with teammates to decide on information for milestone 4 tasks
* reviewed all milestone 4 work
* formatted home page to align with sidebar
* started learning Python - docs.python.org

## 9 September 2018 (3 Sept - 9 Sept)
* met with team
* created team name
* decided on meeting times 
* discussed general backgrounds of each team member
* discussed project overview - audio input options, basic logic (based on audio, do this video effect), determined need more info about what video manipulation is desired. 
* created trello board with specific ideas for issues (link needed) 
* became team captain
* elected client correspondent 
* repo was created
* added initial commit to repo (README and gitignore)
* created basic wiki sttructure
* briefly read over  aubio docs - www.aubio.org, C audio library
* may use python, aubio has python interface. 

## 2 September 2018 (26 Aug - 2 Sept)
* watched welcome lecture
* watched teamwork lecture
* reviewed client projects
* submitted github username
* submitted client project preferences