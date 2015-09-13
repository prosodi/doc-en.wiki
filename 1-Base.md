# /1 Base

## Introduction

This is the base documentation of the Prosodi project. All child or derivative docs must refer to this doc.

For the sake of brevity, documentation is sometimes shortened as doc. Derivative doc is shortened as child doc.

This base doc has child docs, and all child docs may have their own child docs.

Each change in a doc cannot contradict its parent doc. A change in a parent doc must logically propagate to its child docs.

If a doc has child docs, the doc must have a special section **More** at the end, containing a list of its child docs. Each item in the list must have a title consisting of a name (see Naming Convention below) and a descriptive title, followed by a short description.

### A Note on Deduction

The doc is written in natural language spoken by human agents which, naturally, is not a formal deduction system. What is considered 'logical' may or may not be problematic. Prosodi doc does not attempt to simulate [Tractatus](https://pbellon.github.io/tractatus-tree/#/) or similar treatises on metaphysics. It is more of an [instrumentalist](https://en.wikipedia.org/wiki/Instrumentalism) guide to build collaborative documentation system we can later do further works on.

Having acknowledged the shortcomings, let us just put our good faith in it, try our best to minimize blatant inconsistencies, and refrain from abusing it, especially since it is very easy to do so.

In case of an unavoidable inconsistency, use [non-monotonic logic](http://plato.stanford.edu/entries/logic-nonmonotonic/) strategy by way of adding one or more exception child docs to preserve consistency.

### Naming Convention

Docs are represented as a tree with indexes of current node of the same parent being numbers starting from 1.

The name of a doc is a sequence of slash '/' and indexes starting from base doc.

A doc must start with the doc name and its descriptive title, e.g. '/1 Base' for this particular doc you're currently reading.

## More

### /1/1 Meta

This doc primarily describes the documentation system itself in detail: natural language convention, the rationale behind some computational choices, collective decision making mechanism within the project, etc.

### [/1/2 Overview](https://github.com/prosodi/prosodi.github.io/wiki/-1-2-Overview)

This provides an observation on the real-life system we would like to work on. Such system is generally dynamic, laden with temporal advancement. Contrary to whatever comes out of your favorite school of thought, revision on a regular basis is expected.

### /1/3 Designs

This describes proposed designs on how to make a change on certain portion of whatever described in /1/2, starting from a problem statement, the initial hypothetical conditions, a design of an instrumentation and how it interacts with the conditions, and the possible outcome.

### /1/4 Implementations

This contains technical details of a portion of implementation described in /1/3, how far it has been implemented, and where it is heading in the future with respect to latest advancement.

### /1/5 Reports

This provides a report on performance of certain implementation in /1/4. The report provides a feedback to the entire doc. It can revise false observation in /1/2, improve flawed designs in /1/3, etc. 