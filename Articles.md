# Articles

## [A systematic approach to debugging](https://ntietz.com/blog/how-i-debug-2023/)
Here's the process laid out in sequence. After going through the steps, I'll provide more detail on each one.

1. Figure out the symptoms.
2. Reproduce the bug.
3. Understand the system(s).
4. Form a hypothesis about where the bug is.
5. Test this hypothesis, and repeat if needed.
6. Fix the bug! Check the fix, and repeat if needed.
7. We go through quite a bit of this process before even touching code. This can feel counter-intuitive and is difficult to get in the habit of, because the instinct is to dive right into the code (reading it and modifying it). Let's dive into each of these steps in more detail.