We have established that software development is equivalent to refining vague needs and wants into precise, encoded knowledge. That is, we are starting from "crude knowledge" end end up with "refined knowledge".

This process involves activities that fit into 3 main categories:

* storing knowledge
* transferring knowledge
* refining knowledge

## Storing Knowledge

We can store knowledge in a few different mediums:

* **human brain**: very capable, but lossy
* **documents**: included here are paper documents, digital documents, diagrams etc. - anything that is not executable
* **code**: very precise, but difficult to get to and difficult to use for recovering certain types of knowledge

## Transferring knowledge

Knowledge transfer can happen between any of the knowledge storage:

* from human brain to human brain: also called communication :p, it is fundamental since ideas appear in a human brain (for now) but lossy in nature
* from document to human brain: also called reading :p, even more lossy in nature than communication unless the documents are written in a very precise manner (thus approaching code)
* from human brain to document: also called writing :p. Obviously helpful, but see reading.
* from document to code: I mean there were attempts to generate code from diagrams, but the issue is that the diagrams have to be as precise as the code, so why not write code instead?
* from code to document: as we know, there are ways to create diagrams from code, however I found them to be quite difficult to use for any complex code.
* from human brain to code: also called programming
* from code to human brain: also called "reading code". Depending on how the code is written, the knowledge can be very obfuscated or very easy to recover. However, parts of the knowledge are difficult to recover from a static representation.

## Refining knowledge

This involves any activity that takes in knowledge in a "cruder" form and results in knowledge in a "more refined" form. At this point, only the human brain is capable of performing these activities. Here are a few examples, without being an exhaustive list:

* Impact mapping
* User storymapping
* User story writing
* User story elaboration
* BDD analysis sessions
* Pair programming
* Mob programming

Since the goal is to refine knowledge to the precision required by a computer, the most effective ways to refine knowledge have a few characteristics:

* they involve multiple brains
* they result in a specific artefact, as precise as possible (preferably code, but sometimes a step closer to code)
* they enable the contribution of all the brains attending