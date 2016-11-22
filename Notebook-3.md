# Design notebook entry

## Last week's critique

Daniel provided a lot of feedback from last week. For me, there are two main things he mentioned:
 * The environment of my DSL. Currently, my algorithm for picking notes is written in Python.
 * Additional features. My DSL is fairly limited in what it lets the user do. This is done currently for the sake of implementation.

For parser combinators, Daniel mentions a library he is using in Python. A good point he mentions is that Python doesn't have a way to pattern match and deal with the abstract syntax tree. Scala does well in this and is one reason why I started with it. Daniel also mentions that he uses the visitor pattern to deal with this problem. That might be a possibility in the future as the language grows more mature.

## Description

I was gone for most of last week and wasn't very productive. There are a couple of things that I have improved:
 * My DSL can now produce a piece of sheet music from start to finish with just one command in the terminal. This takes advantage of Scala subprocesses. The subprocesses allow me to call a Python script to write the notes onto a pdf.
 * My algorithm for generating music is slightly improved. Notes are predicted based on a first-order Markov process. That is, the next note to be added only depends on the previous note added. I do this so that notes don't jump around a lot.
## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

Right now, the biggest concern is what feature I should add to my DSL. The infrastructure is in place, so now it is a matter of expanding the expressiveness of my DSL. There are a couple of features I am considering:

 * Allowing users to change key signatures and time signatures.
 * Letting them add titles, author names, tempo markings, and dynamics.
 * Supporintg two staves (two lines of music at the same time)

One question is which of these should I work on first? With the limited amount of time we have, I have to be cautious in which direction I go now. Another question is how I will implement these features. If you guys have any comments on the syntax or the design in general, feel free to let me know. Especially in the features you think are good and/or feasible to implement.

I don't think I will modify my algorithm for generating music much more. There are probably a lot of good music generation algorithms, and this isn't the main focus of the class or project. I might tweak the algorithm a little to make the music better if the changes are easy to implement. Please let me know if you agree with this sentiment.

I am also having trouble dealing with enharmonics right now. People can ask for both Gb and F# major scales, but my Python code doesn't handle this well. That is, the 12 fundamental keys only have 1 name to each of them. (Like I don't have both F# and Gb as a note). This is problematic as there are aliases to the same notes. Is this a problem I should tackle? My lack of support for enharmonics is hindering the expressiveness of the language because users are not allowed to say all possible major/minor scale names. I think this problem is doable, but might be a little annoying.