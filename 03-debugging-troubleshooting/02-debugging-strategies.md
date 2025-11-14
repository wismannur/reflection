# Debugging Strategies (A2 Level)

## Learning Objectives
- Describe your debugging approach
- Explain what you've tried
- Discuss debugging tools and techniques
- Communicate progress in debugging

## New Vocabulary (5 words)

### 1. **isolate** (verb)
**Pronunciation:** /ˈaɪsəleɪt/
**Meaning:** To separate or identify the specific cause
**Usage:** "I'm trying to isolate the problem"

### 2. **inspect** (verb)
**Pronunciation:** /ɪnˈspekt/
**Meaning:** To examine or look at something carefully
**Usage:** "I inspected the logs for errors"

### 3. **console** (noun)
**Pronunciation:** /ˈkɒnsəʊl/
**Meaning:** A tool that shows messages and errors (browser/terminal)
**Usage:** "Check the console for error messages"

### 4. **breakpoint** (noun)
**Pronunciation:** /ˈbreɪkpɔɪnt/
**Meaning:** A marker where code execution pauses for debugging
**Usage:** "I added a breakpoint to check the variable value"

### 5. **trace** (verb/noun)
**Pronunciation:** /treɪs/
**Meaning:** To follow the path of code execution
**Usage:** "I traced the bug to the authentication module"

---

## Example Sentences

### Isolating Problems
1. I'm trying to isolate the root cause.
2. I isolated the bug to the payment module.
3. Let me isolate which function is failing.
4. I need to isolate the problem first.
5. I isolated the issue by testing each component.
6. We should isolate the failing test.
7. I'm isolating the variables that cause this.
8. I successfully isolated the performance bottleneck.
9. To isolate the bug, I disabled other features.
10. I'm working on isolating the exact line.
11. I isolated it to a specific API call.
12. The issue is isolated to mobile devices.
13. I couldn't isolate a single cause.
14. Isolating the problem took most of my time.
15. I isolated the bug by using binary search approach.

### Inspecting Code and Logs
16. I inspected the error logs carefully.
17. Let me inspect the network requests.
18. I'm inspecting the database queries.
19. I inspected the code line by line.
20. I need to inspect the API response.
21. I inspected the browser console.
22. After inspecting the code, I found the issue.
23. I'm inspecting the variables at runtime.
24. I inspected the configuration files.
25. Let me inspect what data is being sent.
26. I inspected the stack trace.
27. I'm inspecting the memory usage.
28. I inspected the user's session data.
29. After inspecting, I noticed a pattern.
30. I need to inspect the production logs.

### Using Console
31. Check the console for error messages.
32. I logged the values to the console.
33. The console shows a 500 error.
34. I'm using console.log to debug this.
35. Open the console and refresh the page.
36. The console displays the API response.
37. I cleared the console and ran it again.
38. The console is full of warning messages.
39. I added console statements everywhere.
40. Nothing appears in the console.

### Setting Breakpoints
41. I added a breakpoint at line 45.
42. Set a breakpoint before the API call.
43. I'm using breakpoints to debug this.
44. The breakpoint shows the variable is null.
45. I placed breakpoints in multiple locations.
46. The debugger stops at my breakpoint.
47. I removed all breakpoints after fixing.
48. Use breakpoints to step through the code.
49. The breakpoint revealed the issue.
50. I'm setting conditional breakpoints.

### Tracing Issues
51. I traced the bug to the authentication module.
52. I'm tracing the execution flow.
53. I traced it back to the initial API call.
54. Let me trace where this value comes from.
55. I traced the error to a typo.
56. I'm tracing the data transformation.
57. I traced the issue to a recent deployment.
58. The stack trace helps me trace the error.
59. I traced the problem to a missing dependency.
60. I'm tracing how the data flows through the system.

---

## Debugging Process

1. **Reproduce:** Make the bug happen consistently
2. **Isolate:** Find which part of the code causes it
3. **Inspect:** Look at logs, variables, and data
4. **Trace:** Follow the execution path
5. **Fix:** Make the correction
6. **Verify:** Test that it's fixed

---

## Practice Dialogues

### Dialogue 1: Explaining Debugging Progress
**Manager:** How's the debugging going?
**You:** I'm making progress. I isolated the bug to the checkout module. I inspected the logs and found that the payment API returns an unexpected error code. I'm tracing which function handles this error.
**Manager:** When do you think you'll fix it?
**You:** I should have a fix ready in two hours. I need to inspect the error handling logic more carefully.

### Dialogue 2: Asking for Debugging Help
**You:** I'm stuck debugging this issue.
**Senior Dev:** What have you tried so far?
**You:** I added console logs to check the data. I inspected the network requests. I set breakpoints to see the variable values. Everything looks correct, but it still fails.
**Senior Dev:** Did you check the browser console for any errors?
**You:** Yes, there's one error I don't understand: "Cannot read property of undefined".
**Senior Dev:** Let me help you trace where that undefined value comes from.

### Dialogue 3: Describing Debugging Strategy
**You:** I have a plan for debugging this crash.
**Tech Lead:** What's your approach?
**You:** First, I'll reproduce the crash consistently. Then I'll isolate whether it's frontend or backend. I'll inspect the error logs on both sides. Finally, I'll use breakpoints to trace the exact moment it fails.
**Tech Lead:** Good systematic approach. Start with that and let me know if you need help.

---

## Practice Exercises

### Exercise 1: Order the Steps
Put these debugging steps in logical order:
- A. Fix the bug
- B. Reproduce the issue
- C. Isolate the problem
- D. Inspect the code
- E. Verify the fix

**Answer:** B → C → D → A → E

### Exercise 2: Complete the Debugging Report
Fill in the blanks:
"I __________ the bug by testing different inputs. Then I __________ the error logs and found a null pointer exception. I __________ it back to the data validation function. I added a __________ to check the variable value. Finally, I found the issue in the __________ output."

**Words to use:** isolated, inspected, traced, breakpoint, console

### Exercise 3: Describe Your Debugging
Write 3-4 sentences describing how you would debug this issue:
"Users report that search results are empty, but only on weekends."

_____________________________________________
_____________________________________________
_____________________________________________

---

## Debugging Vocabulary

### Starting Debugging
- "Let me start by checking..."
- "First, I'll try to reproduce..."
- "I'm going to inspect..."
- "I'll add some logging to..."

### During Debugging
- "I'm currently investigating..."
- "I'm checking the..."
- "I'm examining the..."
- "I'm testing whether..."

### Finding the Cause
- "I found that..."
- "It turns out..."
- "The issue is caused by..."
- "The problem is in..."

### After Fixing
- "I fixed it by..."
- "The solution was to..."
- "I resolved it by..."
- "It's working now because..."

---

## Common Debugging Tools

1. **Console/Terminal:** For logs and errors
2. **Debugger:** For breakpoints and stepping through code
3. **Network Tab:** For API requests/responses
4. **Browser DevTools:** For inspecting web pages
5. **Logging Statements:** For tracking values
6. **Stack Traces:** For finding error sources

---

## Common Mistakes to Avoid

❌ "I'm isolating to find..." → ✅ "I'm isolating the problem."
❌ "I inspect yesterday." → ✅ "I inspected it yesterday."
❌ "Check console for error." → ✅ "Check the console for errors."
❌ "I put breakpoint." → ✅ "I added/set a breakpoint."
❌ "I trace the bug yesterday." → ✅ "I traced the bug yesterday."

---

## Tips for Effective Debugging

1. **Be systematic:** Follow a logical process
2. **Take notes:** Write down what you've tried
3. **Use tools:** Don't just guess—use debugging tools
4. **Divide and conquer:** Break the problem into smaller parts
5. **Ask for help:** If stuck for too long, ask someone
6. **Learn from bugs:** Understand why it happened

---

## Next Steps
After mastering this document, move to: `03-root-cause-analysis.md`

---

**Study Time:** 40-50 minutes
**Level:** A2 (Elementary)
**Focus:** Systematic debugging approaches
