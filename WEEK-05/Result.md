# Week 05 – Web Application Security

**Days:** 21–25

[Back to main index](../README.md)

---

## 1. Weekly Goals and Progress

### Goal for the week

Understand HTTP security risks and application-level defenses relevant to a WAF.

### Progress

| Goal | Status | Where |
|---|---|---|
| Explain web architecture and HTTP messages | Documented; practical unverified | [Day 21](Day-21.md) |
| Understand OWASP Top 10 and request inspection | Documented; practical unverified | [Day 22](Day-22.md) |
| Explain SQL injection and parameterization | Documented; practical unverified | [Day 23](Day-23.md) |
| Explain XSS and directory traversal defenses | Documented; practical unverified | [Day 24](Day-24.md) |
| Explain WAF and reverse proxy responsibilities | Documented; practical unverified | [Day 25](Day-25.md) |

### Summary of the week

The diary moves from HTTP fundamentals to common web application risks and their primary defenses. Parameterized queries, context-aware output handling and path restrictions address underlying weaknesses. WAF classification is an additional defensive layer and may produce false positives or false negatives.

### Milestone

**Target:** A clear explanation of web security controls and a documented WAF classification simulation.

**Status:** Learning material is documented; achievement requires actual practical evidence.

---

## 2. Tools and Technologies

| Tool | Purpose in the exercises |
|---|---|
| curl / Python HTTP server | Inspect local HTTP traffic |
| Burp Suite | Inspect and replay authorized requests |
| SQLite / Python | Demonstrate parameterized queries |
| Python html / pathlib | Demonstrate encoding and path handling |
| Python | Simulate request classification |

## 3. Practical Activities and Results

| Day | Activity | Evidence to record | Observed result |
|---|---|---|---|
| 21 | Inspect requests and responses from a local HTTP server | Actual status codes and headers | Not verified |
| 22 | Inspect local requests using Burp Suite or curl | HTTP history or alternative output | Not verified |
| 23 | Run a synthetic SQLite parameterized-query example | Script output and handling of special characters | Not verified |
| 24 | Demonstrate HTML escaping and path validation | Encoded output and allowed/denied paths | Not verified |
| 25 | Classify synthetic requests and sketch architecture | Classification output and architecture diagram | Not verified |

## 4. Learning Outcomes

By completing the exercises and reviewing the material, the learner should be able to:

- Explain web architecture and HTTP messages.
- Understand OWASP Top 10 and request inspection.
- Explain SQL injection and parameterization.
- Explain XSS and directory traversal defenses.
- Explain WAF and reverse proxy responsibilities.

## 5. Weekly Conclusion

The weekly diary provides the study material and exercise instructions. Practical completion, errors, screenshots and measured outcomes must be recorded from actual execution. No attendance dates or successful test results are asserted here.

[Back to main index](../README.md)
