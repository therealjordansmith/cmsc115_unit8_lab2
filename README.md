# Reflection - AI Number Program Lab

## Student Name
Jordan Smith

## GitHub Repository Link
https://github.com/therealjordansmith/cmsc115_unit8_lab2

## Iteration 1

Prompt: Write a Java class named NumberProgram that includes the following method: public static int findResult(int[] values).

What the AI code does:
- The prompt did not define the result. The generated implementation assumed a sum, starting at zero and adding each value.

Tests passed/failed:
- IntelliJ JUnit run: 1 passed, 3 failed. testSingleValue passed. testBasicArray, testNegativeNumbers, and testEmptyArray failed.
- The basic array produced 26 instead of 9; the negative array produced -64 instead of -1; the empty array produced 0 instead of Integer.MIN_VALUE.

What surprised you:
- The single-value test passed even though summing was the wrong operation. One passing example was not enough to establish correctness.

Commit message:
- Iteration 1: AI-generated implementation

## Iteration 2

Prompt: Write a Java method that returns the largest integer in an array.

What changed:
- The method starts largest at values[0], then checks each remaining element and replaces largest when a greater value is found.

What improved:
- IntelliJ JUnit run: 3 passed, 1 failed. testBasicArray, testNegativeNumbers, and testSingleValue passed. Starting with an actual array element also works when every number is negative.

What still failed and why:
- testEmptyArray failed with ArrayIndexOutOfBoundsException because values[0] does not exist in an empty array. The prompt still did not specify the empty-array result.

Commit message:
- Iteration 2: largest value implementation

## Iteration 3
Pending.

## Final Reflection
Pending.
