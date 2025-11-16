# Mini-LLVM Compiler Infrastructure Design Guide
## Based on LLVM Codebase Analysis

---

## 📊 Quick Reference

### What's in LLVM
- **Total Code**: ~3,000,000+ lines of C++
- **Main Components**: 5 major (IR, Transforms, CodeGen, Target, Frontend)
- **IR Instructions**: 60+ opcodes
- **Optimization Passes**: 200+ passes
- **Target Architectures**: 20+ (x86, ARM, RISC-V, etc.)
- **Type System**: Rich (integers, floats, pointers, vectors, structs, etc.)

### What Your Mini Version Should Have
- **Target Size**: 10,000-20,000 lines of C++
- **Core IR Instructions**: ~20-30 opcodes
- **Basic Passes**: 5-10 optimization passes
- **Type System**: 4-5 basic types (i32, i64, float, pointer, function)
- **Target**: One architecture (toy or simplified x86-64)
- **Memory**: Simple allocation (no complex GC)

---

## 🏗️ Architecture Overview

```
Source Code (Kaleidoscope-like)
         ↓
    LEXER               (500-800 lines)
         ↓
    PARSER              (1,000-1,500 lines)
         ↓
    AST
         ↓
    IR GENERATOR        (1,500-2,000 lines)
  ├─ Type System
  ├─ Instruction Builder
  └─ Module/Function Builder
         ↓
    LLVM IR
         ↓
    OPTIMIZATION PASSES (2,000-4,000 lines)
  ├─ Dead Code Elimination
  ├─ Constant Folding
  ├─ Instruction Combining
  ├─ Common Subexpression Elimination
  └─ Control Flow Simplification
         ↓
    Optimized IR
         ↓
    CODE GENERATOR      (3,000-5,000 lines)
  ├─ Instruction Selection
  ├─ Register Allocation
  ├─ Code Emission
  └─ Assembly Output
         ↓
    Machine Code / Assembly
```

---

## 📚 Component Design Details

### 1. LEXER (500-800 lines)
**Purpose**: Convert source text → token stream

**Tokens to recognize**:
- **IDENTIFIERS**: Variable and function names
- **NUMBERS**: Integer and floating-point literals
- **KEYWORDS**: `def`, `extern`, `if`, `then`, `else`, `for`, `in`, `return`
- **OPERATORS**: `+`, `-`, `*`, `/`, `<`, `>`, `==`, `!=`, `=`
- **DELIMITERS**: `(`, `)`, `,`, `;`
- **COMMENTS**: `#` single-line comments

**Simplified Implementation**:
```cpp
enum Token {
    tok_eof = -1,
    tok_def = -2,
    tok_extern = -3,
    tok_identifier = -4,
    tok_number = -5,
    tok_if = -6,
    tok_then = -7,
    tok_else = -8,
    // ... other tokens
};

class Lexer {
    std::string source;
    int pos;

public:
    int gettok();  // Main tokenization function
    std::string getIdentifier();
    double getNumber();
};
```

**Reference**: `/home/user/llvm-project/llvm/examples/Kaleidoscope/Chapter2/`

---

### 2. PARSER (1,000-1,500 lines)
**Purpose**: Convert tokens → Abstract Syntax Tree (AST)

**AST Node Types**:

**Expressions**:
- `NumberExpr` → Numeric constant
- `VariableExpr` → Variable reference
- `BinaryExpr` → Binary operations (a + b)
- `CallExpr` → Function calls
- `IfExpr` → Conditional expressions

**Statements**:
- `PrototypeAST` → Function signature
- `FunctionAST` → Function definition

**Example Structure**:
```cpp
class ExprAST {
public:
    virtual ~ExprAST() = default;
    virtual llvm::Value* codegen() = 0;
};

class NumberExprAST : public ExprAST {
    double Val;
public:
    NumberExprAST(double Val) : Val(Val) {}
    llvm::Value* codegen() override;
};

class BinaryExprAST : public ExprAST {
    char Op;
    std::unique_ptr<ExprAST> LHS, RHS;
public:
    BinaryExprAST(char Op, std::unique_ptr<ExprAST> LHS,
                  std::unique_ptr<ExprAST> RHS)
        : Op(Op), LHS(std::move(LHS)), RHS(std::move(RHS)) {}
    llvm::Value* codegen() override;
};
```

**Parsing Strategy**:
- Recursive descent parsing
- Operator precedence climbing
- Simple error recovery

**Key Functions**:
- `ParseExpression()` → Parse full expression
- `ParsePrimary()` → Parse primary expressions (numbers, identifiers)
- `ParseBinOpRHS()` → Parse binary operation right-hand side
- `ParsePrototype()` → Parse function signature
- `ParseDefinition()` → Parse function definition

**Reference**: `/home/user/llvm-project/llvm/examples/Kaleidoscope/Chapter3/`

---

### 3. IR GENERATOR (1,500-2,000 lines)
**Purpose**: Walk AST, emit LLVM IR instructions

#### **LLVM IR Basics**

**20-30 Essential IR Instructions**:

**Arithmetic**:
- `add` → Integer addition
- `fadd` → Floating-point addition
- `sub`, `fsub` → Subtraction
- `mul`, `fmul` → Multiplication
- `sdiv`, `fdiv` → Division
- `srem`, `frem` → Remainder

**Memory**:
- `alloca` → Stack allocation
- `load` → Load from memory
- `store` → Store to memory
- `getelementptr` (GEP) → Address calculation

**Control Flow**:
- `br` → Unconditional branch
- `br i1 <cond>, label <true>, label <false>` → Conditional branch
- `ret` → Return from function
- `phi` → PHI node (SSA form)

**Comparison**:
- `icmp` → Integer comparison (eq, ne, slt, sle, sgt, sge)
- `fcmp` → Float comparison (oeq, one, olt, ole, ogt, oge)

**Function Calls**:
- `call` → Function invocation

**Type Conversions**:
- `zext` → Zero extend
- `sext` → Sign extend
- `trunc` → Truncate
- `sitofp` → Signed int to float
- `fptosi` → Float to signed int

#### **IR Structure**

```cpp
// Example: Generate IR for "a + b"
llvm::Value* BinaryExprAST::codegen() {
    llvm::Value *L = LHS->codegen();
    llvm::Value *R = RHS->codegen();

    if (!L || !R)
        return nullptr;

    switch (Op) {
    case '+':
        return Builder.CreateFAdd(L, R, "addtmp");
    case '-':
        return Builder.CreateFSub(L, R, "subtmp");
    case '*':
        return Builder.CreateFMul(L, R, "multmp");
    case '/':
        return Builder.CreateFDiv(L, R, "divtmp");
    case '<':
        L = Builder.CreateFCmpULT(L, R, "cmptmp");
        // Convert bool to double
        return Builder.CreateUIToFP(L,
            llvm::Type::getDoubleTy(TheContext), "booltmp");
    default:
        return LogErrorV("invalid binary operator");
    }
}
```

#### **Key LLVM Classes**:

```cpp
// Core IR building blocks
llvm::LLVMContext TheContext;          // Global LLVM context
llvm::IRBuilder<> Builder(TheContext); // IR builder for instructions
std::unique_ptr<llvm::Module> TheModule; // Module (compilation unit)

// Symbol table for variables
std::map<std::string, llvm::Value*> NamedValues;
```

**Reference**: `/home/user/llvm-project/llvm/lib/IR/` (~74,000 lines)

---

### 4. OPTIMIZATION PASSES (2,000-4,000 lines)

**Purpose**: Transform IR to improve performance

#### **5-10 Essential Passes**:

**1. Dead Code Elimination (DCE)**
- Remove instructions whose results are never used
- Remove unreachable basic blocks

```cpp
// Example: Detect dead code
for (BasicBlock &BB : F) {
    for (Instruction &I : BB) {
        if (I.use_empty() && !I.mayHaveSideEffects()) {
            I.eraseFromParent();  // Delete dead instruction
        }
    }
}
```

**2. Constant Folding**
- Evaluate constant expressions at compile time
- Example: `2 + 3` → `5`

```cpp
if (auto *CI1 = dyn_cast<ConstantInt>(LHS)) {
    if (auto *CI2 = dyn_cast<ConstantInt>(RHS)) {
        // Both operands are constants
        APInt Result = CI1->getValue() + CI2->getValue();
        return ConstantInt::get(CI1->getType(), Result);
    }
}
```

**3. Instruction Combining**
- Simplify instruction sequences
- Example: `x * 2` → `x << 1`

**4. Common Subexpression Elimination (CSE)**
- Eliminate redundant computations
- Example:
  ```
  a = b + c
  d = b + c  →  d = a
  ```

**5. Control Flow Simplification**
- Merge basic blocks
- Remove empty blocks
- Simplify conditional branches

**6. Mem2Reg (Memory to Register Promotion)**
- Promote stack allocations to SSA registers
- Example: `alloca` + `load`/`store` → SSA values

**7. Loop Invariant Code Motion (LICM)**
- Move loop-invariant computations outside loops

**8. Inlining**
- Replace function calls with function body (for small functions)

**9. Scalar Replacement of Aggregates (SROA)**
- Break down structs into individual scalars

**10. Global Value Numbering (GVN)**
- Advanced redundancy elimination

#### **Pass Infrastructure**:

```cpp
class Pass {
public:
    virtual bool runOnFunction(Function &F) = 0;
};

class DeadCodeElimination : public Pass {
public:
    bool runOnFunction(Function &F) override {
        bool Changed = false;
        // Implement DCE logic
        return Changed;
    }
};

// Pass manager
class PassManager {
    std::vector<std::unique_ptr<Pass>> Passes;
public:
    void addPass(std::unique_ptr<Pass> P) {
        Passes.push_back(std::move(P));
    }

    void run(Module &M) {
        for (auto &P : Passes) {
            for (Function &F : M) {
                P->runOnFunction(F);
            }
        }
    }
};
```

**Reference**: `/home/user/llvm-project/llvm/lib/Transforms/Scalar/` (~96,000 lines)

---

### 5. CODE GENERATOR (3,000-5,000 lines)

**Purpose**: Convert IR → Machine Code

#### **Three Main Phases**:

**Phase 1: Instruction Selection**
- Map IR instructions to target machine instructions
- Handle target-specific patterns

**Phase 2: Register Allocation**
- Assign virtual registers to physical registers
- Spill registers to memory if needed
- Use graph coloring or linear scan algorithm

**Phase 3: Code Emission**
- Generate final assembly or object code
- Handle relocations and symbols

#### **Simplified Toy Backend**:

For learning, we'll create a simple **Stack Machine** or **Toy Assembly**:

**Toy Assembly Instructions**:
```asm
; Stack machine instructions
PUSH <value>      ; Push value onto stack
POP <reg>         ; Pop stack into register
ADD               ; Pop two, add, push result
SUB               ; Pop two, subtract, push result
MUL               ; Pop two, multiply, push result
DIV               ; Pop two, divide, push result
LOAD <addr>       ; Load from memory
STORE <addr>      ; Store to memory
CALL <func>       ; Call function
RET               ; Return from function
JMP <label>       ; Jump to label
JZ <label>        ; Jump if zero
JNZ <label>       ; Jump if not zero
```

**Code Generation Example**:
```cpp
class ToyCodeGen {
    std::vector<std::string> Assembly;

public:
    void visitAdd(AddInst &I) {
        visit(I.getOperand(0));  // Generate code for left
        visit(I.getOperand(1));  // Generate code for right
        Assembly.push_back("ADD");
    }

    void visitStore(StoreInst &I) {
        visit(I.getValueOperand());
        Assembly.push_back("STORE " + getName(I.getPointerOperand()));
    }
};
```

**Alternative: x86-64 Subset**:
- Limited to a few registers (rax, rbx, rcx, rdx)
- Basic instructions (mov, add, sub, mul, call, ret, jmp, cmp, je, jne)
- No complex addressing modes

**Reference**: `/home/user/llvm-project/llvm/lib/CodeGen/` (~170,000 lines)

---

### 6. TYPE SYSTEM (500-1,000 lines)

**Purpose**: Represent and manipulate types

**Basic Types to Implement**:

```cpp
class Type {
public:
    enum TypeID {
        VoidTyID,
        IntegerTyID,
        FloatTyID,
        DoubleTyID,
        PointerTyID,
        FunctionTyID,
        StructTyID,
        ArrayTyID
    };

    virtual TypeID getTypeID() const = 0;
    virtual unsigned getBitWidth() const = 0;
};

class IntegerType : public Type {
    unsigned BitWidth;
public:
    IntegerType(unsigned NumBits) : BitWidth(NumBits) {}

    static IntegerType* get(LLVMContext &C, unsigned NumBits);
    unsigned getBitWidth() const override { return BitWidth; }
};

class PointerType : public Type {
    Type *ElementType;
public:
    PointerType(Type *ElTy) : ElementType(ElTy) {}

    Type* getElementType() const { return ElementType; }
};
```

**Type System Features**:
- Type checking during IR generation
- Type conversions (implicit and explicit)
- Function signatures with parameter types

**Reference**: `/home/user/llvm-project/llvm/include/llvm/IR/Type.h`

---

### 7. MEMORY MANAGEMENT (300-500 lines)

**Simple Approach for MVP**:
- Use C++ standard library (`std::unique_ptr`, `std::shared_ptr`)
- LLVM's own memory management (BumpPtrAllocator for fast allocation)
- No complex garbage collection needed

```cpp
class BumpPtrAllocator {
    std::vector<char*> Slabs;
    size_t CurrentOffset;

public:
    void* Allocate(size_t Size, size_t Alignment) {
        // Fast bump-pointer allocation
        if (CurrentOffset + Size > SlabSize) {
            allocateNewSlab();
        }
        void* Ptr = Slabs.back() + CurrentOffset;
        CurrentOffset += alignTo(Size, Alignment);
        return Ptr;
    }
};
```

---

## 🗓️ Implementation Roadmap

### **Phase 1: Lexer & Parser (Week 1-2, ~2,000 lines)**

**Goals**:
- Tokenize simple language (Kaleidoscope)
- Parse expressions and function definitions
- Build AST

**Test**: Parse `def fib(n) if n < 2 then 1 else fib(n-1) + fib(n-2)`

---

### **Phase 2: IR Generation (Week 2-3, +2,000 lines)**

**Goals**:
- Generate LLVM IR from AST
- Handle basic types (double, i32)
- Support function definitions and calls
- Implement control flow (if/then/else)

**Test**: Generate IR for Fibonacci function

**Example Output**:
```llvm
define double @fib(double %n) {
entry:
  %cmptmp = fcmp ult double %n, 2.0
  br i1 %cmptmp, label %then, label %else

then:
  ret double 1.0

else:
  %subtmp = fsub double %n, 1.0
  %calltmp = call double @fib(double %subtmp)
  %subtmp1 = fsub double %n, 2.0
  %calltmp2 = call double @fib(double %subtmp1)
  %addtmp = fadd double %calltmp, %calltmp2
  ret double %addtmp
}
```

---

### **Phase 3: Optimization Passes (Week 3-4, +2,500 lines)**

**Goals**:
- Implement Dead Code Elimination
- Implement Constant Folding
- Implement Basic Block Merging
- Create Pass Manager infrastructure

**Test**: Optimize generated IR, verify transformations

---

### **Phase 4: Code Generation (Week 4-6, +4,000 lines)**

**Goals**:
- Implement instruction selection for toy backend
- Simple register allocation (infinite virtual registers or fixed allocation)
- Emit assembly code

**Test**: Generate assembly for simple programs

---

### **Phase 5: Integration & Testing (Week 6-7, +1,000 lines)**

**Goals**:
- End-to-end compilation pipeline
- JIT execution (optional: use LLVM JIT)
- Comprehensive test suite

**Test**: Run complete programs

---

### **Phase 6: Advanced Features (Phase 2+)**

**Optional Extensions**:
- Structs and arrays
- Pointers and memory operations
- More optimization passes (CSE, LICM, GVN)
- Better error messages
- Debugging information (DWARF)

---

## 🎯 Key Design Decisions for Mini Version

### 1. **IR Design**
- **LLVM uses**: Full SSA form, complex type system
- **Recommendation**: Simplified SSA, basic types only

### 2. **Optimization Level**
- **LLVM uses**: O0, O1, O2, O3, Os with 200+ passes
- **Recommendation**: Single optimization level with 5-10 passes

### 3. **Target Backend**
- **LLVM supports**: 20+ architectures
- **Recommendation**: One toy backend or simplified x86-64

### 4. **Type System**
- **LLVM has**: Complex (vectors, structs, unions, etc.)
- **Recommendation**: 4-5 basic types (i32, i64, double, pointer, function)

### 5. **Memory Model**
- **LLVM uses**: Complex (alignment, address spaces)
- **Recommendation**: Simple memory model, basic alignment

### 6. **Error Handling**
- **LLVM uses**: Detailed diagnostics with source locations
- **Recommendation**: Simple error messages initially

### 7. **API Design**
- **LLVM provides**: Extensive C++ API
- **Recommendation**: Minimal API for learning purposes

---

## 📁 File Organization for Mini-LLVM

```
mini-llvm/
├── README.md                 # Project overview
├── LEARNING_GUIDE.md         # How to use for learning
├── HISTORICAL_TIMELINE.md    # Maps to LLVM history
│
├── docs/
│   ├── adrs/                 # Architecture Decision Records
│   │   ├── 001-ir-design.md
│   │   ├── 002-ssa-form.md
│   │   ├── 003-pass-infrastructure.md
│   │   └── ...
│   │
│   ├── comparisons/          # Mini vs Real LLVM
│   │   ├── ir-comparison.md
│   │   ├── passes-comparison.md
│   │   └── ...
│   │
│   ├── diagrams/             # Architecture diagrams
│   │   ├── pipeline.svg
│   │   ├── ir-structure.svg
│   │   └── ...
│   │
│   └── checkpoints/          # Learning checkpoints
│       ├── phase1-checkpoint.md
│       ├── phase2-checkpoint.md
│       └── ...
│
├── include/                  # Header files
│   ├── mini-llvm/
│   │   ├── IR/
│   │   │   ├── Type.h
│   │   │   ├── Value.h
│   │   │   ├── Instruction.h
│   │   │   ├── BasicBlock.h
│   │   │   ├── Function.h
│   │   │   └── Module.h
│   │   │
│   │   ├── Parser/
│   │   │   ├── Lexer.h
│   │   │   └── Parser.h
│   │   │
│   │   ├── Transforms/
│   │   │   ├── Pass.h
│   │   │   ├── PassManager.h
│   │   │   └── Passes/
│   │   │       ├── DCE.h
│   │   │       ├── ConstantFolding.h
│   │   │       └── ...
│   │   │
│   │   └── CodeGen/
│   │       ├── CodeGen.h
│   │       └── MachineInstr.h
│   │
│
├── lib/                      # Implementation files
│   ├── IR/                   # (1500 lines)
│   │   ├── Type.cpp
│   │   ├── Value.cpp
│   │   ├── Instruction.cpp
│   │   ├── BasicBlock.cpp
│   │   ├── Function.cpp
│   │   ├── Module.cpp
│   │   └── IRBuilder.cpp
│   │
│   ├── Parser/               # (2000 lines)
│   │   ├── Lexer.cpp
│   │   └── Parser.cpp
│   │
│   ├── Transforms/           # (2500 lines)
│   │   ├── PassManager.cpp
│   │   └── Passes/
│   │       ├── DCE.cpp
│   │       ├── ConstantFolding.cpp
│   │       ├── InstCombine.cpp
│   │       ├── CSE.cpp
│   │       └── CFGSimplification.cpp
│   │
│   └── CodeGen/              # (4000 lines)
│       ├── CodeGen.cpp
│       ├── InstructionSelection.cpp
│       ├── RegisterAllocation.cpp
│       └── AsmPrinter.cpp
│
├── tools/                    # Utilities
│   ├── mini-llc/             # Compiler driver
│   │   └── main.cpp
│   │
│   ├── mini-opt/             # Optimization tool
│   │   └── main.cpp
│   │
│   └── visualizer/           # IR visualizer
│       └── visualize.py
│
├── tests/                    # Test suite
│   ├── unit/                 # Unit tests
│   ├── integration/          # End-to-end tests
│   └── benchmarks/           # Performance tests
│
├── examples/                 # Example programs
│   ├── fibonacci.kal
│   ├── factorial.kal
│   ├── mandelbrot.kal
│   └── ...
│
└── CMakeLists.txt           # Build configuration
```

---

## 🧪 Testing Strategy

### **Unit Tests per Component**:
1. **Lexer**: Test tokenization
2. **Parser**: Test AST construction
3. **IR Generator**: Test IR output
4. **Passes**: Test transformations
5. **CodeGen**: Test assembly output

### **Integration Tests**:
1. Simple expressions
2. Function definitions and calls
3. Control flow (if/else, loops)
4. Optimization effects

### **Test Files**:
```python
# test1.kal - Basic arithmetic
def add(a b)
    a + b

# test2.kal - Fibonacci
def fib(n)
    if n < 2 then
        1
    else
        fib(n-1) + fib(n-2)

# test3.kal - Loops (if supported)
def sum(n)
    for i = 1, i < n, 1.0 in
        i

# test4.kal - External functions
extern sin(x)
extern cos(x)

def sincos(x)
    sin(x) + cos(x)
```

---

## ⚡ Performance Expectations

- **LLVM**: Highly optimized, production-ready
- **Mini-LLVM**: Educational, correctness over performance
- **Focus**: Understanding concepts, not raw speed

---

## 🚧 Common Pitfalls to Avoid

1. **Trying to implement full LLVM**
   - Start small, add features incrementally

2. **Complex type system from the start**
   - Begin with simple types, add complexity later

3. **Premature optimization**
   - Get it working first, optimize later

4. **Ignoring SSA form**
   - SSA is fundamental to modern compilers, understand it well

5. **Underestimating register allocation**
   - Start with simple allocation, can use infinite virtual registers

6. **Not testing incrementally**
   - Test each component thoroughly before moving forward

---

## 📖 References

All paths are to `/home/user/llvm-project/llvm`:

### **To understand Lexer/Parser**:
- `/home/user/llvm-project/llvm/examples/Kaleidoscope/Chapter2/`
- `/home/user/llvm-project/llvm/examples/Kaleidoscope/Chapter3/`

### **To understand IR**:
- `/home/user/llvm-project/llvm/include/llvm/IR/`
- `/home/user/llvm-project/llvm/lib/IR/`
- `/home/user/llvm-project/llvm/docs/LangRef.rst` (Language Reference)

### **To understand Passes**:
- `/home/user/llvm-project/llvm/include/llvm/Transforms/`
- `/home/user/llvm-project/llvm/lib/Transforms/Scalar/`
- `/home/user/llvm-project/llvm/lib/Transforms/IPO/`

### **To understand CodeGen**:
- `/home/user/llvm-project/llvm/include/llvm/CodeGen/`
- `/home/user/llvm-project/llvm/lib/CodeGen/`
- `/home/user/llvm-project/llvm/lib/Target/X86/` (Example target)

### **Tutorials**:
- Kaleidoscope Tutorial: `/home/user/llvm-project/llvm/docs/tutorial/MyFirstLanguageFrontend/`
- Official LLVM Documentation: https://llvm.org/docs/

---

## 🎓 Good Luck!

Building a compiler is one of the most rewarding projects in computer science. By building Mini-LLVM, you'll gain deep understanding of:
- Intermediate representations
- Static Single Assignment (SSA) form
- Optimization algorithms
- Code generation techniques
- The entire compilation pipeline

**Start small, test often, and gradually add features. The clarity you'll gain about compiler internals is invaluable!** 🚀
