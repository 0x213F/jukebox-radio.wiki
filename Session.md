## Synopsis

## Music services

Jukebox Radio allows users to listen to music from the following services.

#### Spotify

In order to listen to music from Spotify:

* The user must have a Spotify Premium account.
* The user approve Jukebox Radio to access to their Spotify data and features.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#spotify)

#### YouTube

There are no authentication requirements for YouTube.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#youtube)

#### Manual upload

Users may manually upload audio files. Jukebox Radio securely stores and manages these files.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#manual-uploads)

## Playback controls

#### Next track

Play the next track in the queue.

#### Previous track

Play the previous track in the queue.

#### Pause track

Pause the track currently playing in the session.

#### Play track

Play the track currently paused in the session.

#### Scan forward

Scan forward 10 seconds in the currently playing track.

#### Scan backwards

Scan backward 10 seconds in the currently playing track.

## Queue controls

#### Markers

Users may create and delete markers at various positions in a track. For example, a user may decide to drop a marker at the start of a verse.

These markers are exposed both in the player and the feed when the track is playing in the user's session.

Markers persist outside of a queue instance. For example, if consider the following:

* `User A` queues up `Track B`.
* `User A` creates `Marker C` on `Track B`.
* `User A` listens to `Track B`
  * When `User A` is listening to `Track B`, `Marker C` is present.
* A day later, `User A` queues up `Track B`.
  * When `User A` is listening to `Track B`, `Marker C` is present.

#### Intervals

Users may create and delete intervals in a queued track. These intervals reflect how the track will be played back. The interval types supported include:

* Muting an interval.

[_Feature requests_](https://github.com/0x213F/jukebox-radio/wiki/Feature-requests#intervals)

#### Collection management

Consider a collection with 100 tracks. If you add that collection to your queue:

* In Spotify it creates 100 queue items.
* In Jukebox Radio it creates 1 queue item.

While managing the queue, collection queue items may be expanded and collapsed. When expanded, all of the tracks inside the collection are displayed. Individual tracks may be edited or deleted from the queue.

## Default behavior

This section explains some of the intricacies

## Settings

This section explains some of the settings available.
