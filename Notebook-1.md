# Design notebook entry

## Last week's critique

Last week, I received a critique on my initial ideas of my DSL. There were two
main questions in the critique. The first asked how I would measure the success
of my DSL. By success, the critique was concerned about the output of the DSL.
A simple strategy to generating random sheet music is to pick random notes from
a scale. This strategy is naive, however, and generally will not produce sheet
music that is musical or practical. The second question asked how much specificity
I would give to my users. One could be vague about what they want from the
sheet music such as giving only a key signature. One can also be specific and
give descriptions of what they want per bar.

These two questions are highly relevant to the design and functionality of my DSL.
Although I am not too sure how successful the DSL will be in terms of output, I
hope it will be successful in a couple of ways. One is to have some form my musicality.
Although this is a vague description at the moment, musicality is generally formed
by creating patterns in music with shaping and phrasing. Although this sounds difficult,
I think it makes the problem a bit easier because it reduces the kinds of output
the DSL can give.

Success in output is certainly something desirable, but I am also concerned about
success in the design of the language. The language should be relatively easy to use/
pick up for users. In addition, it should give the right amount of power to users.
Too much power (such as specificity) makes this DSL into a program for composers.
Too little power limits the kind of sight reading people can experience with this
DSL.

I still struggle with how much specificity I am going to give my users. In thinking
about this, I will for now implement features of the DSL one at a time. This
will let us see how the DSL functions with different kinds of features. The hope then
is to stop before we add too much.

Overall, the critique helped me understand a bit more of what I wanted out of this DSL.
These issues are not that pressing, but are good to keep in mind. Daniel, the author
of this critique, also mentioned during class to first create an intermediate
representation of the DSL. I really liked this idea and took his advice.

## Description

I've finally decided that this language will be external. For now, I will be using Scala
to contain the intermediate representation and parse the langauge. As for creating the music
and possibly handling the intermediate representation, I will be using Python. There is
a nice library to write sheet music in python calld Abjad, which uses LilyPond as a backend.

I've created an intermediate representation of my DSL first. Although there are other
issues such as actually creating the music, getting the DSL setup so that we have some
sort of minimum viable product is important to me.

For now, I only plan to let the user specify what kind of scale they want in a bar.
I plan to give more control for the user, but for the sake of implementing the language
as soon as possible, this is what I have decided on.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Currently, my most pressing issue is to create a DSL that simply works. It doesn't have
to be perfect, but I'd like to have something to work. That way, it is easier to make
changes or add features.

I am also debating what the syntax of the language should look like. I may just create
something rough for now, but with more features to be added in the future, I know the
syntax will change.

**What questions do you have for your critique partners? How can they best help
you?**

I feel my critique partners can help me in terms of what the language should and shouldn't
be able to do. In addition, I'd like to get feedback on how my DSL looks when I get
something created. This can also occur during the process as well. These things
are the things I am mostly interested in.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I've spent 4-5 hours.