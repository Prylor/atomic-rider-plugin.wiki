# Contributing Guide

Thank you for your interest in contributing to the Atomic Plugin! This guide will help you get started with contributing to the project.

## 🤝 Ways to Contribute

### 1. Report Bugs
- Search [existing issues](https://github.com/Prylor/atomic-rider-plugin/issues) first
- Create detailed bug reports with reproduction steps
- Include environment details (Rider version, OS, plugin version)

### 2. Suggest Features
- Open a [discussion](https://github.com/Prylor/atomic-rider-plugin/discussions) first
- Describe the use case and benefits
- Provide examples of how it would work

### 3. Improve Documentation
- Fix typos and grammar
- Add examples and clarifications
- Translate documentation
- Create tutorials and guides

### 4. Submit Code
- Fix bugs
- Implement new features
- Improve performance
- Add tests

## 🚀 Getting Started

### Prerequisites

- **JDK 17** or higher
- **Gradle 7.6** or higher
- **JetBrains Rider 2024.1** or higher
- **.NET SDK 6.0** or higher
- **Git**
- **PowerShell** (Windows) or **Bash** (macOS/Linux)

### Development Setup

1. **Fork the Repository**
   ```bash
   # Fork via GitHub UI, then clone
   git clone https://github.com/YOUR_USERNAME/atomic-rider-plugin.git
   cd atomic-rider-plugin
   ```

2. **Set Up Development Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Install Dependencies**
   ```bash
   ./gradlew build
   ```

4. **Run Tests**
   ```bash
   ./gradlew test
   ```

5. **Run Rider with Plugin**
   ```bash
   ./gradlew runIde
   ```

## 📁 Project Structure

```
atomic-rider-plugin/
├── src/
│   ├── rider/                 # Kotlin/Java frontend (IntelliJ Platform)
│   │   └── main/
│   │       ├── kotlin/        # Plugin logic, PSI, actions
│   │       │   └── com/jetbrains/rider/plugins/atomic/
│   │       │       ├── language/      # Language support
│   │       │       ├── actions/       # IDE actions
│   │       │       ├── psi/          # PSI elements
│   │       │       └── services/     # Services
│   │       └── resources/
│   │           └── META-INF/
│   │               └── plugin.xml    # Plugin configuration
│   │
│   └── dotnet/                # C# backend (ReSharper)
│       └── ReSharperPlugin.AtomicPlugin/
│           ├── Services/      # Code generation services
│           ├── Model/         # Data models
│           └── Rider/         # Rider-specific components
│
├── protocol/                  # RD Protocol definitions
│   └── src/main/kotlin/model/
│
├── gradle/                    # Gradle configuration
├── build.gradle.kts          # Main build script
└── settings.gradle.kts       # Settings
```

## 💻 Development Workflow

### 1. Language Support (Kotlin/Java)

#### Adding New Language Features

```kotlin
// src/rider/main/kotlin/.../language/AtomicAnnotator.kt
class AtomicAnnotator : Annotator {
    override fun annotate(element: PsiElement, holder: AnnotationHolder) {
        // Your annotation logic
        when (element) {
            is AtomicValueItem -> annotateValue(element, holder)
            is AtomicTagItem -> annotateTag(element, holder)
        }
    }
}
```

#### Creating Quick Fixes

```kotlin
class AddImportQuickFix(private val typeName: String) : LocalQuickFix {
    override fun getName() = "Import '$typeName'"
    
    override fun applyFix(project: Project, descriptor: ProblemDescriptor) {
        val element = descriptor.psiElement
        val file = element.containingFile as? AtomicFile ?: return
        
        // Add import
        val import = AtomicPsiFactory.createImport(project, typeName)
        file.addImport(import)
    }
}
```

### 2. Code Generation (C#)

#### Modifying Generation Logic

```csharp
// src/dotnet/.../Services/CodeGenerator.cs
public class CodeGenerator : ICodeGenerator
{
    public string GenerateExtensionMethods(EntityApiConfig config)
    {
        var sb = new StringBuilder();
        
        // Generate tags
        foreach (var tag in config.Tags)
        {
            sb.AppendLine(GenerateTagMethods(tag, config));
        }
        
        // Generate values
        foreach (var value in config.Values)
        {
            sb.AppendLine(GenerateValueMethods(value, config));
        }
        
        return sb.ToString();
    }
}
```

### 3. Protocol Communication

#### Adding Protocol Messages

```kotlin
// protocol/src/main/kotlin/model/AtomicGenerationModel.kt
object AtomicGenerationModel : Ext(Solution) {
    val generateCode = signal<GenerateCodeRequest, GenerateCodeResponse>()
    
    class GenerateCodeRequest(
        val filePath: String,
        val content: String
    )
    
    class GenerateCodeResponse(
        val success: Boolean,
        val generatedCode: String?,
        val error: String?
    )
}
```

## 🧪 Testing

### Unit Tests (Kotlin)

```kotlin
class AtomicParserTest {
    @Test
    fun `test parse simple atomic file`() {
        val content = """
            entityType: "IEntity"
            namespace: "Test"
            values:
                Health: int
        """.trimIndent()
        
        val file = createAtomicFile(content)
        val values = file.valuesSection?.valueItems
        
        assertEquals(1, values?.size)
        assertEquals("Health", values?.first()?.name)
        assertEquals("int", values?.first()?.type)
    }
}
```

### Integration Tests (C#)

```csharp
[TestFixture]
public class CodeGeneratorTests
{
    [Test]
    public void GeneratesCorrectGetterMethod()
    {
        var config = new EntityApiConfig
        {
            EntityType = "IEntity",
            Values = new Dictionary<string, string> { ["Health"] = "int" }
        };
        
        var generator = new CodeGenerator();
        var code = generator.GenerateExtensionMethods(config);
        
        Assert.That(code, Contains.Substring("GetHealth"));
        Assert.That(code, Contains.Substring("public static int"));
    }
}
```

## 📝 Code Style

### Kotlin Style Guide

- Follow [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Use 4 spaces for indentation
- Maximum line length: 120 characters
- Use meaningful variable names

```kotlin
// Good
val atomicFile = psiFile as? AtomicFile
val importsSection = atomicFile?.importsSection

// Bad
val f = psiFile as? AtomicFile
val is = f?.importsSection
```

### C# Style Guide

- Follow [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)
- Use 4 spaces for indentation
- Use PascalCase for public members
- Use camelCase for private fields

```csharp
// Good
public class EntityApiConfig
{
    private readonly string entityType;
    public string EntityType => entityType;
}

// Bad
public class entityapiconfig
{
    public string entity_type;
}
```

## 🔄 Pull Request Process

### 1. Before Submitting

- [ ] All tests pass (`./gradlew test`)
- [ ] Code follows style guidelines
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] Branch is up to date with main

### 2. PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if applicable)
Add screenshots here

## Checklist
- [ ] My code follows the project style
- [ ] I've added tests for my changes
- [ ] Documentation is updated
- [ ] All tests pass
```

### 3. Review Process

1. Automated checks run (tests, linting)
2. Code review by maintainers
3. Address feedback
4. Approval and merge

## 🏗️ Building and Packaging

### Build Plugin

```bash
# Windows
.\buildPlugin.ps1

# macOS/Linux
./gradlew buildPlugin
```

### Run All Tests

```bash
./gradlew test
```

### Generate Documentation

```bash
./gradlew dokkaHtml
```

## 🐛 Debugging

### Debug in Rider

1. Set breakpoints in your code
2. Run with debug:
   ```bash
   ./gradlew runIde --debug-jvm
   ```
3. Attach debugger in Rider

### Enable Logging

```kotlin
import com.intellij.openapi.diagnostic.Logger

class MyClass {
    companion object {
        private val LOG = Logger.getInstance(MyClass::class.java)
    }
    
    fun myMethod() {
        LOG.debug("Debug message")
        LOG.info("Info message")
        LOG.error("Error message", exception)
    }
}
```

## 📚 Resources

### Documentation
- [IntelliJ Platform SDK](https://plugins.jetbrains.com/docs/intellij/)
- [ReSharper SDK](https://www.jetbrains.com/help/resharper/sdk/)
- [Kotlin Documentation](https://kotlinlang.org/docs/)
- [Gradle Documentation](https://docs.gradle.org/)

### Tools
- [Grammar-Kit](https://github.com/JetBrains/Grammar-Kit) - For BNF grammar
- [PsiViewer](https://plugins.jetbrains.com/plugin/227-psiviewer) - PSI tree inspection
- [Plugin DevKit](https://plugins.jetbrains.com/plugin/22851-plugin-devkit) - Plugin development tools

## 🎯 Focus Areas

### High Priority
- Performance improvements
- Bug fixes
- Unity integration enhancements
- Documentation improvements

### Feature Requests
- Multi-file generation
- Template support
- Better refactoring support
- Advanced validation

## 📋 Commit Guidelines

### Commit Message Format

```
type(scope): subject

body

footer
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style
- `refactor`: Refactoring
- `perf`: Performance
- `test`: Tests
- `chore`: Maintenance

### Examples

```bash
feat(generation): add support for generic types

Add ability to use generic types in .atomic files.
Includes validation and proper code generation.

Closes #123
```

```bash
fix(parser): handle empty values section

Previously crashed when values section was empty.
Now generates valid code with no value methods.

Fixes #456
```

## 🙏 Recognition

Contributors are recognized in:
- README.md contributors section
- Release notes
- GitHub contributors page

## 📬 Contact

- **Issues**: [GitHub Issues](https://github.com/Prylor/atomic-rider-plugin/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Prylor/atomic-rider-plugin/discussions)
- **Author**: Iaroslav Sarchuk

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for contributing to the Atomic Plugin! Your efforts help make this tool better for everyone.**