# checkstyle: Convert XPath test strings to text blocks

**PR:** [#23569](https://github.com/checkstyle/checkstyle/pull/23569) · **Issue:** [#21417](https://github.com/checkstyle/checkstyle/issues/21417) · **Status:** Merged on 2026-12-22

## Problem

Many tests built long strings by concatenating several lines with `+`, which is hard to read. The issue tracks replacing these with Java text blocks across the codebase.

## Solution

I converted the expected XPath queries in `XpathRegressionNestedTryDepthTest`. Each line ends in `\`, which suppresses the line break, so the resulting strings are identical to the old ones.

## Feedback

I had converted only `testMax()` and `testInnerClass()`. The maintainer asked me to update the whole file, so I converted `testCorrect()` as well.

## Learned

<!-- TODO (Enes): 1-3 points in your own words -->
