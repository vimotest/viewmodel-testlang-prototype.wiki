First collection of requirements gathered by the Demo and previous experiences:

* ViewModel shall have a built-in "Updating Flag" (i.e. to avoid that UIs fire events while larger updates of the ViewModel)
* Extended Gherkin features: "But"-Keyword, Data-Tables, Feature descriptions, Scenario Outlines
* Support partial assertions (e.g. 1 Column of a given expected table)
* Allow reuse of context (or context parts)
* Support multiple programming languages (especially Java, C++, C#)
* Provide extensible Context Data mechanism (e.g. Hamster Simulator has its own file-based context structure)