# Project description

## Motivation

This problem is motivated by the difficulty to practice sight-reading on an instrument.
Specifically, it is difficult to pick the right music to sight-read in order to get
better at sight-reading. The nature of sight-reading forces musicians to almost blindly
pick the music they are going to read. Furthermore, it is hard to find specific textures
and even difficult to be selective about broad categories like key and time signatures.
Publishers generally don't organize composers' music into key signatures or specific textures.

A DSL would be an interesting solution because it would attempt to capture how musicians
think about choosing what to sight-read and how they think about music. A DSL is an appropriate
solution because a DSL can embody the complexity of music to sight-read without obfuscating
the problem to the point of uselessness.

## Language domain

The domain I am concerned with is sight-reading for musicians. Musicians rely on sight-reading
for various reasons. Sight-reading allows musicians to learn music more quickly. For musicians,
time is a serious constraint, and whether it is a student or a professional, time will always
be limited, making sight-reading a valuable skill. The main benefit of this DSL is to (hopefully)
all musicians.

There are several other DSLs in the domain. Milo Han from a previous iteration of this class has
a small set of links:

[http://www.randomsheetmusic.com/][Random Sheet Music] Randomly generates music for single clef instruments.

[http://www.link.cs.cmu.edu/melody-generator/][Melisma Stochastic Melody Generator ] Generates midi files based on constraints given by the users.

[https://www.cs.hmc.edu/~keller/jazz/improvisor/][Impro-visor] Generates single line jazz improvisations over lead sheets. It can be used to practice jazz improvisation.

[https://www.sightreadingfactory.com/][Sight Reading Factory] Commerical software that generates surprisingly good sheet music. Users pay to use it.

They are good in their own ways. They take into account basic features of music such as time, key, and duration.
However, I think it would be cool to have more features available classical or jazz musicians.

## Language design

I feel my DSL's design can be described as data interpretation with constraint satisfaction. I envision
my problem to be blocks of code that can be organized based on the structure of the music. When the program
runs, sheet music should pop out depending on the desired instrument.

The program can take in descriptions about the music to be outputted. This can be vague or specific in where
the descriptions apply. For example, one could say the music should contain A major harmony, which is vague
in when this will occur. Someone else could say that the music should use an authentic cadence in bars 11-12,
which now specifies the occurrence of the description.

I feel that certain control-flow like if statements or loops can help the user of this DSL create music
for sight-reading. Although I am not sure what kind of data structures might be useful yet, I would like
to have the user be able to group characterizations of the music and be able to compose them.

Errors can be simple syntax errors. There can also be compile time errors as well. For example, it is impossible
for a piece to be in 2 keys for the whole time. My DSL could return an error, or simply use the last key specified.
I think for now, errors should be printed out and point to which lines they occur. The message should describe
whether it failed to parse the code (syntax error), or has conflicts with other lines of code.

