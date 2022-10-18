# Test-driven paradigm (TDD)
This  software development process relies on some well-defined requirements to be met. The latter becomes specific test cases. Each test case must be met at any time of the software life; that is if any code is altered, the tests must continue to be met. Traditionally, we write a test first from the list of test cases and expect the test to fail; the latter is an expected outcome as no code is written yet. The third step is to write the code and run the test again. These two steps may be repeated until the test passes. Once the test passes, the code is refactored; this phase organises the code again, so that it becomes highly maintainable (see diagram below).

![A process of TDD](https://github.com/patRyserWelch8/tutorials_jupyter/blob/main/tdd.jpg)# Test-driven paradigm (TDD)

### [Read me I am interesting](https://agileindia.org/uploads/downloads/TDD.pdf)

# Refactoring
The last phase of the (TDD) development cycle requires to once again structure the code, without changing its behaviour. In many programming langues, this step often requires shortening of lengthy functions into a more manageable and maintainable size. 

To achieve this purpose, code is broken down into reusable functions that present clear, well-defined, simple-to-use arguments. Each of these functions should be named meaningfully and complete only one goal.  Those are referred as helper functions.

The benefits of refactoring brings some R functions that can be maintained more easily. The reduced size of the code should enhance comprehension, through self-documentation of the logical flow of the implementation and meaningful naming of variables and helper functions. 
 
_“Whenever I have to think to understand what the code is doing, I ask myself if I can refactor the code to make that understanding more immediately apparent.” _
_― Martin Fowler, [Refactoring: Improving the Design of Existing Code](https://www.goodreads.com/work/quotes/44258)_