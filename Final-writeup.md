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
    G major, 5/4 for 2-4 bars;
}
```
Users are then able to use the definition again throughout their program as `recapitulation;`. Control flow is currently not available in the DSL, but I believe it would make for interesting programs. It would achieve another level of randomness that is still controlled to some degree. Inputs, as described above, would be of the form of documents with statements. Output would be a pdf of sheet music.

Programs can often go wrong based by specifying wrong keys, missing semicolons and braces, and other spelling mistakes. The language is able to tell the user through a terminal window which line and column the error happened. Other errors are semantic, such as cyclic definitions. Take the following example:
```
def recapitulation {
    Bb major for 4 bars;
    recapitulation;
}
```
If this were not handled nicely, then the program would go into an infinite loop trying to resolve this error. The DSL currently gives a error message saying there is a cycle. How this is done will be describe in more detail below.

There are several other DSLs in the domain. Here is a set of links that Milo Han, a previous CS111 student, that show other DSLs in the domain:

[Random Sheet Music](http://www.randomsheetmusic.com/) Randomly generates music for single clef instruments.

[Melisma Stochastic Melody Generator](http://www.link.cs.cmu.edu/melody-generator/) Generates midi files based on constraints given by the users.

[Impro-visor](https://www.cs.hmc.edu/~keller/jazz/improvisor/) Generates single line jazz improvisations over lead sheets. It can be used to practice jazz improvisation.

[Sight Reading Factory](https://www.sightreadingfactory.com/) Commerical software that generates surprisingly good sheet music. Users pay to use it.

They are good in their own ways. They take into account basic features of music such as time, key, and duration.
However, I think it would be cool to have more features available classical or jazz musicians. In addition, some of these DSLs are not free.

## Example program
Here is an example program:
```
time: 3/4;
key: A major;

5/4 for 2-8 bars;
variation;

def recapitulation {
	G major for 2 bars;
	e minor, 6/8 for 2 bars;
	secondTheme;
}

def secondTheme {
	d minor, 6/8 for 3 bars;
	a minor for 3 bars;
	variation;
}

def variation {
	F major for 2 bars;
	Bb major for 2 bars;
}

recapitulation;
4/4, A major for 4 bars;
b minor, 3/4 for 4 bars;


secondTheme 2 times;
```

This is a program that captures all the features so far. The first two lines describe the global variables time and key. These two variables can be specified so that users do not have to write the key or time signature when writing a statement. The first line of the definition of `recapitulation` has the time signature omitted because the time signature is implied. Another thing to note is that definitions can also have variables in them. When `recapitulation` is expanded out, it will be 6 statements long. Users are also able to specify ranges of bars, as in the statement `5/4 for 2-8 bars;`. The DSL will then randomly choose between having 2-8 bars

Possible major keys include `C,F,Bb,Eb,Ab,Db,C#,Gb,F#,Cb,B,E,A,G,D`. Possible minor keys include `c#,g#,d#,a#,ab,eb,bb,a,e,b,f,c,g,d`.

Users are able to currently specify major and minor keys for now. In addition, users are also able to specify variables with repetition, as shown in the last line `secondTheme 2 times;`. This reduces the amount of code someone would have to write if their program has a lot of patterns/repetition. Note that users are also allowed to use variables whose definitions come after the use of the variable.

If one's program were saved as `myProgram` at the top directory of this DSL, the command to running it would look like `./srg myProgram name [numberOfTimes]`. The `name` specifies the name of the output. The `numberOfTimes` argument is an optional argument that specifies the number of times the DSL should be run. If, for example, the user wanted 5 different pieces of music specified by the program, then all he or she would have to do is specify `numberOfTimes` to be 5. The output is still saved as one pdf but now with 5 variations.

An example output of this program can be found as "example.pdf" in the repository.
## Language Implementation

When implementing this DSL, I decided to use Scala and Python. Scala is used because it is able to handle abstract syntax trees nicely. In other languages like C++ and Python, one would have to use the visitor pattern because case classes don't exist in those languages. I chose Python as well because Python has an abundance of support for writing music through programs. I also decided that this would be an external DSL because I wanted a lot of control of what my user could write. I wanted to make the language as intuitive as possible, and in the process, I felt that writing an external DSL gave me a lot of space in reaching for this goal.

The process of creating sheet music can be described as follows:
1. The DSL parses the language into case classes (our first intermediate representation (IR)). Parsing is done using parse combinators. In particular, JavaTokenParsers and RegexParsers are used.
2. The DSL then does a couple of passes through the first IR. This is to find cycles in definitions as well as initialize definitions of variables. Cycles are found using DFS and a hash table to keep track of unvisited nodes in the graph, where the graph's nodes are the definitions and directed edges are determined by having variables in the definitions. Definitions are saved in a hash table for future reference. 
3. The DSL then writes to a file (our second IR) and calls a subprocess that runs our algorithm in Python through this second IR. The second IR is simply lines of text in a file that contain the bare minimum information like time, key, and bars. The algorithm writes music using the Abjad library in Python. Our algorithm is where the constraint satisfaction of this DSL comes from. The algorithm is based on first-order Markov process. Predicted notes are based on previous notes.
4. The algorithm writes to within the `output` folder found at the top of the directory.

## Evaluation
I think the language is pretty "DSL-y". It is very constrained in what it can do, but I believe that the stuff it can do can be done pretty well. Although the syntax looks like something from a general-purpose programming language, the statements themselves are like natural language descriptions of the music desired.

Within the language, I think it is very nice that users are able to specify variables and repetition of those variables. Music is all about patterns, so I am really happy that the user is able to specify the patterns with variables and repetitions. The note generation algorithm is also not bad. Unfortunately, it does not support multi-staff generation, and I am sure that there are other algorithms that could do better. However, I think it does enough to be a substitute for now.

I wish the DSL were more cohesive. It is currently in two languages, something that I am not too happy with. This gives an additional burden to the user as the user is now required to have two languages installed. There are also proprietary libraries required (such as Abjad and PyPDF2) in order for the music to be generated and nicely formed. 

I didn't get around to having others in the domain test the DSL. This is something I really wanted to do because the DSL is meant for musicians. In addition, I was having trouble thinking about the direction I wanted this DSL to go. One direction was to simply add more scales and possible musical content. However, I believed this wasn't the way to go. For me, this project was about trying to be able express the kind of music I want to sight read. There has been work about generating music and musical content, so I felt that simply adding music wouldn't really building up the DSL to its full potential. I still wish, though, that I could've added more scales and patterns, but that could be done in the future.
