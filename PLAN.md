# Functional Compiler API - Bootstrap Plan

## Vision
Create a compiler-as-a-service that accepts inputs over HTTP, runs compilation inside WebAssembly modules, and returns WebAssembly outputs stored in the cloud.

## Design Goals
- **C compiler service** as initial scope
- **Phased self-hosting** approach (native → progressively move to WASM)
- **Simple deployment** initially (defer HTTP service complexity)
- **Focus on compiler pipeline** before infrastructure

---

## Phase 1: Quick C→WASM Pipeline (1-2 weeks)

### Goal
Get C source → WASM compilation working using existing tools from `inspo/`

### Tasks

#### 1.1 Set up Zig-based compilation
- Create CLI wrapper around `zig cc -target wasm32-freestanding`
- Handle basic C compilation with minimal runtime
- Support common C library functions (libc subset)
- Validate output with WABT tools (`wasm-validate`)
- Store outputs to local filesystem first

**Why Zig?**
- Native WASM support built-in
- Can compile C code without external dependencies
- Self-hosting compiler (proves it's possible)
- Cross-compilation is first-class

#### 1.2 Build compilation pipeline
```
Input: C source files (stdin or filesystem)
  ↓
Zig CC: Compile to wasm32-freestanding
  ↓
Binaryen wasm-opt: Optimize WASM module
  ↓
Output: WASM binary + optional text format (.wat)
```

**Pipeline features:**
- Accept single .c file or multiple files
- Support basic compiler flags (-O0, -O1, -O2, -O3, -Oz)
- Include/exclude runtime features
- Generate debug symbols (optional)

#### 1.3 Test with real programs
- Compile simple hello world (with custom runtime)
- Compile mathematical programs (no I/O dependencies)
- Compile subset of chibicc to WASM
- Verify outputs with `wasm-interp` (WABT interpreter)
- Document limitations and runtime requirements

**Success criteria:**
- Can compile non-trivial C programs to working WASM
- Pipeline is scriptable and repeatable
- Clear documentation of what works and what doesn't

---

## Phase 2: Minimal Self-Hosting Compiler (4-8 weeks)

### Goal
Build a simple C→WASM compiler that can compile itself, running in WASM

### Why build our own compiler?
1. **True self-hosting**: Compiler running in WASM compiling C to WASM
2. **Educational**: Understand every layer of the stack
3. **Minimal**: Only implement what's needed for bootstrapping
4. **Controllable**: Full control over compilation process
5. **Demonstrable**: Shows the service can host itself

### Architecture: chibicc-inspired design

Based on `inspo/chibicc/` structure (proven self-hosting C compiler):

```
┌─────────────────────────────────────────────────┐
│  Stage 0: System C Compiler builds our compiler │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│  Stage 1: Zig CC compiles our compiler to WASM  │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│  Stage 2: Our compiler (in WASM) compiles itself│
└─────────────────────────────────────────────────┘
```

### 2.1 Design compiler architecture

**Four-stage pipeline** (from chibicc):

1. **Tokenizer** (`tokenize.c`)
   - Lexical analysis
   - Convert source text → token stream
   - Handle keywords, operators, literals, identifiers

2. **Preprocessor** (`preprocess.c`)
   - Handle `#include`, `#define`, `#if`, etc.
   - Macro expansion
   - File inclusion

3. **Parser** (`parse.c`)
   - Syntax analysis
   - Token stream → Abstract Syntax Tree (AST)
   - Type checking and semantic analysis

4. **Code Generator** (`codegen_wasm.c`)
   - **NEW**: Replace chibicc's x86-64 codegen with WASM codegen
   - AST → WASM module using Binaryen C API
   - Emit WASM functions, locals, control flow
   - Linear memory management

### 2.2 C Language Subset

Support enough C11 to compile the compiler itself:

**Must-have features:**
- Basic types: `int`, `char`, `long`, `void`, pointers, arrays, structs
- Control flow: `if`, `while`, `for`, `switch`, `break`, `continue`, `return`
- Functions: declarations, definitions, calls, recursion
- Operators: arithmetic, logical, bitwise, assignment, comparison
- Preprocessor: `#include`, `#define`, `#ifdef`, `#ifndef`
- Storage classes: `static`, `extern`
- Type qualifiers: `const`

**Nice-to-have (later):**
- `typedef`
- Function pointers
- `union`
- Variadic functions (`...`)
- Complex expressions
- More complete standard library

### 2.3 Implement WASM Code Generation with Binaryen

Use Binaryen C API (`inspo/binaryen/src/binaryen-c.h`) for WASM module building:

**Why Binaryen?**
- Comprehensive C API (3,700+ lines)
- Thread-safe function creation
- Built-in optimization passes
- Used by Emscripten and other production compilers
- Can emit binary WASM directly

**Code generation strategy:**

```c
// Create module
BinaryenModuleRef module = BinaryenModuleCreate();

// For each function in AST:
BinaryenType params = ...; // map C types to WASM types
BinaryenType results = ...;
BinaryenExpressionRef body = codegen_statement(fn->body);

BinaryenFunctionRef func = BinaryenAddFunction(
    module, fn->name, params, results, locals, body);

// Optimize
BinaryenModuleOptimize(module);

// Write output
BinaryenModuleWrite(module, output, outputSize);
```

**Type mapping (C → WASM):**
- `char`, `short`, `int` → `i32`
- `long`, `long long` → `i64`
- `float` → `f32`
- `double` → `f64`
- pointers → `i32` (linear memory offset)
- structs → layout in linear memory

**Memory management:**
- Single linear memory (exported)
- Stack grows down from high address
- Heap grows up from low address
- Simple bump allocator initially

### 2.4 Bootstrap Sequence

**Makefile structure** (inspired by `inspo/chibicc/Makefile`):

```makefile
# Stage 0: Build with system compiler (gcc/clang)
tinycc: $(OBJS)
    $(CC) -o $@ $^ -lbinaryen

# Stage 1: Build with Zig to WASM
stage1/tinycc.wasm: $(SRCS)
    zig cc -target wasm32-freestanding -o $@ $^ -lbinaryen

# Stage 2: Compiler in WASM compiles itself
stage2/tinycc.wasm: stage1/tinycc.wasm $(SRCS)
    wasm-interp stage1/tinycc.wasm -- -o $@ $(SRCS)

# Verify stages match (bit-identical output)
test-bootstrap: stage2/tinycc.wasm stage3/tinycc.wasm
    cmp stage2/tinycc.wasm stage3/tinycc.wasm
```

### 2.5 Testing Strategy

1. **Unit tests**: Each compiler stage independently
2. **Integration tests**: Full pipeline with known programs
3. **Self-hosting test**: Compiler compiles itself
4. **Comparison test**: Stage 2 output matches Stage 3 output
5. **Runtime tests**: Execute generated WASM with test programs

**Test programs progression:**
1. Empty program
2. Single return statement
3. Simple arithmetic
4. Variables and assignments
5. Control flow (if/while/for)
6. Functions and calls
7. Pointers and memory
8. Structs
9. Full compiler source

---

## Phase 3: Service Integration (2-4 weeks)

### Goal
Package as usable service (defer HTTP complexity for now)

### 3.1 Create CLI Service

**Interface:**
```bash
# Compile C source to WASM
tinycc-service compile input.c -o output.wasm

# Run in WASM (self-hosted mode)
tinycc-service compile --self-hosted input.c -o output.wasm

# With optimization
tinycc-service compile -O2 input.c -o output.wasm

# Output formats
tinycc-service compile input.c -o output.wasm --text-format  # Also emit .wat
```

**Supported options:**
- Optimization levels: `-O0`, `-O1`, `-O2`, `-O3`, `-Oz`
- Target features: `--import-memory`, `--export-table`
- Debug info: `--debug`, `--source-map`
- Format: `--binary` (default), `--text` (wat), `--both`

### 3.2 Cloud Storage Integration

**Storage backends:**
- S3 (AWS)
- R2 (Cloudflare)
- MinIO (self-hosted S3 compatible)
- Local filesystem (development)

**Features:**
- Upload compiled WASM modules
- Generate presigned download URLs
- Content-based addressing (hash of output)
- Deduplication (same input → same output → one storage)
- Expiration/retention policies

**CLI with storage:**
```bash
# Upload output to cloud
tinycc-service compile input.c --storage s3://bucket/path

# Returns: { "wasm_url": "https://...", "size": 1234, "hash": "..." }
```

### 3.3 Runtime Options

**Native execution:**
- Run compiler as native binary
- Uses Binaryen shared library
- Fast, low overhead

**WASM execution (self-hosted):**
- Run compiler in WASM runtime (Wasmtime, WAMR, etc.)
- Prove self-hosting works
- Sandbox compilation for security
- Portable across platforms

**Command:**
```bash
# Native mode (default)
tinycc-service compile input.c -o output.wasm

# Self-hosted mode (compiler runs in WASM)
tinycc-service compile --runtime wasmtime input.c -o output.wasm
```

### 3.4 Containerization

**Dockerfile:**
```dockerfile
FROM debian:bookworm-slim

# Install dependencies
RUN apt-get update && apt-get install -y \
    binaryen \
    wasmtime \
    && rm -rf /var/lib/apt/lists/*

# Copy compiler
COPY tinycc-service /usr/local/bin/
COPY tinycc.wasm /usr/local/lib/

# Storage config
ENV STORAGE_BACKEND=s3
ENV S3_BUCKET=compiler-outputs

ENTRYPOINT ["tinycc-service"]
```

**Deployment:**
- Simple VPS/bare metal
- Run container with Docker or Podman
- Mount storage credentials
- Expose CLI via SSH or simple HTTP wrapper

---

## Phase 4: HTTP Service Layer (4-6 weeks) - FUTURE

*Deferred for now, but planned architecture:*

### API Design

**POST /compile**
```json
{
  "source": "int main() { return 42; }",
  "options": {
    "optimization": "O2",
    "format": "binary"
  }
}
```

**Response:**
```json
{
  "status": "success",
  "wasm_url": "https://storage.example.com/abc123.wasm",
  "size": 1234,
  "hash": "sha256:...",
  "metadata": {
    "compile_time_ms": 150,
    "optimization_passes": 42
  }
}
```

**GET /download/:hash**
- Retrieve compiled WASM module
- Presigned URL or direct download
- Cache headers

### Architecture

```
┌──────────────────────────────────────┐
│       HTTP API Gateway               │
│   (Rust/Go/Node.js TBD later)        │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│       Job Queue (Redis/SQS)          │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│    Compilation Workers (pooled)      │
│  - Sandboxed execution               │
│  - Resource limits (CPU/memory)      │
│  - Timeout handling                  │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│    Cloud Storage (S3/R2/MinIO)       │
└──────────────────────────────────────┘
```

---

## Technical Stack Summary

### Core Components

| Component | Technology | Why |
|-----------|-----------|-----|
| **Bootstrap Compiler** | Zig CC | Native WASM support, self-hosting, can compile C |
| **Self-Hosting Compiler** | Custom C (tinycc) | Educational, minimal, full control, provably self-hosting |
| **WASM Codegen** | Binaryen C API | Production-ready, comprehensive API, optimizations |
| **WASM Validation** | WABT (wasm-validate) | Spec-compliant validation |
| **WASM Execution** | Wasmtime or WAMR | Run compiler in WASM for self-hosting |
| **Storage** | S3 or compatible | Cloud-native storage with presigned URLs |
| **Containerization** | Docker | Simple deployment, dependency management |

### Source Files Structure

```
tiny/
├── PLAN.md                    (this file)
├── README.md
├── Makefile                   (bootstrap stages)
├── src/
│   ├── main.c                 (CLI entry point)
│   ├── tokenize.c             (lexer)
│   ├── preprocess.c           (preprocessor)
│   ├── parse.c                (parser)
│   ├── codegen_wasm.c         (WASM code generator - NEW)
│   ├── compiler.h             (shared definitions)
│   └── runtime/
│       ├── libc_minimal.c     (minimal libc for WASM)
│       └── startup.c          (WASM startup code)
├── tests/
│   ├── unit/                  (unit tests per stage)
│   ├── integration/           (full pipeline tests)
│   └── programs/              (test C programs)
├── tools/
│   ├── compile.sh             (wrapper scripts)
│   └── storage/               (cloud storage helpers)
├── docker/
│   └── Dockerfile
└── inspo/                     (existing - reference implementations)
    ├── binaryen/
    ├── chibicc/
    ├── emscripten/
    ├── wabt/
    └── zig/
```

---

## Success Metrics

### Phase 1 (Quick Pipeline)
- ✅ Can compile hello world C program to WASM
- ✅ Can compile programs with basic libc functions
- ✅ Output validates with wasm-validate
- ✅ Output runs in wasm-interp or Wasmtime
- ✅ Pipeline is scripted and reproducible

### Phase 2 (Self-Hosting)
- ✅ Compiler compiles itself (stage 2 works)
- ✅ Stage 2 and stage 3 outputs match (deterministic)
- ✅ Can compile subset of chibicc to WASM
- ✅ Self-hosted compiler runs in Wasmtime
- ✅ Performance is acceptable (within 10x of native)

### Phase 3 (Service)
- ✅ CLI accepts C source and returns WASM
- ✅ Outputs stored in cloud storage
- ✅ Service runs in Docker container
- ✅ Both native and self-hosted modes work
- ✅ Deployed on simple VPS/bare metal

### Phase 4 (HTTP - Future)
- ✅ HTTP API accepts POST requests
- ✅ Compilation runs asynchronously
- ✅ Returns presigned download URLs
- ✅ Handles errors gracefully
- ✅ Rate limiting and abuse prevention

---

## Key Design Principles

1. **Incremental Progress**: Each phase delivers working functionality
2. **Self-Hosting Focus**: Design for compiler-in-WASM from the start
3. **Educational Value**: Understand every layer of the stack
4. **Practical First**: Working pipeline before perfect architecture
5. **Defer Complexity**: HTTP service comes after core works
6. **Reference Heavily**: Learn from inspo/ tools (chibicc structure, Binaryen API, Zig patterns)
7. **Test Thoroughly**: Every stage must be testable and verifiable

---

## Open Questions & Future Directions

### Near-term
- [ ] Which WASM runtime for self-hosting? (Wasmtime vs WAMR vs custom)
- [ ] How much of libc to implement initially?
- [ ] Optimization strategy (which Binaryen passes to enable)?
- [ ] Memory model for generated WASM (stack/heap layout)

### Medium-term
- [ ] Support multiple C standards (C89, C99, C11, C23)?
- [ ] Support C++ (massive scope increase)?
- [ ] Add other source languages (Rust, Zig, AssemblyScript)?
- [ ] Build package/module system?

### Long-term
- [ ] JIT compilation inside WASM?
- [ ] Incremental compilation?
- [ ] Link-time optimization (LTO)?
- [ ] Multi-module linking?
- [ ] WASI support for fuller runtime?

---

## Timeline Estimate

| Phase | Duration | Cumulative |
|-------|----------|------------|
| Phase 1: Quick Pipeline | 1-2 weeks | 2 weeks |
| Phase 2: Self-Hosting Compiler | 4-8 weeks | 10 weeks |
| Phase 3: Service Integration | 2-4 weeks | 14 weeks |
| **MVP Complete** | | **~3.5 months** |
| Phase 4: HTTP Layer | 4-6 weeks | 20 weeks |
| **Full Service** | | **~5 months** |

*Note: Timeline assumes single developer, part-time effort. Adjust accordingly.*

---

## Getting Started (Next Steps)

When ready to begin implementation:

1. **Set up development environment**
   - Verify Zig installation and WASM target support
   - Build Binaryen from source (get C API)
   - Build WABT tools (get wasm-validate, wasm-interp)

2. **Create Phase 1 prototype**
   - Write wrapper script around `zig cc`
   - Test with simple C programs
   - Integrate wasm-opt optimization

3. **Study reference implementations**
   - Read chibicc source (understand architecture)
   - Explore Binaryen C API examples
   - Review Zig's WASM codegen patterns

4. **Begin Phase 2 design**
   - Sketch AST structure
   - Design WASM codegen strategy
   - Plan memory layout

---

## Resources & References

### From inspo/
- **chibicc**: Self-hosting pattern, compiler architecture, Makefile structure
- **Binaryen**: C API for WASM codegen, optimization passes
- **WABT**: Validation tools, WASM interpreter for testing
- **Zig**: WASM compilation, self-hosting bootstrap patterns
- **Emscripten**: Production WASM toolchain patterns (reference)

### External Documentation
- [WebAssembly Spec](https://webassembly.github.io/spec/)
- [Binaryen C API Reference](https://github.com/WebAssembly/binaryen/blob/main/src/binaryen-c.h)
- [Zig Language Reference](https://ziglang.org/documentation/master/)
- [chibicc commit history](https://github.com/rui314/chibicc/commits/main) (educational)

---

*Last updated: 2025-11-10*
*Status: Planning phase - ready to begin implementation*
