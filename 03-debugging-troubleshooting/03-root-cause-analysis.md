# Root Cause Analysis (B1 Level)

## Learning Objectives
- Explain the underlying cause of issues
- Differentiate between symptoms and root causes
- Communicate findings from investigation
- Propose permanent solutions

## New Vocabulary (5 words)

### 1. **symptom** (noun)
**Pronunciation:** /ˈsɪmptəm/
**Meaning:** A sign of a problem, not the problem itself
**Usage:** "Slow loading is a symptom, not the root cause"

### 2. **underlying** (adjective)
**Pronunciation:** /ˌʌndəˈlaɪɪŋ/
**Meaning:** Hidden beneath the surface, fundamental
**Usage:** "The underlying issue is the database design"

### 3. **correlation** (noun)
**Pronunciation:** /ˌkɒrəˈleɪʃən/
**Meaning:** A relationship or connection between things
**Usage:** "I found a correlation between deployment time and errors"

### 4. **hypothesis** (noun)
**Pronunciation:** /haɪˈpɒθəsɪs/
**Meaning:** A theory or educated guess to be tested
**Usage:** "My hypothesis is that the cache is causing this"

### 5. **verify** (verb)
**Pronunciation:** /ˈverɪfaɪ/
**Meaning:** To confirm that something is true
**Usage:** "I need to verify this theory before concluding"

---

## Example Sentences

### Identifying Symptoms vs Root Causes
1. The slow performance is a symptom of a deeper issue.
2. We're treating symptoms, not addressing the root cause.
3. The crashes are symptoms of memory leaks.
4. Don't confuse symptoms with root causes.
5. The error messages are symptoms, not the problem itself.
6. We need to look beyond the symptoms.
7. The symptom appeared after the deployment.
8. This symptom helps us identify the root cause.
9. Multiple symptoms point to the same root cause.
10. The visible symptom is timeout errors.

### Discussing Underlying Issues
11. The underlying problem is inefficient queries.
12. We need to address the underlying architecture issue.
13. The underlying cause was a race condition.
14. I discovered the underlying data inconsistency.
15. The underlying issue has existed for months.
16. Let's investigate the underlying factors.
17. The underlying problem affects multiple features.
18. I found the underlying configuration error.
19. The underlying assumption was incorrect.
20. We must fix the underlying issue, not patch symptoms.

### Finding Correlations
21. I found a correlation between load and response time.
22. There's a strong correlation with peak traffic hours.
23. The correlation suggests a resource limitation.
24. I'm analyzing the correlation between these events.
25. The data shows a correlation with user behavior.
26. There's no correlation between these two issues.
27. The correlation helped identify the pattern.
28. I noticed a correlation with specific browsers.
29. The timing correlation is too precise to be coincidence.
30. This correlation points to a shared dependency.

### Forming and Testing Hypotheses
31. My hypothesis is that the API timeout is too short.
32. Let me test this hypothesis with experiments.
33. The data supports my hypothesis.
34. I have a hypothesis about what's causing this.
35. This hypothesis doesn't match the evidence.
36. My initial hypothesis was incorrect.
37. The hypothesis needs to be verified.
38. I formed a hypothesis based on the logs.
39. Let's test multiple hypotheses systematically.
40. The hypothesis was confirmed by testing.

### Verifying Findings
41. I need to verify this theory before presenting it.
42. I verified the fix in multiple environments.
43. Can someone else verify my findings?
44. I'm verifying that the patch works correctly.
45. The tests verify that the root cause is fixed.
46. I verified the correlation with more data.
47. Let me verify this assumption.
48. We should verify the root cause before deploying.
49. I verified the hypothesis through A/B testing.
50. The metrics verify that the issue is resolved.

---

## Root Cause Analysis Process

### The "5 Whys" Technique
**Problem:** The website is down
- **Why?** The server crashed
- **Why?** It ran out of memory
- **Why?** Memory leak in the application
- **Why?** Connections aren't being closed
- **Why?** Missing try-finally blocks in database code
- **Root Cause:** Improper resource management

---

## Practice Dialogues

### Dialogue 1: Presenting Root Cause Analysis
**You:** I completed the root cause analysis for yesterday's outage.
**Team:** What did you find?
**You:** The symptoms were timeout errors and slow response times. The underlying issue is that our database connection pool was exhausted. I found a correlation between peak traffic and connection pool usage. My hypothesis was that we're not releasing connections properly. I verified this by reviewing the code and found several places where connections aren't closed in error cases. The root cause is improper error handling in the database layer.
**Manager:** What's the fix?
**You:** We need to implement proper try-finally blocks to ensure connections are always released. I've already created a patch and verified it in staging.

### Dialogue 2: Challenging Surface-Level Analysis
**Junior Dev:** I fixed the bug! It was showing "undefined" in the UI.
**You:** Great that you fixed the symptom. Did you investigate the underlying cause?
**Junior Dev:** What do you mean? I just added a check for undefined.
**You:** That's treating the symptom. The root cause question is: why is the value undefined in the first place? Let's verify whether it should be undefined or if there's an underlying data fetching issue. If we only patch the symptom, the real problem might cause other issues later.
**Junior Dev:** Oh, I see. Let me investigate why it's undefined.
**You:** Exactly. Form a hypothesis, then verify it. Understanding the root cause leads to better solutions.

### Dialogue 3: Systematic Analysis
**Senior Dev:** What's your hypothesis for these intermittent failures?
**You:** Based on the logs, I have a hypothesis. The symptoms—random disconnections—correlate strongly with garbage collection pauses. The underlying issue appears to be memory pressure. My hypothesis is that we're holding too many objects in memory unnecessarily.
**Senior Dev:** How would you verify this?
**You:** I'd profile the memory usage during normal and failure conditions. If the hypothesis is correct, we'll see heap utilization near 100% before failures. I'll also check for correlation between GC frequency and error rates.
**Senior Dev:** Good approach. Once you verify the root cause, we can discuss solutions.

---

## Practice Exercises

### Exercise 1: Identify Symptoms vs Root Causes
Label each as Symptom (S) or Root Cause (RC):
1. ___ The page loads slowly
2. ___ The database queries are not indexed
3. ___ Users see error messages
4. ___ The API has no timeout configuration
5. ___ The app crashes frequently
6. ___ There's a memory leak in the code

**Answers:** 1-S, 2-RC, 3-S, 4-RC, 5-S, 6-RC

### Exercise 2: Apply the 5 Whys
Problem: Users can't log in

Apply the 5 Whys technique:
Why? _______________
Why? _______________
Why? _______________
Why? _______________
Why? _______________
Root Cause: _______________

### Exercise 3: Vocabulary in Context
Fill in the blanks:
1. The crash is a __________, the __________ issue is the memory leak.
2. I found a __________ between server load and response time.
3. My __________ is that caching will solve this.
4. We need to __________ that the fix works in production.

**Answers:** 1. symptom, underlying; 2. correlation; 3. hypothesis; 4. verify

---

## Analysis Frameworks

### Fishbone Diagram Categories
When analyzing root causes, consider:
- **People:** Human error, training, communication
- **Process:** Workflow, procedures, deployment
- **Technology:** Code, infrastructure, tools
- **Environment:** Load, network, external services

### Root Cause Communication Template
**Incident Summary:** [Brief description]
**Symptoms Observed:** [What users/systems experienced]
**Initial Hypothesis:** [What we initially thought]
**Investigation Process:** [How we analyzed it]
**Correlation Found:** [Patterns discovered]
**Verified Root Cause:** [The actual underlying issue]
**Solution Implemented:** [How we fixed it]
**Prevention Measures:** [How we'll prevent recurrence]

---

## Advanced Vocabulary

### Expressing Certainty
- "I'm confident the root cause is..."
- "The evidence strongly suggests..."
- "I've verified that..."
- "The data conclusively shows..."

### Expressing Uncertainty
- "I hypothesize that..."
- "It appears that..."
- "One possible root cause is..."
- "I suspect the underlying issue might be..."

### Connecting Evidence
- "The correlation between X and Y indicates..."
- "This symptom is consistent with..."
- "The pattern suggests..."
- "The evidence points to..."

---

## Common Mistakes to Avoid

❌ "The symptoms is..." → ✅ "The symptom is..." or "The symptoms are..."
❌ "The underlying problem are..." → ✅ "The underlying problem is..."
❌ "I found correlation with..." → ✅ "I found a correlation with..."
❌ "My hypothesis are..." → ✅ "My hypothesis is..." (singular) or "My hypotheses are..." (plural)
❌ "I need verify this." → ✅ "I need to verify this."

---

## Tips for Root Cause Analysis

1. **Don't stop at symptoms:** Keep asking "why?"
2. **Look for patterns:** One incident might be chance; multiple is a pattern
3. **Use data:** Base analysis on evidence, not assumptions
4. **Test hypotheses:** Verify your theories before concluding
5. **Document findings:** Write down your analysis for future reference
6. **Consider multiple causes:** Some issues have several contributing factors
7. **Think systemically:** Consider how components interact

---

## Next Steps
After mastering this document, move to: `04-collaborative-debugging.md`

---

**Study Time:** 45-55 minutes
**Level:** B1 (Intermediate)
**Focus:** Deep analysis and root cause identification
