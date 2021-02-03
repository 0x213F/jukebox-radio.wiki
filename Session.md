## Synopsis

## Music services

Jukebox Radio allows users to listen to music from the following services. Additional music services can be found listed on the [feature requests wiki page](https://github.com/0x213F/jukebox-radio/wiki/Feature-requests#music-services).

### Spotify

In order to listen to music from Spotify:

* The user must have a Spotify Premium account.
* The user approve Jukebox Radio to access to their Spotify data and features.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#spotify)

### YouTube

There are no authentication requirements for YouTube.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#youtube)

### Manual upload

Users may manually upload audio files. Jukebox Radio securely stores and manages these files.

[_Frequently asked questions_](https://github.com/0x213F/jukebox-radio/wiki/Frequently-asked-questions#manual-uploads)

## Player

[_Definition_](https://github.com/0x213F/jukebox-radio/wiki/Terminology#player)

### Default behavior

There will be nothing playing in a user's session when the load it up for the first time.

When there is nothing playing in the session, items added to the queue are not automatically played. This behavior is intentional. This allows the user to prepare their queue before listening to it. "Adding to queue" and "start playing" are decoupled.

This next point may be confusing to the reader. It is more of an important technical implementation detail for engineers to be mindful of. A session is initialized with a `null` queue item "now playing." This doesn't really mean much to the end user. The only thing this enables is the ability to "rewind" all the way to the beginning. Doing that would idle the player and require the user to click "next track."

### Controls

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

## Queue management

### Search

A user may search across all services to add music to the queue.

### Markers

[_Definition_](https://github.com/0x213F/jukebox-radio/wiki/Terminology#marker)

Users may create and delete markers at various positions in a track. For example, a user may decide to drop a marker at the start of a verse.

These markers are exposed both in the player and the feed when the track is playing in the user's session.

Markers persist outside of a queue instance. For example, consider the following:

* `User A` queues up `Track B`.
* `User A` creates `Marker C` on `Track B`.
* `User A` listens to `Track B`
  * When `User A` is listening to `Track B`, `Marker C` is present.
* A day later, `User A` queues up `Track B`.
  * When `User A` is listening to `Track B`, `Marker C` is present.

### Intervals

[_Definition_](https://github.com/0x213F/jukebox-radio/wiki/Terminology#interval)

Users may create and delete intervals in a queued track. These intervals reflect how the track will be played back. The interval types supported include:

* Skipping an interval.

**Intervals do not persist outside of its queue instance.** For example, consider the following:

* `User A` queues up `Track B`.
* `User A` creates `Interval D (skipped)` on `Track B`.
* `User A` listens to `Track B`
  * When `User A` is listening to `Track B`, `Interval D (skipped)` is skipped.
* A day later, `User A` queues up `Track B`.
  * When `User A` is listening to `Track B`, `Interval D (skipped)` **is not present**. The full track is played.

[_Feature requests_](https://github.com/0x213F/jukebox-radio/wiki/Feature-requests#intervals)

### Collection management

Consider a collection with 100 tracks. If you add that collection to your queue:

* In Spotify it creates 100 queue items.
* In Jukebox Radio it creates 1 queue item.

While managing the queue, collection queue items may be expanded and collapsed. When expanded, all of the tracks inside the collection are displayed. Individual tracks may be edited or deleted from the queue.

## Feed

[_Definition_](https://github.com/0x213F/jukebox-radio/wiki/Terminology#player)

### Text comments

The user 

### Voice recordings

### Player updates

* Markers encountered
* Intervals encountered
* The latest relevant action (e.g. the session is paused)

## Settings

### Idle after queue

Default: `False`

This value signifies wether the playback should 
