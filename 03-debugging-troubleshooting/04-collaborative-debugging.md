# Collaborative Debugging (B1-B2 Level)

## Learning Objectives
- Work with others to solve complex problems
- Share debugging insights effectively
- Ask for and provide debugging assistance
- Facilitate debugging sessions

## New Vocabulary (5 words)

### 1. **brainstorm** (verb)
**Pronunciation:** /ˈbreɪnstɔːm/
**Meaning:** To generate ideas together as a group
**Usage:** "Let's brainstorm possible causes for this bug"

### 2. **pair** (verb)
**Pronunciation:** /peə/
**Meaning:** To work together with someone (pair programming/debugging)
**Usage:** "Can we pair on debugging this issue?"

### 3. **perspective** (noun)
**Pronunciation:** /pəˈspektɪv/
**Meaning:** A particular way of viewing something
**Usage:** "A fresh perspective helped us find the bug"

### 4. **walk through** (phrasal verb)
**Pronunciation:** /wɔːk θruː/
**Meaning:** To explain step by step
**Usage:** "Let me walk you through what I've tried"

### 5. **sanity check** (noun)
**Pronunciation:** /ˈsænəti tʃek/
**Meaning:** A quick test to confirm something makes sense
**Usage:** "Can you do a quick sanity check on this fix?"

---

## Example Sentences

### Brainstorming Solutions
1. Let's brainstorm possible causes for this crash.
2. We brainstormed several debugging approaches.
3. The team brainstormed together and found the issue.
4. Can we brainstorm alternatives to this solution?
5. During brainstorming, someone suggested checking the logs.
6. We need to brainstorm why this only happens in production.
7. The brainstorming session was very productive.
8. Let's brainstorm edge cases we haven't considered.
9. Brainstorming with the team uncovered new insights.
10. We brainstormed for an hour before finding the root cause.

### Pair Debugging
11. Can we pair on this debugging task?
12. I'm pairing with Sarah to troubleshoot the API issue.
13. Pair debugging helped us solve it faster.
14. Would you like to pair on this complex bug?
15. We paired for two hours and fixed three bugs.
16. I learn best when I pair with experienced developers.
17. Let's pair up to debug this production issue.
18. Pair debugging provides a fresh perspective.
19. I'm available to pair this afternoon.
20. We successfully paired to resolve the memory leak.

### Gaining Different Perspectives
21. I need a fresh perspective on this problem.
22. Your perspective helped me see what I was missing.
23. Let's get another perspective on this approach.
24. A different perspective revealed the issue immediately.
25. Sometimes stepping back gives you perspective.
26. Your perspective on the architecture was valuable.
27. We need multiple perspectives to solve this.
28. The designer's perspective highlighted a UX issue.
29. Getting perspective from the QA team helped.
30. New team members often provide useful perspective.

### Walking Through Problems
31. Let me walk you through the debugging process.
32. Can you walk me through what you've tried?
33. I'll walk through the steps to reproduce.
34. Let's walk through the code together.
35. Walk me through your thought process.
36. I'm happy to walk you through the solution.
37. We walked through the entire flow and found the issue.
38. Can you walk through the error handling logic?
39. Let me walk you through the stack trace.
40. Walking through it out loud helped clarify my thinking.

### Requesting Sanity Checks
41. Can you do a quick sanity check on this fix?
42. I need a sanity check before deploying.
43. Let me run this by you for a sanity check.
44. Your sanity check caught my mistake.
45. Always do a sanity check before production release.
46. The sanity check revealed I forgot to update the config.
47. Can someone sanity check my logic here?
48. A quick sanity check would be helpful.
49. The sanity check confirmed our hypothesis.
50. I should have done a sanity check first.

---

## Collaborative Debugging Approaches

### Screen Sharing Session
**Setup:**
- Share your screen with the issue visible
- Walk through what you've tried
- Let others ask questions and suggest ideas
- Try suggestions in real-time

### Rubber Duck Debugging (with a person)
**Process:**
- Explain the problem out loud to someone
- Walk through your code line by line
- Often, explaining helps you find the issue yourself
- The listener asks clarifying questions

### Mob Debugging
**Setup:**
- 3+ people working on same problem
- One person drives (types), others navigate
- Rotate regularly
- Brainstorm solutions together

---

## Practice Dialogues

### Dialogue 1: Asking for Pair Debugging
**You:** Hey, do you have 30 minutes to pair on a debugging task?
**Colleague:** Sure! What's the issue?
**You:** I've been stuck on this memory leak for two hours. I could use a fresh perspective.
**Colleague:** Absolutely. Can you walk me through what you've tried so far?
**You:** Yes, let me share my screen. I've isolated it to this service, inspected the heap dumps, and traced the object retention. But I can't figure out why these objects aren't being garbage collected.
**Colleague:** Okay, walk me through the object lifecycle. When are they created and when should they be released?
**You:** [Explains while colleague asks questions]
**Colleague:** Wait, are you removing the event listeners before destroying the objects?
**You:** Oh! That's it. I wasn't cleaning up the listeners. Thank you for that perspective!

### Dialogue 2: Facilitating Brainstorming
**You:** Let's brainstorm why the API is timing out randomly.
**Team Member 1:** Could it be network issues?
**Team Member 2:** Maybe the database is slow?
**You:** Good ideas. Let me walk you through what I've verified. Network latency is normal. Database queries are fast. But I noticed it correlates with specific user actions.
**Team Member 3:** Which user actions?
**You:** File uploads larger than 10MB. 
**Team Member 3:** Ah! Do we have a timeout configured for uploads?
**You:** Wait, let me sanity check the upload timeout config... You're right! The timeout is 30 seconds but large files take 45 seconds.
**Team:** That's the root cause!
**You:** Great brainstorming, team. The different perspectives really helped.

### Dialogue 3: Providing Debugging Assistance
**Junior Dev:** I'm completely stuck. Can you help me debug this?
**You:** Of course. First, walk me through what's happening.
**Junior Dev:** The form submits but the data doesn't save.
**You:** Okay. What have you tried so far?
**Junior Dev:** I checked the console—no errors. I checked the network tab—the request succeeds with 200 status.
**You:** Good debugging so far. Let's pair on this. Can you share your screen? Let's walk through the request and response together. [They investigate together] Ah, I see it. The response says success, but the database isn't actually saving. Let's inspect the backend logs.
**Junior Dev:** [Checks logs] Oh! There's a validation error that's being silently caught.
**You:** Exactly. The backend should return a proper error status. But for now, you found the issue. Good collaborative debugging!

---

## Practice Exercises

### Exercise 1: Requesting Help
You've been debugging for 3 hours and you're stuck. Write what you would say to a colleague:
_____________________________________________
_____________________________________________
_____________________________________________

Include: What you've tried, what you need (pair/brainstorm/perspective), specific question

### Exercise 2: Facilitating Collaboration
You're leading a debugging session with 3 people. Write how you'd start:
_____________________________________________
_____________________________________________
_____________________________________________

### Exercise 3: Vocabulary in Context
Fill in the blanks:
1. Let's __________ possible causes for this issue.
2. Can we __________ on debugging this together?
3. I need a fresh __________ on this problem.
4. Let me __________ __________ what I've discovered.
5. Can you __________ __________ my logic before I deploy?

**Answers:** 1. brainstorm, 2. pair, 3. perspective, 4. walk through, 5. sanity check

---

## Effective Collaboration Phrases

### Asking for Help
- "I could use a fresh perspective on..."
- "Could we pair on this? I've been stuck for..."
- "Would you mind doing a sanity check on..."
- "Can we brainstorm solutions together?"

### Offering Help
- "I'm happy to pair with you on this."
- "Let me take a look from a different perspective."
- "Would it help if I walked through it with you?"
- "I can do a quick sanity check for you."

### During Collaboration
- "What if we tried..."
- "Have you considered..."
- "From my perspective..."
- "Let's walk through this together..."
- "Can you explain why you think..."

### After Solving Together
- "Thanks for the fresh perspective!"
- "Pairing really helped us solve this faster."
- "Your insight was key to finding the root cause."
- "The brainstorming session was really productive."

---

## Best Practices for Collaborative Debugging

### When Asking for Help
1. **Document what you've tried:** Come prepared with notes
2. **Respect others' time:** Ask if they have time first
3. **Be specific:** Explain what you need help with
4. **Stay open-minded:** Consider suggestions even if they seem unlikely
5. **Share credit:** Acknowledge others' contributions

### When Providing Help
1. **Ask questions first:** Understand what they've tried
2. **Guide, don't solve:** Help them learn, don't just fix it
3. **Stay patient:** Remember when you were learning
4. **Explain your reasoning:** Help them understand your thought process
5. **Celebrate together:** Acknowledge the collaborative success

### For Everyone
1. **Communicate clearly:** Share your thinking out loud
2. **Stay focused:** Limit debugging sessions to avoid fatigue
3. **Take breaks:** If stuck, step away and return fresh
4. **Document findings:** Write down what you discovered
5. **Learn from each other:** Every debugging session is a learning opportunity

---

## Common Mistakes to Avoid

❌ "Let's brainstorming ideas." → ✅ "Let's brainstorm ideas."
❌ "Can we pairing on this?" → ✅ "Can we pair on this?"
❌ "I need perspective from you." → ✅ "I need a perspective from you." or "I need your perspective."
❌ "Walk me through what did you try." → ✅ "Walk me through what you tried."
❌ "Can you sanity checking this?" → ✅ "Can you sanity check this?" or "Can you do a sanity check?"

---

## Virtual Collaboration Tips

### For Remote Debugging
- **Use screen sharing:** Show, don't just tell
- **Use collaborative tools:** Shared terminals, collaborative IDEs
- **Over-communicate:** More communication needed remotely
- **Use video:** Seeing faces helps collaboration
- **Record sessions:** Capture complex debugging for reference

---

## Next Steps
After mastering this document, move to: `05-post-mortem-communication.md`

---

**Study Time:** 50-55 minutes
**Level:** B1-B2 (Intermediate to Upper Intermediate)
**Focus:** Teamwork and collaborative problem-solving
