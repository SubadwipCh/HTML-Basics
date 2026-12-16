# Chapter 09 — Audio, Video and Embedded Content

## Audio
The `<audio>` element can provide controls for supported audio files:
```html
<audio controls>
  <source src="media/podcast.mp3" type="audio/mpeg">
  Your browser does not support audio playback.
</audio>
```

## Video
```html
<video controls width="640" poster="images/poster.jpg">
  <source src="media/demo.mp4" type="video/mp4">
  <track src="captions-en.vtt" kind="captions" srclang="en" label="English">
  Your browser does not support video playback.
</video>
```
Provide captions for spoken content and consider transcripts. Avoid autoplay with sound; it can disrupt users.

## Iframes
An `<iframe>` embeds another browsing context:
```html
<iframe src="https://example.com" title="Example website" width="600" height="400" loading="lazy"></iframe>
```
Use a meaningful `title`. Only embed trusted sources, and apply appropriate sandboxing and permissions when needed.

## Questions and answers
1. **Which element embeds audio?** — `<audio>`.
2. **Which element embeds video?** — `<video>`.
3. **What does `controls` do?** — It asks the browser to display playback controls.
4. **What is an iframe?** — An embedded browsing context inside a page.
5. **Why provide captions?** — They make audio information available to deaf and hard-of-hearing users and help in noisy or muted environments.

## Exercises
1. Add an audio player with a fallback message.
2. Add a video with controls and a caption track.
3. Embed a trusted page in an iframe with a descriptive title.
