# Sungho Archive

A small, static archive site with a simple home page and separate pages for messages, photos, and voice messages. No build tools or coding setup are required; the pages are plain HTML and CSS.

## Edit the home page later

Open `index.html` in GitHub and choose the pencil icon to edit it. You can change the heading and description, add text or an image, or update the navigation. Commit your changes and GitHub Pages will publish them after Pages is enabled. To add a homepage image, upload it to `assets/images/` and reference it with an `<img>` element, for example:

```html
<img src="assets/images/your-photo.jpg" alt="A short description of the photo">
```

You can edit any other page the same way. Keep image/audio filenames simple (lowercase, no spaces) and make sure the paths match exactly.

## Add archive content

### Messages

In `messages.html`, replace the empty-state section with message entries like this:

```html
<article class="archive-entry">
  <p class="eyebrow">2026 · 01</p>
  <blockquote>Write the message you are authorized to share here.</blockquote>
</article>
```

### Photos

Upload photo files using **Add file → Upload files** in GitHub. Put them in a new `assets/images/` folder, then add cards inside `photos.html`:

```html
<figure class="photo-card">
  <img src="assets/images/your-photo.jpg" alt="Describe the image">
  <figcaption>Optional caption</figcaption>
</figure>
```

### Voice messages

Upload audio files into a new `assets/audio/` folder, then add a player inside `voice.html`:

```html
<article class="audio-entry">
  <p>Optional date or caption</p>
  <audio controls preload="none" src="assets/audio/your-recording.mp3">
    Your browser does not support audio playback.
  </audio>
</article>
```

## Publish with GitHub Pages

This repository is private. Before publishing, confirm you want the site and its contents publicly accessible; GitHub Pages availability for private repositories depends on the account/organization plan. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub will show the published site URL on that Settings page. If the branch option is unavailable, check the repository visibility and plan or change visibility only after reviewing the content.

Only publish messages, photos, and recordings that you have permission to share. Review uploads for personal information and remove anything you do not want publicly accessible.
