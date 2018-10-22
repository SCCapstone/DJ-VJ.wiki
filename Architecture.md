## Audio Input
![](https://user-images.githubusercontent.com/38513513/47297732-fa64c280-d5e3-11e8-92cf-7a70df1d038f.png)
The audio input portion of DJ-VJ supports live recording of audio as well as playback of audio files. The user selects whether they want to record new audio or play an existing file, and based on that decision one of two streams is made. Upon loading the audio input class, an instream and outstream are initialized and, based on the users choice, these streams are manipulated to record audio(using the recorder class) or play a file(using the player file)

## Audio Listener
![](https://user-images.githubusercontent.com/38513513/47275159-d325db00-d57a-11e8-83e4-911aa78669e8.png)
The Audio Listener for DJ-VJ is made up of a source, a current sample, and a set of parameters. The source is where the Audio Listener gets the samples of the audio that are then analyzed. As the program iterates through the audio data, it updates the Audio Listener’s current sample. A sample is analyzed and is used to create the parameters. The parameters are a set of data that represents the audio found in the sample. Each piece of data is found using its related function. 

The Audio Listener saves its data in memory.

## Video Effects / Queuing
![](https://user-images.githubusercontent.com/38513513/47297548-5c70f800-d5e3-11e8-824a-a569d77da8f7.png)
As images are set by the user’s audio conditions, the video will be process by the opencv library. Opencv will be able to execute the need to add image effects and transition. As an assign audio piece is detected, the related image will be displayed along with an optional effect. Effects on an image is based on an array of numbers being calculated within each pixel additive color of the image. Within the ImageChange parameter, the function will take in the given image and compute each pixel with the series of numbers within the effect array. ColorS is the number of Additive colors within the pixel the program will change to display desire effect. 

## Load/Create View
![gui uml](https://user-images.githubusercontent.com/12420311/47252223-d439f980-d40e-11e8-842d-0657834ebb38.png)

The main screen of the DJ-VJ GUI is an interface, allowing users to either select Create Show or Load Show.  CreateShow has the attributes FileName, which is the name of the file the show parameters are saved under, FileLocation, where the show is saved, Parameter, which is the "if" statement the user creates, SoundAttribute, which is what the program is listening for (ie tempo, pitch, etc), Target, which is what target value will trigger the change, and Video, which is a file path to the location of the video. AddParameter combines SoundAttribute, Target, and Video to return into Parameter. CreateFile combines the created Parameter variables, FileName, and FileLocation to save the show file. LoadShow inherits FileName and FileLocation from CreateShow, and uses those attributes to load the parameters in LoadShow. SetModules takes the parameters, and turns them into lists, listing the groups of parameters that go together.

- app maintains state through memory yo

### Splash Screen View
![](https://user-images.githubusercontent.com/42659795/46266188-f0730680-c4f2-11e8-9da5-f10349f2385a.png)
### Load/Create View
![](https://user-images.githubusercontent.com/12420311/46263228-733b9780-c4da-11e8-97f3-7e5add44e4fc.png)


## Display Show
![](https://user-images.githubusercontent.com/33046925/47275689-70830e00-d57f-11e8-90e6-ffb953175b0a.png)
When the audience views the show, the app will call a function to play the show.  That function will find the file it wants to play, and call the load show function.  The load show function is also connected to the Create Show function, but for the sake of the viewers, the show has already been made and they are trying to watch it. 
### Display Show View
![](https://user-images.githubusercontent.com/33046925/46268005-0a6a1480-c506-11e8-9416-f2d8e42ebcd1.png)


