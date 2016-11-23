Critique by: Sophia

Matthew -- great job with your DSL! It was so exciting to watch you demo your DSL during class on Monday. I'm glad you prioritized the functionality of specifying the number of bars to display notes in a certain key signature. It's awesome that you are able to generate a sequence of notes that's also "play-able" in that you control the maximum distance (in half step intervals) that two adjacent notes can have between them. I know you mentioned the difficulty of handling enharmonic notes, which is something that I'm also struggling with, so feel free to look at my code to see how I handle enharmonic notes!

In response to your question about how to prioritize the implementation of certain features, here are some of my thoughts. You mentioned that you were interested in deciding among the following:
+ Allowing users to change key signatures and time signatures
+ Letting them add titles, author names, tempo markings, and dynamics.
+ Supporting two staves (two lines of music at the same time).

The first feature is really easy! In my syntax, I ask the user to specify the ```key signature``` ~ ```comma``` ~ ```time signature``` in the first line of the input. This is quite easy to parse (if they're separated by commas) if you split the string by comma and parse the first half of the string as the ```key signature``` and the second half of the string as ```time signature```. I think you should implement this first -- it's easy, and definitely a basic component of writing music.

I think the second feature you should implement is supporting two staves. You should tackle this early on to see if it's possible -- I'm not doing this with my DSL, so I can't offer much help here (although I'm sure that LilyPond has good documentation that will allow you to figure it out). If it's not easy to do, you can move onto other features. However, if it is, this might be a cool part of your DSL that you want to build a lot upon, so it's important to decide, early on, if you want to include two staves in the sheet music.

I also don't know much information about adding tempo markings and dynamics at different points of the music. However, I think your DSL can ask the user to input information about titles and author names in the same place as where the user specifies the key and time signature. I would group them this way because these features all apply to the entire piece of music.

In response to your question about whether you should modify your algorithm for generating music, I think that what you have now seems pretty good! However, you can arrive at an answer to this question by listing different features you want to implement, and then gauge whether your current implementation is flexible and extensible enough to accommodate these new features!

In response to your concern about enharmonics -- I agree that the current "lack of support for enharmonics is hindering the expressiveness of the language because users are not allowed to say all possible major/minor scale names." I describe how I handle this below:
+ I have 2 ```String[]``` of note names. The first ```String[]``` is called ```sharps``` and the second ```String[]``` is called ```flats```. 
+ ```sharps``` contains a, a#, b, c, c#, d, d#, e, f, f#, g, g#
+ ```flats``` contains a, bb, b, c, db, d, eb, e, f, gb, g, ab
+ When given a major scale, you go through either ```sharps``` or ```flats``` and pick the notes based on the intervals between each note, as determined by the quality. Put all the notes in a ``` String[]``` , ```notesInScale``` . 
+ What's tricky is choosing whether to use ```sharps``` or ```flats```. For example, A Major uses ```sharps``` and F Minor uses  ```flats```. Maybe you have to create 2 ```String[]``` called ```useSharps``` and ```useFlats```. For example, ```useSharps``` contains ```A Major``` and ```useFlats``` contains ```F Minor```. Thus, when you get a string describing root and quality, you check if it's in ```useSharps``` or ```useFlats```. Depending on which ```String[]``` contains your root and quality string, you generate notes in a scale using either ```sharps``` or  ```flats```.
+ Another tricky aspect is producing scales with double sharps or double flats. Instead of generating the notes in a scale based on the root and quality of the scale and putting them in ```notesInScale```, you might have to manually create a ```notesInScale``` and for certain roots and qualities (inefficient, but I don't know the way around this...).

