# pause

Yield execution so another waiting context can run.

## Stack notation

`( -- )`

## Behaviour

This does not suspend the task until a later resume call, and does not impose a timed delay. In a single-context build it does nothing. Use `delay` where a timed wait is wanted. `ppause` and `presume` control persistence writes and are unrelated to task scheduling.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
