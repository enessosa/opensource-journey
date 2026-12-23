# checkstyle: Convert XPath test strings to text blocks

**PR:** [#23569](https://github.com/checkstyle/checkstyle/pull/23569) · **Issue:** [#21417](https://github.com/checkstyle/checkstyle/issues/21417) · **Status:** Merged on 2026-12-22

## Problem

Many tests built long strings by concatenating several lines with `+`, which is hard to read. The issue tracks replacing these with Java text blocks across the codebase.

## Solution

I converted the expected XPath queries in `XpathRegressionNestedTryDepthTest`. Each line ends in `\`, which suppresses the line break, so the resulting strings are identical to the old ones.

## Feedback

I had converted only `testMax()` and `testInnerClass()`. The maintainer asked me to update the whole file, so I converted `testCorrect()` as well.

## Learned

This was my first open source contribution. The change itself was small, so I mainly learned how the process works:

- Read the issue carefully: I misread the scope at first and changed less than the maintainer expected.
- Check the project's conventions before opening a PR: my first PR title was wrong.
- Know what each review button does: I accidentally requested a re-review.
