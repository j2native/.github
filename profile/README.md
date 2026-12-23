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

**State, December 2026:** it works, and it is still an experiment. Version 0.1 of j2llvm is on Maven Central, with the compiler, the names for your programs and the Maven plugin, and a first Maven project builds in five minutes.

- The compiler runs on Windows, Linux and macOS, on x64 and ARM64 processors. On each of them it builds libraries and complete programs for all six, and the files are the same in every byte.
- All tests passed on real computers of all six kinds. We have not measured yet how fast the programs run on ARM64.
- With our Maven plugin, `mvn package` builds the native library together with your program.

**On this page:** [When to use it](#when-to-use-it) · [Why Java projects contain C and C++](#why-java-projects-contain-c-and-c) · [Why it is as fast as C and Rust](#why-it-is-as-fast-as-c-and-rust) · [The same Java in every part of a program](#the-same-java-in-every-part-of-a-program) · [AI assistants](#ai-assistants-work-well-with-it) · [j2llvm](#j2llvm) · [j2asm](#j2asm) · [What you have to install](#what-you-have-to-install) · [How much of Java works](#how-much-of-java-works) · [Measurements](#measurements) · [Where we use it](#where-we-use-it) · [Other tools for Java](#other-tools-for-java) · [History](#history) · [Plans](#plans) · [Repositories](#repositories)

## When to use it

**Use it when a small part of your Java program has to be native.** You write that part in Java as well. You keep your IDE, your debugger, your tests and your colleagues who can read the code.

We do not say no to Python, Rust, TypeScript, Go or C. We use what is good in each of them. These are our rules:

1. **Use libraries that exist,** in whatever language they are written. We use LLVM (C++), FFmpeg (C), ONNX Runtime (C++) and Whisper by Const-me (C++) from Java.
2. **Write new code in one language:** Java or another JVM language, with one build (Maven or Gradle).
3. **Generate the code that connects the two.** The tool jextract reads the header file of a C library and writes the Java classes for it. One call from Java into a native library takes [about 10 nanoseconds](#what-a-call-from-java-costs) on our laptop.

**j2llvm does not try to do everything.** It is for calculations, engines and small tools. If you need a garbage collector, many threads or the whole Java library, run that part on the JVM. If there is a good library in C or Rust, call it. j2llvm can call C functions, and C can call the functions that you write. It can also write an object file, which your C compiler links into a C program.

**Should you use j2llvm or Rust?** If a good library already exists in Rust, C or C++, use it and call it from Java. Write new native code in Java, on the JVM or with j2llvm. So far we have not had a single case in which we needed to write Rust. If you have such a case, write that part in Rust. One example could be native code in which many threads share the same memory, because j2llvm has only one thread today. We expect this in less than 1% of all cases.

## Why Java projects contain C and C++

**Many well-known Java projects are partly written in C or C++.** These are the shares, counted in bytes by GitHub in December 2026, with tests:

- [OpenJDK](https://github.com/openjdk/jdk): 22%, and 2.6% assembly
- [Eclipse OpenJ9](https://github.com/eclipse-openj9/openj9): 55%
- [JavaFX](https://github.com/openjdk/jfx): 72%, because it contains a web browser engine
- [libGDX](https://github.com/libgdx/libgdx): 43%
- [Conscrypt](https://github.com/google/conscrypt): 12%
- [OpenSearch k-NN](https://github.com/opensearch-project/k-NN): 8%
- [qxotic](https://github.com/qxoticai/qxotic): 6%
- [GraalVM](https://github.com/oracle/graal) and [Elasticsearch](https://github.com/elastic/elasticsearch): 3%
- [Netty](https://github.com/netty/netty): 2%

**This native code is hard for a Java team to maintain.** It is often the fastest and most important part, but only a few people in the team know C++. So it gets fewer reviews, fewer tests and fewer improvements.

**We want Java teams to write this part in Java.** We estimate that j2llvm is enough for about 99% of it. For the few loops where every instruction counts there is j2asm.

We mean the native code that a project writes itself. There is no need to rewrite a C library that somebody else maintains.

**The JDK is moving in the same direction:**

- The C2 compiler of the JVM is written in C++. [People who know it say](https://www.infoq.com/articles/Graal-Java-JIT-Compiler) that it "has become very hard to maintain and extend". The newer Graal compiler is written in Java.
- In 2017 OpenJDK started [Project Metropolis](https://openjdk.org/projects/metropolis), to "re-implement significant parts of Hotspot's C++ runtime in Java itself". The project was [paused in 2021](https://mail.openjdk.org/pipermail/metropolis-dev/2021-June/000046.html). Its members wrote that they still think it is the "right direction for some components".
- The mathematics library behind `StrictMath` was written in C. Since JDK 21 [it is written in Java](https://bugs.openjdk.org/browse/JDK-8171407).

## Why it is as fast as C and Rust

**C, C++, Rust, Swift, Julia and j2llvm all use the same optimiser: [LLVM](https://llvm.org).** Each language has its own compiler for the first step. Then LLVM turns the program into fast machine code. j2llvm does this first step for Java, so your Java code gets the same optimiser.

You also keep the advantages of Java:

- **You debug on the JVM.** The same class files run there, so you can find your mistakes before you compile to native code.
- **You can use modern Java:** records, sealed types and pattern matching in `switch`, even without a heap.
- **The arithmetic is safe to rely on.** In Java an integer overflow has a defined result, and a division by zero stops the program and tells you the line. In C the result of both is undefined.
- **The files are small,** because they contain no runtime.

## The same Java in every part of a program

**Programs with several languages need extra work.** You write the same data types in each language, you write code that connects them, and you learn several compilers.

Here is an example: a web page with a slider that makes a picture brighter. This is the native part, in Java:

```java
public final class Pixels {
    /** Normal Java. Every part of the program can call this method. */
    public static int adjust(int value, int brightness) {
        return Math.max(0, Math.min(255, value + brightness * 255 / 100));
    }

    @Export(name = "brighten")
    static void brighten(Address rgba, int pixels, int brightness) {
        for (int i = 0; i < pixels * 4; i++)
            if (i % 4 != 3)
                rgba.add(i).putByte((byte) adjust(rgba.add(i).getByte() & 255, brightness));
    }
}
```

j2llvm compiles it to a library of 2,560 bytes. The web page also needs the formula, to show a preview while you move the slider. The browser code simply calls `Pixels.adjust(value, brightness)`, and [TeaVM](https://teavm.org) compiles it to JavaScript. So the formula exists only once. If you change it, the native library and the web page both change. If you rename it, your IDE renames it everywhere.

## AI assistants work well with it

**We tested whether an AI assistant can work with Java in every part of a program.** We wrote one small program in three versions: completely in Java, in TypeScript and Rust, and in TypeScript, Java and C. It has a web page with a picture, two sliders and a histogram, a server, native code and one loop in assembly. Claude then built each program from a description, changed it, moved a formula to the browser, repaired a mistake and answered questions about the code. We did this 113 times, with Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, and we checked the results with tests that Claude could not see.

- **The results were right.** In Java 35 of 36 results passed all tests. In TypeScript and Rust 36 of 36 did.
- **Claude learned our libraries quickly.** AI models have seen millions of TypeScript and Rust programs, but they had never seen luvtea or j2asm. A guide of about 800 words was enough: all nine Java programs that Claude built from the description were right.
- **Claude did not make more mistakes in Java.** It made 24 compile errors in Java, and 25 in TypeScript and Rust. The Java compiler found all 24 before the program ran.
- **Changing Java code was as easy for Claude.** We asked after each task how hard it was. The answer was the same for Java as for TypeScript and Rust: 2 or 3 points out of 10.
- **The formula was written only once in Java.** In TypeScript and Rust, Claude had to write it a second time for the browser.
- **The error messages help.** When j2llvm or j2asm does not accept your code, the message says what to write instead. j2asm rejected a function three times, and each time Claude read the message and repaired the function.

**We also improve our libraries for AI assistants.** We asked a small AI model to guess the method names in [luvml](https://github.com/luvml/luvml) and [luvs](https://github.com/luvml/luvs), our libraries for HTML and CSS. When it guessed a different name, we changed the library. Before the change 5 of 30 new CSS examples were right, and afterwards 29 of 30 ([the test is public](https://github.com/luvml/luvs/tree/main/ai-bias)).

We have now done the same for luvtea and j2asm, and each has a short guide. Claude Haiku, a small model, read only the guide and could not compile anything. We gave it new tasks that we had not used while we improved the libraries:

- **luvtea:** all 20 web pages worked (ten tasks, two times). We tested every page by clicking and typing in a browser ([the tasks and answers](https://github.com/luvml/luvtea/tree/master/ai-bias)).
- **j2asm:** all 69 functions were right (23 tasks, three times). Without the guide 29 of 69 were right ([the tasks and answers](https://github.com/j2native/j2asm/tree/main/ai-bias)). Since then the guide has become longer, because j2asm has more instructions now, and we have not repeated the test.

For large programs we have made [jacli](https://github.com/littlejlib/jacli). It tells an AI assistant who calls a method and which classes implement an interface, using the Java compiler.

## j2llvm

[j2llvm](https://github.com/j2native/j2llvm) reads your class files, gives them to LLVM and writes a native library.

**Without a heap** (the normal mode) you can use records, generic records, sealed types, pattern matching with conditions, interfaces, enums with methods, lambdas, method references and constant strings. **With a heap** (the option `--heap`) you can also use `null`, lists, maps, new strings, arrays and `catch`.

**Your code gives the same result on the JVM and as native code.** If j2llvm cannot guarantee that, it stops and tells you what to write instead. This is an example of such a message:

```
Counter.java:11: [V3-shared] 'Counter' can change after it is made, and here a second copy of it would be needed (stored in a second variable).
    Why: On the JVM both names would mean the same object, so a change made through one is seen through the other. A copy would not see it.
    Instead: Make it a record and build a new one for each change, or keep it in one local variable and pass it to methods, which is allowed.
```

## j2asm

[j2asm](https://github.com/j2native/j2asm) lets you write x86-64 assembly as Java code, for Windows and Linux:

```java
var jit = new Jit();
var add = jit.link(fn(int64(), int64(), retI64, (x, y) -> code(
    block(mov(RAX, x), add(RAX, y)).ret())));

add.call(40L, 2L);   // 42
```

A function can have up to six parameters. There are vector instructions for floats, for integers, and also for bytes and 16-bit numbers. So you can write loops over the pixels of a picture or the samples of a sound. [This example](https://github.com/j2native/j2asm/blob/main/src/test/java/j2asm/PixelRow.java) turns the brightness and colour values of a video into pixels, sixteen pixels in each step.

**Your assembly is checked three times before it can do damage:**

1. **By the Java compiler, while you write.** For example, you cannot mix registers of different sizes or write to memory that is read-only.
2. **By j2asm, before the code runs.** It checks that every register has a value before it is read, and that every memory access stays inside its buffer. Windows and Linux pass the parameters in different registers. So j2asm also checks, on every computer, that your function reads the right parameters on both systems. If it cannot prove this, it rejects the code and tells you what is missing. This happens once, when the function is loaded.
3. **When you call the function.** j2asm checks that the buffers you pass are large enough.

**The check at the call costs very little.** It is a short comparison in Java, which takes a few nanoseconds and does not depend on the size of the buffer. So write the whole loop in assembly and call the function once. Then the check also happens only once, and not for every element. We have [measured what a call costs](#what-a-call-from-java-costs).

**You decide for each function how much is checked:**

- **Buffers, the normal way:** all three checks, as described above.
- **Only numbers:** a function that gets only numbers has nothing to check at the call.
- **`Raw`:** you pass an address as a number and read or write there with `Raw`. j2asm does not check this address at all, so a mistake can crash the program. The word `Raw` in your code shows where you do this.
- **In a native program without a JVM** (possible today through TeaVM): the first two checks are done when you build it. There is no check at the call, so your own code has to pass buffers that are large enough.
- **Test mode:** Java carries out every instruction itself and checks every memory access. This is slow, but a mistake is a Java exception and not a crash. Use it to find mistakes.

Today you call these functions from the JVM. We plan to let j2llvm libraries call them too.

## What you have to install

**You only need a JDK.** The first time you run j2llvm, it downloads LLVM and a linker, checks the files and keeps them. On Windows this is 34 MB, on Linux 84 MB and on macOS 125 MB. After that you can work without the internet. You do not need a C compiler, Visual Studio or header files.

Other tools need more on Windows: GraalVM native image [needs Visual Studio with the C++ compiler](https://www.graalvm.org/latest/getting-started/windows/), and Rust normally needs Microsoft's build tools, [about 6 GB according to users](https://users.rust-lang.org/t/installing-microsoft-c-build-tools/133170).

**With Maven, the native library is built together with your program.** You mark a method with `@Export` and add our plugin to your `pom.xml`:

```xml
<plugin>
    <groupId>io.github.j2native</groupId>
    <artifactId>j2llvm-maven-plugin</artifactId>
    <version>0.1-SNAPSHOT</version>
    <executions><execution><goals><goal>build</goal></goals></execution></executions>
</plugin>
```

`mvn package` then builds the native library and puts it into your jar. The plugin also writes a Java class that calls the library, with the same methods. For the class `Pixels` from the example above this class is called `PixelsNative`:

```java
PixelsNative.brighten(picture, width * height, 30);   // picture is a MemorySegment
```

**For a short function that you call very often,** you can add `critical = true` to `@Export`. The call is then cheaper, and you can pass a Java array without copying it. In return the garbage collector has to wait until the function is finished. So the function should need much less than a millisecond, and it must not call back into Java, because that would end the JVM.

The plugin is on Maven Central as `io.github.j2native:j2llvm-maven-plugin:0.1`, and the programs use `io.github.j2native:j2n:0.1`. The [j2llvm README](https://github.com/j2native/j2llvm#five-minutes) shows the steps with a complete example.

**You can build for another system from your own computer.** Windows, Linux and macOS all build libraries and programs for all three systems, for x64 and for ARM64 processors.

- **For Linux:** a program that calls no C function is a single file and needs no C library. A program that calls C functions needs glibc 2.17, which is from 2012, or a later version.
- **For macOS:** you do not need a Mac or Apple's SDK to build. The files run on macOS 11 and later. If people download your program with a browser, it needs your own signature and Apple's check, like every other program for the Mac.

## How much of Java works

**The library:**

- **Without `--heap`:** the Java language, numbers, native memory and calls to C functions, also to those like `printf` that take any number of arguments.
- **With `--heap`:** also strings, `StringBuilder`, lists, maps, sets and exceptions. This small library is called tjdk. It has no streams, files, threads, `String.format` or dates.
- **The complete Java library:** use the JVM for this, or GraalVM.

**The memory:**

- **No heap:** objects live on the stack or in registers. This is the best choice for calculations and engines.
- **A heap that only grows:** for small tools that do their work and end. The memory is freed when the program ends.
- **Memory that you free in blocks:** planned, for tools that run for a long time.
- **A garbage collector:** use the JVM for this.

Part of tjdk comes from TeaVM, under its licence. The collections behave like those of the JDK. If you use something that tjdk does not have, j2llvm tells you the line.

## Measurements

We measured everything on one Windows laptop (Ryzen 5800H) in December 2026, with LLVM 23, clang 23, rustc 1.100 and JDK 25. Each program ran many times in random order. The numbers are the time that the fastest tenth of the runs reached. You can repeat most of the measurements with one script: they are in the [j2llvm README](https://github.com/j2native/j2llvm#the-experiments).

### How fast the programs run

| | j2llvm | C | Rust | JVM |
|---|---|---|---|---|
| make an object and read it | 2.41 ns | 2.29 | 2.27 | 13.85 |
| call a lambda in an enum | 3.57 ns | 3.60 | 2.96 | 20.61 |
| call a lambda inside a lambda | 2.64 ns | 2.58 | 2.46 | 2.41 |
| convert the colours of one video frame | 0.485 ms | 0.485 | 0.463 | |

j2llvm is as fast as C or up to 5% slower. If you compare the middle run and not the fastest tenth, it is up to 11% slower.

We also wrote the main calculations of a speech recognition model in Java. They give the same results as the C versions and are about as fast. For example, one matrix block takes 34 microseconds in Java and 36 in C. One tip: keep the sums in local variables. There are no local arrays yet, and with the sums in memory the same block takes 496 microseconds.

### How large the files are, in bytes

| | j2llvm | C | Rust |
|---|---|---|---|
| library "shapes" | 2,048 | 8,704 | 285,184 |
| library "functions" | 2,560 | 8,704 | 285,696 |
| library for video colours | 4,608 | 11,264 | 287,744 |
| program that counts prime numbers | 2,560 | 10,752 | 298,496 |

C and Rust add a runtime to every file, and j2llvm does not. You can also remove the runtime in C and Rust by hand. Then C files are as small as ours, and Rust files almost.

These are files for Windows. On a Mac with an ARM64 processor the files are larger, because there every part of a file begins on a page of 16 KB. The [calculator](https://github.com/j2native/j2llvm/tree/main/examples) from our examples has 67 KB on such a Mac, and 37 KB on a Mac with an x64 processor.

### What a call from Java costs

We called a function that only gives back its argument:

- **j2llvm:** 9 to 12 nanoseconds, and 7 to 9 with `critical = true`.
- **j2asm:** 14 nanoseconds, and 11 with `linkCritical`, where the garbage collector also has to wait. If you use `Jit.forever()`, the code stays in memory until the program ends. Then a call takes 8 to 9 nanoseconds, and 6 to 7 with `linkCritical`. You can keep the function in a constant or in a normal variable. Before, a call from a variable took 20 to 30 nanoseconds.
- **The JDK alone,** with nothing checked: 6 nanoseconds for a critical call to the same code.

**A Java array without a copy:** we added up an array of 2,048 numbers with j2llvm. The critical call took 220 to 270 nanoseconds. When the array was copied to native memory first, it took 500 to 510, and in plain Java 380 to 390. We built this library for our own processor (`--cpu native`). Built for any x64 processor, it was slower than plain Java, with and without the copy.

These times are the middle one of nine rounds. The processor was held at 2.0 of its 3.2 GHz, so compare them with each other and not with the times of another computer.

### How long you wait after a change

- **You can test most changes on the JVM,** right after the Java compiler, without any native build.
- **Native library:** about 0.25 seconds after you save the file. You start `mvn j2llvm:dev` once, and it builds the library again after every change. We measured this with a small library, after the first ten builds. When the compiler has to start first, it takes about one second, after the Java compiler. C takes 0.7 seconds for the same library.
- **Web page:** about 0.8 seconds with `mvn luvtea:dev`.
- **The complete example program** with page, server and native code: 19 seconds with Maven. The version in TypeScript and Rust takes 18 seconds with npm and cargo.
- **GraalVM native image** needs 95 seconds and 1.25 GB of memory for the same small library, and the file has 6.4 MB. GraalVM is made for complete applications, and for them it is the right tool.

### How we know that the results are right

- We ran 436 random programs on the JVM and as native code, with 438,240 calls. There was no difference.
- The converted video frames are identical to those of C, Rust and the JVM, in every byte.
- To test our tests, we put 115 mistakes into the compiler, its library and the Maven plugin on purpose. At first the tests did not find all of them, so we improved the tests. Now they find all 115.
- All tests passed on six computers at GitHub: Windows, Linux and macOS, each with an x64 processor and with a real ARM64 processor. Each computer also built the same library and the same program for all six systems, and the files were identical in every byte.
- j2asm translates 40,000 random instructions to the same bytes as the assembler of clang.
- In every build j2asm checks 90,000 random functions. If it accepts a function, the function must not read or write outside its buffers, and it must give the same result with the registers of Windows and with those of Linux. In the first days we found two errors in this check and repaired them.
- In December 2026 an independent review tried to break this check of j2asm. It found no function that reads or writes outside its buffers. It found two other mistakes: one instruction could end the JVM, and a function could write old values from the JVM into your buffer. We repaired both.
- **After that we found two more mistakes in the public version of j2asm.** The second repair had missed one instruction, `vfmadd231ps`. So a function could still write old values from the JVM into your buffer, although this page said that it was repaired. And a function that used the register `rsi` for its own values could lose its second parameter on Linux. It stayed inside its buffers, but its result was wrong, and there was no message. Both are repaired now, and each has its own test. If you have built j2asm before, please build it again.

### What is still missing

- j2llvm does not support threads itself, and it does not free memory while the program runs. The Java part of your program, on the JVM, has threads and a garbage collector as usual.
- Memory that you access with `Address` is not checked, as in C.
- j2asm has no instructions for ARM64 processors and does not run on macOS yet, except in its slow test mode.

## Where we use it

Three programs of ours show how this works. Each is written in Java, and each shows another way to make Java native: a whole program, one loop inside a program on the JVM, and a program for the graphics card and the processor.

**jr: a whole program.** [jr](https://github.com/jarrunner/jr) gives a Java program its own exe file. The released version is compiled with TeaVM and has 678,400 bytes. We compiled the same 117 Java files with j2llvm, without changing them, and the exe has 282,112 bytes. We started both versions 2,280 times with random settings, and they always did the same. One difference did not show in this test, and we found it a day later: a program with a window that crashed at its start showed no error message. That is repaired. On Windows Server 2022 it crashed in 45 of 50 starts: jr had closed one of its standard files, and when Java asked about it, C's library ended the program. The released jr makes the same mistake; its start-up code makes C's library answer with an error, which hides it. Both are repaired: jr keeps its files in order, and j2llvm gives a program the same answer from C's library as the released jr has. After that it crashed in none of 150 starts, and it did the same as the released jr on Windows Server 2022 and 2025, Windows on ARM64, and Linux. The new version also needs three lines of C. We have compared it on Linux too. Before we release it, we still have to test it on macOS and on Windows computers with an ARM64 processor.

**Text recognition: one loop of a program that stays on the JVM.** [oneocr](https://github.com/oneocr/onnx) is a Java library that runs the text recognition engine of the Windows 11 Snipping Tool without its DLL. It runs the engine's networks with ONNX Runtime. Most of the work of reading a line is one operation, the 3x3 convolution. We wrote it again in Java, with a method that needs a quarter of the multiplications, and j2llvm compiles those few classes into a library of about 20 KB inside the jar. The rest of the program stays on the JVM, and ONNX Runtime still does the rest of the networks. j2asm is not used here.

This is what such Java looks like. In the native library, this record of eight floats is one processor register and never an object ([V8.java](https://github.com/oneocr/onnx/blob/main/src/main/java/oneocr/onnx/V8.java), [Kernels.java](https://github.com/oneocr/onnx/blob/main/src/main/java/oneocr/onnx/Kernels.java)):

```java
record V8(float a, float b, float c, float d, float e, float f, float g, float h) {
    /** this + o * k, rounded once. */
    V8 plus(V8 o, float k) {
        return new V8(Math.fma(o.a, k, a), Math.fma(o.b, k, b), Math.fma(o.c, k, c), Math.fma(o.d, k, d),
                Math.fma(o.e, k, e), Math.fma(o.f, k, f), Math.fma(o.g, k, g), Math.fma(o.h, k, h));
    }
}
```

| milliseconds a page (lower is better) * | ONNX Runtime alone | with our kernels | oneocr.dll |
|---|---|---|---|
| 14 languages | 2471 | 1017 | 2604 |
| sloped, blurred and tiny print | 3272 | 1223 | 3457 |
| old scanned forms | 894 | 751 | 1116 |

\* One warm laptop (Ryzen 7 5800H, held at 2.0 of its 3.2 GHz), in use. The accuracy and the memory are in [the project's table](https://github.com/oneocr/onnx#compared-with-oneocrdll).

The text is the same with and without the kernels, but for a rare letter. Where they cannot run, as on macOS, ARM or JDK 22 to 24, ONNX Runtime does all the work and the program is the same. Not all of the gain came from j2llvm: much of what we gained over our own earlier version came from changes in ordinary Java, such as looking at the page once and not four times. Our first kernels were slower than ONNX Runtime when all processor cores were at work, until we no longer wrote the large layers to memory. And the DLL is still ahead in two things: on small pages it needs less memory, and on old, dirty forms it gives a little less stray text.

**Speech recognition: the graphics card and the processor, with j2llvm and j2asm.** [d3dwhisper](https://github.com/speechfx/d3dwhisper) turns speech into text on Windows ([download](https://github.com/speechfx/d3dwhisper/releases/latest)). It is one exe of 363,008 bytes, made with j2llvm and j2asm, and nothing else has to be installed: no JVM, no Python, no CUDA, no DLL that Windows does not have. For comparison, the same with the C++ program parakeet.cpp and CUDA is about 980 MB, and Whisper with PyTorch and CUDA is 9.63 GB. It reads NVIDIA's Parakeet models and OpenAI's Whisper models. Only the code that runs on the graphics card itself is written in Direct3D's own language, HLSL. On our laptop it was faster than the other programs we tried, and it made about the same number of mistakes:

| seconds of sound in one second (higher is better), Parakeet 0.6b-v3 q8 * | graphics card | processor |
|---|---|---|
| d3dwhisper, j2llvm + HLSL | 80 | |
| d3dwhisper, j2llvm + j2asm | | 13.5 |
| [parakeet.cpp](https://github.com/mudler/parakeet.cpp), C++, with CUDA on the card | 54 | 4.3 |
| [jinfer](https://github.com/qxoticai/qxotic), Java and C | | 7.2 |

\* The middle of three runs, on one hot and busy laptop (Ryzen 5800H without AVX-512, RTX 3060). The runs lay far apart, and those on the card overlap. On a newer processor the order may be another, and jinfer's matrix kernels, measured by themselves, are faster than ours. All numbers and conditions are [here](https://github.com/speechfx/d3dwhisper/blob/main/BENCHMARKS.md).

**The exe is only one shape of it.** The same Java sources also give a native library, which a program on the JVM, for example with JavaFX, loads through Java's own foreign function API. And the same class files run on the JVM alone, without j2llvm. On the graphics card that is as fast. On the processor it is about a third as fast (28 and 77 with the smaller model), because LLVM makes better vector code of the Java loops; the loops in j2asm are the same in both. On the JVM those Java loops could be written with the Java Vector API, which is still in incubation, or with j2asm.

**What it showed us about our own tools.** Almost everything is ordinary Java through j2llvm: threads, sound, attention, and all calls to Windows. But a plain Java loop was not enough for the innermost products of whole numbers, because LLVM did not find the best instructions. We wrote these two loops with j2asm, 150 and 204 bytes of machine code, and they became about twice as fast. The threads are started directly through Windows; j2llvm itself does not support them yet.

**The model for it was [the version by Const-me](https://github.com/Const-me/Whisper),** a C++ library of only 431 KB that also uses Direct3D. The usual way needs 9.63 GB of PyTorch and CUDA. Its author measured 19 seconds for a recording that took 45 seconds with PyTorch. Before, we [called this library from Java](https://github.com/xyz-jphil/xyz-jphil-const-me-whisper-ffm).

**You do not have to choose.** jr is a native program from end to end. oneocr is a program on the JVM with one native part. d3dwhisper is a program, a library or plain Java on the JVM. We draw no line between the JVM, GraalVM, j2llvm and j2asm: use each where it fits, or only one of them.

**Other projects in which we think it could help.** They have not asked us, and we have not tried it:

- [skiafx](https://github.com/xdsswar/skiafx) draws JavaFX with the library Skia. About 30% of it is C and C++, and we think that a part of this could be Java. Its author also makes [Jux](https://github.com/xdsswar/juxlang), a language similar to Java that is translated to Rust.
- [qxotic](https://github.com/qxoticai/qxotic) runs AI models on the JVM. Its fastest part is about 9,500 lines of C with special processor instructions. j2llvm alone cannot replace it, but such loops can be written with j2asm, as d3dwhisper does for processors with AVX2. We have not tried it with the code of qxotic, and there is nothing yet for AVX-512 and ARM64.
- OpenJDK, JavaFX, Netty, Elasticsearch and OpenSearch all contain small parts in C or C++ that connect Java to the system or do fast calculations.

## Other tools for Java

j2native is for native code. For the other parts of a program there are these tools:

- **Web pages and CSS:** [luvml](https://github.com/luvml/luvml) and [luvs](https://github.com/luvml/luvs)
- **Browser code:** [luvtea](https://github.com/luvml/luvtea) with [TeaVM](https://teavm.org)
- **JavaScript libraries:** [ts2jso](https://github.com/teavmfans/ts2jso) generates Java classes from TypeScript declarations
- **Desktop:** [JavaFX](https://openjfx.io), with [luvjfx](https://github.com/luvml/luvjfx)
- **Phone:** [MobileFX](https://github.com/HebiRobotics/mobilefx), [Gluon Substrate](https://github.com/gluonhq/substrate) and the [mobile port of OpenJDK](https://github.com/openjdk/mobile)
- **AI models:** [qxotic](https://github.com/qxoticai/qxotic)
- **Graphics card:** Direct3D from j2llvm, as in [d3dwhisper](https://github.com/speechfx/d3dwhisper) and described [above](#where-we-use-it); [TornadoVM](https://www.tornadovm.org), which compiles Java for the graphics card; and [HAT](https://github.com/openjdk/babylon/tree/code-reflection/hat), which OpenJDK is developing

**The same Java code can run on the desktop and in the browser.** We tested this with [prosefx](https://github.com/prosefx), our text editor for the desktop. We compiled it to JavaScript with TeaVM and did not change the part that edits the text. We only wrote a new user interface for the browser, 400 lines, because the desktop version uses JavaFX. After 3,000 random edits the results on the JVM and in JavaScript were identical.

The page of [javafanboys](https://github.com/javafanboys) shows a code example for each of these tools.

## History

**People have compiled Java to native code for almost thirty years.** We studied their projects before we started:

- **1998, GCJ,** part of the C compiler GCC. Its team wrote the whole Java library again. It stopped near Java 5 and was [removed from GCC](https://gcc.gnu.org/gcc-7/changes.html) in 2017.
- **2000, [Excelsior JET](https://en.wikipedia.org/wiki/Excelsior_JET).** A good commercial product with the complete Java library. It ended in 2019 with Java 8.
- **2008, [Avian](https://github.com/ReadyTalk/avian).** It made complete programs with a window in about 1 MB. There has been no work on it since 2020.
- **2012, RoboVM, today [MobiVM](https://github.com/MobiVM/robovm).** It uses the Java library of Android and still works on iPhones. One expert needed six years to move it to a newer version of that library.
- **2013, [TeaVM](https://teavm.org).** It has its own small library. It is in daily use for programs in the browser, and since 2018 it can also produce C.
- **2017, `jaotc`,** part of the JDK. It was [removed in JDK 17](https://openjdk.org/jeps/410), because few people used it and it was a lot of work.
- **2018, [GraalVM native image](https://www.graalvm.org).** It is the best way to compile a complete Java application to native code.
- **2020, [qbicc](https://github.com/qbicc/qbicc).** A research project that used LLVM. There has been little work on it since 2024.

**We learned that the Java library is harder than the compiler.** A project that supports the whole library has to update it with every new Java version, and only a large company can do that. The library is also very connected. We measured that one loop with a `StringBuilder` needs 2,546 classes of the JDK, because an error message needs formatting, formatting needs languages and dates, and so on.

**The author of TeaVM solved this with a small library and clear limits.** That is why TeaVM is still alive after thirteen years. We do the same.

**We started with TeaVM.** Our launcher [jr](https://github.com/jarrunner/jr) is compiled with TeaVM's C output. We made a copy of TeaVM and tested how far we could go with it. The results are in [this scorecard](https://github.com/j2native/teavm/blob/experiment/no-gc/SCORECARD.md), good and bad ones. It worked, but for small libraries it was too much: Java was translated to C, then a C compiler was needed, and a C runtime was added. So we tried to give the Java class files directly to LLVM. Our first version had 172 lines. It was as fast as C, and the library for video colours had 4 KB and no longer 92 KB.

**These are the decisions we made:**

- Start without a library, and then add a small one.
- If something is not supported, say so clearly, with the line, the reason and a solution.
- Do not compete with the JVM. It runs the rest of your program.
- Do not write a garbage collector.
- Use LLVM, in one fixed version.
- Read class files with the official library of the JDK, so that new Java versions do not break the compiler.

Because of these decisions the compiler has only about 3,400 lines of Java, and the small library about 1,500. A few people can understand all of it.

## Plans

1. **Features for engines:** memory that you free in blocks, threads and atomic operations. We already had threads in our copy of TeaVM: a video decoder ran for ten minutes as steadily as the same program in C.
2. **Libraries for the Windows and Linux functions on Maven Central.** The compiler and the Maven plugin are there since version 0.1. You will then add a dependency and call these functions like normal Java methods. Our tool [jextract-teavm](https://github.com/jarrunner/jextract-teavm) already generates such classes from the C header files.

## Thank you

- **[TeaVM](https://teavm.org)** and its author Alexey Andreev. Our project began as a copy of TeaVM. The name `@Export`, a part of our library and many ideas come from there.
- **[LLVM](https://llvm.org).** LLVM makes our programs fast. We use the builds of [llvm-mingw](https://github.com/mstorsjo/llvm-mingw).
- **[JPassport](https://github.com/boulder-on/JPassport).** It showed us how to make the calls of j2asm cheaper.
- **OpenJDK,** for jextract and for the Java functions with which we call native code and read class files.

j2native is not affiliated with any of these projects.

## Repositories

- **[j2llvm](https://github.com/j2native/j2llvm):** compiles Java to native libraries and programs. It contains the small library tjdk. Works, experimental.
- **[j2asm](https://github.com/j2native/j2asm):** assembly as Java code. Works, experimental.
- **[teavm](https://github.com/j2native/teavm):** our copy of TeaVM, with our first experiments. We do not develop it any more.

The licence is Apache 2.0. If you have a question or an idea, please open an issue in one of the repositories.
