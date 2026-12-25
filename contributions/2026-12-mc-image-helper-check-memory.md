# mc-image-helper: Add `check-memory` subcommand

**PR:** [#988](https://github.com/itzg/mc-image-helper/pull/988) · **Issue:** [#805](https://github.com/itzg/mc-image-helper/issues/805) · **Status:** Merged on 2026-12-23

## Problem

There was no check for whether the memory requested for a Minecraft server fits into what the system or container actually has. The issue asked for a subcommand that evaluates this up front.

## Solution

Before starting, I asked in the issue whether the command should only warn or also return a non-zero exit code. The maintainer wanted both, so startup scripts can decide what to do.

The command compares the initial and maximum heap size with the total and available memory. It fails if the values cannot fit and only warns if they might still work out. On Linux it reads `MemAvailable`, because the free memory reported by the JVM does not include reclaimable caches.

I used AI assistance for parts of the code and tests, and guided and reviewed the changes myself.

## Feedback

- **Configurable tolerance:** The memory to leave outside the heap became an option, `--memory-tolerance`, with 512M as the default.
- **Portability:** The tool should also work on Windows and macOS. I used the JVM's `OperatingSystemMXBean`, which needs no extra library. I could not test it on those systems.
- **Parsing:** I now extract the number and unit through regex groups instead of trimming the last character.
- **Tests:** The tests managed their own log appender. They now use the project's existing `TestLoggingAppender.captureLogs` helper. I also separated running the command from the assertions to make them easier to read.
- **Parsing library:** The maintainer asked whether a built-in way or library could do the parsing. I suggested Logback's `FileSize` as an alternative and explained its limits. The PR was merged with my own parsing.
- **Outcome:** The maintainer approved the PR after three rounds of changes and released the command in version 1.84.0.

## Learned

- How to use regex groups to split a value into its number and unit
- How subcommands are structured in an existing CLI tool
- To question whether each step is necessary or can be combined with another
- To check how the project already solves something, such as shared test helpers, before building my own
