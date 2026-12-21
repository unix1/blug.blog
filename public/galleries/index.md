---
title: Galleries in blug 0.2.0
date: 2026-12-20
featured_image: ./ridge.svg
---

[blug](https://github.com/unix1/blug) 0.2.0 is out; and it adds support for galleries.

A list of images or videos is a gallery. For example if you write

```markdown
- ![North ridge](./ridge.jpg)
- ![Walk to the creek](./walk.mp4)
- [![Walk to the creek](./walk.jpg)](./walk.mp4)
```

You'll get a grid of thumbnails. Clicking one will open it larger.

There's also support for video playback - see the middle line above.

The last line shows a video with a custom still.

Here's a sample gallery

- ![Ridge](./ridge.svg)
- ![Creek](./creek.svg)
- ![Trail](./trail.svg)
- ![Dusk](./dusk.svg)

There's also newly added support for featured images for posts. They show up alongside each post on the main page, just as on this site.

Read more about galleries and featured images in the [README](https://github.com/unix1/blug/blob/main/README.md#images-and-videos).

For more details on usage and hosting steps, see the [blug on GitHub](https://github.com/unix1/blug).
