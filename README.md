# Tenth Figure

**A YouTube channel about how big companies make their money, and the program that makes its Shorts.**

**[youtube.com/@thetenthfigure](https://www.youtube.com/@thetenthfigure)**

![Channel art: 1,000,000,000 with the line "Ten figures. Sixty seconds."](assets/banner.jpg)

This is an experiment. I wanted to know if software could match the pace of Shorts that people watch to the end, without making anything up. One command takes a topic and returns a finished video, with its cover, captions, title and description.

> [!NOTE]
> **AI disclosure.** The presenter and his voice are generated with AI and don't depict a real person. Real people appear only in real, licensed photographs.

## How a Short gets made

```mermaid
flowchart LR
    A["Topic"] --> B["Script, with a primary<br/>source for every fact"]
    B --> C["Voice"]
    C --> D["Presenter"]
    C --> E["Pictures, timed<br/>to the words"]
    D --> F["Captions, sound<br/>and cover"]
    E --> F
    F --> G{"Final check"}
    G -- fails --> X["Fix it and<br/>run it again"]
    X --> G
    G -- passes --> H["I watch it and<br/>upload it myself"]
```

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
