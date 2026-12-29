# ILU2 — Object-oriented programming, TP2

A Java console application extending the village marketplace exercise through a boundary/controller/entity-style separation.

**Status:** Academic Java project · learning portfolio

## Learning objectives

- Separate interaction, application control and domain responsibilities.
- Implement use cases such as moving into the village, managing stalls and buying products.
- Wire the application through a console menu and exercise controller scenarios.

## Repository structure

| Path | Purpose |
| --- | --- |
| `src/frontiere/` | Console interfaces / boundary classes |
| `src/controleur/` | Use-case controllers |
| `src/personnages/` and `src/villagegaulois/` | Domain entities and marketplace |
| `src/histoire/Scenario.java` | Application entry point and dependency wiring |
| `src/histoire/TestControleursDesCas.java` | Coursework scenario checks (some examples are commented out) |

## Run locally

From the repository root, with a JDK installed (JDK 17 recommended):

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
java -cp out histoire.Scenario
```

The commands are intended for macOS/Linux terminals; the source can also be opened in a Java IDE. Build and runtime behavior have not been independently re-tested as part of this documentation update.

Related coursework: [ILU2-POO-TP1](https://github.com/hliryaei/ILU2-POO-TP1).

## Context

Coursework preserved as a learning artifact. The implementation and identifiers are primarily in French; it is not presented as production software.
