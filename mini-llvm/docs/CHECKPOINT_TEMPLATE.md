# Phase X Checkpoint: [Phase Name]

**Phase**: Phase X
**Duration**: [X weeks]
**Lines of Code**: ~X,XXX lines
**Commits**: X.1 through X.Y
**Completion Date**: [YYYY-MM-DD]

---

## Overview

**What You Built:**
- [Component 1]
- [Component 2]
- [Component 3]

**Key Files Created:**
- `src/[path]/[file].h` (~XXX lines)
- `src/[path]/[file].cpp` (~XXX lines)
- `tests/[path]/test_[component].cpp` (~XXX lines)

**Historical Parallel:**
This phase corresponds to **LLVM X.X (YEAR)** when [historical context].

---

## Self-Assessment Quiz

### Part 1: Conceptual Understanding

#### Question 1: [Core Concept]
**Question**: [Specific question about a design decision]

**Your Answer**:
```
[Space for your answer]
```

**Expected Answer**: [Correct answer]

**Reference**: ADR-XXX, [LLVM file:line]

---

#### Question 2: [Implementation Detail]
**Question**: [Question about how something works]

**Your Answer**:
```
[Space for your answer]
```

**Expected Answer**: [Correct answer]

**Reference**: [Specific code file:line]

---

#### Question 3: [Trade-offs]
**Question**: Why did we choose [approach A] over [approach B]?

**Your Answer**:
```
[Space for your answer]
```

**Expected Answer**: [Explanation of trade-offs]

**Reference**: ADR-XXX

---

#### Question 4: [LLVM Comparison]
**Question**: How does our implementation differ from LLVM's?

**Your Answer**:
```
[Space for your answer]
```

**Expected Answer**: [Key differences and reasons]

**Reference**: [LLVM file:line]

---

#### Question 5: [Historical Context]
**Question**: When and why was [feature] added to LLVM?

**Your Answer**:
```
[Space for your answer]
```

**Expected Answer**: [Historical context]

**Reference**: HISTORICAL_TIMELINE.md

---

### Part 2: Code Comprehension

#### Question 6: Trace Execution
**Given this input:**
```
[Example input code]
```

**Trace the execution through your code:**
1. [Step 1: What happens]
2. [Step 2: What happens]
3. [Step 3: What happens]

**Expected Trace**:
<details>
<summary>Click to reveal</summary>

1. [Correct step 1]
2. [Correct step 2]
3. [Correct step 3]

</details>

---

#### Question 7: Identify the Bug
**This code has a bug:**
```cpp
[Buggy code snippet]
```

**What's wrong?**
```
[Your answer]
```

**How to fix it?**
```cpp
[Your fix]
```

**Expected Answer**:
<details>
<summary>Click to reveal</summary>

**Bug**: [Description of bug]

**Fix**:
```cpp
[Correct fix]
```

**Explanation**: [Why this fix works]

</details>

---

#### Question 8: Extend the Code
**Task**: Add support for [new feature]

**What files need to change?**
```
[Your answer]
```

**What's the high-level approach?**
```
[Your answer]
```

**Expected Answer**:
<details>
<summary>Click to reveal</summary>

**Files to modify**:
- `[file1]`: [why]
- `[file2]`: [why]

**Approach**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

</details>

---

### Part 3: Design Decisions

#### Question 9: Architecture Choice
**Why did we use [data structure/pattern]?**

**Your Answer**:
```
[Your reasoning]
```

**Expected Answer**: [Correct reasoning]

**Reference**: ADR-XXX

---

#### Question 10: Alternatives
**What alternative approaches did we consider for [feature]?**

**Your Answer**:
```
Alternative 1: [...]
Alternative 2: [...]
Why rejected: [...]
```

**Expected Answer**: [List of alternatives from ADRs]

**Reference**: ADR-XXX

---

## Hands-On Exercises

### Exercise 1: Basic Extension ⭐⭐☆☆☆

**Task**: [Simple feature addition]

**Difficulty**: Easy
**Estimated Time**: 30 minutes
**Learning Goal**: [What this teaches]

**Instructions**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Hints**:
- [Hint 1]
- [Hint 2]

**LLVM Reference**: [Where to look for inspiration]

**Verification**:
```bash
# Run these tests to verify
make test-[feature]
```

**Solution**:
<details>
<summary>Click to reveal</summary>

```cpp
[Solution code]
```

**Explanation**: [Why this works]

</details>

---

### Exercise 2: Intermediate Challenge ⭐⭐⭐☆☆

**Task**: [More complex feature]

**Difficulty**: Medium
**Estimated Time**: 1-2 hours
**Learning Goal**: [Deeper understanding]

**Background**: [Context needed]

**Requirements**:
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

**Test Cases**:
```
Input: [test case 1]
Expected Output: [...]

Input: [test case 2]
Expected Output: [...]
```

**Approach** (high-level):
1. [Step 1]
2. [Step 2]
3. [Step 3]

**LLVM Reference**: `/home/user/llvm-project/[path]`

**Solution**:
<details>
<summary>Click to reveal</summary>

**Files to modify**:
- `[file1]`
- `[file2]`

**Implementation**:
```cpp
[Solution code]
```

**Testing**:
```bash
[How to test]
```

**Explanation**: [Detailed explanation]

</details>

---

### Exercise 3: Advanced Project ⭐⭐⭐⭐☆

**Task**: [Significant feature requiring design]

**Difficulty**: Hard
**Estimated Time**: 3-5 hours
**Learning Goal**: [Comprehensive understanding]

**Problem Statement**: [Detailed description]

**Design Considerations**:
- [Consideration 1]
- [Consideration 2]
- [Consideration 3]

**Suggested Approach**:
1. [Phase 1: Design]
2. [Phase 2: Implementation]
3. [Phase 3: Testing]

**Resources**:
- LLVM implementation: `/home/user/llvm-project/[path]`
- Research paper: [citation]
- ADR: [relevant ADR]

**Deliverables**:
- [ ] Design document (ADR format)
- [ ] Implementation code
- [ ] Unit tests
- [ ] Integration test

**Evaluation Criteria**:
- Correctness (does it work?)
- Design quality (is it well-structured?)
- Test coverage (are edge cases handled?)

**Partial Solution** (hints):
<details>
<summary>Design hints</summary>

1. Consider using [data structure]
2. Think about [edge case]
3. Look at how LLVM handles [similar situation]

</details>

---

### Exercise 4: Debugging Challenge ⭐⭐⭐⭐⭐

**Task**: Find and fix 3 bugs we've introduced

**Difficulty**: Very Hard
**Estimated Time**: 2-4 hours
**Learning Goal**: Deep debugging skills, edge case handling

**Scenario**: [Description of buggy behavior]

**Symptoms**:
- [Symptom 1]
- [Symptom 2]
- [Symptom 3]

**Test Cases That Fail**:
```
[Failing test 1]
[Failing test 2]
[Failing test 3]
```

**Debugging Strategy**:
1. Use `gdb` or `lldb` to step through code
2. Add print statements to trace execution
3. Check assumptions at each step

**Progressive Hints**:

<details>
<summary>Hint 1 (for Bug 1)</summary>

Look at [specific function]. What happens when [edge case]?

</details>

<details>
<summary>Hint 2 (for Bug 1)</summary>

The issue is in [specific line]. Consider what happens if [condition].

</details>

<details>
<summary>Solution (Bug 1)</summary>

**Bug**: [Description]

**Location**: `[file]:[line]`

**Fix**:
```cpp
// Before:
[buggy code]

// After:
[fixed code]
```

**Explanation**: [Why this fixes it]

</details>

<details>
<summary>Solutions (Bugs 2 & 3)</summary>

[Similar format for other bugs]

</details>

---

## Comparative Analysis

### Mini-LLVM vs. Real LLVM

| Aspect | Our Implementation | Real LLVM | Rationale for Difference |
|--------|-------------------|-----------|-------------------------|
| Lines of Code | ~X,XXX | ~XX,XXX | We focus on core concepts |
| Feature Coverage | [X%] | 100% | Learning subset |
| Performance | [X ms] | [Y ms] | Not optimized for speed |
| [Aspect 4] | [Our way] | [LLVM way] | [Why different] |

### Detailed Comparison

#### Feature 1: [Feature Name]

**Our Approach**:
```cpp
[Our code]
```

**LLVM Approach**:
```cpp
// Simplified from /home/user/llvm-project/[path]
[LLVM code]
```

**Key Differences**:
1. [Difference 1]
2. [Difference 2]

**Why LLVM is More Complex**:
- [Reason 1]
- [Reason 2]

**What We Can Learn**:
- [Lesson 1]
- [Lesson 2]

---

#### Feature 2: [Feature Name]

[Similar analysis]

---

## Performance Benchmark

**Test Program**:
```
[Example program to benchmark]
```

**Metrics**:
| Metric | Our Result | LLVM Result | Notes |
|--------|-----------|-------------|-------|
| Compilation Time | X ms | Y ms | Expected to be slower |
| Memory Usage | X MB | Y MB | |
| Generated Code Size | X bytes | Y bytes | |
| Optimization Level | [X] | [Y] | |

**Analysis**:
- [Analysis point 1]
- [Analysis point 2]

**Bottlenecks Identified**:
1. [Bottleneck 1]: [Why it's slow]
2. [Bottleneck 2]: [Why it's slow]

**LLVM's Solutions**:
- For [Bottleneck 1]: [How LLVM optimizes]
- For [Bottleneck 2]: [How LLVM optimizes]

---

## Code Reading Exercise

**Task**: Read and understand equivalent LLVM code

**LLVM Files to Read**:
1. `/home/user/llvm-project/[file1]` (lines X-Y)
   - **Focus**: [What to look for]
   - **Time**: 30 minutes

2. `/home/user/llvm-project/[file2]` (lines X-Y)
   - **Focus**: [What to look for]
   - **Time**: 45 minutes

**Questions to Answer**:
1. How does LLVM handle [scenario]?
2. What optimizations does LLVM use that we don't?
3. What complexity does LLVM have that we avoid?

**Reflection**:
```
[Space for your notes and insights]
```

---

## Reflection Questions

### Technical Growth
1. What was the most challenging part of this phase?
   ```
   [Your answer]
   ```

2. What surprised you about how [feature] works?
   ```
   [Your answer]
   ```

3. What concept do you now understand that you didn't before?
   ```
   [Your answer]
   ```

### Design Insights
4. If you were to redesign [component], what would you do differently?
   ```
   [Your answer]
   ```

5. What trade-offs did we make that you now appreciate?
   ```
   [Your answer]
   ```

### Comparative Understanding
6. After reading LLVM's code, what impressed you most?
   ```
   [Your answer]
   ```

7. What LLVM complexity do you now understand the reason for?
   ```
   [Your answer]
   ```

---

## Learning Outcomes Verification

**Check all that apply after completing this phase:**

### Conceptual Understanding
- [ ] I can explain [core concept 1] to someone else
- [ ] I understand why we chose [approach] over alternatives
- [ ] I can trace execution through the codebase
- [ ] I understand the historical context of [feature]

### Practical Skills
- [ ] I can add a new [component type] without looking at references
- [ ] I can debug issues in the [component] code
- [ ] I can write tests for [component]
- [ ] I can read LLVM's equivalent code with understanding

### Design Appreciation
- [ ] I understand the trade-offs in our design decisions
- [ ] I can compare our approach to LLVM's
- [ ] I appreciate why LLVM is more complex
- [ ] I can articulate when simplicity is appropriate

### Ready for Next Phase?
- [ ] All tests pass
- [ ] Code is well-commented
- [ ] I've completed at least 2 exercises
- [ ] I've read the LLVM comparison code
- [ ] I understand the architecture decisions

---

## Next Steps

**Before Starting Phase [X+1]:**
1. [ ] Complete all exercises (or at least 3/4)
2. [ ] Review all ADRs for this phase
3. [ ] Read LLVM code sections mentioned
4. [ ] Update documentation for any changes
5. [ ] Commit all code with good commit messages

**Preview of Phase [X+1]:**
- [What comes next]
- [Why it builds on this phase]
- [What you'll learn]

**Estimated Time for Next Phase**: [X weeks / Y hours]

---

## Resources for Further Learning

### Papers to Read
1. [Paper 1]: [Why relevant]
2. [Paper 2]: [Why relevant]

### Blog Posts / Tutorials
1. [Resource 1]: [What it covers]
2. [Resource 2]: [What it covers]

### LLVM Documentation
1. [Doc 1]: [Section to focus on]
2. [Doc 2]: [Section to focus on]

### Optional Extensions
1. [Extension 1]: [What it adds]
2. [Extension 2]: [What it adds]

---

## Checkpoint Completion

**Date Completed**: [YYYY-MM-DD]
**Time Spent**: [XX hours]
**Exercises Completed**: [X/4]
**Self-Assessment Score**: [X/10]

**Notes for Future Reference**:
```
[Personal notes about what you learned,
 difficulties encountered, insights gained]
```

**Ready for Next Phase?** ✅ / ❌

---

**Congratulations on completing Phase X!** 🎉

You've built [X,XXX] lines of working compiler code and learned [key concepts].
Keep this momentum going into Phase [X+1]!
