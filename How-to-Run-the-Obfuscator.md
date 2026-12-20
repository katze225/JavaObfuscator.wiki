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

### Libraries (`--libs` / `--classpath`)

To generate valid stack map frames, the obfuscator needs to know the libraries your project uses (Paper/Bukkit API, Minecraft, Fabric, etc.). It automatically checks `libs/` and `lib/` next to the input JAR and also accepts your own paths via `--libs <path>` (or `--classpath <path>` — same thing). You can pass a JAR, a folder, or `dir/*`.

If no libraries are found, you'll get a warning. Some classes may then fail to resolve, which can cause `VerifyError` at runtime — just pass the needed JARs explicitly:

```bash
java -jar JavaObfuscator-1.1.jar input.jar output.jar --libs path/to/paper-api.jar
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
