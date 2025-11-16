# ADR-001: SSA-based Intermediate Representation

**Status**: Accepted
**Date**: 2025-01-16
**Commit**: [To be filled upon implementation]
**Phase**: Phase 2.1
**LLVM Reference**: `/home/user/llvm-project/llvm/include/llvm/IR/Value.h:50-200`
**Related Research**: Cytron et al. (1991) - "Efficiently Computing SSA Form"

---

## Context

**What problem are we solving?**
- We need an intermediate representation (IR) between the AST and machine code
- The IR must facilitate optimization and analysis
- It must be language-agnostic to support multiple frontend languages
- It needs to be human-readable for debugging and learning

**Why does this matter?**
- The IR is the heart of the compiler
- Good IR design enables powerful optimizations
- Bad IR design makes optimizations difficult or impossible

**Current state:**
- We have an AST from parsing
- We need to convert this to a form suitable for optimization
- We need to choose between multiple IR design approaches

---

## Decision

**We will use Static Single Assignment (SSA) form as our IR.**

In SSA form:
1. Each variable is assigned exactly once
2. Every variable is defined before being used
3. Control flow merge points use **phi (φ) nodes** to select values

**Code Example:**
```cpp
// Non-SSA pseudo-code:
x = 1
if (condition)
  x = 2
else
  x = 3
print(x)  // Which x?

// SSA form with phi node:
%x1 = 1
br %condition, %then, %else

then:
  %x2 = 2
  br %merge

else:
  %x3 = 3
  br %merge

merge:
  %x4 = phi [%x2, %then], [%x3, %else]
  call @print(%x4)
```

**Integration:**
- Parser generates AST
- IRBuilder converts AST → SSA IR
- Optimization passes transform SSA IR
- Backend lowers SSA IR → machine code

---

## Rationale

### Why SSA?

1. **Simplifies Optimization**:
   - Use-def chains are explicit
   - No need to track variable versions manually
   - Dataflow analysis becomes trivial

   Example: Constant propagation
   ```cpp
   // With SSA:
   %1 = 5
   %2 = mul %1, 2  // Easy to see %1 is constant

   // Without SSA:
   x = 5
   x = x * 2  // Is first x constant? Need dataflow analysis!
   ```

2. **Industry Standard**:
   - LLVM, GCC 4+, V8, JVM all use SSA
   - Proven effective for 30+ years
   - Extensive literature and research

3. **Explicit Data Dependencies**:
   - Each value has exactly one definition
   - Makes parallelization analysis easier
   - Compiler can easily find all uses of a value

### Alternatives Considered

#### Alternative A: Three-Address Code (TAC)
**Description**: Each instruction has at most 3 operands (destination, source1, source2)
```cpp
t1 = a + b
t2 = t1 * c
return t2
```

**Pros**:
- ✅ Simple to generate from AST
- ✅ Close to assembly language
- ✅ Easy to understand

**Cons**:
- ❌ Not in SSA form (variables can be reassigned)
- ❌ Requires additional dataflow analysis for optimizations
- ❌ Use-def chains not explicit

**Why Rejected**: Requires extra work to convert to SSA anyway for optimizations

#### Alternative B: Continuation-Passing Style (CPS)
**Description**: All control flow is explicit via function calls
```cpp
add(a, b, k) = k(a + b)  // k is continuation
```

**Pros**:
- ✅ Control flow is very explicit
- ✅ Good for functional languages

**Cons**:
- ❌ Overkill for imperative languages like C
- ❌ Harder to optimize traditional code patterns
- ❌ Less familiar to most developers

**Why Rejected**: Too complex for our learning-focused project, better for functional languages

#### Alternative C: Abstract Syntax Graph (ASG)
**Description**: Keep tree structure but share common subexpressions
```cpp
// Both if branches refer to same "x + 1" node
```

**Pros**:
- ✅ Compact representation
- ✅ Some CSE (common subexpression elimination) built-in

**Cons**:
- ❌ Not SSA form
- ❌ Difficult to handle statements (not just expressions)
- ❌ Complex graph manipulation

**Why Rejected**: SSA gives us more optimization opportunities

---

## LLVM Comparison

### What LLVM Does

**Implementation**:
```cpp
// From /home/user/llvm-project/llvm/include/llvm/IR/Value.h
class Value {
  Type *VTy;
  Use *UseList;  // Track all uses of this value

  void replaceAllUsesWith(Value *New);  // Update all uses
  // ...
};

class Instruction : public Value {
  BasicBlock *Parent;
  // Each instruction is a value (can be used by other instructions)
};

// From /home/user/llvm-project/llvm/lib/IR/Instructions.cpp
class PHINode : public Instruction {
  // Phi node: merge values from different control flow paths
  void addIncoming(Value *V, BasicBlock *BB);
  Value *getIncomingValue(unsigned i);
  BasicBlock *getIncomingBlock(unsigned i);
};
```

**File Reference**:
- `/home/user/llvm-project/llvm/include/llvm/IR/Value.h:50-150`
- `/home/user/llvm-project/llvm/include/llvm/IR/Instructions.h:2500-2700`

**Key Characteristics**:
- **Everything is a Value**: Instructions produce values, constants are values
- **Use-Def Chains**: Each Value tracks all its uses
- **Type Safety**: Every value has an explicit type
- **Immutability**: Once created, SSA values never change (can only replace uses)

**Why LLVM Does It This Way**:
- **Production Requirements**: Must handle all edge cases (exception handling, computed gotos, etc.)
- **Performance**: Optimized for speed (intrusive linked lists, arena allocation)
- **Tooling**: Needs to support refactoring, code browsers, debuggers

### What We're Doing Differently

**Our Implementation**:
```cpp
// Simplified mini-LLVM approach
class Value {
  Type *type;
  std::string name;
  std::vector<Instruction*> users;  // Simpler than LLVM's Use lists
};

class Instruction : public Value {
  Opcode opcode;
  std::vector<Value*> operands;
  // Simpler ownership model
};

class PHINode : public Instruction {
  std::vector<std::pair<Value*, BasicBlock*>> incomingValues;
};
```

**Simplifications**:
1. **We skip**: Intrusive use lists
   - **Reason**: Complex pointer manipulation, hard to debug
   - **Trade-off**: Slower use tracking, more memory

2. **We simplify**: Memory management
   - **LLVM**: Custom allocators, careful ownership
   - **Us**: Simple `new`/`delete`, later add `unique_ptr`
   - **Justification**: Learning focus, not production speed

3. **We skip**: Metadata system
   - **Reason**: Used for debug info, profiling - not core to learning
   - **Trade-off**: Can't attach arbitrary info to instructions

**What We Preserve**:
- ✅ SSA form with phi nodes
- ✅ Explicit type system
- ✅ Instructions as values
- ✅ Basic blocks and control flow graph

---

## Historical Evolution

### Original Design (LLVM 1.0, 2003)
**Context**: Chris Lattner's PhD thesis on lifetime compilation
**Implementation**: SSA form from day one, inspired by academic research
**Motivation**: Enable sophisticated analysis and optimization

### Major Changes
- **LLVM 2.0 (2007)**: First-class aggregates (structs/arrays as SSA values)
  - **Motivation**: Improve struct handling in optimizations
  - **Impact**: More complex type system, better optimization opportunities

- **LLVM 3.0 (2012)**: New memory SSA representation (experimental)
  - **Motivation**: Better alias analysis for memory operations
  - **Impact**: Separate SSA form for memory operations

- **LLVM 15.0 (2022)**: Opaque pointers become default
  - **Motivation**: Simplify IR, remove redundant type information
  - **Impact**: Major IR change after 20 years

### Modern Approach (LLVM 18+)
**Current State**: Mature SSA with opaque pointers, memory SSA optional
**Evolution Summary**: Started with pure SSA, refined over 20 years, now simpler with opaque pointers

**Timeline**:
```
2003: SSA with typed pointers
  ↓
2007: First-class aggregates in SSA
  ↓
2015: Opaque pointers proposed
  ↓
2022: Opaque pointers default
  ↓
2024: Memory SSA integration
```

---

## Trade-offs

### Benefits
✅ **Optimization Simplicity**: Each value defined once
   - No need to track which definition reaches which use
   - Example: Constant propagation is trivial

✅ **Explicit Data Flow**: Use-def chains are explicit
   - Can quickly find all uses of a value
   - Example: Dead code elimination becomes straightforward

✅ **Standard Representation**: Used by all modern compilers
   - Transferable knowledge to GCC, V8, Rust compiler, etc.
   - Extensive research and optimization techniques available

### Limitations
❌ **Phi Node Complexity**: Requires understanding of SSA construction
   - **Impact**: More complex than simple variable assignment
   - **Mitigation**: Mem2Reg pass handles this automatically

❌ **Memory Overhead**: Each value needs separate object
   - **Impact**: More memory than reusing variables
   - **Acceptable because**: Modern machines have plenty of memory, clarity is priority

❌ **Construction Complexity**: Converting from AST to SSA non-trivial
   - **Impact**: Need Mem2Reg or eager SSA construction
   - **Future work**: Implement both approaches for comparison

### Performance Implications
- **Time Complexity**: O(1) to find definition of a value (SSA property)
- **Space Complexity**: O(n) for n instructions (each instruction is a value)
- **Comparison to LLVM**: LLVM uses more complex data structures for production performance; ours prioritizes clarity

---

## Learning Outcomes

**After implementing SSA IR, you should understand:**

1. **Static Single Assignment (SSA) Form**
   - Why each value is assigned exactly once
   - How phi nodes merge values from different paths
   - Why SSA simplifies optimization

2. **Intermediate Representations**
   - Role of IR in compilers (language-agnostic, optimization-friendly)
   - Difference between high-level IR (close to source) and low-level IR (close to machine)
   - Trade-offs in IR design (simplicity vs. expressiveness)

3. **Control Flow and Data Flow**
   - How control flow graph (CFG) relates to SSA
   - What dominance means and why it matters
   - How to construct SSA from non-SSA code (Mem2Reg)

**Practical Skills Gained:**
- Implementing SSA construction algorithms
- Working with graph data structures (CFG)
- Understanding compiler intermediate representations

**Transferable Knowledge:**
- SSA is used in: LLVM, GCC, V8 (JavaScript), HotSpot (Java), Rust compiler
- Concepts apply to: program analysis, verification, refactoring tools
- Phi nodes appear in: compilers, JIT compilers, interpreters

---

## References

### LLVM Source Code
- **Primary**: `/home/user/llvm-project/llvm/include/llvm/IR/Value.h` (lines 50-200)
- **Related**: `/home/user/llvm-project/llvm/include/llvm/IR/Instructions.h` (lines 2500-2700)
- **Construction**: `/home/user/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`

### Documentation
- **LLVM Docs**: https://llvm.org/docs/LangRef.html#instruction-reference
- **SSA Tutorial**: https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/

### Research Papers
- **Primary Paper**: "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph" (Cytron et al., 1991)
  - [ACM Link](https://dl.acm.org/doi/10.1145/115372.115320)
  - **Key contribution**: Algorithm for SSA construction using dominance frontiers

- **Related Paper**: "SSA is Functional Programming" (Appel, 1998)
  - Shows equivalence between SSA and functional programming
  - Insight: Phi nodes are like function arguments

### Historical Context
- **Original LLVM Design**: Chris Lattner's PhD thesis (2002)
  - https://llvm.org/pubs/2002-12-LattnerMSThesis.html
- **SSA Book**: "SSA-based Compiler Design" (Hack, Goos, 2006)

---

## Exercises

### Exercise 1: SSA Conversion
**Task**: Convert the following non-SSA code to SSA form with phi nodes
```c
int x = 0;
if (condition) {
  x = 10;
} else {
  x = 20;
}
return x;
```

**Difficulty**: ⭐⭐☆☆☆
**Estimated Time**: 15 minutes
**Learning Goal**: Understand phi node placement

**Solution**:
<details>
<summary>Click to reveal</summary>

```llvm
%x1 = 0
br %condition, %then, %else

then:
  %x2 = 10
  br %merge

else:
  %x3 = 20
  br %merge

merge:
  %x4 = phi [%x2, %then], [%x3, %else]
  ret %x4
```
</details>

### Exercise 2: Implement Value Class
**Task**: Implement the basic `Value` class with use tracking
**Difficulty**: ⭐⭐⭐☆☆
**Estimated Time**: 45 minutes
**Learning Goal**: Understand use-def chains

**Starter Code**:
```cpp
class Value {
  Type *type;
  std::string name;
  std::vector<Instruction*> users;

public:
  // TODO: Implement these methods
  void addUser(Instruction *user);
  void removeUser(Instruction *user);
  void replaceAllUsesWith(Value *newValue);
};
```

**LLVM Reference**: `/home/user/llvm-project/llvm/lib/IR/Value.cpp:400-500`

### Exercise 3: SSA Analysis
**Task**: Given LLVM IR, identify optimization opportunities enabled by SSA
**Difficulty**: ⭐⭐⭐⭐☆
**Estimated Time**: 1 hour

**IR to Analyze**:
```llvm
define i32 @example(i32 %a, i32 %b) {
entry:
  %1 = add i32 %a, %b
  %2 = mul i32 %1, 2
  %3 = add i32 %a, %b    ; Redundant!
  %4 = add i32 %2, %3
  ret i32 %4
}
```

**Questions**:
1. Which instruction is redundant? Why?
2. What optimization can remove it?
3. Would this be easier or harder without SSA?

---

## Future Work

**Potential Enhancements** (for Phase 6+):
1. **Memory SSA**: Separate SSA form for memory operations
   - More precise alias analysis
   - Better memory optimization

2. **Opaque Pointers**: Remove type information from pointers
   - Simpler type system
   - Follows modern LLVM design

3. **First-Class Aggregates**: Treat structs/arrays as SSA values
   - More optimization opportunities
   - Requires more complex phi nodes

**Related ADRs**:
- ADR-002: Control Flow Graph Construction
- ADR-003: Dominator Tree Algorithm
- ADR-010: Mem2Reg Pass Implementation

---

## Changelog

| Date | Change | Reason |
|------|--------|--------|
| 2025-01-16 | Created | Initial decision for Phase 2 |

---

## Appendix: Detailed Examples

### Example 1: Simple Function
**Input C Code**:
```c
int add(int a, int b) {
  return a + b;
}
```

**Our SSA IR**:
```llvm
define i32 @add(i32 %a, i32 %b) {
entry:
  %1 = add i32 %a, %b
  ret i32 %1
}
```

**LLVM IR** (nearly identical):
```llvm
define i32 @add(i32 noundef %0, i32 noundef %1) {
  %3 = add nsw i32 %1, %0
  ret i32 %3
}
```

**Analysis**:
- We skip `noundef` attributes (optimization hints)
- We skip `nsw` (no signed wrap) flag
- Core structure is the same!

### Example 2: Loop with Phi Node
**Input C Code**:
```c
int sum(int n) {
  int s = 0;
  int i = 0;
  while (i < n) {
    s = s + i;
    i = i + 1;
  }
  return s;
}
```

**Our SSA IR**:
```llvm
define i32 @sum(i32 %n) {
entry:
  br label %loop

loop:
  %i = phi i32 [ 0, %entry ], [ %i_next, %loop ]
  %s = phi i32 [ 0, %entry ], [ %s_next, %loop ]
  %cond = icmp slt i32 %i, %n
  br i1 %cond, label %body, label %exit

body:
  %s_next = add i32 %s, %i
  %i_next = add i32 %i, 1
  br label %loop

exit:
  ret i32 %s
}
```

**Key Points**:
- Two phi nodes (one for `i`, one for `s`)
- Each phi has two incoming values (from entry and from loop)
- This is canonical SSA form for loops

---

**ADR Status**: Accepted
**Last Reviewed**: 2025-01-16
**Next Review**: After Phase 2 completion
