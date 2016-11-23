**Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?**

So far, I haven't thought too much about evaluating the design of my DSL. It is very simple right now and only handles being able to specify major/minor scales for each bar. For now, I plan on continuing to ask Sophia and Daniel for their advice on the DSL. They both have a lot of experience with music, so their input is highly valuable. I am considering having other people try using the DSL, but I hope to do so when there are more features.

**What works well? What are you particularly pleased with?**

I am glad that the infrastructure for the DSL is in place. It took a bit of time bridging Abjad in Python to my IR in Scala. With Scala subprocesses, I am able to generate a piece of sheet music with one Scala command. Another thing I am happy with is my current algorithm to generating notes. It isn't the best, but it is one that looks reasonable at a high level. I could imagine myself sight reading my current DSL on my viola.

**What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?**

Having more features is the main concern right now of the project. Being a bit behind, it would be interesting to see how much more expressiveness I can give to the users without making the DSL overwhelming. I might also just starting using parser combinators in Python and use the visitor pattern. In addition, it would be nice to start giving nice error messages and make it so that I don't fail silently. I want the user's learning experience as quick and painless as possible, and error messages are one way to help achieve this goal.

**Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?**

I think from my evaluation plan, I wanted expressiveness and ease of use to be the main priorities of the DSL. Right now, I think my DSL is fairly easy to use but only because the expressiveness is limited. I think in the future, the ease of use will decrease as I increase the expressiveness of the language. Unfortunately, I haven't used any tools to evaluate the quality of my design.

**Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?**

Something that I didn't think about until implementing is bridging the gap between writing the sheet music and handling the abstract syntax tree. I couldn't find a good Python parser library until Daniel told me about PLY. In addition, it was hard to break myself from things I knew how to do. That meant writing sheet music in Python and create an intermediate representation in Scala. The current prototype is fairly clunky because of the use of multiple languages.

**What's left to accomplish before the end of the project?**

I hope to add more expressiveness to the DSL. Although it seems that I am on track from my evaluation plan schedule, I forgot to include the time to assess the quality of my DSL as well as test it with different people. I would like to make time next week (the week after Thanksgiving) to be able to assess the quality of the syntax and the usability.