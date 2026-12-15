# native-terminal

[![Build status](https://github.com/alexarchambault/native-terminal/actions/workflows/ci.yml/badge.svg)](https://github.com/alexarchambault/native-terminal/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.alexarchambault.native-terminal/native-terminal.svg)](https://central.sonatype.com/artifact/io.github.alexarchambault.native-terminal/native-terminal)

*native-terminal* is a small Java library to set up and interact with terminals in a native fashion. It lets you
- query the terminal size, and
- on Windows, change the console mode so that it accepts ANSI escape codes.

Unlike [JLine](https://github.com/jline/jline3), which sets up a whole terminal abstraction,
*native-terminal* only makes the few system calls needed for that: `ioctl` on Linux / macOS, and
`kernel32.dll` functions like [`SetConsoleMode`](https://learn.microsoft.com/en-us/windows/console/setconsolemode)
or [`GetConsoleScreenBufferInfo`](https://learn.microsoft.com/en-us/windows/console/getconsolescreenbufferinfo)
on Windows. This lowers the odds of something going wrong, when generating or using a GraalVM native image for example.

It relies on internals of the [jline-native](https://github.com/jline/jline3/tree/master/native) library
to make these calls (or on the [FFM API](#jdk-22-and-later) on JDK 22 and later), and also works from
GraalVM native images.

## Installation

*native-terminal* requires Java 8 or later.

sbt:
```scala
libraryDependencies += "io.github.alexarchambault.native-terminal" % "native-terminal" % "0.1.0"
```

Mill:
```scala
def mvnDeps = Seq(
  mvn"io.github.alexarchambault.native-terminal:native-terminal:0.1.0"
)
```

Scala CLI:
```scala
//> using dep io.github.alexarchambault.native-terminal:native-terminal:0.1.0
```

Gradle:
```kotlin
implementation("io.github.alexarchambault.native-terminal:native-terminal:0.1.0")
```

Maven:
```xml
<dependency>
  <groupId>io.github.alexarchambault.native-terminal</groupId>
  <artifactId>native-terminal</artifactId>
  <version>0.1.0</version>
</dependency>
```

The latest version is [![Maven Central](https://img.shields.io/maven-central/v/io.github.alexarchambault.native-terminal/native-terminal.svg)](https://central.sonatype.com/artifact/io.github.alexarchambault.native-terminal/native-terminal).

### Upgrading from 0.0.x

From 0.1.0 onwards, `native-terminal` is the only module published. Former modules were
merged into it, or dropped:
- `native-terminal-graalvm`: its GraalVM native image substitutions now ship in `native-terminal`
  (see [GraalVM native images](#graalvm-native-images)). Remove it from your dependencies.
- `native-terminal-fallbacks`: this was an empty artifact, kept for compatibility. `TerminalScriptFallbacks`
  lives in `native-terminal` (see [Fallbacks running external processes](#fallbacks-running-external-processes)).
  Remove it from your dependencies.
- `native-terminal-no-ffm`: this was the same as `native-terminal`, minus the [FFM-based implementation](#jdk-22-and-later)
  used on JDK 22 and later. Depend on `native-terminal` instead.

## Usage

### Change terminal mode

Change the terminal mode on Windows, so that it accepts ANSI escape codes with
```java
import io.github.alexarchambault.nativeterm.NativeTerminal;

boolean success = NativeTerminal.setupAnsi();
```

A returned value of `false` means ANSI escape codes aren't supported by the Windows version you're running on.
These are supposed to be supported by Windows 10 build 10586 (Nov. 2015) onwards.

Calling this method is safe on other platforms. It simply returns true in that case.
It also returns true without changing anything on Windows, if the current process isn't
attached to a terminal (if its output is redirected for example).

On Windows, it throws an `IOException` if the current console mode can't be read.

### Get terminal size

```java
import io.github.alexarchambault.nativeterm.NativeTerminal;
import io.github.alexarchambault.nativeterm.TerminalSize;

TerminalSize size = NativeTerminal.getSize();
int width = size.getWidth();
int height = size.getHeight();
```

The size is queried for the standard output of the current process. If it isn't a terminal
(if it's redirected to a file or a pipe for example), the native calls fail, and the returned size
can be 0 × 0 rather than an exception being thrown. Check for a non-positive width or height if your
application can run with its output redirected.

If you call this method often, you might want to use `TerminalSizeCache` instead.

```java
import io.github.alexarchambault.nativeterm.TerminalSize;
import io.github.alexarchambault.nativeterm.TerminalSizeCache;

// Create a single instance, and re-use it throughout your application
TerminalSizeCache cache = new TerminalSizeCache();

TerminalSize size = cache.getSize();
int width = size.getWidth();
int height = size.getHeight();
```

On Linux / macOS, creating a `TerminalSizeCache` registers a handler for the WINCH signal, that invalidates
the cached terminal size. That way, the terminal size is queried only when the terminal size
changes, or if it's not cached yet (or the cached value has been invalidated).
If the terminal size didn't change, the cached value is returned, and no unnecessary system call
querying the terminal size is made.

Windows has no WINCH signal. There, `TerminalSizeCache` starts a daemon thread that polls the terminal
size (every 250 ms by default; set the `native-terminal.windows.size-poll-interval` Java property to
change that, in milliseconds), and invalidates the cached terminal size when it changes. Versions up to
0.1.0 don't do that: on Windows, their `TerminalSizeCache#getSize()` calls `NativeTerminal.getSize()` every time.

If the WINCH signal handler can't be set up (if the WINCH signal is already used by the JVM, for example),
the cached size is never invalidated. Errors setting up the handler are ignored by default. Pass a callback
to the constructor to be notified of them:

```java
TerminalSizeCache cache = new TerminalSizeCache(
    t -> System.err.println("Can't watch terminal size changes: " + t)
);
```

### Fallbacks running external processes

`TerminalScriptFallbacks` has the same methods as `NativeTerminal`, but doesn't make any native call
from the JVM. It runs external processes instead: `tput` on Linux / macOS, and PowerShell scripts
calling `kernel32.dll` methods on Windows. This is much slower, but can be used if native calls
aren't an option in your environment.

```java
import io.github.alexarchambault.nativeterm.TerminalScriptFallbacks;
import io.github.alexarchambault.nativeterm.TerminalSize;

boolean success = TerminalScriptFallbacks.setupAnsi();
TerminalSize size = TerminalScriptFallbacks.getSize();
```

`TerminalScriptFallbacks.getSize()` throws an `IllegalArgumentException` if the current process
isn't attached to a terminal.

## JDK 22 and later

The `native-terminal` JAR is a multi-release JAR. On JDK 22 and later, it doesn't use
jline-native, and calls `ioctl` or `kernel32.dll` methods via the
[Foreign Function & Memory API](https://openjdk.org/jeps/454) instead.

The JVM prints a warning the first time such native calls are made, unless native access is enabled. Pass
```text
--enable-native-access=ALL-UNNAMED
```
to `java` to enable it (or the name of your module rather than `ALL-UNNAMED`, if you use the module system).
For an executable JAR, you can also add `Enable-Native-Access: ALL-UNNAMED` to its manifest.

Note that from JDK 24 onwards, loading JNI libraries such as jline-native's also prints such a warning
if native access isn't enabled.

## GraalVM native images

*native-terminal* works from GraalVM native images out of the box: its JAR, like the jline-native one,
ships the native image configuration it needs (under `META-INF/native-image`).

## Development

*native-terminal* is built with [Mill](https://mill-build.org). The `./mill` launcher at the root
of the repository downloads the right Mill version.

Compile all modules and publish them locally (in `~/.ivy2/local`) with
```text
$ ./mill __.publishLocal
```

Check binary compatibility with the former releases with
```text
$ ./mill __.mimaReportBinaryIssues
```

Run the tests with
```text
$ ./mill __.test
```

These run on the JVM Mill runs on by default. Set `NATIVE_TERMINAL_TEST_JVM` to a
[coursier JVM id](https://get-coursier.io/docs/cli-java) or a Java home path to run them on another
JVM, like
```text
$ NATIVE_TERMINAL_TEST_JVM=zulu:11 ./mill __.test
```

Mill's test runner requires Java 11 or later. To run the tests on Java 8, use
```text
$ ./mill native.test.consoleTest --jvm zulu:8
```

To check that native-terminal works from GraalVM native images, build a native image of a small
test app, and run it from a terminal, like
```text
$ ./mill native.test.ttyCheckNativeImage --graalvm graalvm-community:25
$ out/native/test/ttyCheckNativeImage.dest/tty-check
```

Up to GraalVM 24, pass `-H:+UnlockExperimentalVMOptions -H:+ForeignAPISupport` after the GraalVM
id, for the FFM classes to work.

The published version is computed from git tags. Pushing a `v*` tag (like `v0.1.1`) makes the CI
publish that version to Maven Central. Pushes to `main` publish snapshots.

## License

All files in this repository can be used either under the Apache 2.0 license, or the GNU GPL
version 2 license with the Classpath Exception, at your convenience.

See [LICENSE](LICENSE) for the full terms.

