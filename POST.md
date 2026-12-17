# When _printf Reports Success After a Write Fails

## 1. Introduction

For a Holberton School project, my teammate and I worked with a C implementation of a subset of `printf`. I reviewed the project on my own fork for the AI-Assisted Code Reviewer assignment. I reviewed the shared header, format dispatcher, character and string output, and decimal and base conversion helpers. The original implementation was left unchanged during this review.

## 2. Focus Area: Error Handling & Edge Cases

I chose this area because callers rely on the return value to tell whether output succeeded. I focused on how `_printf` handles a NULL format, a trailing percent sign, unknown conversions, and write failures. I wanted to distinguish behavior that follows the project's conventions from cases where the function reports success incorrectly.

## 3. AI Prompt (Verbatim)

```text
Review the entire printf codebase I provided earlier: main.h, _printf.c, print_functions.c, print_numbers.c, and print_bases.c.

Act only as a code reviewer. Do not rewrite, refactor, optimize, or automatically fix the code.

Review:
1. Code structure and readability.
2. Logical correctness.
3. Memory safety and low-level concerns.
4. Edge cases and undefined behavior.
5. Efficiency and architectural decisions.

My primary focus is Error Handling & Edge Cases. Examine this area in depth, especially NULL handling, unsupported specifiers, trailing percent signs, write failures, error propagation, and return values.

For each finding, identify the relevant function, explain the reasoning and impact, and distinguish confirmed source-level findings from claims that require testing. Respect the original project's limited printf specification; do not assume full standard printf compatibility.

Provide review feedback only, without replacement code.
```

## 4. Summary of AI Feedback

The AI found that the code separates format parsing from output and numeric conversion. Its main concern was inconsistent error handling: `_putchar` returns the result of `write`, but some callers ignore it and others add negative results to their counts. It also highlighted existing safeguards for NULL formats and trailing percent signs, noted that the supplied code does not allocate heap memory, and pointed out that there is one write call per output byte.

## 5. Critical Evaluation

**Confirmed by testing: string output can report success after a write failure.** I compiled a temporary test with the project's source files and called `_printf("%s", "abc")` twice. The first call used normal stdout. Before the second call, the test closed stdout successfully. It reported both return values through stderr, which remained open.

```text
abc
Normal output: 3
Closed stdout: 3
```

The first call printed three bytes. The second printed none but still returned `3`. The source explains why: `print_string` ignores the result of `_putchar` and increments its counter each time. The counter therefore reflects attempted output in this failure case.

**Supported by the source, with limits.** The format check rejects NULL before the parser reads it. A trailing percent sign causes an error return, but any preceding text can already have been written. The code also prints an unknown conversion literally without consuming an argument. I would verify the assignment's rules before classifying that fallback as a defect; a difference from another implementation is not enough evidence.

**Not verified by this test.** The test covers only the string path under a closed stdout. It does not establish the exact return values for ordinary text, numeric conversions, or unsupported specifiers when output fails. Likewise, the code shows one write per byte, but the AI's description of the overhead as substantial goes beyond the evidence: I did not benchmark it. The helper's invalid-base concerns also depend on direct calls that violate its preconditions; the normal dispatch paths pass fixed, valid bases.

## 6. Reflection on AI as a Reviewer

The AI helped me trace return values across several functions and turn a source observation into a small test. Its review was most useful when it named a function, identified what the code did, and made a prediction I could check. For low-level C, a reviewer still needs to verify argument types, system-call behavior, and which paths are actually reachable. A plausible explanation can be incomplete even when the underlying observation is correct.

## 7. Conclusion

I would use AI to prioritize what to inspect and test. I would trust a finding only to the extent that it is supported by the source, the project's requirements, or a test. The clearest result here is narrow and reproducible: with stdout closed, the tested string conversion returned three even though it produced no output.

Project: [holbertonschool-printf](https://github.com/albara20/holbertonschool-printf)
