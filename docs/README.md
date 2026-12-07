
# ⚠️ REPOSITORY MOVED & ARCHIVED

This repository is **archived and read-only**. Development has moved to our monorepo:

👉 **[New Location:`github.com/Qowaiv/Qowaiv`](https://github.com/Qowaiv/Qowaiv/)**

---

### What does this mean?
* **Issues & PRs:** Please submit all new issues, feature requests, and pull requests in the [monorepo issue tracker](https://github.com/Qowaiv/Qowaiv/issues).
* **Releases:** Future releases and package updates will be published from the monorepo.
* **Legacy Code:** This repository remains available as a read-only archive for historical reference.

---

![Qowaiv](https://github.com/Qowaiv/qowaiv-analyzers/blob/main/design/qowaiv-header.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Code of Conduct](https://img.shields.io/badge/%E2%9D%A4-code%20of%20conduct-blue.svg?style=flat)](https://github.com/Qowaiv/qowaiv-analyzers/blob/main/CODE_OF_CONDUCT.md)
![Build Status](https://github.com/Qowaiv/qowaiv-analyzers/workflows/Build%20%26%20Test/badge.svg?branch=main)

| version                                                              | downloads                                                   | package                                                                          |
|----------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------|
|![v](https://img.shields.io/nuget/v/Qowaiv.Analyzers.CSharp?color=18C)|![v](https://img.shields.io/nuget/dt/Qowaiv.Analyzers.CSharp)|[Qowaiv.Analyzers.CSharp](https://www.nuget.org/packages/Qowaiv.Analyzers.CSharp/)|

# Qowaiv (static code) analyzers
Contains [Roslyn](https://docs.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/)
(static code) [diagnostic analyzers](https://docs.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.diagnostics.diagnosticanalyzer).

## Rules
* [**QW0001** - Use a testable Time Provider](rules/QW0001.md)
* [**QW0003** - Decorate pure functions](rules/QW0003.md)
* [**QW0004** - Characters with Trojan Horse potential are not allowed](rules/QW0004.md)
* [**QW0005** - Seal concrete classes unless designed for inheritance](rules/QW0005.md)
* [**QW0006** - Only unsealed concrete classes should be decorated as inheritable](rules/QW0006.md)
* [**QW0007** - Use file-scoped namespace declarations](rules/QW0007.md)
* [**QW0008** - Define properties as not-nullable for types with a defined empty state](rules/QW0008.md)
* [**QW0009** - Define properties as not-nullable for enums with a defined none/empty value](rules/QW0009.md)
* [**QW0010** - Use System.DateOnly instead of Qowaiv.Date](rules/QW0010.md)
* [**QW0011** - Define properties as immutables](rules/QW0011.md)
* [**QW0012** - Use immutable types for properties](rules/QW0012.md)
* [**QW0013** - Use Qowaiv decimal rounding](rules/QW0013.md)
* [**QW0014** - Define global using statements separately](rules/QW0014.md)
* [**QW0015** - Define global using statements in single file](rules/QW0015.md)
* [**QW0016** - Prefer regular over positional properties](rules/QW0016.md)
* [**QW0017** - Apply arithmetic operations on non-nullables only](rules/QW0017.md)
* [**QW0018** - Use Qowaiv.Clock.TimeProvider](rules/QW0018.md)
* [**QW0019** - Prefer XML to LINQ over DOM](rules/QW0019.md)
* [**QW0020** - Prefer System.Text.Json over Newtonsoft.Json](rules/QW0020.md)
* [**QW0021** - Use leading zeros to define date constants](rules/QW0021.md)
* [**QW0022** - Use compliant GUID literals](rules/QW0022.md)
* [**QW0023** - Provide GUID values](rules/QW0023.md)
* [**QW0024** - Create GUID's using Guid.Parse or Guid.Empty](rules/QW0024.md)
* [**QW0025** - Use compliant UUID literals](rules/QW0025.md)
* [**QW0026** - Provide UUID values](rules/QW0026.md)
* [**QW0027** - Create UUID's using Uuid.Parse or Uuid.Empty](rules/QW0027.md)
* [**QW0028** - Prefer strongly typed identifiers over GUIDs](rules/QW0028.md)
* [**QW0029** - Prefer strongly typed identifiers over primitives](rules/QW0029.md)
* [**QW0030** - Prefer single value objects over data annotations](rules/QW0030.md)
* [**QW0031** - Format amount literals](rules/QW0031.md)
* [**QW0032** - Round converted double values](rules/QW0032.md)

### Data Annotation rules
* [**QW0100** - Define only one Required attribute](rules/QW0100.md)
* [**QW0101** - Required attribute cannot invalidate value types](rules/QW0101.md)
* [**QW0102** - Use compliant validation attributes](rules/QW0102.md)
* [**QW0103** - Decorate validation attributes](rules/QW0103.md)
* [**QW0104** - Use validates attribute on validation attributes only](rules/QW0104.md)

## Code fixes
* Use Qowaiv.Clock ([QW0001](rules/QW0001.md), [S6354](https://www.sonarsource.com))
* Seal class ([QW0005](rules/QW0005.md))
* Change property type to not-nullable ([QW0008](rules/QW0008.md), [QW0009](rules/QW0009.md))
* Change type System.DateOnly ([QW0010](rules/QW0010.md))
* Apply suggestions of obsolete code attribute [CS0618, CS0619](rules/ObsoleteCode.md))
* Use Qowaiv round extensions ([QW0013](rules/QW0013.md))
* Convert positional properties ([QW0016](rules/QW0016.md))
* Use Qowaiv.Clock.TimeProvider ([QW0018](rules/QW0018.md))
* Add leading zero(s) ([QW0021](rules/QW0021.md))
* Generate GUIDs ([QW0022](rules/QW0022.md), [QW0023](rules/QW0023.md), [QW0024](rules/QW0024.md))
* Generate UUIDs ([QW0025](rules/QW0025.md), [QW0026](rules/QW0026.md), [QW0027](rules/QW0027.md))
* Format amount ([QW0031](rules/QW0031.md))
* Use decimal suffix ([QW0032](rules/QW0032.md))

## Configuration
Some of the rules are not intended for (unit) test code. Unit tests that set
`IsTestProject` to `true` are excluded. When setting `IsTestProject` is undesirable,
a project can set `IsTestCode` to `true` instead. It is worth to
mention that only a subset of the rules is considered irrelevant for test code,
the rest is always executed.
