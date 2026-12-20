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

**Plugin (Paper/Bukkit)**
```bash
java -jar JavaObfuscator-1.1.jar PowerClans.jar PowerClans-obf.jar --libs "target/libs/*"
```

**Fabric mod**
```bash
java -jar JavaObfuscator-1.1.jar build/libs/mymod.jar build/libs/mymod-obf.jar \
  --libs "libs/*" --libs "$HOME/.gradle/caches/fabric-loom"
```

**Minecraft client (MCP / custom client)**
```bash
java -jar JavaObfuscator-1.1.jar MyClient.jar MyClient-obf.jar \
  --libs "libs/*" --libs "lib/*" --libs "jars/*"
```

**Console application**
```bash
java -jar JavaObfuscator-1.1.jar app.jar app-obf.jar --seed 12345
```

All transformers are enabled unless specific flags are passed. For explicit selection:
```bash
java -jar JavaObfuscator-1.1.jar input.jar output.jar \
  --strings --numbers --booleans --expression --flow --dispatcher --shuffle --field-access --trash
```
