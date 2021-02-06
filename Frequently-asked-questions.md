## Platform

### What kind of application is Jukebox Radio?

Right now, Jukebox Radio is a web application.

Due to a lack of engineering resources, Jukebox Radio is not currently available as a desktop or mobile application. Hopefully in the future we may grow to support every platform!

### What is the design status of Jukebox Radio?

There are no currently no designs for the application.

In its current state, most of the UX is placeholder. Most of the features that have gone into Jukebox Radio have at least some UX premeditated. Ideally, the UX would be made more concrete before design is implemented.

### What is "Sounds?"

Sounds is a feature proposal that would allow a user to create and loop music from inside Jukebox Radio.

* Sounds would work in tandem with live-streaming - a user could build a beat live.
* Sounds would be collaborative - two users could collaborate on a beat from 2 different computers.
* Sounds would be able to take microphone input - and apply filters to it.
* Sounds would be able to take MIDI input.

Due to a shortage of engineering resources, there is no timeline for when this feature will be implemented.

### What is "Lights?"

Lights is a feature proposal that would allow a user to sync smart lights with their music.

* Lights would work in tandem with live-streaming - a user could build control lights live.
* Lights would be collaborative - two users could collaborate and keep 2 houses smart lights in sync at the same time.
* Lights would be adaptive and accommodating - a light setup would work with anywhere from 3 to 30+ lights.
* Lights would be able to take MIDI input - and map to light controls.

Due to a shortage of engineering resources, there is no timeline for when this feature will be implemented.

## Spotify

### How is a Jukebox Radio instance allowed to use the Spotify API? Is this a commercial application?

The open source development by 0x213F is independent from any hosted service that serves the Jukebox Radio application.

The Jukebox Radio application itself is built to be non-commercial.

### Is there a risk that Spotify might terminate a Jukebox Radio instance's API access?

Yes. [(Terms)](https://developer.spotify.com/terms/)

## YouTube

### What risks are involved with YouTube integration?

* New YouTube developer accounts are limited to 10,000 API credits per day. [(API Overview)](https://developers.google.com/youtube/v3/getting-started)
* YouTube may choose to deny the Jukebox Radio instance's application to increase its daily credit allowance.

## Manual Uploads

### How do you manage copyrights?

By default, all the audio files that a user uploads remains private. Files may only be accessed by the user that uploaded them.

If a user wants to share a session that contains manually uploaded audio files, the user must be given access to the feature by one of the instance's site administrators. To apply for a Jukebox Radio instance's distributors license, get in contact with its administration.