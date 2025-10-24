# Application Inspector Architecture Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture Design](#architecture-design)
3. [Core Components](#core-components)
4. [Key Features](#key-features)
5. [Data Flow](#data-flow)
6. [Design Patterns](#design-patterns)
7. [Extensibility](#extensibility)

---

## Project Overview

### Introduction
Microsoft Application Inspector is a source code characterization tool that helps identify coding features of first or third-party software components based on well-known library/API calls. It uses 400+ rules and regex patterns to surface interesting characteristics of source code.

### Key Features
- **Multi-Language Support**: C, C++, C#, Java, JavaScript, HTML, Python, Objective-C, Go, Ruby, PowerShell, and more
- **Feature Detection**: File operations, cryptography, shell operations, cloud APIs, frameworks, etc.
- **Multiple Output Formats**: HTML, JSON, SARIF, Text
- **Rule-Based**: 400+ built-in rules + custom rule support

### Use Cases
- **Design Choices**: Choose components with minimal attack surface
- **Feature Delta Identification**: Detect changes between component versions
- **Automated Security Compliance**: Identify components requiring additional security scrutiny

---

## Architecture Design

### Layer Structure

Application Inspector follows a multi-layered architecture with clear separation of concerns:

```
┌─────────────────────────────────────────┐
│     CLI Layer (AppInspector.CLI)        │  - User Interface
│     - Program.cs (Entry Point)          │  - Command Line Parsing
│     - Writers (Output Generation)       │  - Progress Display
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   Command Layer (AppInspector.Commands) │  - Business Logic
│   - AnalyzeCommand                      │  - Command Execution
│   - TagDiffCommand                      │  - Result Models
│   - ExportTagsCommand, etc.             │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  Rules Engine (AppInspector.RulesEngine)│  - Rule Processing
│  - RuleProcessor                        │  - Pattern Matching
│  - Rule/SearchPattern                   │  - OAT Integration
│  - OAT Extensions                       │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   Common Utilities (AppInspector.Common)│  - Common Utilities
│   - Utils                               │  - Data Models
│   - Enums (Severity, Confidence, etc.)  │  - Exception Handling
└─────────────────────────────────────────┘
```

### Project Structure

```
ApplicationInspector/
├── AppInspector.CLI/              # CLI entry point and output generation
│   ├── Program.cs                 # Main entry point
│   ├── CLICmdOptions.cs           # Command line options
│   ├── ResultsWriter.cs           # Output orchestration
│   └── Writers/                   # Format-specific output generators
│       ├── WriterFactory.cs
│       ├── AnalyzeHtmlWriter.cs
│       ├── AnalyzeJsonWriter.cs
│       ├── AnalyzeSarifWriter.cs
│       └── AnalyzeTextWriter.cs
│
├── AppInspector/                  # Core command implementations
│   ├── Commands/
│   │   ├── AnalyzeCommand.cs     # Code scanning command
│   │   ├── TagDiffCommand.cs     # Tag comparison command
│   │   ├── ExportTagsCommand.cs  # Tag extraction command
│   │   ├── VerifyRulesCommand.cs # Rule validation command
│   │   └── PackRulesCommand.cs   # Rule packaging command
│   ├── MetaData.cs                # Analysis result metadata
│   ├── MetaDataHelper.cs          # Metadata aggregation
│   ├── FileRecord.cs              # Per-file scan state
│   └── rules/default/             # Built-in rules (400+ files)
│
├── AppInspector.RulesEngine/      # Rules engine and pattern matching
│   ├── RuleProcessor.cs           # Rule execution orchestration
│   ├── Rule.cs                    # Rule definition model
│   ├── SearchPattern.cs           # Pattern definition
│   ├── TextContainer.cs           # File content wrapper
│   ├── RulesVerifier.cs           # Rule validation
│   ├── Languages.cs               # Language detection
│   └── OatExtensions/             # OAT framework extensions
│       ├── ApplicationInspectorAnalyzer.cs
│       ├── ConvertedOatRule.cs
│       └── WithinOperation.cs
│
├── AppInspector.Common/           # Common utilities
│   ├── Utils.cs                   # Utility functions
│   └── OpException.cs             # Exception classes
│
└── AppInspector.Logging/          # Logging abstraction
    └── Serilog configuration
```

---

## Core Components

### 1. CLI Layer

#### Program.cs
- **Role**: Application entry point
- **Responsibilities**:
  - Parse command line arguments (using CommandLine library)
  - Route 5 commands: analyze, tagdiff, exporttags, verifyrules, packrules
  - Configure logger (Serilog)
  - Display progress (ShellProgressBar)
  - Coordinate output generation

**File Location**: `/home/user/ApplicationInspector/AppInspector.CLI/Program.cs`

#### Writers (Output Generators)

**WriterFactory** (`WriterFactory.cs:9`)
- Factory pattern implementation
- Creates appropriate Writer based on command type and output format

**CommandResultsWriter** - Abstract base class
- Foundation for Strategy pattern
- Defines `WriteResults()` method

**Concrete Writer Implementations**:

| Writer | Format | Description |
|--------|--------|-------------|
| AnalyzeHtmlWriter | HTML | Uses DotLiquid template engine, generates interactive reports |
| AnalyzeJsonWriter | JSON | Serializes full metadata and match details |
| AnalyzeSarifWriter | SARIF | SARIF 2.1.0 format compliance |
| AnalyzeTextWriter | Text | Customizable text output |

---

### 2. Command Layer

#### Command Pattern Implementation

All commands follow a common structure:
- **Options Class**: Encapsulates command parameters
- **Command Class**: Implements execution logic
- **Result Class**: Returns execution results

#### Five Core Commands

##### 1) AnalyzeCommand (Most Complex - 1,148 Lines)

**File Location**: `/home/user/ApplicationInspector/AppInspector/Commands/AnalyzeCommand.cs`

**Purpose**: Main analysis command that scans source files against rule set

**Key Responsibilities**:
- Source file enumeration and filtering
- Rule set configuration (default + custom)
- Per-file processing (with parallel support)
- Metadata aggregation
- Match record generation
- Git information extraction

**Execution Flow**:
```
Constructor: Configuration phase
├─ Load/validate custom rules
├─ Initialize RuleProcessor
└─ Setup file exclusions

GetResult(): Execution phase
├─ EnumerateFileEntries() - File enumeration
├─ PopulateRecords() - File processing
│  ├─ Check binary files
│  ├─ Detect language
│  ├─ Call RuleProcessor.AnalyzeFile()
│  └─ Aggregate metadata
├─ RemoveDependsOnNotPresent() - Dependency filtering
├─ ExtractGitInformation() - Git info extraction
└─ Return AnalyzeResult
```

**Key Options**:
- `SourcePath`: Source path to scan
- `CustomRulesPath`: Custom rules
- `IgnoreDefaultRules`: Disable default rules
- `FilePathExclusions`: File patterns to exclude (Glob)
- `SingleThread`: Single-threaded processing
- `ConfidenceFilters`: Filter by confidence
- `SeverityFilters`: Filter by severity
- `FileTimeout`: Per-file timeout
- `ProcessingTimeout`: Overall processing timeout

##### 2) TagDiffCommand (265 Lines)

**File Location**: `/home/user/ApplicationInspector/AppInspector/Commands/TagDiffCommand.cs`

**Purpose**: Compare tags between two sources

**Features**:
- Analyze two separate sources
- Compare discovered tags
- Report missing tags in either source

##### 3) ExportTagsCommand (126 Lines)

**Purpose**: Extract all tags from rules

**Features**:
- Load rule set
- Extract unique tags
- Return flattened tag list

##### 4) VerifyRulesCommand (154 Lines)

**Purpose**: Validate rule syntax and integrity

**Features**:
- Verify rules using RulesVerifier
- Validate regex patterns compile
- Check for duplicate rule IDs
- Verify must-match/must-not-match self-tests

##### 5) PackRulesCommand (123 Lines)

**Purpose**: Combine multiple rule files into one

**Features**:
- Combine multiple rule files
- Output single packaged rule file
- Preserve rule metadata

---

### 3. Rules Engine

The Rules Engine is the heart of Application Inspector, built on Microsoft CST's **OAT (Organizational Analysis Tool)** framework.

#### Rule Definition Model

**File Location**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/Rule.cs`

```csharp
public class Rule
{
    // Identity
    string Id                      // Unique rule identifier
    string Name                    // Human-readable name
    string Description             // Detailed description

    // Application scope
    IList<string> AppliesTo        // Languages to apply to
    IList<string> DoesNotApplyTo   // Languages to exclude
    IList<string> FileRegexes      // File patterns to apply to
    IList<string> DoesNotApplyFileRegex  // File patterns to exclude

    // Matching logic
    SearchPattern[] Patterns       // Match patterns (OR logic)
    SearchCondition[] Conditions   // Additional conditions (AND logic)

    // Results
    IList<string> Tags             // Tags to apply on match
    Severity Severity              // Issue severity

    // Dependencies
    IList<string> DependsOnTags    // Tags that must exist in result set
    IList<string> Overrides        // Rules this overrides

    // Testing/validation
    IList<string> MustMatch        // Self-test samples that must match
    IList<string> MustNotMatch     // Self-test samples that must not match
}
```

#### SearchPattern Definition

**File Location**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/SearchPattern.cs`

```csharp
public class SearchPattern
{
    string Pattern                 // Regex, string, or substring
    PatternType PatternType        // Regex|RegexWord|String|Substring
    Confidence Confidence          // High|Medium|Low|Unspecified
    List<string> Modifiers         // Regex flags: i,m,s,c,n,x,e,b,nb
    PatternScope[] Scopes          // Scope (default: Code)

    // Structured data support
    string[] XPaths                // XPath selectors for XML
    Dictionary<string, string> XPathNamespaces  // XML namespace mappings
    string[] JsonPaths             // JSONPath selectors
    string[] YamlPaths             // YAMLPath selectors
}
```

**Supported Pattern Types**:
- **Regex**: Regular expression pattern
- **RegexWord**: Regular expression with word boundaries
- **String**: Exact string match
- **Substring**: Substring match

#### RuleProcessor - Rule Execution Engine

**File Location**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/RuleProcessor.cs`

**Core Responsibilities**:

```csharp
public class RuleProcessor
{
    // Main analysis entry point
    List<MatchRecord> AnalyzeFile(
        TextContainer textContainer,      // File content
        FileEntry fileEntry,              // File metadata
        LanguageInfo languageInfo,        // Language info
        IEnumerable<string> tagsToIgnore, // Tags to filter
        int numLinesContext               // Context line count
    )

    // Rule filtering
    IEnumerable<ConvertedOatRule> GetRulesForFile(
        LanguageInfo languageInfo,
        FileEntry fileEntry,
        IEnumerable<string> tagsToIgnore
    )
}
```

**Processing Pipeline**:
1. **Rule Filtering** - Select applicable rules based on file type/language
2. **Rule Conversion** - Convert Application Inspector rules to OAT format
3. **Pattern Matching** - Use OAT analyzer to find matches
4. **Context Extraction** - Extract surrounding code for context
5. **Match Recording** - Create MatchRecord with location and details

**Caching Strategy**:
- File pattern-based rule cache (`_fileRulesCache`)
- Language-based rule cache (`_languageRulesCache`)
- Universal rule cache (`_universalRulesCache`)

#### TextContainer - Intelligent Content Analysis

**File Location**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/TextContainer.cs`

**Features**:
- Lazy-load JSON, XML, YAML documents
- Apply XPath, JSONPath, YAMLPath selectors before regex matching
- Track line/column positions
- Thread-safe document parsing

**Capabilities**:
- XML/JSON/YAML parsing with error handling
- XPath namespace support
- JSONPath expression evaluation
- YAMLPath navigation
- String/integer literal matching alongside regex

#### OAT Extensions

**Location**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/OatExtensions/`

Application Inspector extends OAT with:

- **ApplicationInspectorAnalyzer** - Custom analyzer with Application Inspector-specific operations
- **ConvertedOatRule** - OAT rule wrapper preserving Application Inspector rule data
- **WithinOperation** - Custom "within" clause for context searching
- **OatRegexWithIndexOperation** - Regex with index-based position operations
- **OatSubstringIndexOperation** - Substring with index operations

---

### 4. Common Utilities

**Location**: `/home/user/ApplicationInspector/AppInspector.Common/`

#### Utils Class

**File Location**: `/home/user/ApplicationInspector/AppInspector.Common/Utils.cs`

**Key Utility Methods**:
```csharp
StringToRegex(string, RegexOptions, ILogger?)     // Build regex with fallback
StringToRegex(string, List<string>, ILogger?)     // Build with modifiers
RegexModifierToRegexOptions(List<string>)         // Parse regex modifiers
```

**Supported Regex Modifiers**:
- `i`/`ignorecase` - Case-insensitive
- `m`/`multiline` - Multiline mode
- `s`/`singleline` - Single-line (dot matches newline)
- `c`/`cultureinvariant` - Culture invariant
- `n`/`explicitcapture` - Explicit capture only
- `x`/`ignorepatternwhitespace` - Ignore whitespace
- `b` - Require backtracking engine
- `nb` - Prefer non-backtracking engine (NET 7+)

#### Enumerations

**Severity** (Flags Enum):
- `Unspecified`, `Critical`, `Important`, `Moderate`, `BestPractice`, `ManualReview`

**Confidence** (Flags Enum):
- `Unspecified`, `Low`, `Medium`, `High`

**PatternType** (Enum):
- `Regex`, `RegexWord`, `String`, `Substring`

---

## Key Features

### 1. Source Code Analysis (Analyze)

**Core Feature**: Scan source files against 400+ rules

**Supported Languages**: 30+
- C, C++, C#, Java, JavaScript, TypeScript
- Python, Ruby, Go, Rust, PHP
- PowerShell, Shell Script
- HTML, XML, JSON, YAML
- Objective-C, Swift, Kotlin
- And more

**Analysis Process**:
1. **File Enumeration**: Recursive traversal of source directory
2. **Language Detection**: Based on file extension and content
3. **Rule Filtering**: Select applicable rules by language and file pattern
4. **Pattern Matching**: Execute patterns with OAT engine
5. **Metadata Aggregation**: Collect tags, languages, file types, etc.
6. **Result Generation**: Output in HTML/JSON/SARIF/Text format

**Advanced Features**:
- **Parallel Processing**: Multi-threaded file scanning
- **Timeout Control**: Per-file and overall timeouts
- **Archive Support**: Scan inside .zip, .tar.gz, .tgz files
- **Git Integration**: Automatic repository information extraction
- **Dependency Filtering**: DependsOnTags reduces false positives

### 2. Rule System

#### Rule Structure

Rules are defined in JSON format:

```json
{
  "id": "AI.Cryptography.Hashing.SHA256",
  "name": "SHA256 Hash Algorithm",
  "description": "SHA-256 cryptographic hash function usage",
  "tags": ["Cryptography.Hashing.SHA256"],
  "severity": "Moderate",
  "patterns": [
    {
      "pattern": "SHA256",
      "type": "RegexWord",
      "confidence": "High",
      "modifiers": ["i"]
    }
  ],
  "applies_to": ["csharp", "java", "python"],
  "does_not_apply_to": ["javascript"]
}
```

#### Built-in Rule Categories (400+ Rules)

Rules are organized into the following categories:

**1. Cloud Services** (`/rules/default/cloud_services/`)
- Ad Networks
- SaaS Platforms
- Social Media
- E-commerce
- Data Storage
- Cloud Hosting (AWS, Azure, GCP)
- Big Data
- Web Analytics

**2. Components** (`/rules/default/components/`)
- DLL Loading
- Active Content

**3. Cryptography** (`/rules/default/cryptography/`)
- Encoding (Base64, URL encoding, etc.)
- Cryptocurrency
- Ciphers (AES, DES, RSA, etc.)
- Certificates
- Algorithm Implementations
- Protocols (TLS, SSL)
- Random Number Generation
- Key Derivation
- External Libraries
- Hash Algorithms
- Extended Cryptography
- Weak SSL/TLS

**4. Data Handling** (`/rules/default/data_handling/`)
- Deserialization
- Database Operations
- Compressed Files
- XML Parsing
- Pastebin Usage
- Media Parsing
- JSON Parsing

**5. Device Permissions**
- Android Intents
- UWP Permissions
- iOS Permissions

**6. Data Types** (`/rules/default/data_types/`)
- Financial Data
- Media Types
- Sensitive Data
- Secrets (API Keys, Passwords)

**7. Frameworks** (`/rules/default/frameworks/`)
- Logging Frameworks
- JavaScript Frameworks (React, Angular, Vue)
- Java Frameworks (Spring, Hibernate)
- C# Non-Microsoft Frameworks
- C Libraries
- Build Systems
- PHP Frameworks
- Rust Crates
- Ruby Gems
- Python Packages
- Microsoft Frameworks (.NET, ASP.NET)

**8. General** (`/rules/default/general/`)
- Code Metrics
- OSS Licenses
- Platforms
- Solution Info
- Code Hygiene
- Dependencies

**9. Infrastructure** (`/rules/default/infrastructure/`)
- HashiCorp Terraform Templates
- HashiCorp Packer Templates
- Microsoft ARM Templates

**10. Network Communications** (`/rules/default/networkcomms/`)
- Outbound Network Calls

**11. OS Operations** (`/rules/default/os/`)
- File I/O
- Dynamic Execution
- ACL (Access Control Lists)
- System Registry
- User Accounts
- Environment Variables
- Process Management

**12. Security Features** (`/rules/default/security_feature/`)
- Authorization
- Authentication

**13. Test Frameworks** (`/rules/default/test_frameworks/`)
- Objective-C Testing
- Java Testing (JUnit, TestNG)
- JavaScript Testing (Jest, Mocha)
- Go Testing
- C++ Testing (Google Test)
- Ruby Testing (RSpec)
- PowerShell Testing (Pester)
- Python Testing (pytest, unittest)

**14. Web Applications** (`/rules/default/webapp/`)
- Communications
- Storage
- Sessions
- Media
- Headers

**15. Tools** (`/rules/default/tools/`)
- CI/CD Pipelines

### 3. Special Features

#### Structured Data Support

**XPath (XML)**:
```json
{
  "pattern": "vulnerable-config",
  "xpaths": ["//configuration/system.web/httpRuntime[@enableVersionHeader='true']"],
  "xpathNamespaces": {
    "ns": "http://example.com/schema"
  }
}
```

**JSONPath**:
```json
{
  "pattern": "api-key",
  "jsonpaths": ["$.config.apiKey", "$.settings.credentials.key"]
}
```

**YAMLPath**:
```json
{
  "pattern": "secret",
  "yamlpaths": ["$.secrets.*.password"]
}
```

#### Dependency-Based Filtering

**DependsOnTags**: Matches are only valid if other tags exist in result set

Example:
```json
{
  "id": "AI.Security.Injection.SQL.HighConfidence",
  "depends_on_tags": ["Database.Connection", "Data.UserInput"],
  "patterns": [...]
}
```

This only reports SQL injection vulnerabilities if both database connections and user input are found, reducing false positives.

#### Rule Overrides

**Overrides**: More specific rules can override general rules

```json
{
  "id": "AI.Specific.Rule",
  "overrides": ["AI.General.Rule"],
  "patterns": [...]
}
```

#### Non-Backtracking Regex (NET 7+)

Protect against ReDoS attacks:
```json
{
  "pattern": "complex_pattern",
  "modifiers": ["i", "nb"]  // Use non-backtracking engine
}
```

Automatic fallback: If non-backtracking fails, automatically switches to backtracking engine

### 4. Output Formats

#### HTML Report

**Features**:
- Interactive web interface
- Grouped by tag categories
- Filtering and search capabilities
- Code snippet highlighting
- Fully self-contained (all CSS/JS inline)

**Generation**: Uses DotLiquid template engine

#### JSON Output

**Structure**:
```json
{
  "appVersion": "1.8.4",
  "resultCode": "Success",
  "metadata": {
    "applicationName": "MyApp",
    "sourcePath": "/path/to/source",
    "dateScanned": "2025-10-24",
    "languages": ["C#", "JavaScript"],
    "tags": {
      "Cryptography.Hashing.SHA256": 5,
      "Data.UserInput": 12
    },
    "matches": [
      {
        "ruleId": "AI.Cryptography.Hashing.SHA256",
        "ruleName": "SHA256 Hash Algorithm",
        "fileName": "crypto.cs",
        "startLocationLine": 42,
        "sample": "SHA256.Create()",
        "excerpt": "...",
        "tags": ["Cryptography.Hashing.SHA256"]
      }
    ],
    "files": [...]
  }
}
```

#### SARIF Output

**SARIF 2.1.0 Compliance**:
- Standard format for security tools
- GitHub Advanced Security integration
- Visual Studio integration
- Compatible with other SARIF-compliant tools

#### Text Output

**Customizable Format Specifiers**:
- `%T` - Tag
- `%N` - Rule name
- `%R` - Rule ID
- `%X` - Confidence
- `%F` - File name
- `%t` - Pattern type
- `%L` - Line number
- `%m` - Sample

---

## Data Flow

### Complete Analyze Command Flow

```
1. CLI Entry (Program.cs)
   │
   ├─> Parse arguments (CLICmdOptions)
   └─> VerifyOutputArgsAndRunAnalyze()
       │
       └─> GetAdjustedFactory() - Configure logger

2. Create AnalyzeCommand
   │
   └─> Constructor:
       ├─> RuleSetUtils.GetDefaultRuleSet() - Load default rules
       ├─> RulesVerifier.Verify() - Verify custom rules
       ├─> Instantiate RuleProcessor
       └─> Setup file exclusions

3. Execute GetResult()
   │
   ├─> EnumerateFileEntries()
   │   └─> RecursiveExtractor (handle archives)
   │
   ├─> PopulateRecords() - Parallel/sequential file processing
   │   │
   │   └─> For each file:
   │       ├─> IsBinary() check
   │       ├─> Languages.FromFileName() - Detect language
   │       ├─> Create TextContainer
   │       ├─> RuleProcessor.AnalyzeFile()
   │       │   │
   │       │   ├─> GetRulesForFile()
   │       │   │   ├─> ByLanguage() - Filter by language
   │       │   │   ├─> ByFilename() - Filter by file pattern
   │       │   │   └─> GetUniversalRules() - Universal rules
   │       │   │
   │       │   ├─> Analyzer.GetCaptures() - OAT matching
   │       │   ├─> ExtractExcerpt() - Extract context
   │       │   └─> Create MatchRecord
   │       │
   │       ├─> MetaDataHelper.AddMatchRecord()
   │       │   ├─> Matches.Add() (ConcurrentBag)
   │       │   ├─> Update UniqueTags
   │       │   └─> Aggregate Languages/FileExtensions
   │       │
   │       └─> Create FileRecord
   │
   ├─> RemoveDependsOnNotPresent()
   │   └─> Filter by DependsOnTags (iterative)
   │
   ├─> ExtractGitInformation()
   │   └─> Extract repo info with LibGit2Sharp
   │
   └─> MetaDataHelper.PrepareReport()
       └─> Finalize aggregated metadata

4. Create AnalyzeResult
   │
   ├─> Set ResultCode (Success/NoMatches/Error)
   ├─> Set Metadata
   └─> Set AppVersion

5. Generate Output
   │
   └─> ResultsWriter.Write()
       │
       └─> WriterFactory.GetWriter()
           │
           ├─> AnalyzeHtmlWriter → .html
           ├─> AnalyzeJsonWriter → .json
           ├─> AnalyzeSarifWriter → .sarif
           └─> AnalyzeTextWriter → .txt

6. Return Exit Code
   └─> 0 (Success), 1 (NoMatches), 2 (Error)
```

### Data Transformation Pipeline

```
File Stream
    ↓
FileEntry (with content)
    ↓
Binary? Language? Excluded?
    ↓
TextContainer (file content + parsed structures)
    ↓
RuleProcessor.AnalyzeFile()
    ├─ Rule filtering
    ├─ Pattern matching (OAT)
    └─ Context extraction
    ↓
MatchRecord[] (individual matches with locations)
    ↓
MetaDataHelper.AddMatchRecord()
    ├─ Filter by tag dependencies
    ├─ Update tag counters
    ├─ Accumulate metadata
    └─ Update unique tags
    ↓
AnalyzeResult (final result with aggregated MetaData)
    ↓
CommandResultsWriter
    ├─ HTML → Interactive report
    ├─ JSON → Structured data
    ├─ SARIF → Tool integration
    └─ Text → Human-readable format
```

---

## Design Patterns

### 1. Command Pattern

**Location**: `AppInspector/Commands/`

**Implementation**:
- Each command is a separate class (`AnalyzeCommand`, `TagDiffCommand`, etc.)
- `GetResult()` method triggers execution
- Encapsulation of algorithm and parameters

**Benefits**:
- Clear separation of command logic
- Easy testability
- Simple addition of new commands

### 2. Factory Pattern

**WriterFactory** (`WriterFactory.cs`)
- Creates appropriate Writer based on output format

**RuleSetUtils.GetDefaultRuleSet()**
- Factory for built-in rules

**Benefits**:
- Loose coupling between command logic and output format
- Runtime format selection

### 3. Strategy Pattern

**CommandResultsWriter** - Abstract base class
- Defines interface for different output strategies

**Concrete Strategies**:
- `AnalyzeHtmlWriter`
- `AnalyzeJsonWriter`
- `AnalyzeSarifWriter`
- `AnalyzeTextWriter`

**Selection**: Runtime selection based on `CLICommandOptions`

**Benefits**:
- Add new output formats without modifying existing code
- Separation of algorithms from client code

### 4. Template Method Pattern

**PopulateRecords()** - Defines algorithm skeleton
- Overridable steps for binary detection, language detection, analysis

**Benefits**:
- Consistent processing pipeline with customization points

### 5. Facade Pattern

**RuleProcessor** - Simplifies complex OAT analysis

**MetaDataHelper** - Encapsulates metadata aggregation complexity

**Benefits**:
- Client code doesn't need to understand internal complexity

### 6. Decorator/Wrapper Pattern

**ConvertedOatRule** - Wraps OAT rule while preserving Application Inspector rule

**TextContainer** - Wraps file content with intelligent parsing capabilities

**Benefits**:
- Extend functionality without modifying original classes

### 7. Builder/Fluent Pattern

**CLICommandOptions** - Record types with configurable properties

**RuleProcessorOptions** - Immutable configuration object

**Benefits**:
- Flexible, readable option configuration

### 8. Observer/Event Pattern

**ILoggerFactory** - Logging throughout components

**ShellProgressBar** - Progress bars for user feedback

**Benefits**:
- Decoupled logging and progress tracking

---

## Extensibility

### Easy to Extend

#### 1. Add New Output Format

**Steps**:
1. Inherit from `CommandResultsWriter`
2. Implement `WriteResults()` method
3. Add new format to `WriterFactory`

**Example**:
```csharp
public class AnalyzeXmlWriter : CommandResultsWriter
{
    public override void WriteResults(Result result, CLICommandOptions options, bool autoClose = true)
    {
        var analyzeResult = (AnalyzeResult)result;
        // XML serialization logic
    }
}
```

#### 2. Custom Rules

**Method**:
- Create JSON file following rule schema
- Load with `--custom-rules-path` option

**Example Rule**:
```json
{
  "id": "MY.Custom.Rule",
  "name": "Custom Security Check",
  "description": "Detects custom security pattern",
  "tags": ["Security.Custom"],
  "severity": "Critical",
  "patterns": [
    {
      "pattern": "dangerousFunction\\(",
      "type": "Regex",
      "confidence": "High",
      "modifiers": ["i"]
    }
  ],
  "applies_to": ["csharp", "java"]
}
```

#### 3. Extend Language Support

**Method**:
- Add new language definition to `languages.json`
- Add comment syntax to `comments.json`
- Use `--custom-languages-path` option

**Example**:
```json
{
  "Name": "NewLang",
  "Extensions": [".nl"],
  "Type": "code",
  "Line-Comment": ["//"],
  "Multi-Line-Comment": [["/*", "*/"]]
}
```

#### 4. Add New Command

**Steps**:
1. Create Options class with `[Verb]` attribute
2. Implement Command class (with GetResult method)
3. Define Result class
4. Add to `MapResult()` in `Program.cs`
5. Implement Writer (if needed)

#### 5. Extend OAT Operations

**Method**:
- Add new operations to `ApplicationInspectorAnalyzer`
- Implement custom conditional logic

**Example**:
```csharp
public class CustomOperation : OatOperation
{
    public override OperationResult Evaluate(string input)
    {
        // Custom logic
        return new OperationResult { Success = true };
    }
}
```

### Hard to Modify (Core Architecture)

#### 1. Rule Definition Format
- Requires RuleProcessor changes
- Backward compatibility considerations

#### 2. OAT Integration
- Core to pattern matching
- Large-scale refactoring needed

#### 3. MatchRecord Structure
- Affects all output Writers
- Requires careful changes

---

## Performance Optimization

### 1. Parallel Processing

**PopulateRecords()**:
- Uses `Parallel.ForEach` by default
- `--single-thread` option for sequential processing

**Effect**:
- Utilizes multi-core CPUs
- Significant improvement for large codebases

### 2. Rule Caching

**RuleProcessor Caches**:
- `_fileRulesCache` - By file pattern
- `_languageRulesCache` - By language
- `_universalRulesCache` - Universal rules

**Effect**:
- Prevents repetitive rule filtering
- Memory vs speed tradeoff

### 3. Regex Compilation

**Utils.StringToRegex()**:
- Adds `RegexOptions.Compiled` to all Regex
- Improves performance on repeated use

**Non-Backtracking Regex (NET 7+)**:
- Protects against ReDoS attacks
- Faster for some patterns
- Automatic fallback mechanism

### 4. Timeout Control

**Options**:
- `--file-timeout` - Per-file timeout
- `--processing-timeout` - Overall processing timeout

**Effect**:
- Prevents unresponsive Regex
- Predictable execution time

### 5. Lazy Loading

**TextContainer**:
- Lazy parsing of JSON/XML/YAML documents
- Parse only when needed

**Effect**:
- Reduced memory usage
- Prevents unnecessary parsing

---

## Security Considerations

### 1. ReDoS Prevention

**Non-Backtracking Regex**:
- Supports `nb` modifier in NET 7+
- Protects against malicious input

**Timeouts**:
- Set timeouts for file and Regex operations

### 2. Rule Validation

**RulesVerifier**:
- Validates before loading rules
- Prevents invalid Regex patterns
- Checks for duplicate rule IDs

### 3. Archive Handling

**RecursiveExtractor**:
- Limits archive depth
- Applies timeouts
- Protects against Zip bombs

### 4. File System Access

**Restrictions**:
- Scans only within specified source path
- Careful handling of symbolic links
- Permission checks

---

## Testing

### Test Projects

**AppInspector.Tests** (`AppInspector.Tests/`)
- Unit tests
- Integration tests
- Default rule tests

**AppInspector.Tests.CLI** (`AppInspector.Tests.CLI/`)
- CLI-specific tests
- Output format tests

### Test Structure

```
AppInspector.Tests/
├── RuleProcessor/       # RuleProcessor tests
├── Commands/            # Command tests
├── DefaultRules/        # Default rule verification
├── TestData/            # Test data
└── Languages/           # Language detection tests
```

### Rule Self-Testing

**MustMatch/MustNotMatch**:
```json
{
  "id": "TEST.Rule",
  "patterns": [...],
  "must_match": [
    "SHA256.Create()",
    "new SHA256Managed()"
  ],
  "must_not_match": [
    "// SHA256 is used",
    "string sha256 = \"hash\";"
  ]
}
```

---

## Dependencies

### Key NuGet Packages

- **Microsoft.CST.OAT** - Pattern matching engine
- **CommandLineParser** - CLI argument parsing
- **Newtonsoft.Json** - JSON serialization
- **LibGit2Sharp** - Git integration
- **DotLiquid** - HTML templating
- **Serilog** - Logging
- **ShellProgressBar** - Progress display
- **Microsoft.CST.RecursiveExtractor** - Archive handling

### Runtime Requirements

- **.NET 6.0 or later**
- Platforms: Windows, Linux, macOS

---

## Deployment

### Deployment Methods

1. **.NET Global Tool** (Recommended)
   ```bash
   dotnet tool install --global Microsoft.CST.ApplicationInspector.CLI
   ```

2. **Platform-Specific Binaries**
   - Download from GitHub Releases
   - Standalone executables

3. **NuGet Library**
   - Programmatic usage
   - `Microsoft.CST.ApplicationInspector.Commands`

### Build

```bash
git clone https://github.com/microsoft/ApplicationInspector.git
cd ApplicationInspector
dotnet build
dotnet test
dotnet publish -c Release
```

---

## Usage Examples

### Basic Analysis

```bash
appinspector analyze -s /path/to/source
```

### Use Custom Rules

```bash
appinspector analyze -s /path/to/source -r /path/to/custom/rules -o report.html
```

### JSON Output

```bash
appinspector analyze -s /path/to/source -f json -o results.json
```

### Exclude Files with Glob Patterns

```bash
appinspector analyze -s /path/to/source -g "**/tests/**,**/.git/**"
```

### SARIF Output

```bash
appinspector analyze -s /path/to/source -f sarif -o output.sarif
```

### Tag Comparison

```bash
appinspector tagdiff -s1 /path/to/version1 -s2 /path/to/version2
```

### Verify Rules

```bash
appinspector verifyrules -r /path/to/custom/rules
```

---

## Conclusion

Application Inspector is a well-designed, modular, and extensible static code analysis tool. Its core strengths are:

1. **Clear Architecture**: Well-separated concerns by layer
2. **Powerful Rule System**: 400+ built-in rules + customizable
3. **Extensible Design**: Easy to add new commands, rules, output formats
4. **Performance Optimization**: Parallel processing, caching, timeouts
5. **Multiple Outputs**: HTML, JSON, SARIF, Text
6. **Security-Focused**: ReDoS prevention, rule validation, safe file handling

This tool is ideal for quickly understanding software component characteristics, identifying security risks, and automating compliance checks.

---

## References

- **GitHub Repository**: https://github.com/microsoft/ApplicationInspector
- **Wiki**: https://github.com/Microsoft/ApplicationInspector/wiki
- **NuGet Package**: https://www.nuget.org/packages/Microsoft.CST.ApplicationInspector.CLI/
- **Microsoft Blog**: https://www.microsoft.com/security/blog/2020/01/16/introducing-microsoft-application-inspector/
