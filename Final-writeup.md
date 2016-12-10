## Introduction
One of the main skills musicians have is sight reading. Sight reading is the ability to play through new music. In general, sight reading is difficult to practice. How does one practice reading new music? Often, it requires musicians looking through random music they can grab and trying to play through it. There are couple of problems with this however. One is that we can pick how difficult the music will be when we look through it. Although we can have a general idea of how hard it is, we often don't have enough music to be able to fine tune the difficulty of the music we sight read when practicing sight reading. Another problem is that it is hard to focus on specific skills. If someone were having trouble playing music with arpeggios, it is hard to grab music that has enough arpeggios to make it worth his or her time.

A DSL for generating random music for sight reading could benefit both students and teachers of music. Students would be able to describe what kind of music they want, and teachers could create music tailored towards strengthening their students weaknesses.

The reason why a DSL would be highly useful is because a DSL is able to capture patterns. Music is all about patterns whether it be rhythmically, harmonically, or structurally. For teachers, being able to describe the structure of music and allowing a program fill in the structure would ease the problem of practicing sight reading. Languages are excellent at capturing patterns as they can have variables, control flow, and definitions.

## Langauge Design Details

This DSL is setup so that one writes statements about the music in a linear fashion. People could, for example, write `A major, 4/4 for 8 bars;'. They write a series of statements (with definitions and other things) in a document and then run my program on that document. Although the syntax of this programming language is similar to those of general purpose programming languages, the way to express things has a natural language feel. As with the previous code snippet, stuff written in the language is designed with the hopes of feeling intuitive.

The computational model is a mix between data interpretation and constraint satisfaction. Users specify what kind of music they want to see, but also let the program determine notes for the sheet music generated. Although one might be concerned about how much of the music the user is able to specify, the language was designed to try to be broad enough that the music would still feel new.

The basic building block of this DSL are statements about bars. In the statement `A major, 4/4 for 8 bars;', the user has specified that for 8 bars, he would like the algorithm for generating notes satisfy the conditions of being in A major and 4/4 time. One can compose statements by creating definitions like:

```
def recapitulation {
    A major, 6/8 for 4 bars;
    e minor, 4/4 for 2 bars;
    G major, 5/4 for 6 bars;
```
