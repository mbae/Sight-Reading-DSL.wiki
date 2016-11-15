# Design notebook entry

## Last week's critique

Last week's critique helped me understand what kinds of things may or may not be difficult to implement in my DSL. For example, allowing the user specify a style of music might be a little too hard to implement. In giving users as much power as possible, Sophia recommended allowing the user specify concrete patterns like alberti bass. Sophia also gives nice suggestions on how to structure my notes with respect to quality of scale, etc. I will be thinking about letting the user specify common patterns in music. 

## Description

So I have a rough but working implementation of my DSL. The users are allowed to specify which scales they want to see for each bar. In order to make this easier, I let the user specify scales for a contiguous number of bars in one line. Unfortunately, my final output right now isn't sheet music because of some problems with my Lilypond backend for Abjad, but I do have the right Abjad code in making the sheet music.

The overall implementation is a little clunky right now. It takes in valid code in my DSL, parses it into my intermediate representation. Then it writes out a bunch of tuples that represent scales, whether they are major or minor, and duration in bars. This file is then read into a python script that properly converts the file into a valid Abjad program, and should output the sheet music as a pdf.

## Questions

One issue I have is to create a smooth transition between scala and python. I think there are a couple of options right now:
 * I could look into Scala subprocessses and try to use them as a way to call python within Scala. That way users don't have to do anything except. The downside to this whole process is that I am doing a lot of parsing and converting to get to my Abjad code. I think it might be good in considering parsing in Python instead as Daniel is doing.
 * Again, the other option then would be to parse everything in Python. I think I'll talk to Daniel more and see if that's a good option.

Another issue is to decide what features to support next. Should I try having multiple notes on the same line? Should I try implementing different time signatures? Different clefs? I think a lot of these are valid paths I can take.

It would be nice to receive feedback on the above issues. I've spent 5-6 hours working on my DSL.