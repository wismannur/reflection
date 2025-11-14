# Post-Mortem Communication (B2 Level)

## Learning Objectives
- Write comprehensive incident reports
- Present findings to stakeholders
- Discuss lessons learned professionally
- Propose preventive measures

## New Vocabulary (5 words)

### 1. **post-mortem** (noun)
**Pronunciation:** /pəʊst ˈmɔːtəm/
**Meaning:** An analysis done after an incident to learn from it
**Usage:** "We're conducting a post-mortem on yesterday's outage"

### 2. **timeline** (noun)
**Pronunciation:** /ˈtaɪmlaɪn/
**Meaning:** A chronological sequence of events
**Usage:** "I've documented the timeline of the incident"

### 3. **mitigation** (noun)
**Pronunciation:** /ˌmɪtɪˈɡeɪʃən/
**Meaning:** Actions taken to reduce severity or prevent recurrence
**Usage:** "We implemented several mitigation strategies"

### 4. **blameless** (adjective)
**Pronunciation:** /ˈbleɪmləs/
**Meaning:** Without assigning fault to individuals
**Usage:** "We conduct blameless post-mortems to encourage learning"

### 5. **actionable** (adjective)
**Pronunciation:** /ˈækʃənəbəl/
**Meaning:** Can be acted upon; specific enough to implement
**Usage:** "We need actionable recommendations, not vague suggestions"

---

## Example Sentences

### Discussing Post-Mortems
1. We're conducting a post-mortem this afternoon.
2. The post-mortem revealed several improvement areas.
3. I'm preparing the post-mortem document.
4. Post-mortems help us learn from incidents.
5. We hold post-mortems for all major outages.
6. The post-mortem culture promotes transparency.
7. I participated in the post-mortem meeting.
8. The post-mortem identified three action items.
9. We schedule post-mortems within 48 hours of incidents.
10. The post-mortem findings were shared company-wide.

### Creating Timelines
11. I've created a detailed timeline of events.
12. The timeline shows the incident lasted 47 minutes.
13. Let me walk you through the timeline.
14. The timeline helps us understand the sequence.
15. I'm documenting the timeline in the report.
16. The timeline reveals when we detected the issue.
17. Here's the timeline from initial report to resolution.
18. The timeline indicates we could have responded faster.
19. I've verified the timeline with multiple sources.
20. The timeline is crucial for root cause analysis.

### Implementing Mitigation
21. We've implemented several mitigation strategies.
22. The immediate mitigation was to restart the service.
23. Long-term mitigation requires architectural changes.
24. The mitigation prevented further data loss.
25. We need robust mitigation for future incidents.
26. The mitigation plan is in the document.
27. Short-term mitigation is deployed; long-term is planned.
28. The mitigation reduced the impact significantly.
29. We're prioritizing mitigation efforts by risk.
30. Effective mitigation requires cross-team coordination.

### Blameless Culture
31. We maintain a blameless post-mortem culture.
32. This is a blameless analysis focused on systems.
33. Blameless doesn't mean accountability-free.
34. The blameless approach encourages honesty.
35. We're conducting this as a blameless review.
36. Blameless culture promotes learning over punishment.
37. The blameless environment helps identify true causes.
38. We focus on improving systems, not blaming people.
39. Blameless post-mortems build psychological safety.
40. The blameless approach revealed systemic issues.

### Creating Actionable Items
41. We need actionable items from this analysis.
42. These recommendations are specific and actionable.
43. Let's convert findings into actionable tasks.
44. Each action item has an owner and deadline.
45. The actionable outcomes are documented here.
46. Vague suggestions aren't actionable.
47. We've created 5 actionable improvements.
48. Make sure action items are measurable.
49. The team committed to these actionable steps.
50. Track actionable items to completion.

---

## Post-Mortem Document Template

### Incident Summary
- **Date/Time:** [When it occurred]
- **Duration:** [How long it lasted]
- **Impact:** [Who/what was affected]
- **Severity:** [Critical/Major/Minor]

### Timeline
- **[Time]:** First user report received
- **[Time]:** Engineering team alerted
- **[Time]:** Root cause identified
- **[Time]:** Fix deployed
- **[Time]:** Incident resolved
- **[Time]:** Verification completed

### Root Cause Analysis
- **Symptoms:** [What we observed]
- **Underlying Cause:** [Why it happened]
- **Contributing Factors:** [What made it worse]

### Impact Assessment
- **Users Affected:** [Number/percentage]
- **Data Impact:** [Any data loss/corruption]
- **Business Impact:** [Revenue, SLA, reputation]
- **Duration:** [How long users were affected]

### What Went Well
- [Positive aspects worth noting]
- [Effective responses]
- [Things that prevented worse outcome]

### What Went Wrong
- [Areas for improvement]
- [Gaps in process/monitoring]
- [Delays in response]

### Action Items
| Priority | Action | Owner | Deadline | Status |
|----------|--------|-------|----------|--------|
| High | [Specific task] | [Name] | [Date] | [Todo/Done] |

### Lessons Learned
- [Key takeaway 1]
- [Key takeaway 2]
- [Key takeaway 3]

---

## Practice Dialogues

### Dialogue 1: Presenting Post-Mortem to Leadership
**VP Eng:** Tell us about yesterday's outage.
**You:** I've prepared a comprehensive post-mortem. The incident lasted 45 minutes and affected approximately 30% of our users. Let me walk you through the timeline. At 2:15 PM, we received the first user reports. By 2:20, our monitoring alerts triggered. We identified the root cause at 2:35—a database connection pool exhaustion. We deployed mitigation at 2:50 and verified full recovery at 3:00 PM.

**VP Eng:** What caused it?
**You:** The underlying cause was a recent code change that didn't properly release database connections in error scenarios. Contributing factors included insufficient connection pool monitoring and lack of automatic circuit breakers.

**VP Eng:** What are we doing about it?
**You:** We have five actionable items. Immediately, we've added monitoring for connection pool usage. Within one week, we're implementing automatic circuit breakers. Within two weeks, we're conducting a code audit for similar issues. We're also improving our deployment validation process. All action items have owners and deadlines tracked in the post-mortem doc.

**VP Eng:** Good thorough analysis. Make sure we learn from this.

### Dialogue 2: Blameless Post-Mortem Facilitation
**You:** Thanks everyone for joining this post-mortem. I want to emphasize that this is a blameless analysis. We're here to understand what happened and improve our systems, not to assign fault. Our goal is psychological safety and organizational learning.

**Developer:** I feel responsible. I wrote the code that caused it.
**You:** I appreciate your honesty, and it takes courage to speak up. But this isn't about individual blame. The question isn't "who made a mistake?" but rather "what systemic factors allowed this to reach production?" Our code review process, testing procedures, and monitoring all played a role. Let's focus on strengthening those systems.

**Developer:** That's fair. I see your point.
**You:** Exactly. In fact, your transparency helps us learn. Now, let's walk through the timeline and identify actionable improvements.

### Dialogue 3: Action Item Accountability
**Manager:** The post-mortem identified great improvements. How do we ensure they happen?
**You:** Each action item is specifically actionable with clear ownership. For example, instead of "improve monitoring," we have "implement connection pool metrics with alerting on 80% utilization - Owner: Alex, Deadline: Next Friday."

**Manager:** What about the long-term improvements?
**You:** We've prioritized them by impact and effort. High-priority items are scheduled this sprint. Medium-priority items are in the backlog for next month. We're tracking all items in our project management tool and will review progress in our weekly tech lead meeting. The post-mortem doc includes mitigation plans for both immediate and long-term issues.

**Manager:** Excellent. This is exactly the kind of accountability we need.

---

## Practice Exercises

### Exercise 1: Write an Incident Summary
Write a 3-4 sentence incident summary for:
"The login service was unavailable for 2 hours on Wednesday morning, affecting 1,000 users, because the SSL certificate expired."

_____________________________________________
_____________________________________________
_____________________________________________

### Exercise 2: Convert to Actionable Items
Make these vague into actionable:
- ❌ "We should improve our monitoring"
  ✅ _______________________________________________

- ❌ "We need better testing"
  ✅ _______________________________________________

- ❌ "We should be more careful with deployments"
  ✅ _______________________________________________

**Sample answers:**
1. "Implement automated SSL certificate expiration monitoring with alerts 30 days before expiry - Owner: DevOps team, Deadline: 2 weeks"
2. "Add integration tests covering authentication error scenarios with 80% coverage requirement - Owner: QA lead, Deadline: 1 month"
3. "Implement 4-stage deployment pipeline (dev→qa→staging→prod) with manual approval gates - Owner: Engineering Manager, Deadline: 6 weeks"

### Exercise 3: Vocabulary in Context
Fill in the blanks:
1. We're conducting a __________ to learn from the incident.
2. The __________ shows exactly when each event occurred.
3. We've implemented __________ strategies to prevent recurrence.
4. We maintain a __________ culture to encourage learning.
5. All recommendations must be specific and __________.

**Answers:** 1. post-mortem, 2. timeline, 3. mitigation, 4. blameless, 5. actionable

---

## Advanced Post-Mortem Skills

### Facilitating Difficult Discussions
- **When tension arises:** "Let's refocus on systems, not individuals"
- **When people are defensive:** "We've all been in situations like this"
- **When finger-pointing happens:** "Remember, this is blameless—let's look at process gaps"
- **When solutions are vague:** "How can we make this more actionable?"

### Extracting Lessons
Instead of: "We should be more careful"
Ask: "What specific process or tool would have caught this?"

Instead of: "Communication was poor"
Ask: "What specific communication channel or process was missing?"

Instead of: "This shouldn't happen again"
Ask: "What specific changes will prevent recurrence?"

---

## Communication Best Practices

### Written Post-Mortems
- **Be factual:** Stick to data and evidence
- **Be specific:** Use exact times, numbers, metrics
- **Be clear:** Use simple language, avoid jargon
- **Be forward-looking:** Focus on improvements, not dwelling on failure
- **Be blameless:** Use passive voice or system-focused language

### Presenting Post-Mortems
- **Start with summary:** Give the big picture first
- **Use visuals:** Timeline diagrams, impact charts
- **Stay objective:** Present facts, not judgments
- **Invite questions:** Make it interactive
- **End with actions:** Conclude with clear next steps

---

## Common Mistakes to Avoid

❌ "The post-mortem of..." → ✅ "The post-mortem on..." or "The post-mortem for..."
❌ "The timelines are..." → ✅ "The timeline is..." (typically singular per incident)
❌ "We need mitigate this." → ✅ "We need to mitigate this."
❌ "This is blameless analysis." → ✅ "This is a blameless analysis."
❌ "These are actionable items." → ✅ "These are actionable." or "These items are actionable."

---

## Measuring Post-Mortem Effectiveness

### Good post-mortems result in:
1. **Documented learnings:** Clear lessons captured
2. **Completed action items:** Follow-through on improvements
3. **Reduced recurrence:** Fewer similar incidents
4. **Cultural improvement:** Team feels safe discussing failures
5. **Process enhancement:** Better systems and procedures

---

## Remember

Effective post-mortems:
1. **Focus on learning, not blaming**
2. **Document thoroughly but concisely**
3. **Create specific, actionable items**
4. **Follow through on commitments**
5. **Share learnings widely**
6. **Celebrate transparency**
7. **Build resilient systems**

---

## Next Steps
Congratulations on completing the Debugging & Troubleshooting module!
Next recommended module: `04-technical-discussions/`

---

**Study Time:** 55-60 minutes
**Level:** B2 (Upper Intermediate)
**Focus:** Incident analysis and organizational learning
