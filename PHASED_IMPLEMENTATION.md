# Mini-LLVM Phased Implementation Guide
## Detailed Commit-by-Commit Roadmap with Historical Context

---

## Overview

Each phase builds incrementally on the previous one. Every commit should:
1. ✅ **Compile and run** (no broken states)
2. ✅ **Include tests** (unit + integration)
3. ✅ **Include ADR** (Architecture Decision Record)
4. ✅ **Reference LLVM** (point to equivalent code)
5. ✅ **Provide learning checkpoint** (questions, exercises)

---

## Phase 1: Frontend & AST (Weeks 1-2)

**Goal**: Parse C-like source code into Abstract Syntax Tree
**Historical Context**: LLVM 0.x (2000-2002), Clang project genesis
**Estimated Lines**: ~2,500 lines
**Estimated Time**: 10-15 hours

---

### Commit 1.1: Project Setup + Basic Lexer

**Branch**: `phase1/basic-lexer`

**What to Implement**:
```cpp
// src/frontend/Lexer.h
enum TokenType {
  TOK_EOF,
  TOK_NUMBER,      // 42, 3.14
  TOK_IDENTIFIER,  // foo, x, main
  TOK_PLUS,        // +
  TOK_MINUS,       // -
  TOK_STAR,        // *
  TOK_SLASH,       // /
  TOK_SEMICOLON,   // ;
};

struct Token {
  TokenType type;
  std::string lexeme;
  int line, column;
};

class Lexer {
  std::string source;
  size_t pos;
  int line, column;

public:
  Lexer(std::string src);
  Token nextToken();
  char peek();
  char advance();
  void skipWhitespace();
};
```

**Tests**:
```cpp
// Test: "42 + 3" → [NUMBER(42), PLUS, NUMBER(3), EOF]
// Test: "x * y" → [ID(x), STAR, ID(y), EOF]
```

**ADR**: `docs/adrs/001-lexer-design.md`
- **Decision**: Regex-free, hand-written lexer
- **Rationale**: Educational clarity, full control
- **Alternative**: Flex/Lex (less transparent)

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Lex/Lexer.cpp:450-600`

**Learning Checkpoint**:
- Question: Why do we track line/column numbers?
- Exercise: Add support for comments (`// ...`)
- Challenge: Implement string literals with escape sequences

**Estimated Lines**: 150 lines
**Time**: 2 hours

---

### Commit 1.2: Extend Lexer (Keywords, Operators)

**Branch**: `phase1/full-lexer`

**What to Add**:
```cpp
enum TokenType {
  // ... previous tokens
  TOK_INT, TOK_FLOAT, TOK_RETURN, TOK_IF, TOK_ELSE, TOK_WHILE,
  TOK_LPAREN, TOK_RPAREN,  // ( )
  TOK_LBRACE, TOK_RBRACE,  // { }
  TOK_EQ,      // ==
  TOK_NEQ,     // !=
  TOK_LT,      // <
  TOK_GT,      // >
  TOK_ASSIGN,  // =
};

// Add keyword recognition
std::map<std::string, TokenType> keywords = {
  {"int", TOK_INT},
  {"return", TOK_RETURN},
  {"if", TOK_IF},
  {"else", TOK_ELSE},
  {"while", TOK_WHILE},
};
```

**Tests**:
```cpp
// Test: "int x = 42;" → [INT, ID(x), ASSIGN, NUMBER(42), SEMICOLON, EOF]
// Test: "if (x == 5)" → [IF, LPAREN, ID(x), EQ, NUMBER(5), RPAREN, EOF]
```

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Lex/Lexer.cpp:800-1200`

**Learning Checkpoint**:
- Question: How do we distinguish keywords from identifiers?
- Exercise: Add `for` loop keyword
- Challenge: Handle floating-point literals (3.14, 1e-5)

**Estimated Lines**: +200 lines (total: 350)
**Time**: 2-3 hours

---

### Commit 1.3: Parser - Expressions

**Branch**: `phase1/expression-parser`

**What to Implement**:
```cpp
// src/frontend/AST.h
class Expr {
public:
  virtual ~Expr() = default;
};

class NumberExpr : public Expr {
  int value;
public:
  NumberExpr(int v) : value(v) {}
  int getValue() const { return value; }
};

class BinaryExpr : public Expr {
  Expr *lhs, *rhs;
  char op;  // '+', '-', '*', '/'
public:
  BinaryExpr(Expr *l, Expr *r, char o) : lhs(l), rhs(r), op(o) {}
};

class VarExpr : public Expr {
  std::string name;
public:
  VarExpr(std::string n) : name(n) {}
};

// src/frontend/Parser.h
class Parser {
  Lexer &lexer;
  Token currentToken;

  void advance() { currentToken = lexer.nextToken(); }
  bool match(TokenType type);

public:
  Parser(Lexer &lex);
  Expr* parseExpression();
  Expr* parsePrimary();      // Numbers, variables
  Expr* parseBinOpRHS(int precedence, Expr *lhs);
};
```

**Operator Precedence**:
```cpp
int getOpPrecedence(char op) {
  switch (op) {
    case '+': case '-': return 10;
    case '*': case '/': return 20;
    default: return -1;
  }
}
```

**Tests**:
```cpp
// Test: "2 + 3" → BinaryExpr(NumberExpr(2), NumberExpr(3), '+')
// Test: "x * 2 + 1" → BinaryExpr(BinaryExpr(VarExpr(x), NumberExpr(2), '*'), NumberExpr(1), '+')
```

**ADR**: `docs/adrs/002-precedence-climbing.md`
- **Decision**: Use precedence climbing for operator parsing
- **Rationale**: Simpler than Pratt parsing, handles precedence correctly
- **Alternative**: Separate functions per precedence level (verbose)

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Parse/ParseExpr.cpp:200-500`

**Learning Checkpoint**:
- Question: Why is operator precedence important?
- Exercise: Add modulo operator `%`
- Challenge: Implement unary operators (`-x`, `!x`)

**Estimated Lines**: +400 lines (total: 750)
**Time**: 3-4 hours

---

### Commit 1.4: Parser - Statements

**Branch**: `phase1/statement-parser`

**What to Add**:
```cpp
class Stmt {
public:
  virtual ~Stmt() = default;
};

class ExprStmt : public Stmt {
  Expr *expression;
public:
  ExprStmt(Expr *e) : expression(e) {}
};

class ReturnStmt : public Stmt {
  Expr *returnValue;
public:
  ReturnStmt(Expr *val) : returnValue(val) {}
};

class IfStmt : public Stmt {
  Expr *condition;
  Stmt *thenBody, *elseBody;
public:
  IfStmt(Expr *cond, Stmt *then, Stmt *else_)
    : condition(cond), thenBody(then), elseBody(else_) {}
};

class WhileStmt : public Stmt {
  Expr *condition;
  Stmt *body;
public:
  WhileStmt(Expr *cond, Stmt *b) : condition(cond), body(b) {}
};

class BlockStmt : public Stmt {
  std::vector<Stmt*> statements;
public:
  void addStatement(Stmt *stmt) { statements.push_back(stmt); }
};

// Parser methods
Stmt* parseStatement();
Stmt* parseIfStmt();
Stmt* parseWhileStmt();
Stmt* parseBlock();
```

**Tests**:
```cpp
// Test: "return 42;" → ReturnStmt(NumberExpr(42))
// Test: "if (x) { return 1; }" → IfStmt(VarExpr(x), BlockStmt(...), nullptr)
```

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Parse/ParseStmt.cpp:400-800`

**Learning Checkpoint**:
- Question: What's the difference between statements and expressions?
- Exercise: Add variable declarations (`int x = 5;`)
- Challenge: Implement `for` loops

**Estimated Lines**: +450 lines (total: 1,200)
**Time**: 3-4 hours

---

### Commit 1.5: Parser - Functions

**Branch**: `phase1/function-parser`

**What to Add**:
```cpp
class VarDecl {
  std::string name;
  std::string type;  // "int", "float", etc.
public:
  VarDecl(std::string t, std::string n) : type(t), name(n) {}
};

class FunctionDecl {
  std::string name;
  std::string returnType;
  std::vector<VarDecl*> parameters;
  Stmt *body;
public:
  FunctionDecl(std::string ret, std::string n,
               std::vector<VarDecl*> params, Stmt *b)
    : returnType(ret), name(n), parameters(params), body(b) {}
};

class Module {
  std::vector<FunctionDecl*> functions;
public:
  void addFunction(FunctionDecl *func) { functions.push_back(func); }
  std::vector<FunctionDecl*>& getFunctions() { return functions; }
};

// Parser methods
FunctionDecl* parseFunction();
Module* parseModule();
```

**Tests**:
```cpp
// Test: "int add(int a, int b) { return a + b; }"
//   → FunctionDecl("int", "add", [VarDecl("int","a"), VarDecl("int","b")], ReturnStmt(...))
```

**ADR**: `docs/adrs/003-ast-design.md`
- **Decision**: Separate AST nodes for declarations vs. statements
- **Rationale**: Matches language semantics, cleaner separation
- **Alternative**: Unified node type (less type-safe)

**LLVM Reference**: `/home/user/llvm-project/clang/lib/Parse/ParseDecl.cpp:1000-1500`

**Learning Checkpoint**:
- Question: How do we represent function signatures?
- Exercise: Add function call expressions (`foo(1, 2)`)
- Challenge: Support multiple functions in one file

**Estimated Lines**: +600 lines (total: 1,800)
**Time**: 4-5 hours

---

### Commit 1.6: AST Printer & Visualizer

**Branch**: `phase1/ast-printer`

**What to Add**:
```cpp
class ASTPrinter {
  int indent = 0;

  void printIndent() {
    for (int i = 0; i < indent; i++) std::cout << "  ";
  }

public:
  void print(Expr *expr);
  void print(Stmt *stmt);
  void print(FunctionDecl *func);
  void print(Module *module);
};

// Example output:
// FunctionDecl: add(int, int) -> int
//   ReturnStmt
//     BinaryExpr: +
//       VarExpr: a
//       VarExpr: b
```

**Tests**:
```cpp
// Test: Print AST for "int main() { return 0; }"
// Test: Print AST for complex expression
```

**LLVM Reference**: `/home/user/llvm-project/llvm/lib/IR/AsmWriter.cpp`

**Learning Checkpoint**:
- Question: Why is visualizing the AST helpful?
- Exercise: Generate DOT format for Graphviz visualization
- Challenge: Add source location info to AST nodes

**Estimated Lines**: +300 lines (total: 2,100)
**Time**: 2-3 hours

---

**Phase 1 Complete!** ✅
- **Total Lines**: ~2,100 lines
- **Total Time**: 16-21 hours
- **Checkpoint**: Can parse C-like code into AST
- **Next**: Generate LLVM IR from AST

---

## Phase 2: IR Builder & SSA (Weeks 2-3)

**Goal**: Convert AST to LLVM-style IR in SSA form
**Historical Context**: LLVM 1.0 (2003) - Core IR design
**Estimated Lines**: ~2,000 lines
**Estimated Time**: 12-18 hours

---

### Commit 2.1: IR Type System

**Branch**: `phase2/type-system`

**What to Implement**:
```cpp
// src/ir/Type.h
class Type {
public:
  enum TypeID {
    VoidTyID, IntegerTyID, FloatTyID, PointerTyID, FunctionTyID
  };

  virtual TypeID getTypeID() const = 0;
  virtual unsigned getSize() const = 0;
  virtual std::string toString() const = 0;
};

class IntegerType : public Type {
  unsigned bitWidth;  // 32, 64
public:
  IntegerType(unsigned width) : bitWidth(width) {}
  static IntegerType* get(unsigned width);
  unsigned getBitWidth() const { return bitWidth; }
};

class PointerType : public Type {
  Type *elementType;
public:
  PointerType(Type *elem) : elementType(elem) {}
  static PointerType* get(Type *elem);
};

class FunctionType : public Type {
  Type *returnType;
  std::vector<Type*> paramTypes;
public:
  FunctionType(Type *ret, std::vector<Type*> params);
  static FunctionType* get(Type *ret, std::vector<Type*> params);
};
```

**Tests**:
```cpp
// Test: IntegerType::get(32)->toString() == "i32"
// Test: PointerType::get(IntegerType::get(32))->toString() == "i32*"
```

**ADR**: `docs/adrs/004-type-system.md`
- **Decision**: Static type system with explicit pointer types
- **Rationale**: Type safety, enables optimizations
- **Historical Note**: LLVM 15+ uses opaque pointers, but we use typed pointers for learning

**LLVM Reference**: `/home/user/llvm-project/llvm/include/llvm/IR/Type.h:100-300`

**Estimated Lines**: 300 lines
**Time**: 2-3 hours

---

### Commit 2.2: IR Values & Instructions

**Branch**: `phase2/ir-values`

**What to Implement**:
```cpp
// src/ir/Value.h
class Value {
  Type *type;
  std::string name;
public:
  Value(Type *ty, std::string n = "") : type(ty), name(n) {}
  Type* getType() const { return type; }
  std::string getName() const { return name; }
  void setName(std::string n) { name = n; }
};

class Constant : public Value {
public:
  Constant(Type *ty, std::string name) : Value(ty, name) {}
};

class ConstantInt : public Constant {
  int64_t value;
public:
  ConstantInt(IntegerType *ty, int64_t val);
  int64_t getValue() const { return value; }
};

// src/ir/Instruction.h
class Instruction : public Value {
public:
  enum Opcode {
    Add, Sub, Mul, SDiv, UDiv,  // Arithmetic
    Alloca, Load, Store,         // Memory
    Br, CondBr, Ret,             // Control flow
    ICmp,                        // Comparison
    Call,                        // Function call
    PHI,                         // SSA merge
  };

private:
  Opcode opcode;
  std::vector<Value*> operands;

public:
  Instruction(Opcode op, Type *ty, std::vector<Value*> ops)
    : Value(ty), opcode(op), operands(ops) {}

  Opcode getOpcode() const { return opcode; }
  Value* getOperand(unsigned i) const { return operands[i]; }
  unsigned getNumOperands() const { return operands.size(); }
};

// Specific instruction classes
class BinaryInst : public Instruction {
public:
  BinaryInst(Opcode op, Value *lhs, Value *rhs);
  Value* getLHS() { return getOperand(0); }
  Value* getRHS() { return getOperand(1); }
};

class AllocaInst : public Instruction {
  Type *allocatedType;
public:
  AllocaInst(Type *ty);
};

class LoadInst : public Instruction {
public:
  LoadInst(Value *ptr);
};

class StoreInst : public Instruction {
public:
  StoreInst(Value *val, Value *ptr);
};

class ReturnInst : public Instruction {
public:
  ReturnInst(Value *val = nullptr);
};
```

**Tests**:
```cpp
// Test: Create add instruction, verify operands
// Test: Create store instruction, verify type correctness
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/include/llvm/IR/Instruction.h:50-200`
- `/home/user/llvm-project/llvm/include/llvm/IR/Instructions.h`

**Estimated Lines**: +500 lines
**Time**: 3-4 hours

---

### Commit 2.3: Basic Blocks & Functions

**Branch**: `phase2/basic-blocks`

**What to Implement**:
```cpp
// src/ir/BasicBlock.h
class BasicBlock {
  std::string name;
  std::vector<Instruction*> instructions;
  Function *parent;

public:
  BasicBlock(std::string n, Function *p = nullptr)
    : name(n), parent(p) {}

  void addInstruction(Instruction *inst) {
    instructions.push_back(inst);
  }

  std::vector<Instruction*>& getInstructions() { return instructions; }
  std::string getName() const { return name; }
  Function* getParent() const { return parent; }
};

// src/ir/Function.h
class Function {
  std::string name;
  FunctionType *type;
  std::vector<BasicBlock*> basicBlocks;
  std::vector<Value*> arguments;

public:
  Function(std::string n, FunctionType *ty);

  void addBasicBlock(BasicBlock *bb) { basicBlocks.push_back(bb); }
  BasicBlock* createBasicBlock(std::string name);

  std::vector<BasicBlock*>& getBasicBlocks() { return basicBlocks; }
  std::string getName() const { return name; }
  FunctionType* getType() const { return type; }
};

// src/ir/Module.h
class Module {
  std::string name;
  std::vector<Function*> functions;
  std::vector<Value*> globals;

public:
  Module(std::string n) : name(n) {}

  void addFunction(Function *func) { functions.push_back(func); }
  std::vector<Function*>& getFunctions() { return functions; }
};
```

**Tests**:
```cpp
// Test: Create function with basic blocks
// Test: Add instructions to basic blocks
```

**LLVM Reference**:
- `/home/user/llvm-project/llvm/include/llvm/IR/BasicBlock.h:50-150`
- `/home/user/llvm-project/llvm/include/llvm/IR/Function.h:100-300`

**Estimated Lines**: +400 lines
**Time**: 3 hours

---

### Commit 2.4: IR Builder

**Branch**: `phase2/ir-builder`

**What to Implement**:
```cpp
// src/ir/IRBuilder.h
class IRBuilder {
  BasicBlock *insertBlock;  // Where to insert instructions
  Instruction *insertPoint;  // Insert before this instruction

public:
  IRBuilder() : insertBlock(nullptr), insertPoint(nullptr) {}

  void setInsertPoint(BasicBlock *bb) {
    insertBlock = bb;
    insertPoint = nullptr;
  }

  // Create instructions
  BinaryInst* createAdd(Value *lhs, Value *rhs, std::string name = "");
  BinaryInst* createSub(Value *lhs, Value *rhs, std::string name = "");
  BinaryInst* createMul(Value *lhs, Value *rhs, std::string name = "");

  AllocaInst* createAlloca(Type *ty, std::string name = "");
  LoadInst* createLoad(Value *ptr, std::string name = "");
  StoreInst* createStore(Value *val, Value *ptr);

  ReturnInst* createRet(Value *val);
  BranchInst* createBr(BasicBlock *dest);
  BranchInst* createCondBr(Value *cond, BasicBlock *trueBB, BasicBlock *falseBB);

  // Helper methods
  BasicBlock* getInsertBlock() { return insertBlock; }
};
```

**Tests**:
```cpp
// Test: Build simple function: int add(int a, int b) { return a + b; }
IRBuilder builder;
Function *func = new Function("add", ...);
BasicBlock *entry = func->createBasicBlock("entry");
builder.setInsertPoint(entry);
Value *sum = builder.createAdd(arg0, arg1, "sum");
builder.createRet(sum);
```

**ADR**: `docs/adrs/005-ir-builder.md`
- **Decision**: Use builder pattern for IR construction
- **Rationale**: Simplifies code generation, tracks insert point
- **Alternative**: Manually create instructions (more verbose)

**LLVM Reference**: `/home/user/llvm-project/llvm/include/llvm/IR/IRBuilder.h:200-600`

**Estimated Lines**: +400 lines
**Time**: 3-4 hours

---

### Commit 2.5: AST to IR Code Generation

**Branch**: `phase2/ast-to-ir`

**What to Implement**:
```cpp
// src/frontend/CodeGen.h
class CodeGen {
  IRBuilder builder;
  Module *module;
  Function *currentFunction;
  std::map<std::string, Value*> namedValues;  // Symbol table

public:
  CodeGen() {
    module = new Module("main");
  }

  Value* codegen(Expr *expr);
  Value* codegen(NumberExpr *expr);
  Value* codegen(BinaryExpr *expr);
  Value* codegen(VarExpr *expr);
  Value* codegen(CallExpr *expr);

  void codegen(Stmt *stmt);
  void codegen(ReturnStmt *stmt);
  void codegen(IfStmt *stmt);
  void codegen(WhileStmt *stmt);
  void codegen(BlockStmt *stmt);

  Function* codegen(FunctionDecl *decl);
  Module* codegen(ModuleAST *ast);
};
```

**Example**:
```cpp
// AST: return a + b;
// IR:
Value* CodeGen::codegen(ReturnStmt *stmt) {
  Value *retVal = codegen(stmt->getReturnValue());
  return builder.createRet(retVal);
}

Value* CodeGen::codegen(BinaryExpr *expr) {
  Value *lhs = codegen(expr->getLHS());
  Value *rhs = codegen(expr->getRHS());

  switch (expr->getOp()) {
    case '+': return builder.createAdd(lhs, rhs);
    case '-': return builder.createSub(lhs, rhs);
    case '*': return builder.createMul(lhs, rhs);
    // ...
  }
}
```

**Tests**:
```cpp
// Test: "return 2 + 3;" generates correct IR
// Test: "int x = 5; return x;" generates alloca, store, load, ret
```

**LLVM Reference**: Clang's CodeGen: `/home/user/llvm-project/clang/lib/CodeGen/CodeGenFunction.cpp`

**Estimated Lines**: +600 lines
**Time**: 4-6 hours

---

**Phase 2 Complete!** ✅
- **Total Lines**: ~2,200 lines
- **Total Time**: 17-24 hours
- **Checkpoint**: Can generate LLVM IR from AST
- **Next**: Optimize the IR

---

## Phase 3: Analysis Passes (Weeks 3-4)

**Goal**: Analyze IR to enable optimizations
**Historical Context**: LLVM 2.x (2004-2005) - Analysis infrastructure
**Estimated Lines**: ~1,500 lines
**Estimated Time**: 10-15 hours

*(Detailed breakdown similar to above, covering CFG, dominators, use-def chains, loop detection)*

---

## Phase 4: Optimization Passes (Weeks 4-5)

**Goal**: Transform IR to improve performance
**Historical Context**: LLVM 2.x-3.x (2003-2008) - Core optimizations
**Estimated Lines**: ~2,000 lines
**Estimated Time**: 15-20 hours

*(Detailed breakdown for Constant Folding, DCE, CSE, Mem2Reg, InstCombine)*

---

## Phase 5: Interpreter Backend (Weeks 5-6)

**Goal**: Execute optimized IR
**Historical Context**: LLVM 1.0 (2003) - lli interpreter
**Estimated Lines**: ~1,500 lines
**Estimated Time**: 12-18 hours

*(Detailed breakdown for bytecode translation, stack VM, function calls, built-ins)*

---

## Phase 6: Advanced Features (Weeks 7+)

**Goal**: Add sophisticated optimizations and features
**Historical Context**: LLVM 3.x-18.x (2012-2024) - Modern compiler
**Estimated Lines**: ~3,000+ lines
**Estimated Time**: 20+ hours

*(Detailed breakdown for LICM, inlining, vectorization, native codegen)*

---

**Total Project Size**: ~12,500 lines
**Total Time**: 80-100 hours (8-10 weeks part-time)
**Learning Outcome**: Deep understanding of modern compiler architecture! 🎓
