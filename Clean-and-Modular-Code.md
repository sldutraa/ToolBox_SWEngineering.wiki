**Clean Code** is crucial for collaboration within a team and enables a straight forward maintenance process. (Simple, Readable and Concise)
* Use **meaningful names** - allows the necessity of comments to explain your variables:
  * is_ / has_ for booleans;
  * verbs for functions;
  * nouns for variables;
* Try to **avoid abbreviations and single letters**;
* Use consistent **indentation**;
* Use blank lines to separate sections;
* Try to keep the code with at maximum 79 characters per line.

[Additional Code Layout best practices](https://peps.python.org/pep-0008/#code-lay-out)


***


**Modular Code** adds on to a clean code, it uses the principles of functions and modules written in a generic manner to be reused into the same file or even in different files import. (DRY - Don't Repeat Yourself)
* Abstract the code to improve its readability making it less repetitive;
* Find a compromise between in line code and function, classes and modules. **Overusing modularization** is **not helpful**;
* Functions with two or more actions are not recommended, a **function** shall perform **only one action**;
* Functions shall contain arbitrary variable names into their calculation procedure;
* Best practice: avoid using more than 2 arguments per function.


***

** Efficient Code**

**Refactoring** is essential to improve code structure. This also supports the learning process on how to become better in writing code. This process consist of improving the code structure by applying modular and clean code practices without changing its functionality.

**Optimizing** is related to project requirements and may have two main aims:
* Allow it to be executed faster;
* Reduce the amount of space it requires to be stored (memory).

There are many out of the box functions available in any libraries such as numpy and pandas.
As an example: Vector operations are desired over loops. Libraries can support you gain time with specific methods;
Sets are more efficient than list in some cases. So, it is always worth to check what might be available out of the box to your specific topic. 


These best practices ensure efficiency increase and support better code organization.




