# Language design and implementation overview

## Language design

The user writes programs in the language by specifying blocks of code. The
computational model is probably a hybrid between data interpretation and
constraint satisfaction. The basic data structures of my DSL are bars or
measures. The user specifies certain characteristics about a bar or multiple
bars.

I would like my user to have if-else statements and for/while loops. These will
be useful to the user because music often has patterns. In addition, pieces of
music depend in different times depend on one another, motivating the inclusion
of conditionals.

The user gives some blocks of code to the program that specify things about
the bars of the music. The final output should eventually be sheet music.

Errors occur when users make specifications that don't exist in (western) music.
For example, users can only specify valid key signatures such as Ab major. Invalid
key signatures should be caught by the program and returned to the user. The error
will probably be communicated as some form of text.

For now, I do not kno wwhat tool support my project will provide. Error-checking
is probably something important that I will look into.

There are other DSLs in this domain. I've listed them before, but the basic idea
is similar. However, they lack in a couple ways.

 * Specificity. Often programs only provide things like key signatures and time signatures.
 * Cost. Good programs often cost money.

Specificity is kind of weird because too much specificity will make this DSL bad.
However, I believe that other programs can do better in terms of the control they
give to their users.

## Example computations

(These example computations are based on my current thoughts of what the DSL
might be able to do and what it will be able to do initially. This is not a
representative list of the final product.)

One example computation is to produce 16 bars of notes in one line in F Major.
Then the output should be sheet music that has 16 bars and notes from F Major.

Potential form:
Bars for 16 in F

A user might also want 24 bars that is divided into three, equally divided sections
of 8 bars. The user then might request something like C major, G major, and C major
for each section respectively.

Potential form #1:
Bars for 24 in C, G, C

Potential form #2:
Bars for 8 in C
Bars for 8 in G
Bars for 8 in C

## Language implementation

I've decided to make an external implementation because I want to have complete
control over what the syntax looks like. In addition, it seems a bit difficult to
have nice syntax for music internally.

For languages, I've decided to use Scala and Python. Scala is a standard choice
for making DSLs, but I also am planning on using Python to create my sheet music
and potentially do the music generation. This is because I am relatively familiar
with Python.

I have not made any significant syntax design decisions yet. As for an overview
of my system. I'd like it to follow this form:

 1. Written language parsed into Scala IR
 2. Scala IR translated into something exportable to Python
 3. Python "IR" into Abjad syntax
 4. Abjad code into sheet music

Note that the IR in Scala may be translated into a second IR in Python for
the sake of music generation and sheet music creation.