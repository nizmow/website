# RetroTINK

I'm lucky enough to have a RetroTINK 4K SE. Here are a bunch of links and notes
that I want to preserve.

## Links

- [RetroTINK firmware repository](https://retrotink-llc.github.io/firmware/)
- [RetroTINK video timings calculator](https://guspaz.github.io/video_timings_calculator)
  -- work out what put in your `modelines/` files to push your screen in ways it
  shouldn't.
- [RT4K Profiler](https://rt4k-profiler.pipe.hr/) -- edit your profiles from the
  comfort of your chair on your PC, rather than stabbing painfully on your dinky
  remote.

## RetroTINK and the PG32UCDP

I'm also lucky enough to have a PG32UCDP ASUS OLED monitor. Here are some hacks
and tricks you can use with RetroTINK.

### High-res with BFI

You really need to be running at 4K to make the new shadowmasks look good, but
the HDMI 2.0 in the RetroTINK only supports 60Hz max. However, since you're
probably running big scanlines anyway, you probably only really need lots of
horizontal pixels. Luckily, if you have one of these monitors, you can use this
custom modeline:

```sh
3840, 176, 88, 560, 1, 1080, 4, 5, 45, 1, 120, "3840x1080p120", 0, 2.0
```

Drop this into `modelines/custom1.txt` (or whatever) and you'll have lots of
horizontal pictures for a great shadowmask simulation, and enough frames per
second to run nice BFI.
