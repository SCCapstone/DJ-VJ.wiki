# Matt Dr. Tarr Meeting Notes

## MVP
* Plays loaded clips that play in a sequence based on audio input

## GENERAL VISION
* Program that just plugs in and works
* Goal is to give options to his clients, live show vs using the app
* Minimum power
* Raspberry pi or iOS app


* Doesn’t care about video effects
* He creates his own effects usually baked into video
* Generally effects aren’t really random
* Doesn’t necessarily have to be the same show every time given the same piece of music/performance

## Program would determine:
### Specific from Dr. Tarr:
* when to play a clip
* transitions between clips
* layer clips on top of other clips
* speed of the clip
### Ideas
* alter frame rates
* which sub show to play (use clip naming strategy?)

## Program would listen to:
* tempo/bpm
* time signature?
* key signature?
* pitch / chords
* amplitude/volume
* anything else that is technically possible

* Specific target audience is for classical musicians who are performing experimental musical

# Tech specs:
* has to be 1080p
* cannot have any lag, must be real time
* videos could be as small as 1GB, as large as 64+GB
* Possibly video codec: Apple Prores, Quicktime Animation Format, Motion JPEG
* ~20 clips per show (some unique, some different versions of the same clip)

## General thoughts / ideas / questions
* Typical venue = concert hall
* How does the program know when the performance has begun? Has ended?
* The clips are an artistic representation of the musical piece. Dr. Tarr is given the score or the piece before hand and then creates the clips based on that.
* Our program is more or less the creative display of those clips. 
* A lot like triggering in Ableton Live except with images and smarter

## Sample Dr. Tarr creating show:
* films clips based on score/recording
* adds effects that add to artistic vision

* now tries to create creative way to display those clips
* listens to score
* here are the loud parts, soft parts
* comes up with general order for the clips
* When something is X loud, play this
* NOW listen for this tempo
* Listening for piccolo (something that’s high)
* Listening for silence

## Programs Dr. Tarr Referenced:
* Cycling ’74 Max
* Ableton Live




# Oct 5 Team Meeting Notes

### detect audio input
* linux specific ?

### get audio from microphone input
* set up audio stream listening?

### analyze audio
* analyze per sample rate?
* what parameters?: amplitude, pitch, rhythm/speed,

### choose video / effect based on audio
* what effects? 
* rules based on audio

### apply effect to video ???
* save video in memory?

### output video to video output
* detect video output ?
* send data 

### Editor GUI
* create file format ? 
* splash screen
* load/create screen
* create show
* choose display
* preview / live viewing screen
* tie GUI buttons/etc to program functions

### Command line interpreter
* create our own file format? (.djvj)
* read file, execute show

