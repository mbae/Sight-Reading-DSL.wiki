# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

The last critique by Sophia gave nice insight on how to fix some problems I have been having. The critique also mentioned certain directions I could go. This was perhaps the most important information in the critique as it helped me decided to focus on building expressiveness in the language. The result is now a more expressive DSL.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

I'm really glad I got variables to work in my DSL. Now users can specify variables to make programming easier. There are also global variables like time and key signature that one can setup to make it easier to write as well. I'm also glad that I am able to detect cycles in variable definitions so that we don't get into an infinite loop. An example program is shown below.
```
time: 3/4
key: A major

3/4 for 2 bars;

def recapitulation {
	G major for 2 bars;
	e minor, 6/8 for 2 bars;
	secondTheme;
}

def secondTheme {
	d minor, 6/8 for 3 bars;
	a minor for 3 bars;
}

recapitulation;
A major, 4/4 for 4 bars;
b minor, 3/4 for 4 bars;
E major, 6/8 for 4 bars;
A major, 4/4 for 4 bars;
secondTheme 2 times;
```

One possible output of this program can be found on my github [here](https://github.com/mbae/Sight-Reading-DSL/blob/master/0054.pdf).

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

For the remainder of the project, I don't know whether I should add more content (scales and other patterns) that the user can specify or focus more on control flow (if statements and loops). 

I am also wondering whether I should try to give better error messages. I give pretty basic error messages that tell the user if they are missing a variable or if there is a cycle in variable definitions. However, I haven't done it so that it tells which line the error is from within the code and printing out the line that is at fault.

**What questions do you have for your critique partners? How can they best help
you?**

Any suggestions on the direction? I know you all have mentioned stuff like implementing two-hand sight-reading, but I'm curious what else could be done. Maybe I should have another option within the language specifying how many different pieces of music the user wants. For example, I might want 10 different versions of the music my program requests.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent roughly 10-12 hours.