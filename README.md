# JAVA_practice

Java learning exercises covering classes, objects, inheritance, constructors, arrays, and method overloading.

## 📁 Files

| File | Topic |
|------|-------|
| `basic.java` | Empty starter class |
| `Calc.java` | Basic calculator (`add`, `sub`) |
| `AdvCalc.java` | Advanced calculator extending `Calc` (`multi`, `div`) |
| `VeryAdvCalc.java` | Power & root operations (`power`, `root`) |
| `Hi.java` | Demo of all calculator classes |
| `demo.java` | Constructor chaining with `super()` and `this()` |
| `Student.java` | Arrays of objects (student records) |

## 🚀 Compile & Run

Requires JDK 8+ (tested on OpenJDK 17).

```bash
# Compile all sources
javac *.java

# Run the calculator demo
java Hi

# Run the student array demo
java Main

# Run the constructor chaining demo
java demo
```

All `.class` files are build artifacts and are ignored via `.gitignore`.
