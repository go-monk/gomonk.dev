+++
date = '2026-12-09'
author = 'Russ Cox'
title = 'Russ Cox on Software Engineering'
+++

Three fundamental truths of software engineering (SE) that don't seem to change:

1. **Simplicity is the best strategy for scaling.** Simplify the problem you're
trying to solve. For example, Go disallows import cycles. If A imports B, then
B cannot import A, not even indirectly. Forcing the package graph to be acyclic
makes builds faster, makes analysis tools faster, and is easier for people to
understand. The restriction is occasionally annoying, but the benefits far
outweigh any inconvenience.

2. **SE is what happens to programming when you add time and other people.**
Programming is when you have a problem to solve, you write some code, you run
it, you fix the bugs you find, and you're done (I programmed videjka recently).
Programming is already hard. But what if that code has to keep working, day
after day, for years, even as you update it? What if many other programmers
need to work on the code too? Then you need version control systems, bug
trackers, tests, module boundaries, design patterns, and more. All of that
comes in because your programming has turned into SE. Schools can teach
programming, but they don't have the time horizon to teach real SE. It's
something you only learn by experience.

3. **Tests are more for tomorrow than today.** The tests that are checked in
alongside our code are not for proving the code correct today. They are for
being able to check that it's still working tomorrow, even as the code evolves.
If you have automated tests that you can re-run at any moment, and if those
tests check all the important behaviours of your code, then you can guarantee
that those behaviors neve break, simply by running the tests! Almost everything
about SE becomes easier in proportion to how good your tests are.

Notes

- asymptotic analysis (asymptotics) - evaluation of how an algo's resources
  consumption (time and memory) scales as the input size (n) grows
- one of its tools is the Big-O notation

These are my notes from the article at https://www.acm.org/articles/people-of-acm/2026/russ-cox.