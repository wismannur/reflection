# Mentoring Through Code Review (B2 Level)

## Learning Objectives
- Use code reviews as teaching opportunities
- Explain complex concepts clearly
- Encourage growth and learning in team members
- Balance education with project timelines

## New Vocabulary (5 words)

### 1. **nuance** (noun)
**Pronunciation:** /ˈnjuːɑːns/
**Meaning:** A subtle difference or distinction
**Usage:** "There's an important nuance in how we handle async operations"

### 2. **principle** (noun)
**Pronunciation:** /ˈprɪnsəpəl/
**Meaning:** A fundamental truth or rule that guides behavior
**Usage:** "This violates the single responsibility principle"

### 3. **context** (noun)
**Pronunciation:** /ˈkɒntekst/
**Meaning:** The circumstances or setting that help explain something
**Usage:** "In the context of our architecture, this pattern makes sense"

### 4. **intuition** (noun)
**Pronunciation:** /ˌɪntjuˈɪʃən/
**Meaning:** Understanding something instinctively without analysis
**Usage:** "With experience, you'll develop intuition for these patterns"

### 5. **elaborate** (verb)
**Pronunciation:** /ɪˈlæbəreɪt/
**Meaning:** To explain something in more detail
**Usage:** "Can you elaborate on why you chose this approach?"

---

## Example Sentences

### Teaching Through Nuance

1. There's an important nuance in how we handle errors here.
2. Let me explain the nuance of this design pattern.
3. The nuance is subtle but important for scalability.
4. Understanding this nuance will help you with future tasks.
5. There's a nuance between these two approaches worth discussing.
6. The documentation misses this important nuance.
7. This nuance often trips up junior developers.
8. Let me clarify the nuance you might have missed.
9. The nuance here is about when to use each pattern.
10. This is a nuanced decision that depends on context.

### Discussing Principles

11. This follows the dependency inversion principle.
12. We should apply the DRY principle here.
13. The SOLID principles guide our architecture decisions.
14. In principle, this is correct, but in practice, we need to consider constraints.
15. This principle helps us maintain code quality.
16. Let me explain the principle behind this pattern.
17. The principle of least privilege applies here for security.
18. This adheres to the principle of separation of concerns.
19. The open-closed principle suggests we design for extension.
20. Understanding these principles will improve your code quality.

### Providing Context

21. In the context of our codebase, this pattern is consistent.
22. Let me provide context for why we do it this way.
23. The context here is that we're optimizing for read performance.
24. Without proper context, this might seem unnecessary.
25. Context matters when choosing between these approaches.
26. In the context of our team's expertise, this is appropriate.
27. Let me give you historical context for this decision.
28. The business context influences our technical choices.
29. In this specific context, the extra complexity is justified.
30. Understanding the context will help you make better decisions.

### Developing Intuition

31. With experience, you'll develop intuition for these patterns.
32. My intuition says this might cause issues at scale.
33. Good code review intuition comes from seeing many codebases.
34. Trust your intuition that this feels complicated—it probably is.
35. Your intuition about this being a code smell is correct.
36. Developing security intuition takes time and exposure.
37. My intuition told me to look more closely at the error handling.
38. You're building the right intuition for architecture decisions.
39. Intuition helps us spot potential issues quickly.
40. As you gain intuition, code reviews become more insightful.

### Encouraging Elaboration

41. Can you elaborate on why you chose this approach?
42. I'd like you to elaborate on the trade-offs you considered.
43. Let me elaborate on my concerns about scalability.
44. Could you elaborate on how this handles edge cases?
45. I'll elaborate on this in the pull request comments.
46. Let me elaborate with a specific example.
47. Can you elaborate on the performance implications?
48. I'd appreciate if you could elaborate on your thinking here.
49. Let me elaborate on the security considerations.
50. Feel free to elaborate if my explanation wasn't clear.

---

## Mentoring Frameworks

### The "Teach, Don't Tell" Framework
Instead of: "Change this to use dependency injection."
Try: "Have you heard of dependency injection? It's a pattern that makes testing easier. Here's how it would work in this context... [explain]. Would you like to try implementing it, or would you like me to pair with you on it?"

### The "Context → Principle → Practice" Framework
1. **Context:** "In our microservices architecture..."
2. **Principle:** "...we follow the principle of service independence..."
3. **Practice:** "...which means in this case, we should avoid direct database access."

### The "Question → Guide → Confirm" Framework
1. **Question:** "What happens if this API call fails?"
2. **Guide:** "Consider adding retry logic with exponential backoff. Here's why..."
3. **Confirm:** "Does that make sense? Do you need help implementing it?"

---

## Example: Teaching Through Code Review

**Junior Developer's Code:**
```python
def get_user(id):
    user = db.query("SELECT * FROM users WHERE id = " + id)
    return user
```

**❌ Non-Mentoring Review:**
"This has SQL injection vulnerability. Use parameterized queries."

**✅ Mentoring Review:**
"I appreciate you implementing this functionality. I want to share an important security principle with you: never concatenate user input directly into SQL queries.

**The Context:** This creates a SQL injection vulnerability, one of the most common security issues in web applications.

**The Nuance:** Even if `id` comes from a trusted source now, code evolves, and future changes might introduce risk.

**The Principle:** Always use parameterized queries or an ORM to interact with databases safely.

**The Practice:** Here's how to fix this:

```python
def get_user(id):
    user = db.query("SELECT * FROM users WHERE id = ?", [id])
    return user
```

The database library handles escaping, preventing injection attacks.

**Resources:** I recommend reading about SQL injection on OWASP. Would you like me to share some resources or pair with you on implementing this pattern throughout the codebase?"

---

## Practice Dialogues

### Dialogue 1: Teaching Through Questions
**You:** I have a question about your implementation. What happens if `fetchData()` throws an exception?
**Junior Dev:** Oh, I didn't think about that.
**You:** That's okay—error handling is something we all learn through experience. Let me share some context. In production systems, external APIs can fail for many reasons: network issues, rate limiting, service outages. Our code needs to be robust enough to handle these failures gracefully. Have you worked with try-catch blocks before?
**Junior Dev:** A little bit, but I'm not confident with them.
**You:** No problem. The principle here is "defensive programming"—we anticipate failures and handle them. Let me elaborate with an example. [Shares example code]. This pattern ensures that even if the API fails, our application doesn't crash. It's a nuance worth understanding: we're not just catching errors, we're providing fallback behavior. Would you like to implement this, or should we pair on it together?
**Junior Dev:** Can we pair? I want to make sure I understand it.
**You:** Absolutely. That's the best way to learn. Let's schedule 30 minutes today.

### Dialogue 2: Explaining Architecture Principles
**Mid-Level Dev:** Why do we use dependency injection everywhere? It feels like overkill.
**You:** Great question. Let me provide context for this architectural principle. The nuance here is that dependency injection solves several problems simultaneously.

**First**, it makes testing easier—you can inject mock dependencies in tests.
**Second**, it follows the dependency inversion principle: your code depends on abstractions, not concrete implementations.
**Third**, it improves flexibility—we can change implementations without modifying the code that uses them.

In the context of our system, we have multiple environments (dev, staging, prod) with different configurations. Dependency injection lets us swap these without code changes.

With experience and time, you'll develop intuition for when DI is helpful versus overkill. For this codebase, given our testing requirements and multiple environments, the benefits outweigh the initial complexity.

Does that help clarify the rationale? Can you see scenarios where DI has saved us time?
**Mid-Level Dev:** Yes, that makes sense now. When we added the second payment provider, we didn't have to change any business logic.
**You:** Exactly! You're getting the intuition for it.

### Dialogue 3: Balancing Education and Timelines
**Junior Dev:** I implemented the feature, but I'm not sure if it's good enough.
**You:** Let me review it... Okay, this is a solid first implementation. The core logic is correct. I have some suggestions for improvement, and I want to be transparent about which are critical for this PR versus which are learning opportunities for the future.

**Critical for this PR (security/correctness):**
- Add input validation to prevent invalid data
- Handle the error case when the service is unavailable

**Learning opportunities for future PRs (code quality):**
- Consider extracting this logic into a separate service class (following the single responsibility principle)
- The naming could be more descriptive—`process()` is vague

Let me elaborate on the critical items because they're important principles to internalize. [Explains]. The other suggestions are about code quality and maintainability—important, but not blockers. We can address them in a future refactoring if you'd like.

How do you feel about this feedback? Do you need help with any of these changes?
**Junior Dev:** The critical ones make sense, and I can fix them. Can we pair on the refactoring in a future PR? I want to learn the service pattern.
**You:** Perfect approach. Fix the critical items now, and we'll do a learning session on the service pattern next sprint.

---

## Mentoring Vocabulary

### Encouraging Growth
- "You're on the right track here..."
- "I can see you're thinking about..."
- "This shows good understanding of..."
- "You're developing a good intuition for..."
- "I appreciate that you considered..."
- "This is a common challenge that everyone faces..."

### Explaining Without Condescension
- "Let me share what I've learned about..."
- "Here's a principle that might help..."
- "I used to struggle with this too..."
- "This nuance took me a while to grasp..."
- "Many experienced developers miss this subtlety..."

### Offering Resources
- "I found this article helpful when I was learning..."
- "Would you like me to recommend some resources on...?"
- "The book [X] has a great explanation of..."
- "I can share some examples from past projects..."
- "Let me point you to our internal documentation on..."

### Inviting Questions
- "Does this make sense, or should I elaborate?"
- "Do you have questions about any of this?"
- "What part would you like me to explain more?"
- "Feel free to ask if anything is unclear..."
- "I'm happy to dive deeper into any of these points..."

---

## Practice Exercises

### Exercise 1: Transform "Tell" to "Teach"
Rewrite this comment to be more educational:

❌ "Don't use var. Use const or let."

✅ _____________________________________________
_____________________________________________
_____________________________________________

**Sample answer:**
"I noticed you used `var` here. Let me explain an important nuance in JavaScript. The keyword `var` has function scope, while `const` and `let` have block scope. In modern JavaScript, we prefer `const` and `let` because they're more predictable and less error-prone. The principle is to use `const` by default (for values that don't change) and `let` when you need to reassign. Would you like me to elaborate on the differences with examples?"

### Exercise 2: Provide Context
A junior dev writes deeply nested if statements (5 levels deep). Write a mentoring comment that:
- Acknowledges their work
- Explains the principle
- Provides context
- Offers guidance

_____________________________________________
_____________________________________________
_____________________________________________

### Exercise 3: Develop Your Mentoring Voice
Write a code review comment for this scenario using new vocabulary (nuance, principle, context, intuition, elaborate):

Scenario: Junior dev copies the same validation logic in 3 different places.

_____________________________________________
_____________________________________________
_____________________________________________

---

## Advanced Mentoring Techniques

### The "Progressive Disclosure" Technique
Don't overwhelm with information. Teach in layers:
1. **First layer:** The immediate fix
2. **Second layer:** The principle behind it
3. **Third layer:** Advanced considerations

Example:
- "First, let's add error handling here [shows how]"
- "The principle is defensive programming—anticipating failures"
- "As you advance, you'll learn about the Circuit Breaker pattern for resilient systems"

### The "Pattern Recognition" Technique
Help them see patterns across code:
- "Notice how this is similar to what we did in the payment module?"
- "This is the same pattern we use throughout the authentication flow"
- "You'll see this principle applied in our API clients too"

### The "Confidence Building" Technique
- Point out what they did well
- Show progress: "Last PR you missed this; this time you caught it!"
- Normalize learning: "I still reference documentation for this regularly"
- Celebrate growth: "You're applying the principles we discussed last week!"

---

## Knowing When to Stop

### Signs You're Over-Mentoring
- The PR has 50+ comments on stylistic preferences
- You're blocking minor improvements that aren't critical
- The developer is overwhelmed or defensive
- You're teaching patterns they won't use for months

### Finding Balance
- **Critical now:** Security, correctness, performance issues
- **Important soon:** Maintainability, testing, documentation
- **Nice to have:** Advanced patterns, optimizations, style preferences

Use: "Let's focus on [critical] for this PR. We can explore [nice to have] in the future."

---

## Common Mistakes to Avoid

❌ "The nuances here..." → ✅ "The nuance here..." (singular) or "The nuances are..." (plural)
❌ "This is against the principal." → ✅ "This is against the principle."
❌ "In context of..." → ✅ "In the context of..."
❌ "You need better intuitions." → ✅ "You need better intuition." (uncountable)
❌ "Can you elaborate me?" → ✅ "Can you elaborate?" or "Can you elaborate for me?"

---

## Remember

The best code reviews:
1. **Teach, don't just correct**
2. **Build confidence, don't diminish it**
3. **Explain the "why," not just the "what"**
4. **Share your learning journey**
5. **Adapt to the receiver's level**
6. **Balance education with project needs**
7. **Make it safe to ask questions**
8. **Celebrate progress and growth**

---

## Next Steps
Congratulations on completing the Code Review module!
Next recommended module: `03-debugging-troubleshooting/`

---

**Study Time:** 55-60 minutes
**Level:** B2 (Upper Intermediate)
**Focus:** Mentoring, teaching, and developing others
