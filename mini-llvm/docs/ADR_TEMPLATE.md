# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Commit**: [commit hash when implemented]
**Phase**: [Phase X.Y]
**LLVM Reference**: [file:line]
**Related PEPs/RFCs**: [if applicable]

---

## Context

**What problem are we solving?**
- [Describe the technical challenge]
- [Explain constraints and requirements]
- [Provide background information]

**Why does this matter?**
- [Impact on the project]
- [Importance for learning]

**Current state:**
- [What exists now]
- [What's missing]

---

## Decision

**What approach did we choose?**

[Clear, concise statement of the decision]

**Code Example:**
```cpp
// Show the actual implementation approach
[code snippet demonstrating the decision]
```

**Integration:**
- [How this fits into existing system]
- [What components are affected]

---

## Rationale

### Why This Approach?

1. **Reason 1**: [Explanation]
   - [Supporting evidence]
   - [Example]

2. **Reason 2**: [Explanation]
   - [Supporting evidence]
   - [Example]

3. **Reason 3**: [Explanation]
   - [Supporting evidence]
   - [Example]

### Alternatives Considered

#### Alternative A: [Name]
**Description**: [What it is]
**Pros**:
- ✅ [Advantage 1]
- ✅ [Advantage 2]

**Cons**:
- ❌ [Disadvantage 1]
- ❌ [Disadvantage 2]

**Why Rejected**: [Final reasoning]

#### Alternative B: [Name]
**Description**: [What it is]
**Pros**:
- ✅ [Advantage 1]

**Cons**:
- ❌ [Disadvantage 1]

**Why Rejected**: [Final reasoning]

---

## CPython/LLVM Comparison

### What LLVM Does

**Implementation**:
```cpp
// LLVM's approach (simplified)
[code from LLVM codebase]
```

**File Reference**: `/home/user/llvm-project/[path]:[lines]`

**Key Characteristics**:
- [Feature 1]
- [Feature 2]
- [Feature 3]

**Why LLVM Does It This Way**:
- [Reason 1: Production requirements]
- [Reason 2: Performance optimization]
- [Reason 3: Backward compatibility]

### What We're Doing Differently

**Our Implementation**:
```cpp
// Our mini-LLVM approach
[our code]
```

**Simplifications**:
1. **We skip**: [Feature X]
   - **Reason**: [Learning focus / Complexity reduction]
   - **Trade-off**: [What we lose]

2. **We simplify**: [Feature Y]
   - **LLVM**: [Complex approach]
   - **Us**: [Simple approach]
   - **Justification**: [Why it's okay for learning]

**What We Preserve**:
- ✅ [Core concept 1]
- ✅ [Core concept 2]
- ✅ [Core concept 3]

---

## Historical Evolution

### Original Design (LLVM X.X, Year YYYY)
**Context**: [Historical situation]
**Implementation**: [How it was first done]
**Motivation**: [Why it was designed this way]

### Major Changes
- **LLVM X.X (YYYY)**: [Change description]
  - **Motivation**: [Why changed]
  - **Impact**: [Effect on codebase]

- **LLVM X.X (YYYY)**: [Another change]
  - **Motivation**: [Why changed]
  - **Impact**: [Effect on codebase]

### Modern Approach (LLVM 18+)
**Current State**: [How it works now]
**Evolution Summary**: [Path from original to modern]

**Timeline**:
```
2003: [Original design]
  ↓
2008: [First major revision]
  ↓
2015: [Second major revision]
  ↓
2024: [Current state]
```

---

## Trade-offs

### Benefits
✅ **Benefit 1**: [Description]
   - [Impact]
   - [Example]

✅ **Benefit 2**: [Description]
   - [Impact]
   - [Example]

✅ **Benefit 3**: [Description]
   - [Impact]
   - [Example]

### Limitations
❌ **Limitation 1**: [Description]
   - [Impact]
   - [Mitigation strategy]

❌ **Limitation 2**: [Description]
   - [Impact]
   - [Acceptable because...]

❌ **Limitation 3**: [Description]
   - [Future work to address this]

### Performance Implications
- **Time Complexity**: [O(n), O(n log n), etc.]
- **Space Complexity**: [O(n), O(1), etc.]
- **Comparison to LLVM**: [How our approach compares]

---

## Learning Outcomes

**After implementing this decision, you should understand:**

1. **Concept 1**: [Core idea]
   - [Specific learning goal]
   - [Transferable knowledge]

2. **Concept 2**: [Core idea]
   - [Specific learning goal]
   - [Application to real-world compilers]

3. **Concept 3**: [Core idea]
   - [Specific learning goal]
   - [Related topics to explore]

**Practical Skills Gained:**
- [Skill 1]
- [Skill 2]
- [Skill 3]

**Transferable Knowledge:**
- [How this applies to other compilers]
- [General programming patterns learned]
- [Computer science fundamentals reinforced]

---

## References

### LLVM Source Code
- **Primary**: `/home/user/llvm-project/[path]` (lines X-Y)
- **Related**: `/home/user/llvm-project/[path]` (lines X-Y)
- **Tests**: `/home/user/llvm-project/[test-path]`

### Documentation
- **LLVM Docs**: [Link to official docs]
- **Language Reference**: [Link to relevant section]
- **Tutorial**: [Link if applicable]

### Research Papers
- **Primary Paper**: [Title, Authors, Year]
  - [Link or citation]
  - [Key contribution]

- **Related Paper**: [Title, Authors, Year]
  - [Link or citation]
  - [Relevance]

### Historical Context
- **Git Commit**: [LLVM commit hash introducing this feature]
- **Mailing List Discussion**: [Link if available]
- **Design Document**: [Link to original design doc]

---

## Exercises

### Exercise 1: Comprehension
**Task**: [Question testing understanding]
**Difficulty**: ⭐☆☆☆☆
**Estimated Time**: 10 minutes
**Learning Goal**: [What this reinforces]

**Hints**:
- [Hint 1]
- [Hint 2]

### Exercise 2: Extension
**Task**: [Extend the implementation with a related feature]
**Difficulty**: ⭐⭐⭐☆☆
**Estimated Time**: 30 minutes
**Learning Goal**: [Deeper understanding]

**Approach**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**LLVM Reference**: [Where to look for inspiration]

### Exercise 3: Comparison
**Task**: [Compare our implementation to a real compiler]
**Difficulty**: ⭐⭐⭐⭐☆
**Estimated Time**: 1 hour
**Learning Goal**: [Appreciation of production complexity]

**Steps**:
1. Read LLVM implementation at [path]
2. Identify differences from our approach
3. Explain why LLVM's approach is more complex
4. Write a summary (1-2 paragraphs)

### Exercise 4: Debugging Challenge
**Task**: [Find and fix a bug we've introduced]
**Difficulty**: ⭐⭐⭐⭐⭐
**Estimated Time**: 1-2 hours
**Learning Goal**: [Deep debugging skills]

**Bug Description**:
- [What breaks]
- [Symptoms]

**Hints** (reveal progressively):
- <details><summary>Hint 1</summary>[First hint]</details>
- <details><summary>Hint 2</summary>[Second hint]</details>
- <details><summary>Solution</summary>[Complete solution]</details>

---

## Future Work

**Potential Enhancements** (for Phase 2+):
1. [Enhancement 1]
   - [Description]
   - [Estimated complexity]
   - [Dependencies]

2. [Enhancement 2]
   - [Description]
   - [Benefits]
   - [Trade-offs]

**Related ADRs**:
- [ADR-XXX]: [Related decision]
- [ADR-YYY]: [Another related decision]

---

## Changelog

| Date | Change | Reason |
|------|--------|--------|
| YYYY-MM-DD | Created | Initial decision |
| YYYY-MM-DD | Updated | [Reason for update] |
| YYYY-MM-DD | Deprecated | [Reason for deprecation] |

---

## Appendix: Detailed Examples

### Example 1: [Scenario Name]
**Input**:
```
[Example input code]
```

**Our Output**:
```
[What our implementation produces]
```

**LLVM Output**:
```
[What LLVM produces]
```

**Analysis**:
- [Comparison point 1]
- [Comparison point 2]

### Example 2: [Edge Case]
**Description**: [Edge case scenario]
**Our Handling**: [How we handle it]
**LLVM Handling**: [How LLVM handles it]
**Rationale**: [Why different is okay]

---

**ADR Status**: [Current status]
**Last Reviewed**: [Date]
**Next Review**: [Date or milestone]
