# JavaObfuscator Wiki

Java obfuscator with Minecraft plugin support, based on ColonialObfuscator.

## Quick links

- [How to Run the Obfuscator](How-to-Run-the-Obfuscator)
- [Main README](https://github.com/katze225/JavaObfuscator#readme)

## Highlights

- All transformers are enabled by default.
- Supports strings, numbers, booleans, expressions, flow, dispatcher, shuffle,
  field access and trash code.
- Uses `COMPUTE_FRAMES` for valid modern bytecode.
- Optional `--libs` / `--classpath` for resolving external class hierarchy
  (Paper/Bukkit API, dependencies). `libs/` and `lib/` next to the input JAR are
  picked up automatically.
- Warnings are printed when no libraries are specified or external classes cannot
  be resolved.
- `--seed` for reproducible output.
