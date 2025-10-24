# Application Inspector 아키텍처 문서

## 목차
1. [프로젝트 개요](#프로젝트-개요)
2. [아키텍처 설계](#아키텍처-설계)
3. [핵심 컴포넌트](#핵심-컴포넌트)
4. [주요 기능](#주요-기능)
5. [데이터 흐름](#데이터-흐름)
6. [디자인 패턴](#디자인-패턴)
7. [확장성](#확장성)

---

## 프로젝트 개요

### 소개
Microsoft Application Inspector는 소스 코드 특성 분석 도구로, 잘 알려진 라이브러리/API 호출을 기반으로 1차 또는 3차 소프트웨어 컴포넌트의 코딩 기능을 식별합니다. 400개 이상의 규칙과 정규식 패턴을 사용하여 소스 코드의 흥미로운 특성을 분석합니다.

### 주요 특징
- **다양한 언어 지원**: C, C++, C#, Java, JavaScript, HTML, Python, Objective-C, Go, Ruby, PowerShell 등
- **특징 탐지**: 파일 작업, 암호화, 셸 작업, 클라우드 API, 프레임워크 등
- **다양한 출력 형식**: HTML, JSON, SARIF, 텍스트
- **규칙 기반**: 400개 이상의 내장 규칙 + 사용자 정의 규칙 지원

### 사용 사례
- **설계 선택**: 필요한 컴포넌트 선택 시 공격 표면 최소화
- **기능 델타 식별**: 컴포넌트 버전 간 변경 사항 탐지
- **보안 규정 준수 자동화**: 빌드 파이프라인에서 보안 검토 자동화

---

## 아키텍처 설계

### 레이어 구조

Application Inspector는 명확한 관심사 분리를 가진 다층 아키텍처를 따릅니다:

```
┌─────────────────────────────────────────┐
│     CLI Layer (AppInspector.CLI)        │  - 사용자 인터페이스
│     - Program.cs (진입점)                │  - 명령줄 파싱
│     - Writers (출력 생성)                │  - 진행 상황 표시
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   Command Layer (AppInspector.Commands) │  - 비즈니스 로직
│   - AnalyzeCommand                       │  - 명령 실행
│   - TagDiffCommand                       │  - 결과 모델
│   - ExportTagsCommand 등                 │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  Rules Engine (AppInspector.RulesEngine)│  - 규칙 처리
│  - RuleProcessor                         │  - 패턴 매칭
│  - Rule/SearchPattern                    │  - OAT 통합
│  - OAT Extensions                        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   Common Utilities (AppInspector.Common)│  - 공통 유틸리티
│   - Utils                                │  - 데이터 모델
│   - Enums (Severity, Confidence 등)     │  - 예외 처리
└─────────────────────────────────────────┘
```

### 프로젝트 구조

```
ApplicationInspector/
├── AppInspector.CLI/              # CLI 진입점 및 출력 생성
│   ├── Program.cs                 # 메인 진입점
│   ├── CLICmdOptions.cs           # 명령줄 옵션
│   ├── ResultsWriter.cs           # 출력 오케스트레이션
│   └── Writers/                   # 형식별 출력 생성기
│       ├── WriterFactory.cs
│       ├── AnalyzeHtmlWriter.cs
│       ├── AnalyzeJsonWriter.cs
│       ├── AnalyzeSarifWriter.cs
│       └── AnalyzeTextWriter.cs
│
├── AppInspector/                  # 핵심 명령 구현
│   ├── Commands/
│   │   ├── AnalyzeCommand.cs     # 코드 스캔 명령
│   │   ├── TagDiffCommand.cs     # 태그 비교 명령
│   │   ├── ExportTagsCommand.cs  # 태그 추출 명령
│   │   ├── VerifyRulesCommand.cs # 규칙 검증 명령
│   │   └── PackRulesCommand.cs   # 규칙 패키징 명령
│   ├── MetaData.cs                # 분석 결과 메타데이터
│   ├── MetaDataHelper.cs          # 메타데이터 집계
│   ├── FileRecord.cs              # 파일별 스캔 상태
│   └── rules/default/             # 내장 규칙 (400+ 파일)
│
├── AppInspector.RulesEngine/      # 규칙 엔진 및 패턴 매칭
│   ├── RuleProcessor.cs           # 규칙 실행 오케스트레이션
│   ├── Rule.cs                    # 규칙 정의 모델
│   ├── SearchPattern.cs           # 패턴 정의
│   ├── TextContainer.cs           # 파일 내용 래퍼
│   ├── RulesVerifier.cs           # 규칙 검증
│   ├── Languages.cs               # 언어 탐지
│   └── OatExtensions/             # OAT 프레임워크 확장
│       ├── ApplicationInspectorAnalyzer.cs
│       ├── ConvertedOatRule.cs
│       └── WithinOperation.cs
│
├── AppInspector.Common/           # 공통 유틸리티
│   ├── Utils.cs                   # 유틸리티 함수
│   └── OpException.cs             # 예외 클래스
│
└── AppInspector.Logging/          # 로깅 추상화
    └── Serilog 설정
```

---

## 핵심 컴포넌트

### 1. CLI Layer

#### Program.cs
- **역할**: 애플리케이션 진입점
- **책임**:
  - 명령줄 인자 파싱 (CommandLine 라이브러리 사용)
  - 5개 명령 라우팅: analyze, tagdiff, exporttags, verifyrules, packrules
  - 로거 설정 (Serilog)
  - 진행 상황 표시 (ShellProgressBar)
  - 출력 생성 조정

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.CLI/Program.cs`

#### Writers (출력 생성기)

**WriterFactory** (`WriterFactory.cs:9`)
- Factory 패턴 구현
- 명령 타입과 출력 형식에 따라 적절한 Writer 생성

**CommandResultsWriter** - 추상 기본 클래스
- Strategy 패턴의 기반
- `WriteResults()` 메서드 정의

**구체적인 Writer 구현**:

| Writer | 형식 | 설명 |
|--------|------|------|
| AnalyzeHtmlWriter | HTML | DotLiquid 템플릿 엔진 사용, 인터랙티브 리포트 생성 |
| AnalyzeJsonWriter | JSON | 전체 메타데이터와 매치 상세 정보 직렬화 |
| AnalyzeSarifWriter | SARIF | SARIF 2.1.0 형식 준수 |
| AnalyzeTextWriter | Text | 커스터마이징 가능한 텍스트 출력 |

---

### 2. Command Layer

#### 명령 패턴 구현

모든 명령은 공통 구조를 따릅니다:
- **Options 클래스**: 명령 매개변수 캡슐화
- **Command 클래스**: 실행 로직 구현
- **Result 클래스**: 실행 결과 반환

#### 5가지 핵심 명령

##### 1) AnalyzeCommand (가장 복잡 - 1,148 라인)

**파일 위치**: `/home/user/ApplicationInspector/AppInspector/Commands/AnalyzeCommand.cs`

**목적**: 소스 파일을 규칙 세트에 대해 스캔하는 메인 분석 명령

**주요 책임**:
- 소스 파일 열거 및 필터링
- 규칙 세트 구성 (기본 + 사용자 정의)
- 파일별 처리 (병렬 지원)
- 메타데이터 집계
- 매치 레코드 생성
- Git 정보 추출

**실행 흐름**:
```
생성자: 설정 단계
├─ 사용자 정의 규칙 로드/검증
├─ RuleProcessor 초기화
└─ 파일 제외 패턴 설정

GetResult(): 실행 단계
├─ EnumerateFileEntries() - 파일 열거
├─ PopulateRecords() - 파일 처리
│  ├─ 바이너리 파일 체크
│  ├─ 언어 탐지
│  ├─ RuleProcessor.AnalyzeFile() 호출
│  └─ 메타데이터 집계
├─ RemoveDependsOnNotPresent() - 의존성 필터링
├─ ExtractGitInformation() - Git 정보 추출
└─ AnalyzeResult 반환
```

**주요 옵션**:
- `SourcePath`: 스캔할 소스 경로
- `CustomRulesPath`: 사용자 정의 규칙
- `IgnoreDefaultRules`: 기본 규칙 비활성화
- `FilePathExclusions`: 제외할 파일 패턴 (Glob)
- `SingleThread`: 단일 스레드 처리
- `ConfidenceFilters`: 신뢰도별 필터
- `SeverityFilters`: 심각도별 필터
- `FileTimeout`: 파일당 타임아웃
- `ProcessingTimeout`: 전체 처리 타임아웃

##### 2) TagDiffCommand (265 라인)

**파일 위치**: `/home/user/ApplicationInspector/AppInspector/Commands/TagDiffCommand.cs`

**목적**: 두 소스 간 태그 비교

**기능**:
- 두 개의 별도 소스 분석
- 발견된 태그 비교
- 누락된 태그 리포트

##### 3) ExportTagsCommand (126 라인)

**목적**: 규칙에서 모든 태그 추출

**기능**:
- 규칙 세트 로드
- 고유 태그 추출
- 평면화된 태그 목록 반환

##### 4) VerifyRulesCommand (154 라인)

**목적**: 규칙 구문 및 무결성 검증

**기능**:
- RulesVerifier를 사용한 규칙 검증
- 정규식 패턴 컴파일 검증
- 중복 규칙 ID 체크
- must-match/must-not-match 자가 테스트 검증

##### 5) PackRulesCommand (123 라인)

**목적**: 여러 규칙 파일을 하나로 결합

**기능**:
- 여러 규칙 파일 결합
- 단일 패키지 규칙 파일 출력
- 규칙 메타데이터 보존

---

### 3. Rules Engine

Rules Engine은 Application Inspector의 핵심으로, Microsoft CST의 **OAT (Organizational Analysis Tool)** 프레임워크를 기반으로 구축되었습니다.

#### Rule 정의 모델

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/Rule.cs`

```csharp
public class Rule
{
    // 식별자
    string Id                      // 고유 규칙 식별자
    string Name                    // 사람이 읽을 수 있는 이름
    string Description             // 상세 설명

    // 적용 범위
    IList<string> AppliesTo        // 적용 언어
    IList<string> DoesNotApplyTo   // 제외 언어
    IList<string> FileRegexes      // 적용할 파일 패턴
    IList<string> DoesNotApplyFileRegex  // 제외할 파일 패턴

    // 매칭 로직
    SearchPattern[] Patterns       // 매치 패턴 (OR 로직)
    SearchCondition[] Conditions   // 추가 조건 (AND 로직)

    // 결과
    IList<string> Tags             // 매치 시 적용할 태그
    Severity Severity              // 이슈 심각도

    // 의존성
    IList<string> DependsOnTags    // 결과 세트에 있어야 하는 태그
    IList<string> Overrides        // 이 규칙이 재정의하는 규칙

    // 테스트/검증
    IList<string> MustMatch        // 반드시 매치해야 하는 샘플
    IList<string> MustNotMatch     // 매치하면 안 되는 샘플
}
```

#### SearchPattern 정의

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/SearchPattern.cs`

```csharp
public class SearchPattern
{
    string Pattern                 // Regex, 문자열 또는 부분문자열
    PatternType PatternType        // Regex|RegexWord|String|Substring
    Confidence Confidence          // High|Medium|Low|Unspecified
    List<string> Modifiers         // Regex 플래그: i,m,s,c,n,x,e,b,nb
    PatternScope[] Scopes          // 범위 (기본값: Code)

    // 구조화된 데이터 지원
    string[] XPaths                // XML용 XPath 선택자
    Dictionary<string, string> XPathNamespaces  // XML 네임스페이스
    string[] JsonPaths             // JSONPath 선택자
    string[] YamlPaths             // YAMLPath 선택자
}
```

**지원되는 패턴 타입**:
- **Regex**: 정규식 패턴
- **RegexWord**: 단어 경계가 있는 정규식
- **String**: 정확한 문자열 매치
- **Substring**: 부분 문자열 매치

#### RuleProcessor - 규칙 실행 엔진

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/RuleProcessor.cs`

**핵심 책임**:

```csharp
public class RuleProcessor
{
    // 주요 분석 진입점
    List<MatchRecord> AnalyzeFile(
        TextContainer textContainer,      // 파일 내용
        FileEntry fileEntry,              // 파일 메타데이터
        LanguageInfo languageInfo,        // 언어 정보
        IEnumerable<string> tagsToIgnore, // 필터링할 태그
        int numLinesContext               // 컨텍스트 라인 수
    )

    // 규칙 필터링
    IEnumerable<ConvertedOatRule> GetRulesForFile(
        LanguageInfo languageInfo,
        FileEntry fileEntry,
        IEnumerable<string> tagsToIgnore
    )
}
```

**처리 파이프라인**:
1. **규칙 필터링** - 파일 타입/언어 기반 적용 가능 규칙 선택
2. **규칙 변환** - Application Inspector 규칙을 OAT 형식으로 변환
3. **패턴 매칭** - OAT 분석기로 매치 찾기
4. **컨텍스트 추출** - 주변 코드 컨텍스트 추출
5. **매치 레코딩** - 위치와 상세 정보로 MatchRecord 생성

**캐싱 전략**:
- 파일 패턴별 규칙 캐시 (`_fileRulesCache`)
- 언어별 규칙 캐시 (`_languageRulesCache`)
- 범용 규칙 캐시 (`_universalRulesCache`)

#### TextContainer - 지능형 컨텐츠 분석

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/TextContainer.cs`

**기능**:
- JSON, XML, YAML 문서의 지연 로딩
- Regex 매칭 전 XPath, JSONPath, YAMLPath 선택자 적용
- 라인/컬럼 위치 추적
- 스레드 안전한 문서 파싱

**특징**:
- XML/JSON/YAML 파싱 및 오류 처리
- XPath 네임스페이스 지원
- JSONPath 표현식 평가
- YAMLPath 탐색
- Regex와 함께 문자열/정수 리터럴 매칭

#### OAT Extensions

**위치**: `/home/user/ApplicationInspector/AppInspector.RulesEngine/OatExtensions/`

Application Inspector는 OAT를 다음과 같이 확장합니다:

- **ApplicationInspectorAnalyzer** - Application Inspector 전용 작업이 있는 커스텀 분석기
- **ConvertedOatRule** - Application Inspector 규칙 데이터를 보존하는 OAT 규칙 래퍼
- **WithinOperation** - 컨텍스트 검색을 위한 "within" 절
- **OatRegexWithIndexOperation** - 인덱스 기반 위치 작업이 있는 Regex
- **OatSubstringIndexOperation** - 인덱스 작업이 있는 부분문자열

---

### 4. Common Utilities

**위치**: `/home/user/ApplicationInspector/AppInspector.Common/`

#### Utils 클래스

**파일 위치**: `/home/user/ApplicationInspector/AppInspector.Common/Utils.cs`

**주요 유틸리티 메서드**:
```csharp
StringToRegex(string, RegexOptions, ILogger?)     // Fallback이 있는 Regex 빌드
StringToRegex(string, List<string>, ILogger?)     // Modifier로 빌드
RegexModifierToRegexOptions(List<string>)         // Regex modifier 파싱
```

**지원되는 Regex Modifiers**:
- `i`/`ignorecase` - 대소문자 구분 안함
- `m`/`multiline` - 멀티라인 모드
- `s`/`singleline` - 싱글라인 (점이 개행 매치)
- `c`/`cultureinvariant` - 문화권 독립적
- `n`/`explicitcapture` - 명시적 캡처만
- `x`/`ignorepatternwhitespace` - 공백 무시
- `b` - 백트래킹 엔진 요구
- `nb` - 비백트래킹 엔진 선호 (NET 7+)

#### 열거형

**Severity** (플래그 열거형):
- `Unspecified`, `Critical`, `Important`, `Moderate`, `BestPractice`, `ManualReview`

**Confidence** (플래그 열거형):
- `Unspecified`, `Low`, `Medium`, `High`

**PatternType** (열거형):
- `Regex`, `RegexWord`, `String`, `Substring`

---

## 주요 기능

### 1. 소스 코드 분석 (Analyze)

**핵심 기능**: 소스 파일을 400개 이상의 규칙에 대해 스캔

**지원 언어**: 30개 이상
- C, C++, C#, Java, JavaScript, TypeScript
- Python, Ruby, Go, Rust, PHP
- PowerShell, Shell Script
- HTML, XML, JSON, YAML
- Objective-C, Swift, Kotlin
- 등등

**분석 프로세스**:
1. **파일 열거**: 소스 디렉토리 재귀 탐색
2. **언어 탐지**: 파일 확장자 및 내용 기반
3. **규칙 필터링**: 언어 및 파일 패턴으로 적용 가능 규칙 선택
4. **패턴 매칭**: OAT 엔진으로 패턴 실행
5. **메타데이터 집계**: 태그, 언어, 파일 타입 등 수집
6. **결과 생성**: HTML/JSON/SARIF/Text 형식으로 출력

**고급 기능**:
- **병렬 처리**: 다중 스레드 파일 스캔 지원
- **타임아웃 제어**: 파일별 및 전체 타임아웃 설정
- **아카이브 지원**: .zip, .tar.gz, .tgz 파일 내부 스캔
- **Git 통합**: 리포지토리 정보 자동 추출
- **의존성 필터링**: DependsOnTags로 false positive 감소

### 2. 규칙 시스템

#### 규칙 구조

규칙은 JSON 형식으로 정의됩니다:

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

#### 내장 규칙 카테고리 (400+ 규칙)

규칙은 다음 카테고리로 구성됩니다:

**1. Cloud Services** (`/rules/default/cloud_services/`)
- Ad Networks
- SaaS 플랫폼
- Social Media
- E-commerce
- Data Storage
- Cloud Hosting (AWS, Azure, GCP)
- Big Data
- Web Analytics

**2. Components** (`/rules/default/components/`)
- DLL 로딩
- Active Content

**3. Cryptography** (`/rules/default/cryptography/`)
- Encoding (Base64, URL encoding 등)
- Cryptocurrency
- Ciphers (AES, DES, RSA 등)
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

### 3. 특수 기능

#### 구조화된 데이터 지원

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

#### 의존성 기반 필터링

**DependsOnTags**: 다른 태그가 결과 세트에 있어야만 매치가 유효함

예제:
```json
{
  "id": "AI.Security.Injection.SQL.HighConfidence",
  "depends_on_tags": ["Database.Connection", "Data.UserInput"],
  "patterns": [...]
}
```

이는 데이터베이스 연결과 사용자 입력이 모두 발견된 경우에만 SQL 인젝션 취약점을 보고하여 false positive를 줄입니다.

#### 규칙 재정의

**Overrides**: 더 구체적인 규칙이 일반 규칙을 재정의

```json
{
  "id": "AI.Specific.Rule",
  "overrides": ["AI.General.Rule"],
  "patterns": [...]
}
```

#### 비백트래킹 Regex (NET 7+)

ReDoS 공격 방지:
```json
{
  "pattern": "complex_pattern",
  "modifiers": ["i", "nb"]  // 비백트래킹 엔진 사용
}
```

자동 폴백: 비백트래킹이 실패하면 자동으로 백트래킹 엔진으로 전환

### 4. 출력 형식

#### HTML 리포트

**특징**:
- 인터랙티브 웹 인터페이스
- 태그 카테고리별 그룹화
- 필터링 및 검색 기능
- 코드 스니펫 하이라이팅
- 완전히 자체 포함 (모든 CSS/JS 인라인)

**생성**: DotLiquid 템플릿 엔진 사용

#### JSON 출력

**구조**:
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

#### SARIF 출력

**SARIF 2.1.0 준수**:
- 보안 도구 표준 형식
- GitHub Advanced Security 통합
- Visual Studio 통합
- 다른 SARIF 호환 도구와 호환

#### Text 출력

**커스터마이징 가능한 형식 지정자**:
- `%T` - 태그
- `%N` - 규칙 이름
- `%R` - 규칙 ID
- `%X` - 신뢰도
- `%F` - 파일 이름
- `%t` - 패턴 타입
- `%L` - 라인 번호
- `%m` - 샘플

---

## 데이터 흐름

### Analyze 명령 전체 흐름

```
1. CLI 진입 (Program.cs)
   │
   ├─> 인자 파싱 (CLICmdOptions)
   └─> VerifyOutputArgsAndRunAnalyze()
       │
       └─> GetAdjustedFactory() - 로거 설정

2. AnalyzeCommand 생성
   │
   └─> 생성자:
       ├─> RuleSetUtils.GetDefaultRuleSet() - 기본 규칙 로드
       ├─> RulesVerifier.Verify() - 사용자 정의 규칙 검증
       ├─> RuleProcessor 인스턴스화
       └─> 파일 제외 패턴 설정

3. GetResult() 실행
   │
   ├─> EnumerateFileEntries()
   │   └─> RecursiveExtractor (아카이브 처리)
   │
   ├─> PopulateRecords() - 병렬/순차 파일 처리
   │   │
   │   └─> 각 파일에 대해:
   │       ├─> IsBinary() 체크
   │       ├─> Languages.FromFileName() - 언어 탐지
   │       ├─> TextContainer 생성
   │       ├─> RuleProcessor.AnalyzeFile()
   │       │   │
   │       │   ├─> GetRulesForFile()
   │       │   │   ├─> ByLanguage() - 언어로 필터링
   │       │   │   ├─> ByFilename() - 파일 패턴으로 필터링
   │       │   │   └─> GetUniversalRules() - 범용 규칙
   │       │   │
   │       │   ├─> Analyzer.GetCaptures() - OAT 매칭
   │       │   ├─> ExtractExcerpt() - 컨텍스트 추출
   │       │   └─> MatchRecord 생성
   │       │
   │       ├─> MetaDataHelper.AddMatchRecord()
   │       │   ├─> Matches.Add() (ConcurrentBag)
   │       │   ├─> UniqueTags 업데이트
   │       │   └─> Languages/FileExtensions 집계
   │       │
   │       └─> FileRecord 생성
   │
   ├─> RemoveDependsOnNotPresent()
   │   └─> DependsOnTags 필터링 (반복적)
   │
   ├─> ExtractGitInformation()
   │   └─> LibGit2Sharp로 리포지토리 정보 추출
   │
   └─> MetaDataHelper.PrepareReport()
       └─> 집계된 메타데이터 확정

4. AnalyzeResult 생성
   │
   ├─> ResultCode 설정 (Success/NoMatches/Error)
   ├─> Metadata 설정
   └─> AppVersion 설정

5. 출력 생성
   │
   └─> ResultsWriter.Write()
       │
       └─> WriterFactory.GetWriter()
           │
           ├─> AnalyzeHtmlWriter → .html
           ├─> AnalyzeJsonWriter → .json
           ├─> AnalyzeSarifWriter → .sarif
           └─> AnalyzeTextWriter → .txt

6. 종료 코드 반환
   └─> 0 (Success), 1 (NoMatches), 2 (Error)
```

### 데이터 변환 파이프라인

```
파일 스트림
    ↓
FileEntry (내용 포함)
    ↓
바이너리? 언어? 제외?
    ↓
TextContainer (파일 내용 + 파싱된 구조)
    ↓
RuleProcessor.AnalyzeFile()
    ├─ 규칙 필터링
    ├─ 패턴 매칭 (OAT)
    └─ 컨텍스트 추출
    ↓
MatchRecord[] (위치 정보와 개별 매치)
    ↓
MetaDataHelper.AddMatchRecord()
    ├─ 태그 의존성으로 필터링
    ├─ 태그 카운터 업데이트
    ├─ 메타데이터 누적
    └─ 고유 태그 업데이트
    ↓
AnalyzeResult (집계된 MetaData와 최종 결과)
    ↓
CommandResultsWriter
    ├─ HTML → 인터랙티브 리포트
    ├─ JSON → 구조화된 데이터
    ├─ SARIF → 도구 통합
    └─ Text → 사람이 읽을 수 있는 형식
```

---

## 디자인 패턴

### 1. Command Pattern (명령 패턴)

**위치**: `AppInspector/Commands/`

**구현**:
- 각 명령은 별도의 클래스 (`AnalyzeCommand`, `TagDiffCommand` 등)
- `GetResult()` 메서드로 실행 트리거
- 알고리즘과 매개변수의 캡슐화

**장점**:
- 명령 로직의 명확한 분리
- 쉬운 테스트 가능성
- 새로운 명령 추가 용이

### 2. Factory Pattern (팩토리 패턴)

**WriterFactory** (`WriterFactory.cs`)
- 출력 형식에 따라 적절한 Writer 생성

**RuleSetUtils.GetDefaultRuleSet()**
- 내장 규칙의 팩토리

**장점**:
- 명령 로직과 출력 형식 간 느슨한 결합
- 런타임 형식 선택

### 3. Strategy Pattern (전략 패턴)

**CommandResultsWriter** - 추상 기본 클래스
- 다양한 출력 전략을 위한 인터페이스 정의

**구체적인 전략**:
- `AnalyzeHtmlWriter`
- `AnalyzeJsonWriter`
- `AnalyzeSarifWriter`
- `AnalyzeTextWriter`

**선택**: `CLICommandOptions` 기반 런타임 선택

**장점**:
- 기존 코드 수정 없이 새 출력 형식 추가
- 알고리즘과 클라이언트 코드의 분리

### 4. Template Method Pattern (템플릿 메서드 패턴)

**PopulateRecords()** - 알고리즘 골격 정의
- 바이너리 탐지, 언어 탐지, 분석의 재정의 가능한 단계

**장점**:
- 커스터마이징 포인트가 있는 일관된 처리 파이프라인

### 5. Facade Pattern (파사드 패턴)

**RuleProcessor** - 복잡한 OAT 분석 단순화

**MetaDataHelper** - 메타데이터 집계 복잡성 캡슐화

**장점**:
- 클라이언트 코드가 내부 복잡성을 이해할 필요 없음

### 6. Decorator/Wrapper Pattern (데코레이터/래퍼 패턴)

**ConvertedOatRule** - Application Inspector 규칙을 보존하면서 OAT 규칙 래핑

**TextContainer** - 지능형 파싱 기능으로 파일 내용 래핑

**장점**:
- 원본 클래스 수정 없이 기능 확장

### 7. Builder/Fluent Pattern (빌더/플루언트 패턴)

**CLICommandOptions** - 구성 가능한 속성이 있는 레코드 타입

**RuleProcessorOptions** - 불변 설정 객체

**장점**:
- 유연하고 읽기 쉬운 옵션 설정

### 8. Observer/Event Pattern (옵저버/이벤트 패턴)

**ILoggerFactory** - 컴포넌트 전체에 걸친 로깅

**ShellProgressBar** - 사용자 피드백용 진행 표시줄

**장점**:
- 분리된 로깅 및 진행 추적

---

## 확장성

### 쉽게 확장 가능한 부분

#### 1. 새로운 출력 형식 추가

**단계**:
1. `CommandResultsWriter` 상속
2. `WriteResults()` 메서드 구현
3. `WriterFactory`에 새 형식 추가

**예제**:
```csharp
public class AnalyzeXmlWriter : CommandResultsWriter
{
    public override void WriteResults(Result result, CLICommandOptions options, bool autoClose = true)
    {
        var analyzeResult = (AnalyzeResult)result;
        // XML 직렬화 로직
    }
}
```

#### 2. 사용자 정의 규칙

**방법**:
- 규칙 스키마를 따르는 JSON 파일 생성
- `--custom-rules-path` 옵션으로 로드

**예제 규칙**:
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

#### 3. 언어 지원 확장

**방법**:
- `languages.json`에 새 언어 정의 추가
- `comments.json`에 주석 구문 추가
- `--custom-languages-path` 옵션 사용

**예제**:
```json
{
  "Name": "NewLang",
  "Extensions": [".nl"],
  "Type": "code",
  "Line-Comment": ["//"],
  "Multi-Line-Comment": [["/*", "*/"]]
}
```

#### 4. 새로운 명령 추가

**단계**:
1. `[Verb]` 속성으로 Options 클래스 생성
2. Command 클래스 구현 (GetResult 메서드 포함)
3. Result 클래스 정의
4. `Program.cs`의 `MapResult()`에 추가
5. Writer 구현 (필요한 경우)

#### 5. OAT 작업 확장

**방법**:
- `ApplicationInspectorAnalyzer`에 새 작업 추가
- 사용자 정의 조건부 로직 구현

**예제**:
```csharp
public class CustomOperation : OatOperation
{
    public override OperationResult Evaluate(string input)
    {
        // 사용자 정의 로직
        return new OperationResult { Success = true };
    }
}
```

### 수정하기 어려운 핵심 아키텍처

#### 1. 규칙 정의 형식
- RuleProcessor 변경 필요
- 하위 호환성 고려

#### 2. OAT 통합
- 패턴 매칭의 핵심
- 대규모 리팩토링 필요

#### 3. MatchRecord 구조
- 모든 출력 Writer에 영향
- 신중한 변경 필요

---

## 성능 최적화

### 1. 병렬 처리

**PopulateRecords()**:
- 기본적으로 `Parallel.ForEach` 사용
- `--single-thread` 옵션으로 순차 처리 가능

**효과**:
- 다중 코어 CPU 활용
- 대규모 코드베이스에서 크게 향상

### 2. 규칙 캐싱

**RuleProcessor 캐시**:
- `_fileRulesCache` - 파일 패턴별
- `_languageRulesCache` - 언어별
- `_universalRulesCache` - 범용 규칙

**효과**:
- 반복적인 규칙 필터링 방지
- 메모리 vs 속도 트레이드오프

### 3. Regex 컴파일

**Utils.StringToRegex()**:
- 모든 Regex에 `RegexOptions.Compiled` 추가
- 반복 사용 시 성능 향상

**비백트래킹 Regex (NET 7+)**:
- ReDoS 공격 방지
- 일부 패턴에서 더 빠름
- 자동 폴백 메커니즘

### 4. 타임아웃 제어

**옵션**:
- `--file-timeout` - 파일당 타임아웃
- `--processing-timeout` - 전체 처리 타임아웃

**효과**:
- 응답하지 않는 Regex 방지
- 예측 가능한 실행 시간

### 5. 지연 로딩

**TextContainer**:
- JSON/XML/YAML 문서 지연 파싱
- 필요할 때만 파싱

**효과**:
- 메모리 사용량 감소
- 불필요한 파싱 방지

---

## 보안 고려사항

### 1. ReDoS 방지

**비백트래킹 Regex**:
- NET 7+에서 `nb` modifier 지원
- 악의적 입력으로부터 보호

**타임아웃**:
- 파일 및 Regex 작업에 타임아웃 설정

### 2. 규칙 검증

**RulesVerifier**:
- 규칙 로드 전 검증
- 잘못된 Regex 패턴 방지
- 중복 규칙 ID 체크

### 3. 아카이브 처리

**RecursiveExtractor**:
- 아카이브 깊이 제한
- 타임아웃 적용
- Zip bomb 방어

### 4. 파일 시스템 접근

**제한**:
- 지정된 소스 경로 내에서만 스캔
- 심볼릭 링크 처리 주의
- 권한 체크

---

## 테스트

### 테스트 프로젝트

**AppInspector.Tests** (`AppInspector.Tests/`)
- 단위 테스트
- 통합 테스트
- 기본 규칙 테스트

**AppInspector.Tests.CLI** (`AppInspector.Tests.CLI/`)
- CLI 특정 테스트
- 출력 형식 테스트

### 테스트 구조

```
AppInspector.Tests/
├── RuleProcessor/       # RuleProcessor 테스트
├── Commands/            # 명령 테스트
├── DefaultRules/        # 기본 규칙 검증
├── TestData/            # 테스트 데이터
└── Languages/           # 언어 탐지 테스트
```

### 규칙 자가 테스트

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

## 의존성

### 주요 NuGet 패키지

- **Microsoft.CST.OAT** - 패턴 매칭 엔진
- **CommandLineParser** - CLI 인자 파싱
- **Newtonsoft.Json** - JSON 직렬화
- **LibGit2Sharp** - Git 통합
- **DotLiquid** - HTML 템플릿
- **Serilog** - 로깅
- **ShellProgressBar** - 진행 표시
- **Microsoft.CST.RecursiveExtractor** - 아카이브 처리

### 런타임 요구사항

- **.NET 6.0 이상**
- 플랫폼: Windows, Linux, macOS

---

## 배포

### 배포 방식

1. **.NET Global Tool** (권장)
   ```bash
   dotnet tool install --global Microsoft.CST.ApplicationInspector.CLI
   ```

2. **플랫폼별 바이너리**
   - GitHub Releases에서 다운로드
   - 독립 실행형 실행 파일

3. **NuGet 라이브러리**
   - 프로그래밍 방식 사용
   - `Microsoft.CST.ApplicationInspector.Commands`

### 빌드

```bash
git clone https://github.com/microsoft/ApplicationInspector.git
cd ApplicationInspector
dotnet build
dotnet test
dotnet publish -c Release
```

---

## 사용 예제

### 기본 분석

```bash
appinspector analyze -s /path/to/source
```

### 사용자 정의 규칙 사용

```bash
appinspector analyze -s /path/to/source -r /path/to/custom/rules -o report.html
```

### JSON 출력

```bash
appinspector analyze -s /path/to/source -f json -o results.json
```

### Glob 패턴으로 파일 제외

```bash
appinspector analyze -s /path/to/source -g "**/tests/**,**/.git/**"
```

### SARIF 출력

```bash
appinspector analyze -s /path/to/source -f sarif -o output.sarif
```

### 태그 비교

```bash
appinspector tagdiff -s1 /path/to/version1 -s2 /path/to/version2
```

### 규칙 검증

```bash
appinspector verifyrules -r /path/to/custom/rules
```

---

## 결론

Application Inspector는 잘 설계된 모듈식, 확장 가능한 정적 코드 분석 도구입니다. 핵심 강점은:

1. **명확한 아키텍처**: 레이어별로 잘 분리된 관심사
2. **강력한 규칙 시스템**: 400개 이상의 내장 규칙 + 사용자 정의 가능
3. **확장 가능한 설계**: 새 명령, 규칙, 출력 형식 쉽게 추가
4. **성능 최적화**: 병렬 처리, 캐싱, 타임아웃
5. **다양한 출력**: HTML, JSON, SARIF, Text
6. **보안 중심**: ReDoS 방지, 규칙 검증, 안전한 파일 처리

이 도구는 소프트웨어 구성 요소의 특성을 빠르게 이해하고, 보안 위험을 식별하며, 규정 준수를 자동화하는 데 이상적입니다.

---

## 참고 자료

- **GitHub 리포지토리**: https://github.com/microsoft/ApplicationInspector
- **Wiki**: https://github.com/Microsoft/ApplicationInspector/wiki
- **NuGet 패키지**: https://www.nuget.org/packages/Microsoft.CST.ApplicationInspector.CLI/
- **Microsoft 블로그**: https://www.microsoft.com/security/blog/2020/01/16/introducing-microsoft-application-inspector/
