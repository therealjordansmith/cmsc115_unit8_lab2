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

Prompt: Modify the method so that if the array is empty, it returns Integer.MIN_VALUE.

Final behavior:
- An empty array returns Integer.MIN_VALUE. A nonempty array returns its largest integer, including when all values are negative or there is only one value.
- IntelliJ JUnit run: all 4 tests passed (testBasicArray, testNegativeNumbers, testSingleValue, and testEmptyArray), with exit code 0. The supplied test file was not edited.

What was fixed:
- A length check now runs before accessing values[0], preventing the empty-array exception and returning the required value.

What you learned:
- A complete requirement needs to describe special cases. Starting the maximum at the first element handles negative values, but requires checking for an empty array first.

Commit message:
- Iteration 3: final version passing all tests

## Final Reflection

How did AI responses change across prompts?
- The vague first prompt left the operation undefined, so the initial implementation used an explicitly stated sum assumption. The second prompt specified a maximum, and the third added the empty-array rule. Each added detail narrowed the expected behavior.

How did testing affect your changes?
- The test results progressed from 1 of 4 passing, to 3 of 4, to 4 of 4. The first failures showed that the operation was wrong. The remaining exception identified the missing empty-array case. Testing the negative and single-value arrays also helped check the loop initialization.

What did version control help you understand?
- The initial starter commit and three iteration commits show exactly how the method and explanation changed. Keeping each tested version makes it easier to connect a code change with its result, compare approaches, or return to an earlier version. The original starter history was preserved before these four lab commits.
