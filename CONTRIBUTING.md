# Contributing

Two ways to help.

## Ask for a sound

[Open a sound request](https://github.com/sat0oshi/free-sound-effects/issues/new?template=sound-request.yml) and describe the moment in your video, not only the sound. "A phone falling on tiles" is easier to find than "impact".

## Add a sound

1. The sound must be CC0 or public domain. Recorded it yourself? Say in the pull request that you release it under CC0. Found it somewhere? Link the page that shows the licence. CC BY, "royalty-free" and YouTube rips are not accepted.
2. Send a clean WAV or MP3: no silence at the start, no music underneath, no brand jingle or voice of a known person.
3. Name it for what people hear, in lowercase with dashes: `door-slam.mp3`, not `sfx_final_02.mp3`.
4. Put it in the right folder under `sfx/` and add its line to `sounds.json` (`id`, `name`, `category`, `file`, `duration`, `tags`, `source`). `hit` and `wave` can be left out, they get computed.
5. Open the pull request with the source link.
