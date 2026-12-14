---
layout: post
title: "Making moOde work as I want it"
date: 2026-08-25 12:35:58 -0600
categories: [audio, hifi]
tags: [setuo, DAC, digital]
author: Rob Arnold
# Optional: uncomment and set if you want custom permalink
# permalink: /custom-slug/
# Optional: summary for listing pages
excerpt: The moOde back end, as I understand it
---

# moOde's job is to play files from my library...

## ...by controlling mpd

Over time I have refined my library of music files. In very distant times it was MP3 files ripped from my absurd CD collection using Exact Audio Copy. And the main consumer was someone at a PC using a player such as Winamp.

Eventually after getting some Sonos gear it became interesting to expose this library to my Sonos system, which involved (at that time) defining a folder or folders where it lives and letting Sonos index it. That was the main impetus for finally deciding to keep things on the NAS.

If you read my earlier moOde posts, you know the main goal is to get a high-fidelity (unlike Sonos here) bitstream that will drive my hi-fi system. That makes digital files a first class source for my listening setup. Those needs gave rise to the two main system design criteria:

- the files should be lossless
- remove digital processing from the signal chain in order to attain a bit-perfect stream at the DAC input.

## MPD

While I installed and interact with moOde, it's [mpd](https://www.musicpd.org) (a network-controllable music player for servers) that does the things I describe just above. moOde is how I give mpd commands that control it. 

## Library

The configuration of mpd involved setting a directory called "music directory" where the local files are played from. Im ny case it's a SMB mount from my NAS. Part of what mpd does is build and then use an index of those files. After adding files to the music directory, it's necessary to update the database before you can see (hear) those in moOde server.

## Bit-perfect

One of mpd's design goals is to perform the digital stream as it is, without gratuitous or unwanted resampling, format conversion, or even software volume setting. For all that to be true, the sound chip it accesses has to be compatible to the format of your files. For example, a 192 kHz sample rate file won't play back on a 96 kHz DAC without being resampled. So the whole digital signal chain needs to fit the desired specs for sample rate and bit depth.

Right now my DAC is limited to 96 kHz so I use a configuration to resample everything to 96 kHz. Not ideal, and it conflicts with the goal, but in all practical senses is not likely to be audible. A future DAC upgrade will make that setting unnecessary.



> Updated on 2026-08-25
