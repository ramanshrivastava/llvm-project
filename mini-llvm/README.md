# Mini-LLVM: A Learning-Focused Compiler Framework

> **Learn compiler internals by building a simplified LLVM from scratch**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![C++](https://img.shields.io/badge/language-C++17-orange.svg)](https://en.cppreference.com/w/cpp/17)
[![LLVM](https://img.shields.io/badge/inspired%20by-LLVM%2018-red.svg)](https://llvm.org)

---

## 🎯 Project Vision

**Mini-LLVM** is an educational compiler framework that teaches modern compiler architecture by implementing a simplified version of [LLVM](https://llvm.org). Unlike production compilers, we prioritize **learning and clarity** over performance and feature completeness.

### What Makes This Different?

✅ **Historically Grounded**: Each commit maps to LLVM's 20-year evolution
✅ **Reasoning-Based**: Every design decision documented with ADRs (Architecture Decision Records)
✅ **Hands-On Learning**: Exercises, checkpoints, and debugging challenges
✅ **Production Comparison**: Side-by-side with real LLVM code
✅ **Incremental Building**: Each commit is a working, testable state

---

## 📚 Learning Path

```
Week 1-2: Frontend (Lexer, Parser, AST)
    ↓
Week 2-3: IR Builder (SSA construction, type system)
    ↓
Week 3-4: Analysis (CFG, dominators, use-def chains)
    ↓
Week 4-5: Optimization (constant folding, DCE, CSE, Mem2Reg)
    ↓
Week 5-6: Backend (Interpreter or simple code generator)
    ↓
Week 7+: Advanced (LICM, inlining, vectorization)
```

**Total Time**: 8-10 weeks part-time (~80-100 hours)
**Total Code**: ~12,500 lines of C++

---

## 🏗️ Architecture Overview

```
┌─────────────┐
│ Source Code │  (C-like language)
└──────┬──────┘
       │
       ▼
  ┌─────────┐
  │  Lexer  │  (Tokenization)
  └────┬────┘
       │
       ▼
  ┌─────────┐
  │ Parser  │  (AST construction)
  └────┬────┘
       │
       ▼
  ┌─────────┐
  │   AST   │  (Abstract Syntax Tree)
  └────┬────┘
       │
       ▼
  ┌───────────┐
  │ IR Builder│  (SSA construction)
  └─────┬─────┘
        │
        ▼
  ┌──────────┐
  │ LLVM IR  │  (Intermediate Representation)
  └────┬─────┘
       │
       ▼
  ┌─────────────┐
  │  Analysis   │  (CFG, dominators, loops)
  └──────┬──────┘
         │
         ▼
  ┌──────────────┐
  │ Optimization │  (Transforms: DCE, CSE, etc.)
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │   Backend    │  (Interpreter or codegen)
  └──────┬───────┘
         │
         ▼
  ┌────────────┐
  │ Execution  │
  └────────────┘
```

---

## 📁 Project Structure

```
mini-llvm/
├── README.md                      # This file
├── MINI_LLVM_LEARNING_GUIDE.md   # Comprehensive technical guide
├── HISTORICAL_TIMELINE.md         # LLVM history mapped to our phases
├── PHASED_IMPLEMENTATION.md       # Detailed commit-by-commit plan
│
├── docs/
│   ├── ADR_TEMPLATE.md           # Template for decision records
│   ├── CHECKPOINT_TEMPLATE.md    # Template for phase checkpoints
│   │
│   ├── adrs/                     # Architecture Decision Records
│   │   ├── 001-ssa-ir-design.md
│   │   ├── 002-cfg-construction.md
│   │   └── ...
│   │
│   ├── comparisons/              # Mini-LLVM vs Real LLVM
│   │   ├── ir-comparison.md
│   │   └── optimization-comparison.md
│   │
│   ├── checkpoints/              # Learning checkpoints per phase
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   └── ...
│   │
│   └── references/               # External resources
│       ├── llvm-commits.md       # Key LLVM commits
│       ├── papers.md             # Research papers
│       └── peps.md               # Relevant PEPs (if any)
│
├── src/
│   ├── frontend/                 # Lexer, Parser, AST
│   │   ├── Lexer.h
│   │   ├── Lexer.cpp
│   │   ├── Parser.h
│   │   ├── Parser.cpp
│   │   ├── AST.h
│   │   └── CodeGen.cpp           # AST → IR
│   │
│   ├── ir/                       # IR representation
│   │   ├── Type.h
│   │   ├── Value.h
│   │   ├── Instruction.h
│   │   ├── BasicBlock.h
│   │   ├── Function.h
│   │   ├── Module.h
│   │   └── IRBuilder.h
│   │
│   ├── analysis/                 # Analysis passes
│   │   ├── CFG.h
│   │   ├── Dominators.h
│   │   ├── LoopInfo.h
│   │   └── UseDefChain.h
│   │
│   ├── transforms/               # Optimization passes
│   │   ├── ConstantFold.cpp
│   │   ├── DCE.cpp               # Dead Code Elimination
│   │   ├── CSE.cpp               # Common Subexpression Elimination
│   │   ├── Mem2Reg.cpp           # Memory to Register promotion
│   │   ├── LICM.cpp              # Loop-Invariant Code Motion
│   │   └── PassManager.h
│   │
│   ├── backend/                  # Code generation
│   │   ├── Bytecode.h
│   │   ├── Interpreter.cpp
│   │   └── [optional] X86CodeGen.cpp
│   │
│   └── main.cpp                  # Compiler driver
│
├── include/
│   └── mini-llvm/                # Public headers
│
├── tests/
│   ├── unit/                     # Unit tests per component
│   ├── integration/              # End-to-end tests
│   ├── benchmarks/               # Performance tests
│   └── exercises/                # Learning exercises
│
├── examples/                     # Example programs to compile
│   ├── 01-arithmetic.c
│   ├── 02-functions.c
│   ├── 03-loops.c
│   ├── 04-fibonacci.c
│   └── ...
│
├── tools/
│   ├── visualizer/               # Bytecode/IR visualizer
│   ├── debugger/                 # Step-through debugger
│   └── profiler/                 # Performance profiler
│
└── CMakeLists.txt                # Build configuration
```

---

## 🚀 Quick Start

### Prerequisites

- **C++ Compiler**: GCC 9+ or Clang 10+ (C++17 support)
- **CMake**: 3.15+
- **Git**: For version control
- **Optional**: LLVM 18 installed for comparison

### Clone and Build

```bash
# Clone the repository
git clone <your-fork-url>
cd mini-llvm

# Create build directory
mkdir build && cd build

# Configure and build
cmake ..
make -j$(nproc)

# Run tests
make test

# Try the compiler!
./mini-llvm ../examples/01-arithmetic.c
```

### Hello World

```c
// examples/hello.c
int main() {
  return 42;
}
```

```bash
# Compile and run
./mini-llvm examples/hello.c
# Output: Program returned: 42
```

---

## 📖 Learning Resources

### Start Here
1. **[MINI_LLVM_LEARNING_GUIDE.md](MINI_LLVM_LEARNING_GUIDE.md)** - Technical deep-dive into compiler architecture
2. **[HISTORICAL_TIMELINE.md](HISTORICAL_TIMELINE.md)** - LLVM's evolution mapped to our phases
3. **[PHASED_IMPLEMENTATION.md](PHASED_IMPLEMENTATION.md)** - Detailed commit plan

### During Development
- **ADRs** (`docs/adrs/`) - Understand why we made each design decision
- **Checkpoints** (`docs/checkpoints/`) - Self-assessment quizzes after each phase
- **Comparisons** (`docs/comparisons/`) - How we differ from real LLVM

### Reference Materials
- **LLVM Source**: `/home/user/llvm-project/llvm/` (for comparison)
- **LLVM Docs**: https://llvm.org/docs/
- **Papers**: See `docs/references/papers.md`

---

## 🎓 What You'll Learn

### Phase 1: Frontend (Weeks 1-2)
**Skills**:
- Lexical analysis (tokenization)
- Recursive descent parsing
- Abstract Syntax Tree construction
- Language design trade-offs

**LLVM Equivalent**: Clang's frontend (`/home/user/llvm-project/clang/lib/Parse/`)

---

### Phase 2: IR Builder (Weeks 2-3)
**Skills**:
- Static Single Assignment (SSA) form
- Type systems in compilers
- IR design principles
- Code generation from AST

**LLVM Equivalent**: LLVM IR (`/home/user/llvm-project/llvm/lib/IR/`)

**Key Concepts**:
- Why SSA simplifies optimization
- How phi nodes work
- Type safety in IR

---

### Phase 3: Analysis (Weeks 3-4)
**Skills**:
- Control Flow Graph (CFG) construction
- Dominator tree algorithms
- Use-def chain analysis
- Loop detection

**LLVM Equivalent**: Analysis passes (`/home/user/llvm-project/llvm/lib/Analysis/`)

**Key Concepts**:
- What dominance means
- Why analysis enables optimization
- Graph algorithms in compilers

---

### Phase 4: Optimization (Weeks 4-5)
**Skills**:
- Constant folding
- Dead code elimination
- Common subexpression elimination
- Mem2Reg (SSA construction)

**LLVM Equivalent**: Transform passes (`/home/user/llvm-project/llvm/lib/Transforms/`)

**Key Concepts**:
- How optimizations compose
- Why Mem2Reg is critical
- Trade-offs in optimization

---

### Phase 5: Backend (Weeks 5-6)
**Skills**:
- Bytecode design
- Stack-based virtual machines
- Instruction selection
- Runtime systems

**LLVM Equivalent**: CodeGen (`/home/user/llvm-project/llvm/lib/CodeGen/`)

**Key Concepts**:
- Interpreter vs. JIT vs. native compilation
- Calling conventions
- Memory management

---

### Phase 6: Advanced (Weeks 7+)
**Skills**:
- Loop optimizations (LICM, unrolling)
- Function inlining
- Vectorization
- Native code generation (optional)

**LLVM Equivalent**: Advanced optimizations

---

## 🧪 Testing Strategy

### Unit Tests
```bash
# Test individual components
make test-lexer
make test-parser
make test-ir-builder
make test-optimizations
```

### Integration Tests
```bash
# End-to-end compilation tests
make test-integration

# Run specific example
./mini-llvm examples/fibonacci.c
```

### Comparison with LLVM
```bash
# Generate IR with our compiler
./mini-llvm -emit-ir examples/test.c -o test-mini.ll

# Generate IR with LLVM
clang -S -emit-llvm examples/test.c -o test-llvm.ll

# Compare
diff test-mini.ll test-llvm.ll
```

---

## 🔧 Development Workflow

### Commit Message Format
```
[Phase X.Y] Title - Historical Context (LLVM Year)

Brief description of what this commit implements.

Historical Context: This mirrors LLVM's [feature] added in [year]
LLVM Reference: /home/user/llvm-project/[file]:[lines]
Research Paper: [if applicable]

Design Decisions:
- Decision 1: [rationale]
- Decision 2: [rationale]

Learning Outcomes:
1. Understand [concept]
2. See how [feature] works

See docs/adrs/ADR-XXX.md for full decision record.
```

### Before Each Commit
- [ ] Code compiles without warnings
- [ ] Tests pass
- [ ] ADR updated (if design decision)
- [ ] Comments explain why, not what
- [ ] Commit message is detailed

---

## 📊 Progress Tracking

### Phase Completion Checklist

- [ ] **Phase 1: Frontend** (~2,500 lines)
  - [ ] Lexer (tokenization)
  - [ ] Parser (expressions, statements, functions)
  - [ ] AST representation
  - [ ] AST printer/visualizer
  - [ ] All unit tests pass
  - [ ] Checkpoint completed

- [ ] **Phase 2: IR Builder** (~2,000 lines)
  - [ ] Type system
  - [ ] IR instructions
  - [ ] Basic blocks and functions
  - [ ] IRBuilder API
  - [ ] AST → IR code generation
  - [ ] All unit tests pass
  - [ ] Checkpoint completed

- [ ] **Phase 3: Analysis** (~1,500 lines)
  - [ ] CFG construction
  - [ ] Dominator tree
  - [ ] Use-def chains
  - [ ] Loop detection
  - [ ] All unit tests pass
  - [ ] Checkpoint completed

- [ ] **Phase 4: Optimization** (~2,000 lines)
  - [ ] Constant folding
  - [ ] Dead code elimination
  - [ ] Common subexpression elimination
  - [ ] Mem2Reg pass
  - [ ] Pass manager
  - [ ] All unit tests pass
  - [ ] Checkpoint completed

- [ ] **Phase 5: Backend** (~1,500 lines)
  - [ ] Bytecode format
  - [ ] Interpreter
  - [ ] Function calls
  - [ ] Built-in functions
  - [ ] All integration tests pass
  - [ ] Checkpoint completed

- [ ] **Phase 6: Advanced** (~3,000+ lines)
  - [ ] Loop optimizations
  - [ ] Inlining
  - [ ] [Optional features]
  - [ ] All tests pass
  - [ ] Final checkpoint completed

---

## 🤝 Contributing

This is a learning project, but contributions are welcome!

**How to Contribute**:
1. Follow the existing structure
2. Add ADRs for design decisions
3. Include tests for new features
4. Update documentation
5. Reference LLVM equivalents

**Areas for Contribution**:
- More example programs
- Better visualization tools
- Additional optimization passes
- Native code generation backends
- Improved error messages
- Performance benchmarks

---

## 📚 Recommended Reading

### Essential
1. **"Engineering a Compiler"** (Cooper & Torczon)
   - Ch. 5: Intermediate Representations
   - Ch. 8-9: Optimization

2. **"Modern Compiler Implementation"** (Appel)
   - Ch. 19: SSA Form

3. **LLVM Documentation**
   - [LLVM Language Reference](https://llvm.org/docs/LangRef.html)
   - [Writing an LLVM Pass](https://llvm.org/docs/WritingAnLLVMPass.html)

### Research Papers
- **SSA**: Cytron et al. (1991) - "Efficiently Computing Static Single Assignment Form"
- **Dominators**: Lengauer & Tarjan (1979) - "A Fast Algorithm for Finding Dominators"
- **LLVM**: Lattner & Adve (2004) - "LLVM: A Compilation Framework for Lifelong Program Analysis"

---

## 🎯 Learning Goals

By the end of this project, you will:

✅ **Understand** how modern compilers work
✅ **Appreciate** the complexity of production compilers
✅ **Read** LLVM source code with confidence
✅ **Explain** SSA form, dominators, and CFG analysis
✅ **Implement** classic compiler optimizations
✅ **Design** intermediate representations
✅ **Debug** complex compiler issues
✅ **Compare** different compiler architectures

**Transferable to**:
- GCC, Rust compiler, Swift compiler (all use similar techniques)
- Program analysis tools (static analyzers, refactoring tools)
- JIT compilers (V8, HotSpot, PyPy)
- Domain-specific languages (DSLs)

---

## ⚖️ License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

Inspired by the [LLVM Project](https://llvm.org), which is also Apache 2.0 licensed.

---

## 🙏 Acknowledgments

- **LLVM Community**: For 20+ years of compiler innovation
- **Chris Lattner**: For creating LLVM
- **Academic Research**: For SSA, dominator algorithms, and optimization techniques
- **CPython Community**: For inspiring the educational approach

---

## 📞 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/your-repo/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-repo/discussions)
- **LLVM Discourse**: https://discourse.llvm.org (for LLVM-specific questions)

---

## 🗺️ Roadmap

### Current Status
- [x] Phase 1 design complete
- [ ] Phase 1 implementation
- [ ] Phase 2 design
- [ ] Phase 2 implementation
- [ ] ...

### Future Plans
- Native x86-64 code generation
- LLVM IR parser (read .ll files)
- LLVM bitcode support
- Debugger with breakpoints
- Interactive REPL
- JIT compilation

---

**Happy Compiler Building!** 🚀

*Remember: The goal is learning, not perfection. Build, break, debug, and most importantly, understand why things work!*

---

## Quick Links

- 📖 [Learning Guide](MINI_LLVM_LEARNING_GUIDE.md)
- 📅 [Historical Timeline](HISTORICAL_TIMELINE.md)
- 🔨 [Implementation Plan](PHASED_IMPLEMENTATION.md)
- 📝 [ADR Template](docs/ADR_TEMPLATE.md)
- ✅ [Checkpoint Template](docs/CHECKPOINT_TEMPLATE.md)
- 🔍 [LLVM Source Reference](/home/user/llvm-project/llvm/)
