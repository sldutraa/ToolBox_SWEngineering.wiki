**Testing** is essential to ensure that code results are reliable and could be used for decision-making without any fear.

There are some code issues which are straight-forward to figure out, for example when a code crash. However, there are **problems that can't be easily detected** as features being used in the wrong way, or assumptions being broken by some part of the data. Based on that, it can be clearly seen that not only quality and readability of the code shall be checked, but also the **analysis shall be accurate enough to detect such hidden issues**.

Automated test is the solution for code analysis. Code tests shall be performed as specific as possible, as less code is tested as easier it is to figure out the failures and correct errors, so tests shall focus on specific parts. "Debugging is really hard, but testing is really easy." 

**Unit test model** - Basically an automated test
* Python standard library
* Infrastructure for well-structured tests
* Test Isolation:
  * Tests does not affect each other
  * A Test failure will not stop the execution of the next tests

Additional information available [here](https://www.youtube.com/watch?v=FxSsnHeWQBY), [slides](https://speakerdeck.com/pycon2014/getting-started-testing-by-ned-batchelder?slide=10).






