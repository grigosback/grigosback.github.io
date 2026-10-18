---
layout: single
title: "My living room now has a wall panel"
date: 2026-10-18
tags: [home-assistant, raspberry-pi, immich, kiosk]
---

This weekend I finally gave some good use to an old Raspberry Pi 4 and a 10.1" touchscreen that were collecting dust in a drawer. They are now a wall panel in our living room that shows the Home Assistant dashboard, so we can control the lights and the heating without having to look for our phones. And when nobody is using it, it shows a slideshow of our photos from Immich.

It sounded like a one-hour project: install the OS, open a browser in fullscreen, done. It ended up taking much longer, because the screen decided to stay black, then it showed the dashboard on the wrong HDMI port, then it turned out that it wasn't the resolution I thought it was, and then it was so slow that changing a tab took 10 seconds (spoiler: it wasn't the browser's fault). In other words, mistakes were made, and a lot of them.

I also have to confess that, against what I said in the [About](/about/#will-i-use-ai) section, I did this one with the help of an AI agent. Let's say it was an experiment (?), and it was a good reminder that you still need to know what you are doing, because the AI was wrong more than once.

I wrote the whole process, step by step, in [this article]({% link _pages/projects/ha-wall-panel.md %}), including every mistake and how I fixed it, in case you want to build your own or you are fighting with a similar cheap HDMI panel.

Feel free to leave a comment if you have any questions or suggestions!
