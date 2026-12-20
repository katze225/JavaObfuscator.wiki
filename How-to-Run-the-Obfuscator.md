# How to Run the Obfuscator

## Requirements

- Java 21 or higher to build and run the obfuscator
- Output JARs work on Java 7+

## Building

```bash
./gradlew build
```

The output JAR file will be located in `build/libs`.

## Usage

```bash
java -jar JavaObfuscator.jar <input.jar> <output.jar> [options]
```

If no transformer options are specified, **all transformers are enabled by default**.

### Options

- `--names-length <n>` - Name length for generated identifiers (default: 40)
- `--numbers` - Enable number obfuscation
- `--strings` - Enable string encryption
- `--booleans` - Enable boolean obfuscation
- `--expression` - Enable inline arithmetic/boolean expressions
- `--flow` - Enable control-flow obfuscation (`FlowCondition` + `FlowException`)
- `--dispatcher` - Enable dispatcher transformation
- `--shuffle` - Enable shuffle transformation
- `--field-access` - Enable field access obfuscation
- `--trash` - Enable junk code injection
- `--zip-comment` - Add ZIP comment to output JAR
- `--zip-comment-text <text>` - Custom ZIP comment text
- `--seed <n>` - Seed for reproducible output (default: random)
- `--classpath <path>` - Extra JAR/directory with dependencies for frame resolution (repeatable)
- `--libs <path>` - Alias for `--classpath`

### Libraries / `--libs`

The obfuscator recomputes stack map frames (`COMPUTE_FRAMES`). For external class
hierarchy (for example Paper/Bukkit API) it checks:

1. paths passed with `--classpath` / `--libs` (JAR, directory, or `dir/*`),
2. `libs/` and `lib/` directories next to the input JAR,
3. the system classpath.

If no library path is specified and no sibling `libs`/`lib` is found, a warning is
printed. If some external classes still cannot be resolved, the obfuscator warns
about it; some type merges may then fall back to `java/lang/Object`, which can cause
`VerifyError` on the server. In that case pass the dependency JARs explicitly:

```bash
java -jar JavaObfuscator.jar input.jar output.jar --libs path/to/paper-api.jar
```

### Examples

Enable all transformers (default):

```bash
java -jar JavaObfuscator.jar input.jar output.jar
```

Enable specific transformers:

```bash
java -jar JavaObfuscator.jar input.jar output.jar --strings --numbers --flow
```

Disable all transformers except strings and dispatcher:

```bash
java -jar JavaObfuscator.jar input.jar output.jar --strings --dispatcher
```

Custom name length and reproducible seed:

```bash
java -jar JavaObfuscator.jar input.jar output.jar --names-length 60 --seed 12345
```

Minecraft plugin with libraries:

```bash
java -jar JavaObfuscator.jar PowerClans.jar PowerClans-obf.jar --libs target/libs/*
```

### Minecraft client (MCP / custom client)

Example for a custom Minecraft client built from MCP (classes like
`net/minecraft/client/...`). All transformers together with libraries:

```bash
java -jar JavaObfuscator-1.1.jar MyClient.jar MyClient-obf.jar \
  --strings --numbers --booleans --expression --flow --dispatcher --shuffle --field-access --trash \
  --seed 12345 \
  --libs "libs/*" \
  --libs "lib/*"
```

If the client depends on the Minecraft client JAR or other libraries, pass them
too (for example MCP `jars/`, `lib/`, or a Minecraft version's `libraries/`):

```bash
java -jar JavaObfuscator-1.1.jar out/MyClient.jar out/MyClient-obf.jar \
  --strings --numbers --booleans --expression --flow --dispatcher --shuffle --field-access --trash \
  --seed 12345 \
  --libs "libs/*" \
  --libs "lib/*" \
  --libs "jars/*"
```

Use every `--libs` path that contains `net/minecraft/...`, LWJGL, authlib, gson,
log4j, netty or other client dependencies. If some classes are unresolved, the
obfuscator prints warnings with their names — add the JARs that contain them.
