<h1>General</h1>
<details>
  <summary><h3>AuralArc won't open or immediately crashes. What should I do?</h3></summary>
  
  First, completely close AuralArc and open it again.
  If the problem continues:
  1. Restart your device.
  2. Make sure you are running the latest version of AuralArc.
  3. Check that your device meets AuralArc's minimum Android requirements.
  4. If the problem started after an update, try clearing AuralArc's cache from <strong>Android Settings → Apps → AuralArc → Storage → Clear cache.</strong>
  5. If the problem still occurs, report the crash with your device model, Android version, and what you were doing when it happened.
  
  <strong>Do not clear app data unless necessary,</strong> because doing so may remove locally stored AuralArc settings or data.

</details>

<details>
  <summary><h3>What Android versions does AuralArc support?</h3></summary>
  
  AuralArc requires Android 11 (API 30) or newer.
  
  Some features may have additional Android-version requirements because they depend on Android platform functionality.

</details>

<details>
  <summary><h3>Where does AuralArc get my music?</h3></summary>

  AuralArc is designed around music you control.

  Your local music library is read from media stored on your Android device. AuralArc can also connect to a Navidrome server when configured by the user.

</details>

<details>
  <summary><h3>Why isn't one of my songs appearing in AuralArc?</h3></summary>

  Check the following:

  * Make sure the audio file is stored somewhere Android exposes through its media library.
  * Make sure Android has granted AuralArc the required media/audio permission.
  * Check that the file is a supported audio format.
  * Try rescanning your library.
  * If the file was recently added, Android may still be indexing it.

  If the song still does not appear, restart AuralArc and scan the library again.

</details>

<h1>Permissions</h1>
<details>
  <summary><h3>Why does AuralArc need permission to access my music?</h3></summary>

  AuralArc needs Android's media access permission to find and play music stored on your device.

  AuralArc cannot display your local music library without access to the media files and metadata Android makes available to it.

</details>

<details>
  <summary><h3>I denied the media permission. How do I enable it again?</h3></summary>

  Go to:

  Android Settings → Apps → AuralArc → Permissions

  Then enable the appropriate Music and audio or media permission.

  After granting permission, reopen AuralArc and allow it to scan your library.

</details>

<details>
  <summary><h3>Why does AuralArc ask for notification permission?</h3></summary>

  AuralArc uses notifications for playback controls and information about the currently playing song.

  On Android versions that require notification permission, you must allow it for AuralArc's playback notification to work correctly.

</details>

<details>
  <summary><h3>I denied notification permission. Will music playback still work?</h3></summary>

  Playback may still work, but AuralArc's notification and notification-based playback controls may not function correctly.

  You can enable the permission later through:

  Android Settings → Apps → AuralArc → Notifications

</details>

<h1>Library</h1>
<details>
  <summary><h3>My library says it contains fewer songs than I actually have. Why?</h3></summary>

  AuralArc's displayed library count may not immediately reflect the number of files on your device.

  Try:

  * Opening the Library.
  * Running a library scan.
  * Waiting for the scan to finish.
  * Returning to the Library.

  If the count is still incorrect, restart AuralArc and scan again.

</details>

<details>
  <summary><h3>AuralArc is stuck while scanning my library. What should I do?</h3></summary>

  Give the scan some time, especially if you have a large music collection.

  For very large libraries:

  * Keep AuralArc open while the scan runs.
  * Make sure the device has sufficient free storage.
  * Avoid repeatedly starting new scans.
  * Restart AuralArc if the scan appears completely stuck.
  * Try scanning again after restarting.

  If the problem happens consistently, report approximately how many songs are in your library.

</details>

<details>
  <summary><h3>Why are some albums missing from an artist's page?</h3></summary>

  AuralArc relies on the metadata provided by your music files.

  An album may be grouped differently if its artist, album artist, or album metadata is inconsistent.

  Check the file tags with a music-tagging application and make sure related tracks use consistent metadata.

</details>

<details>
  <summary><h3>Why are songs grouped under the wrong artist?</h3></summary>

  This is usually caused by metadata.

  AuralArc uses information stored in the audio file's tags to organize artists and albums.

  For example, differences between:
  * Artist
  * Album Artist
  * Album

  can cause songs to appear in unexpected places.

  Correcting the file's metadata and rescanning the library should resolve the issue.

</details>

<details>
  <summary><h3>Why is an album's artwork missing?</h3></summary>

  AuralArc obtains album artwork from the available media metadata and artwork sources.

  Try:

  * Checking that the music file contains album artwork.
  * Checking that all tracks use consistent album metadata.
  * Rescanning the library.
  * Restarting AuralArc.

  Artwork may also take a moment to load, particularly for larger libraries.

</details>

<h1>Playback</h1>
<details>
  <summary><h3>A song won't play. What should I do?</h3></summary>

  Check that:

  * The file still exists.
  * The file isn't corrupted.
  * Your device can play the format.
  * Another song can be played successfully.

  If other songs work but one specific file doesn't, the problem is likely related to that file or its encoding.

</details>

<details>
  <summary><h3>Why is there no sound even though AuralArc says the song is playing?</h3></summary>

  Check:

  * Your device's media volume.
  * Bluetooth/headphone connections.
  * Whether another application is using audio.
  * Android's audio output device.
  * Whether the song itself contains audible audio.

  Try playing another song in AuralArc.

  If other songs work, the issue is probably specific to the original file.

</details>

<details>
  <summary><h3>Why did playback stop when I left AuralArc?</h3></summary>

  Android may restrict background activity or battery usage.

  Check:

  Android Settings → Apps → AuralArc → Battery

  Make sure AuralArc is allowed to operate normally in the background.

  Battery-saving modes or manufacturer-specific power management can also interfere with background playback.

</details>

<details>
  <summary><h3>Why does playback stop after my phone has been idle for a while?</h3></summary>

  Some Android devices aggressively restrict background applications.

  Check your device's battery optimization settings and make sure AuralArc isn't being placed into a restricted background state.

  Samsung devices may have additional battery-management features that can affect background playback.

</details>

<h1>Playlists & Queue</h1>
<details>
  <summary><h3>I added a song to the queue, but it didn't play next. Why?</h3></summary>

  Check whether the queue already contains songs ahead of the selected track.

  Play Next places a song ahead of the rest of the queued items, while Add to Queue adds it later in the queue.

  If the behavior still seems incorrect, open the queue and verify the song's position.

</details>

<details>
  <summary><h3>What's the difference between "Play Next" and "Add to Queue"?</h3></summary>

  Play Next puts the selected song immediately after the currently playing song.

  Add to Queue adds the song to the end of the current queue.

</details>

<details>
  <summary><h3>Why can't I find a playlist I just created?</h3></summary>

  Make sure the playlist operation completed successfully.

  Try leaving and reopening the Playlists section.

  If the playlist still doesn't appear, restart AuralArc and check again.

</details>

<details>
  <summary><h3>Can I import and export M3U playlists?</h3></summary>

  Yes. AuralArc supports M3U playlist import and export.

  Keep in mind that playlist compatibility can depend on how file paths are represented by the source application.

</details>

<h1>Shuffle & Repeat</h1>
<details>
  <summary><h3>Why isn't Shuffle playing songs in a completely random order?</h3></summary>

  Shuffle randomizes playback according to AuralArc's shuffle behavior, but random playback does not guarantee that every song will be selected before another song repeats.

  A shuffle sequence may also behave differently depending on the current queue and playback state.

</details>

<details>
  <summary><h3>Why does Shuffle turn off or change unexpectedly?</h3></summary>

  Check the playback controls in the Now Playing screen.

  AuralArc's shuffle and repeat states can be controlled independently, so make sure the desired playback modes are enabled.

</details>

<details>
  <summary><h3>Why isn't Repeat working?</h3></summary>

  Check which repeat mode is selected.

  Depending on the current mode, AuralArc may repeat:

  * The current song.
  * The current queue.
  * Nothing.

</details>

<h1>Lyrics</h1>
<details>
  <summary><h3>My lyrics aren't appearing. What should I do?</h3></summary>

  First, check whether the song has a supported lyrics file.

  AuralArc supports:

  * .lrc
  * .dlrc format (Duet Lyrics format created by Keiran Haas)

  Then:

  1. Make sure the lyrics file corresponds to the song.
  2. Check that the file is accessible to AuralArc.
  3. Rescan your lyrics.
  4. Open the lyrics panel again.

</details>

<details>
  <summary><h3>Why does AuralArc say "No lyrics were found" when I know the lyrics exist?</summary></h3>

  Check that the lyrics file is named and associated with the song correctly.

  If you're using .dlrc, make sure the file contains valid DLRC data.

  You may also need to run a lyrics scan after adding or changing lyrics files.

</details>

<details>
  <summary><h3>Why do my synced lyrics work but my Duet lyrics don't?</h3></summary>

  Duet lyrics use Keiran's DLRC format rather than a standard .lrc file.

  Make sure:

  * The file uses the .dlrc extension.
  * The DLRC file is associated with the correct song.
  * The file contains valid Duet lyric data.
  * AuralArc has scanned the file.

</details>

<details>
  <summary><h3>Why are lyrics stuck on "Loading lyrics..."?</h3></summary>

  Try opening the full lyrics panel.

  If that doesn't resolve it:

  1. Exit the lyrics view.
  2. Reopen the song.
  3. Try the lyrics panel again.
  4. Rescan your lyrics.
  5. Restart AuralArc.

  If the issue occurs with one specific song, check that song's lyrics file.

</details>

<details>
  <summary><h3>Why do I have to open the full lyrics card before lyrics appear?</h3></summary>

  This can occur when AuralArc hasn't loaded the lyrics view yet.

  Opening the full lyrics panel forces the lyrics interface and its associated data to load.

  If this happens consistently, report the song and lyrics format being used.

</details>

<h1>Navidrome</h1>
<details>
  <summary><h3>Why can't AuralArc connect to my Navidrome server?</h3></summary>

  Check:

  * The server address is correct.
  * Your device can reach the server.
  * Your username is correct.
  * Your password is correct.
  * The server is currently running.
  * The server isn't blocked by a firewall.
  * The device and server have network connectivity.

  If you're connecting over your local network, make sure your phone is connected to the appropriate Wi-Fi network.

</details>

<details>
  <summary><h3>AuralArc says my Navidrome connection failed even though Navidrome is working. What should I do?</h3></summary>

  First verify the server address from another application or browser.

  Then check the address entered in AuralArc, including:

  * Protocol (http or https)
  * Hostname/IP address
  * Port
  * Username

  If the server uses HTTPS, verify that the certificate is valid and trusted by your device.

</details>

<details>
  <summary><h3>Why is my Navidrome library taking a long time to load?</h3></summary>

  Large Navidrome libraries can take longer to retrieve and process.

  This is especially noticeable with libraries containing thousands of songs.

  Keep AuralArc open while the library is loading and make sure the network connection remains stable.

</details>

<details>
  <summary><h3>Why does my Navidrome library stop loading after connecting successfully?</h3></summary>

  A successful server connection does not necessarily mean that the entire music library has finished loading.

  For large libraries:

  * Wait for the initial library load to complete.
  * Avoid repeatedly disconnecting and reconnecting.
  * Check the network connection.
  * Restart AuralArc if loading becomes permanently stuck.

  If the problem consistently occurs with a large library, include the approximate number of songs when reporting the issue.

</details>

<details>
  <summary><h3>Is my Navidrome password stored or shared?</h3></summary>

  AuralArc is designed with privacy and user control in mind.

  Your Navidrome credentials are used to authenticate with the server you configured. _They should never be posted publicly when reporting a problem._

  **Never include your Navidrome password in a bug report, screenshot, log, or support request.**

</details>

<h1>Audio Quality</h1>
<details>
  <summary><h3>What is Bit-Perfect Mode?</h3></summary>

  Bit-Perfect Mode is intended to minimize audio processing so that supported audio can be passed through the playback pipeline with as little alteration as possible.

  Actual output behavior can still depend on Android, the device's audio hardware, the DAC, Bluetooth connection, and other parts of the audio path.

</details>

<details>
  <summary><h3>Why doesn't Bit-Perfect Mode guarantee bit-perfect output?</h3></summary>

  Android devices can have hardware and software audio processing outside AuralArc's control.

  Examples include:

  * Android's audio pipeline.
  * Device-specific audio processing.
  * Bluetooth codecs.
  * External DACs.
  * Manufacturer audio enhancements.

  Therefore, enabling Bit-Perfect Mode does not guarantee mathematically identical output on every Android device.

</details>

<details>
  <summary><h3>Why does the HD badge show for some songs but not others?</h3></summary>

  AuralArc uses the file's audio metadata to determine whether a track qualifies as HD.

  For example, higher bit-depth audio can qualify for HD display.

  Incorrect or missing metadata can therefore affect the displayed status.

</details>

<h1>Equalizer</h1>
<details>
  <summary><h3>Why isn't my equalizer changing the sound?</h3></summary>

  Make sure the equalizer is enabled and that you are changing the appropriate settings.

  Then play a song while adjusting the EQ.

  Some audio output paths or external devices may not respond to processing in the same way.

</details>

<details>
  <summary><h3>Why does my EQ sound different through Bluetooth?</h3></summary>

  Bluetooth audio is processed through the device's Bluetooth audio pipeline.

  The codec, headphones, Android version, and manufacturer audio processing can all affect the final result.

</details>

<h1>Listening Stats & Today's Picks</h1>
<details>
  <summary><h3>Why aren't my Listening Stats updating?</h3></summary>

  Stats may require AuralArc to record playback activity before they appear.

  Make sure you're allowing songs to play normally and then check the Listening Stats page again.

  If stats appear incomplete, give AuralArc time to process the latest playback information.

</details>

<details>
  <summary><h3>Why does an artist appear incorrectly in my Listening Stats?</h3></summary>

  AuralArc uses album artist information when grouping artists in Listening Stats.

  If your files contain inconsistent album artist metadata, tracks may be attributed differently than expected.

</details>

<details>
  <summary><h3>Why did Today's Picks change?</h3></summary>

  Today's Picks are intended to provide recommendations for the current day.

  The selection may remain consistent during the day rather than regenerating every time you open the screen.

</details>

<h1>Notifications</h1>
<details>
  <summary><h3>My playback notification isn't appearing.</h3></summary>

  Check Android's notification permission:

  Android Settings → Apps → AuralArc → Notifications

  Make sure notifications are enabled.

  Also check whether Android has restricted AuralArc's background activity.

</details>

<details>
  <summary><h3>The Shuffle or Repeat buttons aren't appearing in my notification.</h3></summary>

  Make sure AuralArc has notification permission and that the playback notification is active.

  Some Android versions and device manufacturers may also limit how many notification controls can be displayed.

</details>

<h1>Storage & Privacy</h1>
<details>
  <summary><h3>Does AuralArc upload my local music?</h3></summary>

  AuralArc is designed around local music ownership.

  Your local music files remain on your device unless you explicitly use a feature that communicates with an external service, such as a configured Navidrome server.

</details>

<details>
  <summary><h3>Does AuralArc require an account?</h3></summary>

  AuralArc's local music functionality does not require you to create an account.

  External services such as Navidrome may require their own credentials.

</details>

<details>
  <summary><h3>Does AuralArc track what I listen to?</h3></summary>

  AuralArc maintains listening information needed for features such as Listening Stats and recommendations.

  This information is intended to support AuralArc's functionality rather than require an external music-streaming account.

</details>

<details>
  <summary><h3>Why does AuralArc need access to my files?</h3></summary>

  AuralArc needs access to your media library so it can:

  * Find songs.
  * Read music metadata.
  * Display album artwork.
  * Play local music.
  * Find supported lyrics files.
  * Import or work with playlists.

</details>

<h1>Performance</h1>
<details>
  <summary><h3>AuralArc feels slow with a large library. What can I do?</h3></summary>

  Large libraries require more metadata, artwork, lyrics, and playback information to be processed.

  Try:

  * Letting the initial scan finish.
  * Keeping sufficient free storage available.
  * Restarting AuralArc after a large library import.
  * Avoiding repeated full-library scans unless necessary.
  * Keeping Android and AuralArc updated.

</details>

<details>
  <summary><h3>Album artwork takes a while to appear. Is something wrong?</h3></summary>

  Not necessarily.

  Artwork may need to be loaded or processed before it can be displayed, particularly when browsing a large library.

  If artwork eventually appears, a short delay is generally expected.

</details>

<details>
  <summary><h3>Why does the interface occasionally stutter?</h3></summary>

  Temporary UI stuttering can occur when AuralArc is processing library data, loading artwork, scanning lyrics, or performing other background work.

  If stuttering happens continuously during normal browsing, restart AuralArc and report the screen where the problem occurs.

</details>

<h1>Troubleshooting Reports</h1>
<details>
  <summary><h3>What information should I include when reporting a bug?</h3></summary>

  The more specific the report, the easier it is to reproduce.

  Include:

  * AuralArc version.
  * Android version.
  * Device model.
  * What you were doing.
  * What you expected to happen.
  * What actually happened.
  * Whether the problem happens every time.
  * Whether restarting AuralArc fixes it.
  * Relevant screenshots or screen recordings.

  For music-related issues, also include:

  * Audio format.
  * Approximate file size.
  * Sample rate/bit depth if known.
  * Whether the file is local or from Navidrome.
  * Lyrics format, if applicable.

**Never include passwords, authentication tokens, private server credentials, or other sensitive information.**

</details>

<details>
  <summary><h3>What should I do if I can't reproduce the problem?</h3></summary>

  That's okay. Report what happened as accurately as possible.

  Mention that the problem was intermittent and provide any information you remember about what happened immediately before it occurred.

</details>

<details>
  <summary><h3>AuralArc is completely frozen. What should I do?</h3></summary>

  Try leaving AuralArc and reopening it.

  If Android won't allow you to close it normally:

  * Open Android's recent apps.
  * Swipe AuralArc away.
  * Open AuralArc again.

  If the issue continues, restart your device.

  If the freeze is reproducible, report the exact steps that cause it.

</details>

<details>
  <summary><h3>I found a bug that isn't listed here. Where should I report it?</h3></summary>

  Use the project's official issue tracker or support channel and provide as much reproduction information as possible.

  Before submitting a new report, search existing issues to see whether someone has already reported the same problem.

</details>

<h1>Quick Troubleshooting Checklist</h1>

When something isn't working, try these steps first:

* Restart AuralArc.
* Check Android permissions.
* Check your network connection if using Navidrome.
* Rescan your library if songs, albums, or artwork are missing.
* Rescan lyrics if lyrics aren't appearing.
* Check battery restrictions if background playback stops.
* Restart your device.
* Update AuralArc if an update is available.
* Reproduce the issue and record the exact steps.
* Report the problem with your device and AuralArc version.

Before reporting a problem, **please don't include passwords, private server addresses, authentication tokens, or other sensitive information in screenshots, logs, or bug reports.**