# Mini-LLVM Learning Guide
## Historically-Grounded, Reasoning-Based Compiler Framework

**Based on LLVM Project Codebase Analysis**

---

## Quick Reference

### What's in LLVM
- **Total Code**: ~955,000 lines of C++ (lib directory alone)
- **Main Components**: 6 (Frontend, IR, Analysis, Transforms, CodeGen, Runtime)
- **IR Instructions**: 60+ opcodes
- **Optimization Passes**: 200+ transformations
- **Target Architectures**: 15+ backends (X86, ARM, RISC-V, etc.)
- **Type System**: Static types, SSA form, unlimited virtual registers

### What Your Mini Version Should Have
- **Target Size**: 8,000-15,000 lines of C++
- **Core Instructions**: ~25 opcodes
- **Basic Types**: 4-5 (i32, i64, float, pointer, void)
- **Optimization Passes**: 5-8 essential passes
- **Target**: Single simplified backend (or interpreter)
- **Memory**: Simple malloc/free, GC optional

---

## Architecture Overview

```
Source Code (C-like)
         ↓
    FRONTEND/LEXER      (500-800 lines)
         ↓
    PARSER              (1,000-1,500 lines)
         ↓
    AST
         ↓
    IR BUILDER          (1,500-2,500 lines)
  ├─ Type System
  ├─ SSA Construction
  └─ IR Instructions
         ↓
    LLVM IR (in-memory)
         ↓
    ANALYSIS PASSES     (1,000-1,500 lines)
  ├─ Dominator Tree
  ├─ CFG Analysis
  └─ Use-Def Chains
         ↓
    OPTIMIZATION PASSES (2,000-3,000 lines)
  ├─ Constant Folding
  ├─ Dead Code Elimination
  ├─ Common Subexpression Elimination
  ├─ Mem2Reg (SSA construction)
  └─ Loop Optimizations
         ↓
    BACKEND/CODEGEN     (2,000-4,000 lines)
  ├─ Instruction Selection
  ├─ Register Allocation
  └─ Code Emission
         ↓
    Machine Code / Bytecode
```

---

## Component Design Details

### 1. FRONTEND/LEXER (500-800 lines)

**Purpose**: Convert source text → token stream

**Tokens to recognize**:
- **KEYWORDS**: int, float, if, else, while, for, return, struct, etc.
- **IDENTIFIERS**: variable names, function names
- **LITERALS**: integers (42), floats (3.14), strings ("hello")
- **OPERATORS**: +, -, *, /, =, ==, !=, <, >, <=, >=, &&, ||
- **DELIMITERS**: (, ), {, }, [, ], ;, ,, .

**Simplified Implementation**:
```cpp
enum TokenType {
  TOK_EOF, TOK_IDENTIFIER, TOK_NUMBER,
  TOK_IF, TOK_ELSE, TOK_WHILE, TOK_RETURN,
  TOK_PLUS, TOK_MINUS, TOK_STAR, TOK_SLASH,
  // ...
};

struct Token {
  TokenType type;
  std::string lexeme;
  int line, column;
};

class Lexer {
  std::string source;
  size_t pos = 0;

public:
  Token nextToken();
  char peek();
  char advance();
};
```

**Key function**: `nextToken() → Token`

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Lex/Lexer.cpp` (~3,000 lines)

---

### 2. PARSER (1,000-1,500 lines)

**Purpose**: Convert tokens → Abstract Syntax Tree (AST)

**Parse top-level constructs**:
- **Module** → translation unit
- **FunctionDecl** → `int foo(int x, int y) { ... }`
- **VarDecl** → `int x = 10;`
- **Statement types**:
  - IfStmt → `if (cond) { ... } else { ... }`
  - WhileStmt → `while (cond) { ... }`
  - ReturnStmt → `return expr;`
  - ExprStmt → `foo();`
- **Expression types**:
  - BinaryExpr → `a + b`
  - UnaryExpr → `-x`, `!flag`
  - CallExpr → `foo(1, 2)`
  - VarRef → variable reference

**AST Structure**:
```cpp
class ASTNode {
public:
  virtual ~ASTNode() = default;
};

class Expr : public ASTNode {
public:
  Type *type;  // Type of this expression
};

class BinaryExpr : public Expr {
  Expr *lhs, *rhs;
  BinaryOp op;
};

class FunctionDecl : public ASTNode {
  std::string name;
  std::vector<VarDecl*> params;
  Stmt *body;
  Type *returnType;
};
```

**Key functions**:
- `parseModule() → Module*`
- `parseFunction() → FunctionDecl*`
- `parseExpression() → Expr*`
- `parseStatement() → Stmt*`

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Parse/Parser.cpp` (~2,000 lines)

---

### 3. LLVM IR BUILDER (1,500-2,500 lines)

**Purpose**: Walk AST, generate LLVM IR in SSA form

**Core IR Concepts**:

**SSA (Static Single Assignment)**:
```llvm
; Non-SSA style (registers assigned multiple times)
%x = add i32 1, 2
%x = mul i32 %x, 3    ; ILLEGAL in SSA!

; SSA style (each value assigned once)
%1 = add i32 1, 2
%2 = mul i32 %1, 3
```

**Type System**:
```cpp
class Type {
public:
  enum TypeID {
    VoidTyID, IntegerTyID, FloatTyID,
    PointerTyID, ArrayTyID, FunctionTyID
  };
};

class IntegerType : public Type {
  unsigned bitWidth;  // 1, 8, 16, 32, 64
};

class PointerType : public Type {
  Type *elementType;
};
```

**IR Instructions (25 Essential Opcodes)**:

**Arithmetic**:
- `add`, `sub`, `mul`, `sdiv` (signed div), `udiv` (unsigned div)
- `fadd`, `fsub`, `fmul`, `fdiv` (floating point)
- `srem`, `urem` (remainder)

**Memory**:
- `alloca` — allocate stack memory
- `load` — read from memory
- `store` — write to memory
- `getelementptr (gep)` — pointer arithmetic

**Control Flow**:
- `br` — unconditional branch
- `br i1 %cond, label %true, label %false` — conditional branch
- `ret` — return from function
- `switch` — multi-way branch

**Comparisons**:
- `icmp` (integer compare): `eq, ne, slt, sle, sgt, sge` (signed)
- `fcmp` (float compare): `oeq, one, olt, ole, ogt, oge`

**Function Calls**:
- `call` — invoke function

**Type Conversions**:
- `sext`, `zext` — sign/zero extend
- `trunc` — truncate
- `bitcast` — reinterpret bits
- `inttoptr`, `ptrtoint` — pointer conversions

**Phi Nodes** (SSA merge):
```llvm
entry:
  br i1 %cond, label %then, label %else

then:
  %x = add i32 1, 2
  br label %merge

else:
  %y = add i32 3, 4
  br label %merge

merge:
  %result = phi i32 [ %x, %then ], [ %y, %else ]
  ret i32 %result
```

**IR Generation Example**:
```cpp
// AST: if (x > 0) { return x; } else { return -x; }

class IRGenerator : public ASTVisitor {
  llvm::IRBuilder<> builder;
  llvm::Module *module;

  Value* visitIfStmt(IfStmt *stmt) {
    // Generate condition
    Value *cond = visit(stmt->condition);

    // Create basic blocks
    BasicBlock *thenBB = BasicBlock::Create(context, "then");
    BasicBlock *elseBB = BasicBlock::Create(context, "else");
    BasicBlock *mergeBB = BasicBlock::Create(context, "merge");

    // Branch
    builder.CreateCondBr(cond, thenBB, elseBB);

    // Then block
    builder.SetInsertPoint(thenBB);
    Value *thenVal = visit(stmt->thenBody);
    builder.CreateBr(mergeBB);

    // Else block
    builder.SetInsertPoint(elseBB);
    Value *elseVal = visit(stmt->elseBody);
    builder.CreateBr(mergeBB);

    // Merge block with phi node
    builder.SetInsertPoint(mergeBB);
    PHINode *phi = builder.CreatePHI(Type::getInt32Ty(context), 2);
    phi->addIncoming(thenVal, thenBB);
    phi->addIncoming(elseVal, elseBB);

    return phi;
  }
};
```

**Key Data Structures**:
```cpp
class Module {
  std::vector<Function*> functions;
  std::vector<GlobalVariable*> globals;
};

class Function {
  std::string name;
  FunctionType *type;
  std::vector<BasicBlock*> basicBlocks;
  std::vector<Argument*> arguments;
};

class BasicBlock {
  std::vector<Instruction*> instructions;
  Function *parent;
};

class Instruction : public Value {
  unsigned opcode;
  std::vector<Value*> operands;
  BasicBlock *parent;
};
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/IR/IRBuilder.cpp`
- `/home/user/llvm-project/llvm/lib/IR/Instructions.cpp`
- `/home/user/llvm-project/llvm/include/llvm/IR/IRBuilder.h`

---

### 4. ANALYSIS PASSES (1,000-1,500 lines)

**Purpose**: Analyze IR to enable optimizations

**Essential Analyses**:

**A. Control Flow Graph (CFG)**:
```cpp
class CFG {
  std::map<BasicBlock*, std::set<BasicBlock*>> predecessors;
  std::map<BasicBlock*, std::set<BasicBlock*>> successors;

  void buildCFG(Function *F);
  std::set<BasicBlock*> getPredecessors(BasicBlock *BB);
  std::set<BasicBlock*> getSuccessors(BasicBlock *BB);
};
```

**B. Dominator Tree**:
```cpp
// Block A dominates Block B if all paths to B go through A
class DominatorTree {
  std::map<BasicBlock*, BasicBlock*> immediateDominator;

  void compute(Function *F);
  bool dominates(BasicBlock *A, BasicBlock *B);
  BasicBlock* getIDom(BasicBlock *BB);
};
```

**C. Use-Def Chains**:
```cpp
class UseDefChain {
  std::map<Value*, std::set<Instruction*>> users;
  std::map<Instruction*, std::set<Value*>> operands;

  void analyze(Function *F);
  std::set<Instruction*> getUsers(Value *V);
};
```

**D. Loop Detection**:
```cpp
class LoopInfo {
  std::vector<Loop*> loops;

  void detectLoops(Function *F);
  bool isBackEdge(BasicBlock *from, BasicBlock *to);
};
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/Analysis/CFG.cpp`
- `/home/user/llvm-project/llvm/lib/Analysis/Dominators.cpp`
- `/home/user/llvm-project/llvm/lib/Analysis/LoopInfo.cpp`

---

### 5. OPTIMIZATION PASSES (2,000-3,000 lines)

**Purpose**: Transform IR to improve performance

**Essential Optimizations** (5-8 for MVP):

**A. Constant Folding**:
```cpp
// Before:
%1 = add i32 2, 3
%2 = mul i32 %1, 4

// After:
%1 = 5           ; Folded: 2 + 3
%2 = 20          ; Folded: 5 * 4
```

**B. Dead Code Elimination (DCE)**:
```cpp
// Before:
%1 = add i32 1, 2
%2 = mul i32 3, 4    ; Dead! Never used
ret i32 %1

// After:
%1 = add i32 1, 2
ret i32 %1
```

**C. Common Subexpression Elimination (CSE)**:
```cpp
// Before:
%1 = add i32 %x, %y
%2 = mul i32 %1, 2
%3 = add i32 %x, %y    ; Duplicate!
%4 = mul i32 %3, 3

// After:
%1 = add i32 %x, %y
%2 = mul i32 %1, 2
%4 = mul i32 %1, 3     ; Reuse %1
```

**D. Mem2Reg (Promote Memory to Registers)**:
```cpp
// Before:
%ptr = alloca i32
store i32 5, i32* %ptr
%val = load i32, i32* %ptr
ret i32 %val

// After (promote to SSA register):
ret i32 5
```

**E. Instruction Combining**:
```cpp
// Before:
%1 = mul i32 %x, 8
%2 = add i32 %1, %x

// After (strength reduction):
%1 = shl i32 %x, 3     ; x << 3 is faster than x * 8
%2 = add i32 %1, %x
```

**F. Loop-Invariant Code Motion (LICM)**:
```cpp
// Before:
loop:
  %c = add i32 10, 20    ; Loop invariant!
  %i = phi i32 [0, %entry], [%next, %loop]
  %val = mul i32 %c, %i
  %next = add i32 %i, 1
  br i1 %cond, label %loop, label %exit

// After:
%c = add i32 10, 20      ; Hoisted outside loop
loop:
  %i = phi i32 [0, %entry], [%next, %loop]
  %val = mul i32 %c, %i
  %next = add i32 %i, 1
  br i1 %cond, label %loop, label %exit
```

**Pass Structure**:
```cpp
class Pass {
public:
  virtual bool run(Function *F) = 0;  // Returns true if modified
};

class ConstantFoldingPass : public Pass {
  bool run(Function *F) override {
    bool changed = false;
    for (BasicBlock *BB : F->getBasicBlocks()) {
      for (Instruction *I : BB->getInstructions()) {
        if (Value *folded = tryFold(I)) {
          I->replaceAllUsesWith(folded);
          I->eraseFromParent();
          changed = true;
        }
      }
    }
    return changed;
  }
};

class PassManager {
  std::vector<Pass*> passes;

  void addPass(Pass *P) { passes.push_back(P); }

  void run(Module *M) {
    bool changed = true;
    while (changed) {  // Iterate to fixed point
      changed = false;
      for (Pass *P : passes) {
        for (Function *F : M->getFunctions()) {
          if (P->run(F)) changed = true;
        }
      }
    }
  }
};
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/ConstantFolding.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/DCE.cpp`
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/GVN.cpp` (CSE)
- `/home/user/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`

---

### 6. BACKEND/CODEGEN (2,000-4,000 lines)

**Purpose**: Convert LLVM IR → machine code (or bytecode)

**For Simplicity: Create an Interpreter Instead**

Rather than full native code generation (complex!), create a simple bytecode interpreter:

```cpp
enum Opcode {
  OP_ADD, OP_SUB, OP_MUL, OP_DIV,
  OP_LOAD, OP_STORE,
  OP_BRANCH, OP_BRANCH_IF,
  OP_CALL, OP_RET,
  // ...
};

struct BytecodeInstruction {
  Opcode op;
  int arg1, arg2, arg3;
};

class Interpreter {
  std::vector<int> stack;
  std::map<std::string, int> globals;

  void execute(std::vector<BytecodeInstruction> &code) {
    size_t pc = 0;  // Program counter

    while (pc < code.size()) {
      BytecodeInstruction &inst = code[pc];

      switch (inst.op) {
        case OP_ADD: {
          int b = stack.back(); stack.pop_back();
          int a = stack.back(); stack.pop_back();
          stack.push_back(a + b);
          break;
        }
        case OP_LOAD: {
          stack.push_back(globals[inst.arg1]);
          break;
        }
        case OP_BRANCH_IF: {
          int cond = stack.back(); stack.pop_back();
          if (cond) pc = inst.arg1 - 1;  // -1 because pc++ at end
          break;
        }
        // ... more opcodes
      }
      pc++;
    }
  }
};
```

**Alternative: Simplified Native CodeGen** (more complex):
- **Instruction Selection**: Map IR instructions to machine instructions
- **Register Allocation**: Assign virtual registers to physical registers
- **Code Emission**: Output assembly or machine code

**LLVM Reference**:
- `/home/user/llvm-project/llvm/lib/CodeGen/SelectionDAG/` (instruction selection)
- `/home/user/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.cpp` (register allocation)

---

### 7. TYPE SYSTEM (500-800 lines)

**Core Types**:

```cpp
class Type {
public:
  enum TypeID {
    VoidTyID,      // void
    IntegerTyID,   // i1, i8, i16, i32, i64
    FloatTyID,     // float (32-bit)
    DoubleTyID,    // double (64-bit)
    PointerTyID,   // T*
    ArrayTyID,     // [N x T]
    StructTyID,    // { T1, T2, ... }
    FunctionTyID,  // T (T1, T2, ...)
  };

  virtual TypeID getTypeID() const = 0;
  virtual unsigned getSize() const = 0;  // Size in bytes
  virtual std::string toString() const = 0;
};

class IntegerType : public Type {
  unsigned bitWidth;
public:
  IntegerType(unsigned width) : bitWidth(width) {}
  unsigned getBitWidth() const { return bitWidth; }
};

class PointerType : public Type {
  Type *elementType;
public:
  PointerType(Type *elem) : elementType(elem) {}
  Type* getElementType() const { return elementType; }
};

class FunctionType : public Type {
  Type *returnType;
  std::vector<Type*> paramTypes;
public:
  FunctionType(Type *ret, std::vector<Type*> params)
    : returnType(ret), paramTypes(params) {}
};
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/include/llvm/IR/Type.h`
- `/home/user/llvm-project/llvm/lib/IR/Type.cpp`

---

### 8. MEMORY MANAGEMENT (300-500 lines)

**Simple Approach**:

```cpp
class Value {
  unsigned refCount = 0;
public:
  void addRef() { refCount++; }
  void release() {
    if (--refCount == 0) delete this;
  }
};

class ValueHolder {
  Value *ptr;
public:
  ValueHolder(Value *p) : ptr(p) { if (ptr) ptr->addRef(); }
  ~ValueHolder() { if (ptr) ptr->release(); }
  // Copy/move constructors...
};
```

**For Phase 2**: Add arena allocator for IR objects

**LLVM Reference**: Uses `BumpPtrAllocator` for fast allocation

---

## Implementation Roadmap

### Phase 1: Frontend & AST (Week 1-2, ~2,500 lines)

**Commits**:
1. **Lexer for basic tokens**
2. **Parser for expressions**
3. **Parser for statements**
4. **Parser for functions**
5. **AST printer/visualizer**

**Test**: Parse simple C-like programs, print AST

---

### Phase 2: IR Builder (Week 2-3, ~2,000 lines)

**Commits**:
1. **Define IR types and values**
2. **Define IR instructions**
3. **IRBuilder for expressions**
4. **IRBuilder for control flow**
5. **SSA construction (phi nodes)**

**Test**: Generate LLVM IR for simple functions

---

### Phase 3: Analysis Passes (Week 3-4, ~1,500 lines)

**Commits**:
1. **CFG construction**
2. **Dominator tree**
3. **Use-def chains**
4. **Loop detection**

**Test**: Analyze IR, print analysis results

---

### Phase 4: Basic Optimizations (Week 4-5, ~2,000 lines)

**Commits**:
1. **Constant folding**
2. **Dead code elimination**
3. **Common subexpression elimination**
4. **Mem2Reg**

**Test**: Optimize simple programs, verify correctness

---

### Phase 5: Interpreter Backend (Week 5-6, ~1,500 lines)

**Commits**:
1. **IR to bytecode converter**
2. **Stack-based interpreter**
3. **Function calls and stack frames**
4. **Standard library (print, etc.)**

**Test**: Execute optimized programs

---

### Phase 6: Advanced Features (Phase 2+)

- More optimizations (inlining, loop unrolling)
- Better type system (structs, arrays)
- Native code generation (x86-64 subset)
- Garbage collection
- Debugging support (line info, breakpoints)

---

## Key Design Decisions

### 1. IR Format
**LLVM**: Three forms (in-memory, bitcode, assembly)
**Recommendation**: In-memory only (simpler)

### 2. SSA Construction
**LLVM**: Mem2Reg pass promotes allocas to registers
**Recommendation**: Generate SSA directly from AST

### 3. Type System
**LLVM**: Rich type system (vectors, metadata, etc.)
**Recommendation**: Basic types (int, float, pointer)

### 4. Backend
**LLVM**: Native code for 15+ architectures
**Recommendation**: Bytecode interpreter (simpler)

### 5. Optimization Strategy
**LLVM**: 200+ passes, complex pass manager
**Recommendation**: 5-8 essential passes

---

## File Organization

```
mini-llvm/
├── README.md
├── HISTORICAL_TIMELINE.md
├── docs/
│   ├── adrs/
│   │   ├── 001-ir-design.md
│   │   ├── 002-ssa-construction.md
│   │   └── ...
│   ├── comparisons/
│   │   ├── ir-comparison.md
│   │   └── optimization-comparison.md
│   ├── checkpoints/
│   │   ├── phase1-checkpoint.md
│   │   └── ...
│   └── references/
│       ├── llvm-commits.md
│       └── papers.md
├── src/
│   ├── frontend/
│   │   ├── Lexer.h/cpp       (500 lines)
│   │   ├── Parser.h/cpp      (1,200 lines)
│   │   └── AST.h/cpp         (800 lines)
│   ├── ir/
│   │   ├── Type.h/cpp        (600 lines)
│   │   ├── Value.h/cpp       (400 lines)
│   │   ├── Instruction.h/cpp (800 lines)
│   │   ├── BasicBlock.h/cpp  (300 lines)
│   │   ├── Function.h/cpp    (400 lines)
│   │   ├── Module.h/cpp      (300 lines)
│   │   └── IRBuilder.h/cpp   (1,000 lines)
│   ├── analysis/
│   │   ├── CFG.h/cpp         (400 lines)
│   │   ├── Dominators.h/cpp  (500 lines)
│   │   └── LoopInfo.h/cpp    (400 lines)
│   ├── transforms/
│   │   ├── ConstantFold.cpp  (400 lines)
│   │   ├── DCE.cpp           (300 lines)
│   │   ├── CSE.cpp           (500 lines)
│   │   ├── Mem2Reg.cpp       (600 lines)
│   │   └── PassManager.h/cpp (400 lines)
│   ├── backend/
│   │   ├── Bytecode.h/cpp    (500 lines)
│   │   └── Interpreter.cpp   (1,000 lines)
│   └── main.cpp              (300 lines)
├── include/
│   └── mini-llvm/
│       └── [headers]
├── tests/
│   ├── unit/
│   ├── integration/
│   └── benchmarks/
└── examples/
    ├── fibonacci.c
    ├── factorial.c
    └── ...
```

---

## Testing Strategy

**Unit Tests**:
- Lexer: Token generation
- Parser: AST construction
- IRBuilder: IR generation
- Passes: Transformation correctness

**Integration Tests**:
```c
// test1.c - Basic arithmetic
int main() {
  return 2 + 3 * 4;
}

// test2.c - Control flow
int abs(int x) {
  if (x < 0) return -x;
  return x;
}

// test3.c - Loops
int factorial(int n) {
  int result = 1;
  while (n > 1) {
    result = result * n;
    n = n - 1;
  }
  return result;
}
```

---

## Performance Expectations

**LLVM**: Highly optimized, production-quality
**Mini-LLVM**: Educational, correctness over performance

Focus on **learning compiler concepts**, not performance.

---

## Common Pitfalls

1. **SSA is tricky**: Phi node placement requires dominator analysis
2. **Type mismatches**: Ensure type safety in IR
3. **Memory management**: IR objects have complex ownership
4. **Pass ordering**: Some optimizations depend on others
5. **Testing**: Edge cases (empty functions, unreachable code)

---

## LLVM References (All Absolute Paths)

**To understand IR**:
- `/home/user/llvm-project/llvm/include/llvm/IR/Instructions.h`
- `/home/user/llvm-project/llvm/lib/IR/Instructions.cpp`
- `/home/user/llvm-project/llvm/docs/LangRef.rst`

**To understand IR Builder**:
- `/home/user/llvm-project/llvm/include/llvm/IR/IRBuilder.h`
- `/home/user/llvm-project/llvm/lib/IR/IRBuilder.cpp`

**To understand optimizations**:
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/`
- `/home/user/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`

**To understand analysis**:
- `/home/user/llvm-project/llvm/lib/Analysis/CFG.cpp`
- `/home/user/llvm-project/llvm/lib/Analysis/Dominators.cpp`

**To understand code generation**:
- `/home/user/llvm-project/llvm/lib/CodeGen/`

---

## Historical Evolution of LLVM

### 2000: Origins
- **Chris Lattner** starts LLVM as PhD research at UIUC
- Goal: Lifetime program analysis and transformation

### 2003: LLVM 1.0
- First public release
- GCC frontend integration
- Basic optimization passes

### 2005: Apple Adoption
- Apple hires Chris Lattner
- Used for OpenGL shader compilation

### 2007: Clang Project Begins
- Modern C/C++/Objective-C compiler
- Better diagnostics than GCC

### 2012: LLVM 3.0
- Mature optimizer
- Multiple backends (X86, ARM, etc.)

### 2013: GCC Compatibility
- Clang reaches feature parity with GCC

### 2019: LLVM 9.0
- New pass manager
- Better optimization pipeline

### 2024: LLVM 18.0+
- Advanced optimizations
- MLIR integration
- GPU support

---

## Good Luck!

Building a compiler is challenging but incredibly rewarding. You'll gain deep understanding of:
- **Program representation** (AST, IR, SSA)
- **Optimization techniques** (CSE, DCE, inlining)
- **Control flow analysis** (CFG, dominators, loops)
- **Code generation** (instruction selection, register allocation)

**Start small, test often, learn deeply!** 🚀

---

## Appendix: Quick Command Reference

```bash
# Build LLVM (takes ~1 hour)
cmake -S llvm -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build

# Run LLVM tools
build/bin/clang -S -emit-llvm example.c -o example.ll  # Generate IR
build/bin/opt -passes=mem2reg example.ll -S            # Optimize IR
build/bin/llc example.ll -o example.s                   # Generate assembly
build/bin/lli example.ll                                # Interpret IR

# Analyze IR
build/bin/opt -passes=print-cfg example.ll              # Print CFG
build/bin/opt -passes=print-dom-info example.ll         # Print dominators
```

---

**Total Estimated Size**: ~10,000 lines of well-documented C++ code
**Learning Time**: 6-8 weeks for MVP, lifetime of compiler knowledge!
