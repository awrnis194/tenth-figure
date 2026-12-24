# Tenth Figure

**A YouTube channel about how big companies make their money, and the program that makes its Shorts.**

**[youtube.com/@thetenthfigure](https://www.youtube.com/@thetenthfigure)**

![Channel art: 1,000,000,000 with the line "Ten figures. Sixty seconds."](assets/banner.jpg)

This is an experiment. I wanted to know if software could match the pace of Shorts that people watch to the end, without making anything up. One command takes a topic and returns a finished video, with its cover, captions, title and description.

> [!NOTE]
> **AI disclosure.** The presenter and his voice are generated with AI and don't depict a real person. Real people appear only in real, licensed photographs.

## How a Short gets made

1. **Script.** Every fact needs a primary source before it goes in.
2. **Voice.** The script is read in the channel's own voice, and every word is timed.
3. **Picture.** The presenter fills the bottom half. The top half shows photos and graphics that land on the words.
4. **Finish.** Captions, sound and a cover are added.
5. **Check.** The finished video has to pass a list of rules. If it fails, it doesn't get an upload folder.
6. **Upload.** I watch it and post it myself. The program never posts anything.

## What the final check looks for

- The presenter is talking and the picture is moving from the first moment.
- Something new appears about every two seconds, and nothing freezes.
- Text stays clear of YouTube's buttons.
- The ending runs back into the beginning, with no logo card.
- Every fact has its source and every photo has its license. These two can't be overridden.

## How it's built

- Python runs the chain and remembers finished steps, so changing one line of a script only remakes what depends on it.
- The top half of the picture is drawn with three.js, and ffmpeg puts the video together.
- Claude drafts the scripts. The voice, presenter and checks run on open models, on my own computer or a free cloud graphics card.

## Status

Early. The first Shorts in this format are still in production, so there are no results to show yet.

The source code is private.
