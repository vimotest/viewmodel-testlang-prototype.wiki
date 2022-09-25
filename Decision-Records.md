Here you can find several reasonings to decisions made in the project.

2022-07-18 TODO: Adapt the ADR template

**Title and Decision-ID**

**Status** (proposed, accepted, rejected, superseded by ADR <nr>, deprecated)

**Context** (issue that motivates)

**Rationale**

**Consequences** (impact of decision)

## ViewComponent Features (2022-09-25)

Context: make features of view components explicit, e.g. if a TextBox supports a text-property or not.

Rationale: with explicit features, we can control in code generation if we want all properties or only a subset in the final view model.

**Alternative A**: Use Interfaces like "IHaveText" and derive the ViewComponent-subconcepts from them

Advantages:

* easy solution

Disadvantages:

* code generation is not that easy to isolate
* optional features are not that easy to control

**Alternative B**: Use composition nodes like "TextVCFeature" which are children in ViewComponent-subconcepts

Advantages:

* better separation in code generation
* easier to introduce a default editor

Disadvantages:

* more complex to handle

Decision: Alternative B, since the solution is more flexible and more natural, since features are part of components.

## ViewModel Assertion Code Generation

**Alternative A** _Generate rich string-based assertions (internal DSLs)_

Advantages:

* readable generated code

Disadvantages:

* most complex
* need to find a generic algorithm which generates internal DSLs from MPS, also with arbitrarily complex/nested tables

**Alternative B** _Generate imperative code (no internal DSL)_

Advantages:

* more easy to generate than internal DSLs
* maybe debugging benefits

Disadvantages:

* increased compile times
* more difficult to understand generated code


**Alternative C** _Generate imperative code with plotted string in testcase comment_

Advantages:

* like Alternative A
* the generated comment improves understandability of Alternative B

Disadvantages:

* like Alternative B
* increased effort in generation, since we need to plot arbitrary viewmodels (but we do not need to generate parser logic like in Alternative A)


## Sample Hamster Simulator

The Hamster Simulator is used as the example in this prototype, since it is an open source project where I (Mario) are involved in development.
In the Hamster Simulator, some ViewModel-based tests were written in the past. These tests are written manually, in a non-MDSD way.
Since MPS already provides a Java BaseLanguage and the Hamster Simulator has the required architectural pattern for the ViMoTest approach, this is a good example for experimenting the prototype.

## Gradle Integration

To build the MPS solution automatically using a built tool, usually Gradle is used.
There are plugins from itemis and specificlanguages (both named mps-gradle-plugin) to do this.

But: I used a manual approach to download MPS and its dependencies directly from JetBrains.

Main motivation for this:

* try out this alternative to learn (this repo is a prototype, so I want to experiment)
* avoid dependencies to further, non-JetBrains servers (might be problematic if in Intranets the certification chain for HTTPS is not valid)
* have full control over how MPS and dependencies are downloaded, I especially want to avoid that MPS's 400 MB is hidden in the cache of the user ($UserHome/.gradle/caches)
  * this way, the whole download is in the local `build` directory, so users can simply clean up this repo and have the free space back