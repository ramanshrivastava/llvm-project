# Mini-LLVM Historical Timeline
## Mapping Our Implementation to LLVM's Evolution

This document maps each phase and commit of our Mini-LLVM project to the historical evolution of real LLVM, providing context for why certain features exist and how they evolved.

---

## LLVM Historical Milestones

### 2000-2002: Genesis (Chris Lattner's PhD)
**Context**: LLVM started as research project at University of Illinois
**Goal**: "Low-Level Virtual Machine" for lifetime program analysis
**Key Innovation**: Persistent program representation for continuous optimization

### 2003: LLVM 1.0 - First Public Release
**Features**:
- Basic IR (precursor to modern LLVM IR)
- GCC frontend integration (llvm-gcc)
- Simple optimization passes
- Bytecode format
- Interpreter (lli)

**Size**: ~100,000 lines of C++

### 2005: Apple Adoption
**Impact**: Chris Lattner joins Apple
**Use Case**: OpenGL shader compilation
**Key Addition**: Better code generation, more backends

### 2007: Clang Project Begins
**Motivation**: GCC's limitations (poor error messages, slow compilation)
**Innovation**:
- Better diagnostics
- Modular design
- C++ API for tools

### 2008-2010: Maturation
**2008**: LLVM 2.4 - Improved optimizer
**2009**: Clang reaches self-hosting (can compile itself)
**2010**: LLVM 2.8 - Multiple production users

### 2011-2013: Industry Adoption
**2011**: LLVM used in Xcode
**2012**: LLVM 3.0 - Stable release
**2013**: Clang default compiler on macOS

### 2014-2016: Modern Features
**2014**: LLVM 3.5 - Better loop optimizations
**2015**: LLVM 3.7 - New pass manager design
**2016**: LLVM 3.9 - PGO (Profile-Guided Optimization)

### 2017-2019: Advanced Optimizations
**2017**: LLVM 5.0 - Coroutines support
**2018**: LLVM 7.0 - Better vectorization
**2019**: LLVM 9.0 - New PM becomes default

### 2020-2024: State of the Art
**2020**: LLVM 11.0 - MLIR integration begins
**2021**: LLVM 13.0 - Opaque pointers design
**2022**: LLVM 15.0 - Advanced inlining heuristics
**2023**: LLVM 17.0 - Better compile times
**2024**: LLVM 18.0 - GPU optimizations

**Current Size**: ~2 million lines of C++

---

## Our Mini-LLVM Timeline (Mapped to History)

### Phase 1: Lexer & Parser (Weeks 1-2)
**Historical Parallel**: LLVM 0.x (2000-2002) - Basic language frontend

| Commit | Feature | Historical Context | LLVM Equivalent | Year |
|--------|---------|-------------------|-----------------|------|
| 1.1 | Project setup + basic lexer | Initial infrastructure | llvm-project repo setup | 2000 |
| 1.2 | Tokenize operators & keywords | Language recognition | Early C frontend work | 2000 |
| 1.3 | Parser for expressions | Expression trees | AST for expressions | 2001 |
| 1.4 | Parser for statements | Control flow parsing | CFG construction | 2001 |
| 1.5 | Parser for functions | Function declarations | Module structure | 2002 |

**Learning Focus**:
- How compilers tokenize source code
- Recursive descent parsing
- Abstract Syntax Tree construction

**Key Decisions**:
- Use recursive descent (simpler) vs. parser generators (Bison/YACC)
- Represent AST as tree of objects

**LLVM Reference**:
- `/home/user/llvm-project/clang/lib/Lex/Lexer.cpp`
- `/home/user/llvm-project/clang/lib/Parse/Parser.cpp`

---

### Phase 2: IR Builder & SSA (Weeks 2-3)
**Historical Parallel**: LLVM 1.0 (2003) - Core IR design

| Commit | Feature | Historical Context | LLVM Milestone | Year |
|--------|---------|-------------------|----------------|------|
| 2.1 | Define IR type system | Type safety in IR | LLVM IR types finalized | 2003 |
| 2.2 | Basic instructions (arithmetic) | Computation representation | Core opcodes defined | 2003 |
| 2.3 | Memory operations (alloca, load, store) | Memory model | Stack allocation support | 2003 |
| 2.4 | Control flow (branches, phi nodes) | SSA form | Phi node semantics | 2003 |
| 2.5 | IRBuilder for AST→IR translation | Code generation | IRBuilder.h created | 2004 |

**Historical Note**:
- **SSA (Static Single Assignment)** form dates back to research in the 1980s-1990s
- LLVM adopted SSA because it simplifies optimization
- Phi nodes merge values from different control flow paths

**Why SSA?**
```llvm
; Non-SSA (ambiguous)
%x = ...
if (cond)
  %x = ...   ; Which %x?
else
  %x = ...   ; Which %x?
return %x    ; Which %x?

; SSA (explicit)
%x1 = ...
if (cond)
  %x2 = ...
else
  %x3 = ...
%x4 = phi [%x2, %then], [%x3, %else]  ; Clear!
return %x4
```

**Key Decisions (ADR-001)**:
- **Decision**: Use SSA form from the start
- **Rationale**: Simplifies optimization, standard in modern compilers
- **Alternative**: Convert to SSA later (more complex)

**LLVM Reference**:
- `/home/user/llvm-project/llvm/include/llvm/IR/Type.h`
- `/home/user/llvm-project/llvm/include/llvm/IR/IRBuilder.h`
- `/home/user/llvm-project/llvm/lib/IR/Instructions.cpp`

---

### Phase 3: Analysis Passes (Weeks 3-4)
**Historical Parallel**: LLVM 2.x (2005-2007) - Sophisticated analysis

| Commit | Feature | Historical Context | LLVM Development | Year |
|--------|---------|-------------------|------------------|------|
| 3.1 | Control Flow Graph (CFG) | Basic block relationships | CFG analysis added | 2003 |
| 3.2 | Dominator tree computation | Advanced analysis infrastructure | Dominators pass | 2004 |
| 3.3 | Use-def chains | Value tracking | SSA use tracking | 2004 |
| 3.4 | Loop detection | Loop optimization prep | LoopInfo analysis | 2005 |

**Historical Note**:
- **Dominators**: Algorithm from Lengauer-Tarjan (1979)
- Block A dominates B if all paths to B go through A
- Essential for many optimizations (mem2reg, LICM)

**Why Dominators Matter**:
```llvm
entry:
  %x = alloca i32
  store i32 0, i32* %x
  br label %loop

loop:
  %i = phi i32 [0, %entry], [%next, %loop]
  %val = load i32, i32* %x      ; Safe to promote?
  %next = add i32 %i, 1
  br i1 %cond, label %loop, label %exit

exit:
  ret i32 %val
```

If `entry` dominates `loop` and no stores to `%x` in loop, we can eliminate load!

**Key Decisions (ADR-002)**:
- **Decision**: Compute dominator tree eagerly
- **Rationale**: Many passes need it; compute once, use multiple times
- **Trade-off**: Memory vs. recomputation

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/Analysis/CFG.cpp`
- `/home/user/llvm-project/llvm/lib/Analysis/Dominators.cpp`
- `/home/user/llvm-project/llvm/lib/Analysis/LoopInfo.cpp`

---

### Phase 4: Basic Optimizations (Weeks 4-5)
**Historical Parallel**: LLVM 2.x-3.x (2007-2012) - Production optimizations

| Commit | Feature | Historical Context | LLVM Optimization | Year |
|--------|---------|-------------------|-------------------|------|
| 4.1 | Constant folding | Basic optimization | Always present | 2003 |
| 4.2 | Dead Code Elimination (DCE) | Remove unused code | Early DCE pass | 2003 |
| 4.3 | Common Subexpression Elimination | Avoid redundant computation | GVN (Global Value Numbering) | 2008 |
| 4.4 | Mem2Reg (SSA construction) | Promote memory to registers | Critical optimization | 2004 |
| 4.5 | Instruction combining | Strength reduction, peephole | InstCombine pass | 2004 |

**Historical Note**:
- **Constant Folding**: Classical optimization from 1960s
- **DCE**: Essential for removing unused temporaries
- **CSE/GVN**: Eliminates redundant computations
- **Mem2Reg**: Crucial for generating efficient SSA

**Mem2Reg Example**:
```llvm
; Before Mem2Reg:
define i32 @add(i32 %a, i32 %b) {
  %a.addr = alloca i32
  %b.addr = alloca i32
  store i32 %a, i32* %a.addr
  store i32 %b, i32* %b.addr
  %1 = load i32, i32* %a.addr
  %2 = load i32, i32* %b.addr
  %3 = add i32 %1, %2
  ret i32 %3
}

; After Mem2Reg:
define i32 @add(i32 %a, i32 %b) {
  %1 = add i32 %a, %b
  ret i32 %1
}
```

**Why Mem2Reg is Critical**:
- Clang generates lots of `alloca` for local variables
- Mem2Reg promotes them to SSA registers
- Enables further optimizations (CSE, DCE, etc.)

**Key Decisions (ADR-003)**:
- **Decision**: Implement Mem2Reg before other optimizations
- **Rationale**: Most effective optimization; enables others
- **Alternative**: Rely on frontend to generate good IR (harder)

**Pass Ordering**:
```
1. Mem2Reg       (promote allocas to registers)
2. ConstantFold  (fold constant expressions)
3. InstCombine   (peephole optimizations)
4. DCE           (remove dead code)
5. CSE/GVN       (eliminate redundant computations)
6. Repeat until fixpoint
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/DCE.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/GVN.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/InstCombine/`

---

### Phase 5: Interpreter Backend (Weeks 5-6)
**Historical Parallel**: LLVM 1.0 (2003) - lli interpreter

| Commit | Feature | Historical Context | LLVM Tool | Year |
|--------|---------|-------------------|-----------|------|
| 5.1 | IR to bytecode translation | Executable representation | lli interpreter | 2003 |
| 5.2 | Stack-based VM | Execution engine | ExecutionEngine | 2003 |
| 5.3 | Function calls & stack frames | Calling convention | Call handling | 2003 |
| 5.4 | Built-in functions (printf, etc.) | Runtime support | Intrinsics | 2003 |
| 5.5 | Debugging support (print IR, trace) | Development tools | Debug mode | 2004 |

**Historical Note**:
- LLVM's original interpreter (lli) was for testing and prototyping
- Later, LLVM added JIT (Just-In-Time) compilation
- Modern LLVM uses ORC JIT for dynamic code generation

**Interpreter vs. JIT vs. Native**:
| Approach | Speed | Complexity | Our Choice |
|----------|-------|------------|------------|
| Interpreter | Slow (10-100x slower) | Simple | ✅ Phase 1 |
| JIT | Fast (near-native) | Medium | Phase 2 (optional) |
| Native | Fastest | Complex | Phase 3 (advanced) |

**Simple Interpreter Design**:
```cpp
class Interpreter {
  std::map<Value*, int> valueMap;  // Value -> runtime data
  std::vector<int> stack;          // Operand stack

  int execute(Function *F, std::vector<int> args) {
    // Set up arguments
    for (int i = 0; i < args.size(); i++) {
      valueMap[F->getArg(i)] = args[i];
    }

    // Execute each instruction
    for (BasicBlock *BB : F->getBasicBlocks()) {
      for (Instruction *I : BB->getInstructions()) {
        switch (I->getOpcode()) {
          case ADD:
            int lhs = valueMap[I->getOperand(0)];
            int rhs = valueMap[I->getOperand(1)];
            valueMap[I] = lhs + rhs;
            break;
          // ... more opcodes
        }
      }
    }
  }
};
```

**Key Decisions (ADR-004)**:
- **Decision**: Build interpreter before native codegen
- **Rationale**: Faster to implement, easier to debug
- **Trade-off**: Performance vs. development time

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/ExecutionEngine/Interpreter/`
- `/home/user/llvm-project/llvm/tools/lli/` (interpreter tool)

---

### Phase 6: Advanced Optimizations (Weeks 7-8+)
**Historical Parallel**: LLVM 3.x-8.x (2012-2019) - Advanced features

| Commit | Feature | Historical Context | LLVM Feature | Year |
|--------|---------|-------------------|--------------|------|
| 6.1 | Loop-Invariant Code Motion (LICM) | Loop optimization | LICM pass | 2005 |
| 6.2 | Inlining | Function integration | Inliner | 2004 |
| 6.3 | Scalar Evolution | Loop analysis | SCEV | 2006 |
| 6.4 | Vectorization | SIMD code generation | SLP/Loop vectorizer | 2012 |
| 6.5 | Alias analysis | Memory disambiguation | AliasAnalysis | 2004 |

**LICM Example**:
```llvm
; Before LICM:
loop:
  %i = phi i32 [0, %entry], [%next, %loop]
  %invariant = mul i32 %a, %b    ; Doesn't depend on %i!
  %result = add i32 %i, %invariant
  %next = add i32 %i, 1
  br i1 %cond, label %loop, label %exit

; After LICM:
%invariant = mul i32 %a, %b      ; Hoisted outside loop
loop:
  %i = phi i32 [0, %entry], [%next, %loop]
  %result = add i32 %i, %invariant
  %next = add i32 %i, 1
  br i1 %cond, label %loop, label %exit
```

**Inlining**:
```llvm
; Before inlining:
define i32 @add(i32 %a, i32 %b) {
  %result = add i32 %a, %b
  ret i32 %result
}

define i32 @main() {
  %x = call i32 @add(i32 1, i32 2)
  ret i32 %x
}

; After inlining:
define i32 @main() {
  %result = add i32 1, 2   ; Inlined!
  ret i32 %result
}

; After constant folding:
define i32 @main() {
  ret i32 3
}
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/LICM.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/IPO/Inliner.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/Vectorize/`

---

## Key Research Papers (Historical Context)

### SSA Form
- **Paper**: "Efficiently Computing Static Single Assignment Form and the Control Dependence Graph" (Cytron et al., 1991)
- **Impact**: Became standard IR for optimizing compilers
- **LLVM**: Core design principle since inception

### Dominators
- **Paper**: "A Fast Algorithm for Finding Dominators in a Flowgraph" (Lengauer & Tarjan, 1979)
- **Impact**: O(n log n) algorithm for dominator computation
- **LLVM**: Used in `/home/user/llvm-project/llvm/lib/Analysis/Dominators.cpp`

### Loop Optimizations
- **Paper**: "Advanced Compiler Design and Implementation" (Muchnick, 1997)
- **Impact**: Comprehensive survey of loop optimizations
- **LLVM**: Implements many techniques (LICM, unrolling, vectorization)

### Register Allocation
- **Paper**: "Improvements to Graph Coloring Register Allocation" (Briggs et al., 1994)
- **Impact**: Efficient register allocation algorithms
- **LLVM**: Greedy and graph-coloring allocators

---

## Evolution of Key LLVM Features

### 1. IR Format

| Year | Change | Motivation |
|------|--------|------------|
| 2003 | Initial IR design | Need for language-independent representation |
| 2008 | First-class aggregates | Better struct/array handling |
| 2015 | Opaque pointers proposed | Simplify type system |
| 2022 | Opaque pointers default | Reduced IR complexity |

### 2. Pass Manager

| Year | Change | Motivation |
|------|--------|------------|
| 2003 | Legacy pass manager | Original design |
| 2015 | New PM proposed | Better modularity, performance |
| 2019 | New PM default | Faster compilation |

### 3. Optimization Levels

| Level | Flags | Historical Evolution |
|-------|-------|---------------------|
| -O0 | No optimization | Always present |
| -O1 | Basic optimizations | Added 2003 |
| -O2 | Moderate optimizations | Standard since 2004 |
| -O3 | Aggressive optimizations | Added 2005 |
| -Os | Size optimizations | Added 2006 |
| -Oz | Extreme size optimizations | Added 2013 |

---

## Commit Message Format (Our Project)

```
[Phase X.Y] Title - Historical Context (LLVM Year)

Brief description of what this commit implements.

Historical Context: This mirrors LLVM's [feature] added in [year]
LLVM Reference: [file]:[lines]
Research Paper: [paper name, year] (if applicable)

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Trade-offs:
- Simplification: [what we simplified and why]
- Preservation: [what we kept from LLVM]

Learning Outcomes:
1. Understand [concept]
2. See how [feature] works in real compilers
3. Compare historical vs. modern approaches

See docs/adrs/ADR-XXX.md for full decision record.
```

**Example Commit Message**:
```
[Phase 4.4] Implement Mem2Reg Pass - SSA Construction (LLVM 2004)

Implement the Mem2Reg (Memory to Register) optimization pass that
promotes stack-allocated variables to SSA registers. This is one of
the most important LLVM optimizations.

Historical Context: Added to LLVM in 2004 as a critical optimization
for converting Clang's alloca-heavy IR into efficient SSA form.

LLVM Reference: /home/user/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp
Research Paper: "Efficiently Computing SSA" (Cytron et al., 1991)

Design Decisions:
- Use dominator frontier algorithm for phi placement
- Only promote allocas that are "promotable" (single type, no address-taken)
- Iterate to fixed point if necessary

Trade-offs:
- Simplification: We don't handle all edge cases LLVM handles
- Preservation: Algorithm is same as LLVM (Cytron's dominance frontiers)

Learning Outcomes:
1. Understand SSA construction algorithms
2. See why Mem2Reg is critical for performance
3. Learn about dominator frontiers and phi placement
4. Appreciate how frontend design affects optimizer

See docs/adrs/ADR-010-mem2reg.md for full decision record.
```

---

## Timeline Summary

| Our Phase | Weeks | LLVM Era | Key Milestone | Lines of Code |
|-----------|-------|----------|---------------|---------------|
| Phase 1 | 1-2 | 2000-2002 | Basic frontend | ~2,500 |
| Phase 2 | 2-3 | 2003 | LLVM 1.0 IR | ~2,000 |
| Phase 3 | 3-4 | 2004-2005 | Analysis infrastructure | ~1,500 |
| Phase 4 | 4-5 | 2003-2008 | Core optimizations | ~2,000 |
| Phase 5 | 5-6 | 2003 | Interpreter | ~1,500 |
| Phase 6 | 7-8+ | 2005-2019 | Advanced features | ~3,000+ |
| **Total** | **8+ weeks** | **20+ years** | **Mini-LLVM complete** | **~12,500** |

---

## Next Steps

After completing the MVP (Phases 1-5), you can extend to:

1. **Native Code Generation**: x86-64 backend (complex!)
2. **More Optimizations**: Loop unrolling, auto-vectorization
3. **Better Type System**: Structs, arrays, function pointers
4. **Debugging Support**: DWARF debug info, source-level debugging
5. **JIT Compilation**: On-the-fly code generation (like LLVM's ORC)
6. **Garbage Collection**: Automatic memory management
7. **Parallel Compilation**: Multi-threaded optimization

---

**This timeline gives you the full picture of where we're going and why!** 🚀

Every commit you make follows in the footsteps of LLVM's 20+ year evolution.
