Critique by: Sophia Sun

Responding to the Nov 6 Notebook:

Matthew mentioned that his most pressing issue is to "create a DSL that simply works. It doesn't have to be perfect, but I'd like to have something to work. That way, it is easier to make changes or add features."

One thing we discussed in class was how to create a case class that represents a sequence of measures that contain a specified chord. Daniel and I agreed that this case class could take 3 arguments -- the root of the scale, the quality of the scale (major or minor), and the number of bars that this scale spans. I think that you also wanted to implement some way to weigh certain notes in a scale more heavily than others (the 3rd and 5th note should occur more frequently than the 2nd and 6th note). Maybe you can also think about randomly generating the duration of the notes. However, this may be a little tricky if you want to ensure that an entire scale fits into one measure. If you wanted to fit all 8 notes of a scale in a measure in 4/4 time, you might need to generate/predetermine a combination of 8 durations that add up to 4 quarter note beats. Then, after you randomly generate the order of the notes in the scale, you would also randomly assign each note a duration. 

My DSL does something similar to that of Matthew's DSL -- instead of taking the root and quality of a scale, my DSL takes the root and quality of a chord. My Parser class parses the user's input, and then the NoteProducer class looks through an array of notes and decided, based on the intervals that make up a chord, which notes are in that specific chord. 

For example, I have an array called MajIntervals that keeps track of the intervals between the 1st and 2nd note and 1st and 3rd note of a major chord. I also have an array that keeps track of all the possible notes in a scale. The note in each subsequent index is a half step up. 

For example:
+ MajIntervals = {0, 4, 7}; the 2nd note is 4 half steps above the first note, and the 3rd note is 7 steps above the 2nd note. 
+ AllPossibleNotes array: The first few indices of this array are: {A, A#, B, C} etc. (see my code for more details about how I handle enharmonic notes -- it's definitely a bit tricky). 

NoteProducer finds the index of the root of the chord, and then finds the second note of the chord at

> AllPossibleNotes[index of root chord]+4 

and finds the third note of the chord at 

> AllPossibleNotes[index of root chord]+7. 


Maybe you can use a similar idea for generating the notes in a scale!

To address this comment: "I feel my critique partners can help me in terms of what the language should and shouldn't be able to do" -- I have some ideas!
+ You mentioned wanting to let the user specify the style of the music. I think this might be difficult for a few reasons -- how will the user know what types of styles that he/she can specify? How will you define different styles of music as you program your DSL? I suggest letting the user specify **components** of a song (components that may or may not be characteristic of a certain style of music). 
+ I think the user has much more agency and you will have an easier time in parsing a request such as producing music that contains an Alberti Bass rhythm in the left hand (Alberti Bass is a common left hand pattern that is found in early Classical music). The user can specify how many measures he/she would want to see the Alberti Bass pattern, and you can generate the notes that make up an Alberti Bass pattern based on the key signature of the song.
+ Another example of this would be to include the "Bouncy Rock Pattern" which is an accompaniment figure found in rock and roll music. You can create a great bass pattern using the octave, the fifth, and the sixth intervals of each chord! 
+ If you decide to write up some form of documentation for your users, maybe you can include all the possible accompaniment options that they can specify, and even include links to examples of these accompaniment figures (adds a cool learning component to your DSL as well)!