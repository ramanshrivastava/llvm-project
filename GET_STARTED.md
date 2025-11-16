# Getting Started with Mini-LLVM
## Your Journey from Zero to Compiler Developer

Welcome! This guide will help you navigate the Mini-LLVM learning project effectively.

---

## 🎯 Before You Start

### What This Project Is
- ✅ **Educational**: Learn by building a real (simplified) compiler
- ✅ **Hands-On**: Write ~12,500 lines of C++ code over 8-10 weeks
- ✅ **Historically Grounded**: Understand how LLVM evolved over 20+ years
- ✅ **Reasoning-Based**: Every decision documented with ADRs

### What This Project Is NOT
- ❌ **Production-Ready**: This is for learning, not real-world use
- ❌ **Feature-Complete**: We implement ~20% of LLVM's features
- ❌ **Performance-Optimized**: Correctness and clarity over speed

### Prerequisites

**Required Knowledge**:
- ✅ C++ (intermediate level - pointers, classes, STL)
- ✅ Data structures (trees, graphs, hash maps)
- ✅ Basic algorithms (DFS, BFS)

**Helpful But Not Required**:
- Formal language theory (finite automata, grammars)
- Assembly language
- Prior compiler experience

**Time Commitment**:
- **Minimum**: 10 hours/week for 8-10 weeks
- **Recommended**: 12-15 hours/week for better understanding

---

## 📚 How to Use This Repository

### Document Overview

| Document | Purpose | When to Read |
|----------|---------|--------------|
| **README.md** | Project overview | First! |
| **GET_STARTED.md** | This guide | Second! |
| **MINI_LLVM_LEARNING_GUIDE.md** | Technical deep-dive | Before starting implementation |
| **HISTORICAL_TIMELINE.md** | LLVM evolution context | Alongside each phase |
| **PHASED_IMPLEMENTATION.md** | Commit-by-commit plan | During development |
| **ADR_TEMPLATE.md** | Decision record format | When making design decisions |
| **CHECKPOINT_TEMPLATE.md** | Phase assessment | After completing each phase |

---

## 🗺️ Recommended Learning Path

### Week 0: Preparation (4-6 hours)

**Goals**:
- Set up development environment
- Understand project scope
- Review prerequisite knowledge

**Tasks**:
1. **Read Documentation** (2 hours)
   - [ ] README.md
   - [ ] This document (GET_STARTED.md)
   - [ ] Skim MINI_LLVM_LEARNING_GUIDE.md

2. **Set Up Environment** (1 hour)
   - [ ] Install C++ compiler (GCC 9+ or Clang 10+)
   - [ ] Install CMake 3.15+
   - [ ] Install Git
   - [ ] Clone this repository
   - [ ] Build the project skeleton (once available)

3. **Explore LLVM** (1-2 hours)
   - [ ] Install LLVM 18 (optional but recommended)
   - [ ] Try `clang -S -emit-llvm hello.c` to see LLVM IR
   - [ ] Browse `/home/user/llvm-project/llvm/` to see the real codebase

4. **Review Prerequisites** (1-2 hours)
   - [ ] Refresh C++ concepts (smart pointers, move semantics)
   - [ ] Review graph algorithms (DFS, BFS)
   - [ ] Understand tree data structures

**Checkpoint**: Can you explain what a compiler does in 3-5 sentences?

---

### Week 1-2: Phase 1 - Frontend (15-20 hours)

**Goal**: Build lexer, parser, and AST

**Before Starting**:
- [ ] Read MINI_LLVM_LEARNING_GUIDE.md sections on Lexer, Parser, AST
- [ ] Read HISTORICAL_TIMELINE.md Phase 1 section
- [ ] Review PHASED_IMPLEMENTATION.md commits 1.1-1.6

**Week 1: Lexer (6-8 hours)**

**Day 1-2**: Commit 1.1 - Basic Lexer (3-4 hours)
- [ ] Read ADR-001 on lexer design
- [ ] Implement Token class
- [ ] Implement Lexer class (numbers, operators)
- [ ] Write unit tests
- [ ] Compare with `/home/user/llvm-project/clang/lib/Lex/Lexer.cpp`

**Day 3-4**: Commit 1.2 - Full Lexer (3-4 hours)
- [ ] Add keywords (int, if, while, return)
- [ ] Add more operators (==, !=, <, >)
- [ ] Handle whitespace and newlines
- [ ] Test on example programs

**Week 2: Parser & AST (9-12 hours)**

**Day 5-7**: Commit 1.3 - Expression Parser (4-5 hours)
- [ ] Define AST node classes (Expr, BinaryExpr, NumberExpr)
- [ ] Implement recursive descent parser
- [ ] Handle operator precedence
- [ ] Test expression parsing

**Day 8-10**: Commit 1.4 - Statement Parser (3-4 hours)
- [ ] Add statement nodes (IfStmt, WhileStmt, ReturnStmt)
- [ ] Parse control flow
- [ ] Test statement parsing

**Day 11-12**: Commit 1.5 - Function Parser (2-3 hours)
- [ ] Add FunctionDecl and Module
- [ ] Parse complete programs
- [ ] Test on examples/

**Day 13-14**: Commit 1.6 - AST Printer (2 hours)
- [ ] Implement AST visualization
- [ ] Test pretty-printing

**Phase 1 Checkpoint** (2-3 hours):
- [ ] Complete `docs/checkpoints/phase1-checkpoint.md`
- [ ] Do at least 2 exercises
- [ ] Read LLVM's parser code
- [ ] Reflect on what you learned

**Milestone**: Can parse C-like code into AST! 🎉

---

### Week 3-4: Phase 2 - IR Builder (12-18 hours)

**Goal**: Convert AST to LLVM-style SSA IR

**Before Starting**:
- [ ] Read MINI_LLVM_LEARNING_GUIDE.md sections on IR, SSA, Types
- [ ] Read HISTORICAL_TIMELINE.md Phase 2 section
- [ ] Study example SSA IR

**Week 3: Type System & IR (6-9 hours)**

**Day 15-16**: Commit 2.1 - Type System (2-3 hours)
- [ ] Implement Type hierarchy
- [ ] Add IntegerType, PointerType, FunctionType
- [ ] Test type creation

**Day 17-18**: Commit 2.2 - IR Values & Instructions (3-4 hours)
- [ ] Implement Value, Instruction base classes
- [ ] Add specific instructions (BinaryInst, LoadInst, StoreInst)
- [ ] Test instruction creation

**Day 19-20**: Commit 2.3 - Basic Blocks & Functions (2-3 hours)
- [ ] Implement BasicBlock, Function, Module
- [ ] Test CFG construction

**Week 4: IR Generation (6-9 hours)**

**Day 21-22**: Commit 2.4 - IR Builder (3-4 hours)
- [ ] Implement IRBuilder class
- [ ] Add convenience methods
- [ ] Test IR construction

**Day 23-25**: Commit 2.5 - AST to IR (3-5 hours)
- [ ] Implement CodeGen visitor
- [ ] Generate IR from AST
- [ ] Test on example programs

**Phase 2 Checkpoint** (2-3 hours):
- [ ] Complete `docs/checkpoints/phase2-checkpoint.md`
- [ ] Compare our IR to LLVM's
- [ ] Understand SSA form deeply

**Milestone**: Can generate SSA IR from source code! 🎉

---

### Week 5-6: Phase 3 - Analysis (10-15 hours)

**Goal**: Build analysis infrastructure for optimizations

**Before Starting**:
- [ ] Read about CFG, dominators, use-def chains
- [ ] Understand why analysis is needed

**Week 5: Basic Analysis (5-7 hours)**

**Day 26-27**: Commit 3.1 - CFG Construction (2-3 hours)
- [ ] Implement CFG builder
- [ ] Track predecessors and successors

**Day 28-29**: Commit 3.2 - Dominator Tree (3-4 hours)
- [ ] Implement dominator algorithm
- [ ] Test on example CFGs

**Week 6: Advanced Analysis (5-8 hours)**

**Day 30-31**: Commit 3.3 - Use-Def Chains (2-3 hours)
- [ ] Track uses and definitions
- [ ] Implement use tracking

**Day 32-33**: Commit 3.4 - Loop Detection (3-5 hours)
- [ ] Detect loops in CFG
- [ ] Identify back edges

**Phase 3 Checkpoint** (2-3 hours):
- [ ] Complete checkpoint
- [ ] Understand dominator theory

**Milestone**: Have complete analysis infrastructure! 🎉

---

### Week 7-8: Phase 4 - Optimization (15-20 hours)

**Goal**: Implement classic compiler optimizations

**Before Starting**:
- [ ] Read about optimization passes
- [ ] Understand optimization composition

**Week 7: Basic Optimizations (7-10 hours)**

**Day 34-35**: Commit 4.1 - Constant Folding (2-3 hours)
- [ ] Fold compile-time constants

**Day 36-37**: Commit 4.2 - Dead Code Elimination (2-3 hours)
- [ ] Remove unused instructions

**Day 38-39**: Commit 4.3 - CSE (3-4 hours)
- [ ] Eliminate redundant computations

**Week 8: Advanced Optimizations (8-10 hours)**

**Day 40-42**: Commit 4.4 - Mem2Reg (4-6 hours)
- [ ] Promote allocas to registers
- [ ] Construct SSA form

**Day 43-44**: Commit 4.5 - Pass Manager (2-3 hours)
- [ ] Implement pass infrastructure
- [ ] Test optimization pipeline

**Day 45**: Integration Testing (2 hours)
- [ ] Test full pipeline
- [ ] Verify correctness

**Phase 4 Checkpoint** (3-4 hours):
- [ ] Complete checkpoint
- [ ] Understand why Mem2Reg is crucial

**Milestone**: Have working optimizer! 🎉

---

### Week 9-10: Phase 5 - Backend (12-18 hours)

**Goal**: Execute optimized IR

**Before Starting**:
- [ ] Read about interpreters vs. JIT vs. native codegen
- [ ] Decide on approach

**Week 9: Bytecode Design (6-9 hours)**

**Day 46-48**: Commit 5.1-5.2 - Interpreter (6-9 hours)
- [ ] Design bytecode format
- [ ] Implement stack-based VM
- [ ] Test execution

**Week 10: Runtime Support (6-9 hours)**

**Day 49-51**: Commit 5.3-5.4 - Functions & Built-ins (4-6 hours)
- [ ] Implement function calls
- [ ] Add built-in functions (printf, etc.)

**Day 52-53**: Commit 5.5 - Debugging (2-3 hours)
- [ ] Add IR dumping
- [ ] Add execution tracing

**Phase 5 Checkpoint** (3-4 hours):
- [ ] Complete checkpoint
- [ ] Run example programs end-to-end

**Milestone**: Have working compiler! 🎉🎉🎉

---

## 💡 Learning Strategies

### Daily Workflow

1. **Read First** (15-30 min)
   - Review relevant ADRs
   - Read LLVM documentation
   - Understand the "why" before the "how"

2. **Implement** (2-3 hours)
   - Write code incrementally
   - Test as you go
   - Commit early, commit often

3. **Test & Debug** (30-60 min)
   - Write unit tests
   - Run integration tests
   - Fix bugs before moving on

4. **Compare with LLVM** (30 min)
   - Read equivalent LLVM code
   - Understand differences
   - Appreciate production complexity

5. **Reflect** (15 min)
   - Update learning journal
   - Note challenges and insights
   - Plan next steps

### Study Techniques

**Active Learning**:
- ✅ **Type the code yourself** (don't copy-paste)
- ✅ **Explain concepts out loud** (rubber duck debugging)
- ✅ **Draw diagrams** (CFG, dominator trees, etc.)
- ✅ **Modify and break things** (learn by experimentation)

**Spaced Repetition**:
- Review previous phases weekly
- Revisit ADRs
- Redo exercises after a few weeks

**Peer Learning** (if possible):
- Study with a friend
- Explain your code to others
- Code review each other's work

---

## 🚧 Common Pitfalls & Solutions

### Pitfall 1: Trying to Understand Everything Immediately
**Symptom**: Stuck reading LLVM source code for hours
**Solution**: Start simple, iterate, understand deeply later

### Pitfall 2: Not Testing Incrementally
**Symptom**: Large commits that don't compile or work
**Solution**: Test after every 30-50 lines of code

### Pitfall 3: Skipping the "Why"
**Symptom**: Code works but don't understand design decisions
**Solution**: Read ADRs before implementing, write your own ADRs

### Pitfall 4: Perfectionism
**Symptom**: Rewriting code multiple times before moving on
**Solution**: Make it work, make it right, make it fast (in that order!)

### Pitfall 5: Not Using Debugger
**Symptom**: Adding print statements everywhere
**Solution**: Learn GDB/LLDB, use breakpoints, inspect state

---

## 📊 Tracking Your Progress

### Learning Journal Template

```markdown
# Week X: [Phase Y]

## What I Built
- [Component 1]
- [Component 2]

## What I Learned
- **Technical**: [Concept learned]
- **Design**: [Design insight]
- **LLVM**: [How LLVM does it]

## Challenges
- [Challenge 1]: [How I overcame it]
- [Challenge 2]: [Still working on it]

## Next Week
- [ ] [Goal 1]
- [ ] [Goal 2]

## Questions for Further Study
- [Question 1]
- [Question 2]
```

### Progress Metrics

Track these weekly:
- Lines of code written
- Tests passing
- ADRs completed
- Exercises done
- Hours spent

---

## 🎓 After Completing Mini-LLVM

### You Will Be Able To:
1. **Read LLVM Source Code** with confidence
2. **Explain SSA Form** to someone else
3. **Design an IR** for a new language
4. **Implement Optimizations** from research papers
5. **Debug Compiler Issues** systematically
6. **Contribute to Real Compilers** (LLVM, GCC, Rust, etc.)

### Next Steps:

**Immediate**:
- Add more optimizations (inlining, loop unrolling)
- Implement native code generation (x86-64)
- Add garbage collection
- Support more language features (structs, arrays)

**Advanced**:
- Contribute to LLVM
- Build a JIT compiler
- Implement a DSL (Domain-Specific Language)
- Read advanced compiler papers
- Take a graduate-level compilers course

**Career**:
- Apply to compiler teams (LLVM, GCC, V8, etc.)
- Build language tools (linters, formatters, refactoring tools)
- Work on static analysis
- Research in programming languages

---

## 📞 Getting Help

### When Stuck:

1. **Read the Documentation**
   - ADRs explain design decisions
   - LLVM docs explain concepts
   - Checkpoints have exercises with solutions

2. **Debug Systematically**
   - Use GDB/LLDB
   - Add assertions
   - Write minimal failing test case

3. **Compare with LLVM**
   - Look at equivalent LLVM code
   - See how they solve the problem

4. **Ask for Help**
   - GitHub Discussions
   - LLVM Discourse (for general compiler questions)
   - Stack Overflow (tag: llvm, compiler-construction)

### Resources:
- **LLVM Discourse**: https://discourse.llvm.org
- **LLVM Documentation**: https://llvm.org/docs/
- **Compiler Explorer**: https://godbolt.org (see generated code)

---

## ✅ Pre-Flight Checklist

Before starting Phase 1, make sure:

- [ ] I've read README.md
- [ ] I've read this document (GET_STARTED.md)
- [ ] I've skimmed MINI_LLVM_LEARNING_GUIDE.md
- [ ] I've set up my development environment
- [ ] I've tried `clang -S -emit-llvm` to see LLVM IR
- [ ] I've allocated 10-15 hours/week for this project
- [ ] I understand this is an 8-10 week commitment
- [ ] I'm ready to learn by building!

---

## 🚀 Ready to Start!

If you've checked all the boxes above, you're ready to begin!

**Your first task**:
1. Open `PHASED_IMPLEMENTATION.md`
2. Read the Phase 1, Commit 1.1 section
3. Create a new branch: `git checkout -b phase1/basic-lexer`
4. Start coding! 🎉

**Remember**:
- Learn by doing
- Test incrementally
- Document your decisions
- Compare with LLVM
- Have fun!

---

**Good luck on your compiler journey!** 🚀

You're about to understand how programming languages work at the deepest level.
It's challenging, but incredibly rewarding!

---

## Quick Reference Card

```bash
# Build
cmake .. && make

# Test
make test

# Run compiler
./mini-llvm examples/hello.c

# Compare with LLVM
clang -S -emit-llvm examples/hello.c -o hello-llvm.ll
./mini-llvm -emit-ir examples/hello.c -o hello-mini.ll
diff hello-llvm.ll hello-mini.ll

# Debug
gdb ./mini-llvm
(gdb) break main
(gdb) run examples/hello.c
```

---

**Now go build a compiler!** 💪
