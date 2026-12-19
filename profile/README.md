<p align="center"><img src="https://raw.githubusercontent.com/j2native/.github/main/profile/logo.svg" alt="j2native" width="150"></p>

# j2native

**Java, straight to native code: about as fast as C or Rust, in much smaller files. Made with LLVM, assembly written in Java, and a little inspiration from TeaVM.**

You write ordinary Java and debug it on the JVM. The same class files then become a native library of a few kilobytes, with no garbage collector and no C runtime inside. The rest of your program stays on the JVM and calls it.

```java
import j2n.*;

class Shapes {
    sealed interface Shape permits Circle, Rect { }
    record Circle(int r) implements Shape { }
    record Rect(int w, int h) implements Shape { }

    static long area(Shape s) {
        return switch (s) {
            case Circle(int r) -> 3L * r * r;
            case Rect(int w, int h) -> (long) w * h;
        };
    }

    @Export(name = "sum")
    static long sum(int n) {
        long total = 0;
        for (int i = 0; i < n; i++)
            total += area(i % 2 == 0 ? new Circle(i & 15) : new Rect(i & 7, i & 31));
        return total;
    }
}
```

```
java -jar j2llvm-all.jar classes -o shapes.dll
```

That library is 2,560 bytes and gives the same sum as the JVM. The loop makes an object on every turn, and none of them is left in the machine code: LLVM keeps them in registers.

**State, December 2026:** an experiment that works. The compiler runs on Windows x64 and builds for Windows and Linux; the assembler runs on both, on x64. It compiles libraries without a heap, and small programs with one. Nothing is released on Maven Central yet, so you build from source. On this page, what is planned is called planned.

**On this page:** [The last quarter that is not Java](#the-last-quarter-that-is-not-java) · [The debate that is over](#the-debate-that-is-over) · [One language, for people and for AI](#one-language-for-people-and-for-ai) · [How we got here](#how-we-got-here) · [Two ways down](#two-ways-down-to-the-machine) · [Native in the Java world](#native-in-the-java-world-with-java-tools) · [How much of Java](#how-much-of-java) · [The numbers](#the-numbers) · [Where it is useful](#where-it-is-useful) · [The whole stack](#the-whole-stack-in-java) · [Where it is going](#where-it-is-going) · [Repositories](#repositories)

## The last quarter that is not Java

Look inside a well-known Java project and you find a second language, usually C or C++. Even in the JDK itself. This is how the code divides, by bytes, as GitHub counts it (December 2026, tests included):

| Project | Java | C and C++ | Assembly |
|---|---|---|---|
| [OpenJDK](https://github.com/openjdk/jdk) | 74% | 22% | 2.6% |
| [Eclipse OpenJ9](https://github.com/eclipse-openj9/openj9) | 41% | 55% | 1.2% |
| [JavaFX](https://github.com/openjdk/jfx), with the web engine it bundles | 24% | 72% | 0.4% |
| [libGDX](https://github.com/libgdx/libgdx) | 55% | 43% | |
| [Conscrypt](https://github.com/google/conscrypt) | 86% | 12% | |
| [OpenSearch k-NN](https://github.com/opensearch-project/k-NN) | 91% | 8% | |
| [qxotic](https://github.com/qxoticai/qxotic), AI models on the JVM | 89% | 6% | |
| [GraalVM](https://github.com/oracle/graal) | 93% | 3% | |
| [Elasticsearch](https://github.com/elastic/elasticsearch) | 96% | 3% | |
| [Netty](https://github.com/netty/netty) | 98% | 2% | |

So our estimate is: **about a quarter of the JDK, and 2 to 12% of a typical library on top of it, is native code.** It is the part that is fastest and closest to the system, and the part fewest people in the team dare to touch. A team of Java developers is, as a group, less at home in C++, so that corner gets fewer eyes, fewer tests and fewer changes, and it ages.

We want that part to be Java too:

- **About 99% of it with [j2llvm](https://github.com/j2native/j2llvm):** ordinary Java, compiled through LLVM.
- **About 1% with [j2asm](https://github.com/j2native/j2asm):** the few loops where every instruction counts, as assembly that Java checks.

That split is our estimate for applications and libraries, where hand-written assembly is close to nothing today. In a JDK, or in FFmpeg, about a tenth of the native code is assembly. A video decoder such as dav1d is the exception, with more than three quarters.

What we mean is the code a project writes for itself. Somebody else's C library can stay what it is, and Java calls it. The goal is to modernise Java code bases, not to rewrite the world.

### The JDK is already walking this way

- The C2 compiler in HotSpot is C++, and [by the judgement of people who know it](https://www.infoq.com/articles/Graal-Java-JIT-Compiler) it "has become very hard to maintain and extend", and "very hard for any new engineer to get up to speed with". Its younger counterpart, the Graal compiler, is written in Java.
- In 2017 [Project Metropolis](https://openjdk.org/projects/metropolis) set out to "re-implement significant parts of Hotspot's C++ runtime in Java itself, a move we call [Java-on-Java](https://cr.openjdk.java.net/~jrose/metropolis/Metropolis-Proposal.html)". It was [put on hold in 2021](https://mail.openjdk.org/pipermail/metropolis-dev/2021-June/000046.html), with the words "we still think 'Java-on-Java' is right direction for some components of HotSpot VM".
- The C mathematics library fdlibm, behind `StrictMath`, was [ported to Java](https://bugs.openjdk.org/browse/JDK-8171407), finished in JDK 21, and its C source is gone.

We would like to take the same step and go to the end of it. What was missing, as we see it, is a way to compile Java that brings nothing along: no collector, no megabytes, no start-up. A piece of C++ can only be replaced by something as small as itself.

## The debate that is over

"Should this part be in Rust, in Zig, in C, or do we stay with Java?" That question used to have a cost on every side. Look at what those languages do, though: C and C++ through clang, Rust, Swift, Julia, and Zig in its optimised builds are front ends. They check your program in their own way, and hand it to the same optimiser, [LLVM](https://llvm.org).

Java can do the same. It then gets the same optimiser and the same quality of machine code, and you keep what you have:

- **One language** for the whole team, with the IDE, the refactoring and the code review you know.
- **The debugger and the tests of the JVM.** The same class files run there, so you find the bug in Java and compile afterwards.
- **Records, sealed types and pattern switch,** checked complete by the compiler, also where there is no heap.
- **Defined arithmetic.** Overflow wraps, a division by zero stops the program and names the line. In C, signed overflow and division by zero are undefined.
- **Small files,** because there is no runtime to carry.

And as the cherry on top there is j2asm, for the last bit of speed that no compiler finds.

Rust still gives more than we do in one thing that matters: its compiler refuses data races and checks native memory. If your team knows Rust, it is a fine choice. If your team knows Java, you no longer have to leave.

## One language, for people and for AI

A program in several languages pays at every border between them. Not much in running time: a call from the JVM into a native library costs about 12 ns on our laptop. The price is paid by whoever works on it.

Take one small feature, a slider that brightens a picture, in the usual mix and in Java:

| Layer | The usual mix | In Java |
|---|---|---|
| Page and styles | HTML, CSS | [luvml](https://github.com/luvml/luvml), [luvs](https://github.com/luvml/luvs) |
| In the browser | TypeScript, npm, a bundler | [luvtea](https://github.com/luvml/luvtea) through TeaVM, with bindings generated for JavaScript libraries |
| The middle | Node, C# or Java | Java |
| Native | Rust with cargo, or C | j2llvm, with bindings that jextract generates from C headers |
| The hottest loop | intrinsics, or a file of assembly | j2asm |
| At each border | the same types written twice, and glue | the same Java types on both sides |
| Who finds your mistake | a different compiler in each layer | javac, then the JVM |

In the middle column the brightness is declared again in each language. Rename it, and you search layer by layer. In the right column it is Java everywhere, and the IDE renames it.

**For people** this is an old argument: a team can read what it can read, and code moves to where it belongs when moving it is cheap. A formula tested on the server goes into the browser, or into the native part, without being written again.

**For AI assistants** we believed the same would hold, perhaps more strongly. This was our theory, from daily work:

- The model writes Java at every level, so it does not have to change its habits, its build tool and its way of reading errors at each border.
- The bindings are generated from the real C headers and TypeScript declarations. A wrong name does not compile, so the model does not have to remember an API, and cannot invent one unnoticed.
- [jacli](https://github.com/littlejlib/jacli) answers "who calls this?" and "what implements this?" from the Java compiler, in every layer with the same command. The model opens fewer files to find its way.
- When j2llvm or j2asm refuses something, the message says what to write instead.

There was a good reason to doubt it: models have read far more TypeScript and Rust than luvml or j2asm. One part was measured early. A small model, Claude Haiku, was asked to write 30 pieces of CSS in luvs that the library had not been tuned on. With one paragraph of explanation it got 26 and 28 right in two runs, and after reading the short tutorial 30 and 30 ([the tasks and the grader](https://github.com/luvml/luvs/tree/main/ai-bias)). So a typed Java library can be learned from a few pages.

### We measured it, and on a small program the theory did not hold

We wrote one small program three times, with the same behaviour: a page with a picture, two sliders and a histogram, a server, a native part, and one loop of AVX2 instructions. About 300 lines. Once in Java at every level. Once in TypeScript and Rust, with Node and napi-rs. Once as a Java project usually looks today: a TypeScript page, a Java server, and C.

Then Claude Code worked on each, in fresh sessions that knew nothing of us and had a guide of one page. It built the program from a description, changed a setting in all layers, carried a formula from the native part to the browser, found a planted fault, and answered questions about the code. Hidden tests looked at every result from outside. 113 runs count, with Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5.

| What a run cost in Java, against TypeScript and Rust | Haiku, 5 runs each | Sonnet, 3 each | Opus, 1 each |
|---|---|---|---|
| Build the program from a description | 5.8 times | 1.7 times | 1.6 times |
| Change a setting in all layers | 1.3 | 1.5 | 1.2 |
| Carry a formula from the native part to the browser | 1.2 | **0.97** | 1.3 |
| Find a planted fault | 1.4 | 1.2 | 1.0 |
| Answer questions about the code | 1.0 | **0.83** | |

This is the middle run of each, by the price of its tokens. Before the first run we had written down what would count for the theory: at most nine tenths of the cost, and no fewer tests passed. Of 14 comparisons, 1 is for it and 1 shows no difference. 12 are against it: 10 through the cost, and 2 at about the same cost through fewer right results.

**Against the theory**

- Java cost more in 10 of the 14 comparisons, about the same in 3, and less in 1. It cost most for a new program. There the model first read the libraries it did not know: about 12 look-ups a run with Haiku and 6 with Sonnet, where the mix needed none.
- The models guessed 17 names wrongly in 36 runs: in j2asm, in luvml and luvs, and in the JDK's own memory API, which changed its names in JDK 22. In TypeScript and Rust they guessed none wrongly. javac caught every one, and each cost a build.
- One of the 39 Java runs that changed code ended with a fault: a call that a rename had left behind still compiled. All 39 runs of the mix passed every test.
- One of the eight questions about the code was answered wrongly in 4 of 5 Java runs of Haiku, and in 1 of 5 runs of the mix. It can be read in two ways, and we count it as it was asked.

**For it**

- The results were as good otherwise: 38 of 39 runs passed every hidden test. Every model built all five layers right, with libraries it had never seen.
- Code moved without being written again. To compute the picture in the browser, the Java sessions called the method that the native part uses: one line in one file. The others wrote the formula a second time.
- In code that exists, the models rated the work as light in Java as in the mix, and Sonnet answered questions about it for less.
- j2asm refused a function in three runs before it ran. Each time the model repaired it from the message.

**It was not the number of languages that cost.** The third program has three of them, and cost about what the mix cost: between 0.77 and 1.24 times in 9 of 10 comparisons. What cost was what the model did not know. Compile mistakes were level, 24 in Java and 25 in the mix. In the mix they were lints and strict settings, in Java mostly wrong names.

**What this cannot show.** A model reads 300 lines at once. A rename was a text search in every stack, and hardly a session asked a compiler who calls what. Whether one type system and one index over all layers pay in a large program is not measured.

So for a small program the theory does not hold today: one language is not lighter for a model, and a new program costs clearly more. It showed us where to work: the guides of luvtea and j2asm, the names a model reaches for, and bindings that j2llvm should write itself. The compiler in these runs was j2llvm as it stood that morning, without strings and without a heap. The programs, the tests and every run are kept, and we share them on request.

## How we got here

People have compiled Java to native code for almost thirty years. We read their code and their history before we wrote ours, and almost everything that is simple here is simple because somebody else paid for the lesson.

| Since | Project | Where the Java library came from | What became of it |
|---|---|---|---|
| 1998 | GCJ, in GCC | a complete rewrite, GNU Classpath | frozen near Java 5, [removed from GCC 7](https://gcc.gnu.org/gcc-7/changes.html) in 2017 |
| 2000 | [Excelsior JET](https://en.wikipedia.org/wiki/Excelsior_JET) | the complete Java SE, licensed | a good commercial product for 19 years; ended in 2019 at Java 8 |
| 2008 | [Avian](https://github.com/ReadyTalk/avian) | a small one of its own, or OpenJDK's, or Android's | whole GUI programs in about 1 MB, with the small one; asleep since 2020 |
| 2012 | RoboVM, today [MobiVM](https://github.com/MobiVM/robovm) | Android's | alive on iOS; moving from Android 4.4's library to Android 12's took one expert six years |
| 2013 | [TeaVM](https://teavm.org) | a small one of its own, with clear borders | alive, loved and in production in the browser; a C backend since 2018 |
| 2017 | `jaotc`, in the JDK | the JDK's | [removed in JDK 17](https://openjdk.org/jeps/410): "little use", and the effort to maintain it "significant" |
| 2018 | [GraalVM native image](https://www.graalvm.org) | the JDK's, with hundreds of patched classes | alive, and the best way to make a whole Java application native |
| 2020 | [qbicc](https://github.com/qbicc/qbicc) | the JDK's | class files to LLVM, built by a strong team as research; quiet since 2024 |

Read the third column against the fourth. **The compiler was never the hard part. The class library was.** Whoever promised all of Java had to carry all of Java, every release, for ever. It takes a company to do that, and GraalVM shows that a company can.

We measured how steep it is. One loop with a `StringBuilder` reaches 2,546 classes of the JDK's own library: an index check formats its error message, and behind that stand locales, regular expressions, dates and the security providers.

**TeaVM's author drew the other conclusion.** He said no to a full JDK, wrote down where the borders are, and kept to them. That one decision saved years of work. It is why TeaVM is alive and in daily use in the browser thirteen years on, and why it also has something working in the world of C.

That is where we started. [jr](https://github.com/jarrunner/jr), a launcher for Java programs, is written in Java and compiled through TeaVM's C backend. It ships as one small exe, and of all of `java.*` it needs 64 classes. So we forked TeaVM to see how far that road goes: threads without a collector, a video player's engine, kernels compared with C and Rust, all of it written down in a [scorecard](https://github.com/j2native/teavm/blob/experiment/no-gc/SCORECARD.md), the losses too.

It worked, and it showed us what was too heavy. For code without a heap, the way through a C writer, a C compiler and a C runtime was weight. So we gave the class files of one kernel directly to LLVM. The first translator had 172 lines. The result had the speed of C, every byte of the picture was the same, and the library was 4 KB. Through C, the same kernel had come out at 92 KB, and a similar library, at its leanest, at 18 KB.

From those lessons come the decisions this project stands on:

| What others taught us | What we do |
|---|---|
| The library costs more than the compiler (GCJ, qbicc, MobiVM) | Begin with no library at all, then add a small one with a border |
| Say clearly what you leave out, and keep to it (TeaVM) | Every refusal is a message with the line, the reason and the way out |
| Whole applications need a whole JVM (GraalVM, Excelsior JET) | We do not compete with it. The JVM is the other half of your program |
| A collector of one's own can cost a small project years | Objects are values first. Where a program needs a heap, it only grows, and ends with the program |
| An optimiser is a life's work | Take LLVM, one fixed version |
| Java changes every six months | Read class files with the JDK's own reader and write LLVM's text, so both ends are stable |

Each of these makes the next one easier. Where there is no library, there is no start-up. Where there is no start-up, the file is small. Because the compiler sees the whole program, it needs no tables for interface calls. Because it is small, about 2,700 lines of Java and 1,500 more for the library, a few people can keep it in their heads.

## Two ways down to the machine

### Through LLVM: j2llvm

[j2llvm](https://github.com/j2native/j2llvm) reads your class files, gives them to LLVM inside the same JVM, and links the result. Records, generic records, sealed types, pattern switch with guards, interfaces, enums with bodies, lambdas and method references work without a heap. So do strings that stand in the program. For tools that run and end there is `--heap`: then `null`, lists, maps, new strings, arrays and `catch` work too.

The same class files must mean the same thing in both places. Where native code would behave differently from the JVM, the compiler stops, and says what to write instead. This one is from the mode without a heap:

```
Counter.java:11: [V3-shared] 'Counter' can change after it is made, and here a second copy of it would be needed (stored in a second variable).
    Why: On the JVM both names would mean the same object, so a change made through one is seen through the other. A copy would not see it.
    Instead: Make it a record and build a new one for each change, or keep it in one local variable and pass it to methods, which is allowed.
```

### By hand, with a net: j2asm

[j2asm](https://github.com/j2native/j2asm) is x86-64 assembly as a typed Java list:

```java
var jit = new Jit();
var add = jit.link(fn(int64(), int64(), retI64, (x, y) -> code(
    block(mov(RAX, x), add(RAX, y)).ret())));

add.call(40L, 2L);   // 42
```

This is not assembly in the wild. Three nets are under it:

1. **javac, while you type:** widths cannot be mixed, a read-only buffer cannot be written, every block has exactly one exit, and a branch carries the comparison it depends on.
2. **A verifier, before the first byte runs:** every register is written before it is read, on every path, and every memory access is proven to stay inside its buffer. What it cannot prove it refuses, and it says what is missing.
3. **Each call:** the buffers you pass are checked against what the function asked for.

There is also a managed mode, where Java carries out each instruction itself, and a bad access is an exception instead of a dead process. How all this works, and how to step outside of it on purpose, is in the [j2asm repository](https://github.com/j2native/j2asm).

Planned: a j2asm function linked into a j2llvm library.

## Native in the Java world, with Java tools

This is the part that is simply fun.

To get one native file on Windows you normally install a C compiler first. GraalVM native image [needs Visual Studio with Microsoft's C++ compiler](https://www.graalvm.org/latest/getting-started/windows/), and Rust in its usual form needs Microsoft's build tools, which [users report at about 6 GB](https://users.rust-lang.org/t/installing-microsoft-c-build-tools/133170).

Here you need a JDK. LLVM is just a library, a `.dll`, like any other that Java can load. j2llvm fetches the right version and its linker the first time, **four files, 34 MB**, checks each against its SHA-256, and from then on it works without the network. There is no `cl.exe`, no developer prompt, no `PATH` to set, and no C header to find.

What comes next makes it disappear completely. Planned:

- **A Maven plugin,** so that `mvn package` does all of it and puts the library beside your jar.
- **Java counterparts for native headers, on Maven Central.** You add a dependency and call the Windows or Linux API as Java methods with Java types. They are generated from the real C headers, not typed by hand; [jextract-teavm](https://github.com/jarrunner/jextract-teavm) does this today.
- **The same on Linux and macOS,** where LLVM is a `.so` or a `.dylib`.

**Building for another system** needs no second machine, because LLVM writes code for all of them. A Linux library, built on Windows from the same class files, gives the same pixels under WSL. Libraries for ARM64 are built, and have never been run. macOS has not been started. We have not put enough work into this yet. The larger part of what is left is testing.

## How much of Java

We do not try to make all of Java native, so there are levels, and each says where it ends.

| Library | What you have | State |
|---|---|---|
| None | the whole language, numbers, native memory, calls to C | works today |
| **tjdk**, a small one | strings, `StringBuilder`, lists, maps, sets, exceptions you can catch | works, with `--heap`; no streams, files, threads, `String.format` or dates |
| All of it | the JVM, or GraalVM | exists, and is not our work |

| Memory | What it is for | State |
|---|---|---|
| No heap | kernels, engines, real-time threads: an object is a value on the stack or in registers | works today |
| A heap that only grows | small tools that run and end, with one thread | works, with `--heap` |
| Regions that are freed as a whole | tools and engines that run for long | planned |
| A collector | whole applications: the JVM beside your library | exists |

The name tjdk stands for a tiny JDK, and the t is also for tea. **It is TeaVM's lesson, and partly TeaVM's code:** the collections started from its classes, under its licence and with its notices. They behave as the JDK's do, down to the order of a `HashMap` and the words of an exception. `String`, `StringBuilder` and the other core classes are our own. What is not there is refused at the line that asks for it.

For programs with several threads and a collector, j2llvm has nothing yet. In our TeaVM fork a thread with a collector runs beside threads without one, and, in a separate experiment, many threads share one collector. That work is kept, and how it might come to j2llvm is open.

**Refused without a heap,** each with its own message: arrays made while running, new strings, collections, `null` for an object, `==` between objects, static fields that change, and `catch`. With `--heap` all of these work.

## The numbers

All from one Windows laptop (Ryzen 5800H), December 2026, with LLVM 23, clang 23, rustc 1.100 and JDK 25. It was busy and warm, so each program ran many times in random order, and the tables give the time that the best tenth of the runs stayed under. The programs and the full tables are in the [j2llvm README](https://github.com/j2native/j2llvm#the-experiments), and one script runs them again.

**Speed**

| | j2llvm | C | Rust | JVM |
|---|---|---|---|---|
| one object made, matched and measured | 2.41 ns | 2.29 | **2.27** | 13.85 |
| an enum with a lambda in each constant | 3.57 ns | 3.60 | **2.96** | 20.61 |
| lambdas that wrap lambdas | 2.64 ns | 2.58 | 2.46 | **2.41** |
| a video player's colour conversion, one frame | 0.485 ms | 0.485 | **0.463** | |

Level with C to 5% behind it. By the middle run instead of the best tenth, up to 11% behind.

**Size, in bytes**

| | j2llvm | C as usual | Rust as usual | C without its runtime | Rust `no_std` |
|---|---|---|---|---|---|
| library: shapes | **2,048** | 8,704 | 285,184 | 2,048 | 2,560 |
| library: functions | **2,560** | 8,704 | 285,696 | 2,560 | 3,584 |
| library: colour conversion | **4,608** | 11,264 | 287,744 | 4,608 | 9,728 |
| program: counts primes, prints a line | **2,560** | 10,752 | 298,496 | | |

Our files are small because nothing is carried along, not because the code is cleverer. C reaches the same size, to the byte, when you take its runtime out by hand. Here it is the normal case.

**Build time and what you install**

| From source to a library | j2llvm | clang | rustc |
|---|---|---|---|
| shapes | 1.25 s | **0.38 s** | 0.56 s |
| colour conversion | 1.23 s | **0.40 s** | 0.69 s |
| the tools, on disk | **85 MB**, 34 to download | 737 MB, llvm-mingw | 901 MB |

Twenty builds of each in random order, the best tenth; the middle ones are 10 to 20% longer. j2llvm starts from class files, which your IDE or Maven has made already. javac from a cold start adds a second or a little more. So here C and Rust are faster, and the difference is under a second.

Seen from the other side, where Java goes native today: the same colour conversion took 5.5 s through TeaVM's C road, and a small matrix program took GraalVM native image about 80 s and 1.5 GB of memory on this laptop. A whole application takes it minutes. It also does far more in that time, since it compiles the Java library too. Microsoft's C++ tools, cut down to what a build needs, are 1.4 GB here.

**A whole small program, layer by layer.** This is the program of the [comparison above](#we-measured-it-and-on-a-small-program-the-theory-did-not-hold): 20 builds of each in random order, the best tenth, each with the start of its tool and after a real change of one line.

| | In Java | In the usual mix |
|---|---|---|
| Native part, started for each build | javac 0.9 s, then j2llvm 1.0 s | clang 0.7 s for C. Rust as a Node addon: `cargo check` 0.5 s, a release build with link-time optimisation 8.3 s |
| Native part, compiler kept in memory | **0.3 s** for both | not measured |
| Page, started for each build | javac 2.1 s, then TeaVM 6.2 s | tsc 0.3 s to check, esbuild 0.25 s |
| Page, compiler kept in memory | 0.8 s, with `mvn luvtea:dev` | **0.01 s**, esbuild |
| The whole program, with its usual command | 19 s, Maven | 18 s after one line of Rust, 48 s clean, npm and cargo |

Started for every build, the Java tools are level for the native part and slow for the page. TeaVM compiles 302 classes for it: the program, luvml, luvtea and what they use of Java's library. esbuild only takes the types away. Kept in memory, both Java compilers answer in under a second. For the page that mode is part of luvtea. For j2llvm we measured it by keeping the compiler loaded, and it has no such mode yet. Maven runs every stage every time, and that is nearly all of the 19 seconds. The same native part through TeaVM's C road took 7.1 s and came out at 175 KB. Through GraalVM native image, as a shared library, it took 95 s and 1.25 GB of memory, and came out at 6.4 MB (one build). Through j2llvm it is 2,560 bytes.

**The same result**

- 366 random programs ran on the JVM and natively, 379,440 calls, without one difference.
- The colour conversion gives the same picture as C, Rust and the JVM, every byte.
- To test the tests, 21 faults were planted in the compiler. All 21 are noticed.
- j2asm encodes 20,000 random instructions to the same bytes as clang's assembler. Of 30,000 random functions in each build, whatever the verifier accepts must stay inside its buffers. That is strong evidence, not a proof: two holes were found in its first days, and closed.

**Where we lose today**

- **Sums kept in memory.** A matrix kernel that keeps its 32 sums in an array takes 36 µs in C and 496 µs here, because there are no local arrays yet. With the sums in local variables it takes 34.
- **Build time.** About 1.2 seconds for a library, where clang takes 0.4 and rustc 0.6 to 0.7. A page takes 8 seconds when the compilers start for each build, where TypeScript's tools take under one.
- **For AI assistants, today.** A model pays more to work in Java at every level than in TypeScript and Rust, most of all for a new program. [We measured it](#we-measured-it-and-on-a-small-program-the-theory-did-not-hold).
- **What it can do.** Its heap is never freed while the program runs, it has one thread, and its library is small. C and Rust have no such limits.

**Who is best at what**

| | JVM | GraalVM native image | Rust or C beside Java | j2llvm |
|---|---|---|---|---|
| Best for | whole applications | whole applications as one native file | native parts, by a team that knows the language | native parts, by a team that knows Java |
| Java library | all | nearly all | none | a small one |
| Collector | yes | yes | none | none |
| Smallest result | needs a JVM | about 7 MB ([hello world in its documentation](https://github.com/oracle/graal/blob/master/docs/reference-manual/native-image/BuildOutput.md)) | 2 to 290 KB | 2 to 5 KB; 12 KB with a map, a list and strings |
| To build on Windows | JDK | JDK and Visual Studio | its own toolchain | JDK |
| Debug as Java, on the JVM | yes | yes | no | yes |

For small native parts in a Java program, written by Java developers, we know of nothing that fits better. For the other columns, use the other columns.

## Where it is useful

**In our own projects**

- **[jr](https://github.com/jarrunner/jr),** the launcher that gives a Java program its own exe. It goes through TeaVM today, 678,400 bytes, and works well. The same source, 117 files and not changed, now also builds through j2llvm: 281,600 bytes. In 1,280 launches with random settings both gave the same output and exit code every time. Besides the Java it needs Windows' own C library and three lines of C, for a function that takes a structure by value. Not tried yet: ARM64, Linux, macOS, signing and installed apps. So the released jr is still the one through TeaVM.
- **Speech recognition on any graphics card.** [Const-me's Whisper](https://github.com/Const-me/Whisper) shows what knowing the machine is worth: it speaks to the card through Direct3D 11, which Windows has anyway. By its author's measurement, 431 KB of library replaced 9.63 GB of runtime with PyTorch and CUDA, and a file took 19 seconds instead of 45. We already [call it from Java](https://github.com/xyz-jphil/xyz-jphil-const-me-whisper-ffm). Today that is a binding to its C++ library. The wish is to have that C++ side in Java as well. The shaders, the part that runs on the card, are a separate question.
- **Text recognition.** [oneocr](https://github.com/oneocr) reads images from Java, and [one of its parts](https://github.com/oneocr/onnx) runs the whole pipeline in Java over ONNX Runtime. We are thinking of experiments to make it faster. Some need nothing from here: the Vector API is in the JDK itself. Others, on the graphics card or in the innermost loops, may.
- **A few more of our own,** which we will speak about when there is something to show.

**In projects of others that we admire**

- **JavaFX on Skia.** [skiafx](https://github.com/xdsswar/skiafx) by xdsswar draws JavaFX through Skia; about 30% of it is C and C++. The same author is making [Jux](https://github.com/xdsswar/juxlang), a language with the taste of Java that becomes Rust. We are after the same thing from the other side: keep Java, and change the compiler. We think that the glue of such a project could be plain Java.
- **[qxotic](https://github.com/qxoticai/qxotic)** runs language models on the JVM, nearly all of it in Java. The last piece is about 9,500 lines of finely tuned C kernels. Those use vector instructions that j2llvm cannot name yet, so this is a goal, not an offer.

**In theory, for the rest of the Java world**

None of these has asked us, and none of it is tried. They are places where a small piece of C or C++ stands only because Java could not go there:

- **OpenJDK:** the JNI side of its libraries first, and one day, in principle, the parts of HotSpot that Metropolis had in mind.
- **JavaFX:** the window and Direct3D or Metal layers under it.
- **Netty:** its native transports for Linux and macOS.
- **Elasticsearch and OpenSearch:** the C++ kernels that compare vectors.
- **Any project with a `src/main/c` folder** and one person who still understands it.

## The whole stack, in Java

This organisation is about the native part. It is one end of a larger wish: a program that is Java from top to bottom. The other layers exist already, made by us and by others:

| Layer | In Java, with | Instead of |
|---|---|---|
| Pages and styles | [luvml](https://github.com/luvml/luvml), [luvs](https://github.com/luvml/luvs) | HTML and CSS files |
| In the browser | [luvtea](https://github.com/luvml/luvtea), young and growing, on [TeaVM](https://teavm.org) | JavaScript, TypeScript |
| Desktop | [JavaFX](https://openjfx.io), with [luvjfx](https://github.com/luvml/luvjfx) | |
| Phone | [MobileFX](https://github.com/HebiRobotics/mobilefx) on GraalVM, [Gluon Substrate](https://github.com/gluonhq/substrate), OpenJDK's own [mobile port](https://github.com/openjdk/mobile) | Swift, Kotlin |
| Server and logic | the JVM, or GraalVM | |
| **Native parts** | **[j2llvm](https://github.com/j2native/j2llvm)** | **C, C++, Rust** |
| **The hottest loops** | **[j2asm](https://github.com/j2native/j2asm)** | **assembly** |
| On the graphics card | not yet; [Project Babylon](https://openjdk.org/projects/babylon/) is working on it | shaders, CUDA |

One language, one build, one debugger, and one team that can read all of it.

## Where it is going

Done since this page began: a real program, jr, through j2llvm; names of our own, `Address`, `@Import` and `@Export` in the package `j2n` (TeaVM's `org.teavm.interop` is still accepted); the heap that grows, with arrays, strings, exceptions and the first classes of tjdk; and C code that calls back into Java.

All of this is planned:

1. **What an engine needs:** regions that are freed as a whole, threads and atomics. Threads we had under TeaVM already: a decoding thread without a collector fed a player on the JVM for ten minutes, 18,000 frames, as steadily as the same program in C on Linux. (On Windows too, at the second try; in the first, with memory nearly full, 48 frames came late, and none in C.)
2. **The Maven plugin, the header libraries and a first release,** then ARM64 and macOS, tested on real machines.

## Thank you

**[TeaVM](https://teavm.org)** and Alexey Andreev. This project began as a fork of his. `@Export` in the example above is his idea and his name for it, the collections of tjdk started from his, and from him we learned where to stop.

**[LLVM](https://llvm.org).** Every number here that says "as fast as C" is LLVM's work, on both sides of the comparison. We use the builds of [llvm-mingw](https://github.com/mstorsjo/llvm-mingw).

**OpenJDK,** for the Foreign Function and Memory API, the class-file API and jextract, without which none of this would be pure Java. And everybody in the table of those who went before.

j2native is not affiliated with any of them.

## Repositories

| Repository | What it is | State |
|---|---|---|
| **[j2llvm](https://github.com/j2native/j2llvm)** | Java class files to native libraries and programs, through LLVM | works, experimental: without a heap, or with one that grows |
| **[j2asm](https://github.com/j2native/j2asm)** | x86-64 machine code as a typed, verified Java list | works, experimental |
| **tjdk** | the small class library | works, part of the j2llvm repository |
| **[teavm](https://github.com/j2native/teavm)** | our fork of TeaVM: the first road, with its [scorecard](https://github.com/j2native/teavm/blob/experiment/no-gc/SCORECARD.md), and the work on threads and collectors under `parked/` tags | frozen, kept |

Apache License 2.0. Questions and ideas are welcome in the issues of any repository.
