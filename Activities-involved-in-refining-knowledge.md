We have established that software development is equivalent to refining vague needs and wants into precise, encoded knowledge. That is, we are starting from "crude knowledge" end end up with "refined knowledge".

This process involves activities that fit into 3 main categories:

* storing knowledge
* transferring knowledge
* refining knowledge

Please note that for the sake of brevity we do not discuss here about the activities related to learning new technologies or practices. We are referring specifically only to activities that start from crude product knowledge and refine it into executable code and other artifacts. A more extended model should take into account learning practices and technologies, but we will leave it for the future.

## Storing Knowledge

A good way to think about knowledge storage is by imagining the sets of questions that can be answered by various storage mediums.

We can store knowledge in a few different mediums:

* **human brain**: very capable, but lossy (aka forgetful)
* **documents**: included here are paper documents, digital documents, diagrams etc. - anything that is not executable
* **source control**: very precise in terms of code change sets, but the precision of reasoning for a specific change depends on the precision of comments written upon change
* **code**: very precise, but difficult to get to and difficult to use for recovering certain types of knowledge
* **tools**: TBD

## Transferring knowledge

Knowledge transfer can happen between any of the knowledge storage:

* from human brain to human brain: also called communication :p, it is fundamental since ideas appear in a human brain (for now) but lossy in nature (see the telephone game)
* from document to human brain: also called reading :p, even more lossy in nature than communication unless the documents are written in a very precise manner (thus approaching code)
* from human brain to document: also called writing :p. Obviously helpful, but see reading.
* from document to code: I mean there were attempts to generate code from diagrams, but the issue is that the diagrams have to be as precise as the code, so why not write code instead?
* from code to document: as we know, there are ways to create diagrams from code, however I found them to be quite difficult to use for any complex code.
* from human brain to code: also called programming
* from code to human brain: also called "reading code". Depending on how the code is written, the knowledge can be very obfuscated or very easy to recover. However, parts of the knowledge are difficult to recover from a static representation.

## Refining knowledge

This involves any activity that takes in knowledge in a "cruder" form and results in knowledge in a "more refined" form. At this point, only the human brain is capable of performing these activities. Here are a few examples, without being an exhaustive list:

* Impact mapping: starts from crude knowledge about what we want to achieve or what features we think are useful and ends with a mindmap showing possible paths towards a clearly defined goal
* User storymapping: starts from an idea of useful features to deliver to a user and ends with a model of how to incrementally build a useful user flow
* User story writing: starts from what might be useful for users and ends with a list of "who/what/why" descriptions
* User story elaboration: starts from a "who/what/why" description and ends up with details allowing development to start 
* BDD analysis sessions: starts from a "who/what/why" description and ends up with a list of examples that clarify the description
* Pair programming: starts from a user story or a task and ends with working, peer-reviewed code, and additional knowledge transfer
* Mob programming: starts from a problem and ends with an implemented solution and additional knowledge transferred in the group

Since the goal is to refine knowledge to the precision required by a computer, the most effective ways to refine knowledge have a few characteristics:

* they involve multiple brains
* they result in a specific artefact, as precise as possible (preferably code, but sometimes a step closer to code)
* they enable the contribution of all the brains attending
* they achieve multiple goals: knowledge transfer in addition to refinement