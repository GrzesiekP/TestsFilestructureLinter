# Test Filestructure Linter CLI

A command-line interface for analyzing and fixing test file structure in .NET solutions.

## Installation

Requires Node.js 22.13.0 or later.

```bash
npm i test-filestructure-linter-cli
```

## Usage

```bash
test-filestructure-linter -s <src-root> -t <test-root> [options]
```

## Options

```
Required:
  -s, --src-root <path>           Source files root directory
  -t, --test-root <path>          Test files root directory

Validation:
  -n, --name                      Enable filename validation
  -d, --dir                       Enable directory structure validation
  -m, --missing                   Enable validation of missing test files

Fix modes:
  -a, --all                       Fix all directory structure issues
  -f, --fix <path>               Fix a specific test file
  -i, --interactive              Interactive mode - select files to fix

Filtering:
  --ignore-directories <list>     Comma-separated list of directories to ignore
  --ignore-files <list>           Comma-separated list of files to ignore

Output:
  -o, --output [path]            Output JSON report to file
                                 If path is omitted, defaults to:
                                 test-filestructure-linter-results/result-<datetime>.json

Other options:
  -e, --ext <ext>                File extension to analyze (default: ".cs")
  --test-suffix <suffix>          Test file suffix (default: "Tests")
  --test-project-suffix <suffix>  Test project suffix (default: ".Tests")
  -h, --help                     Display help
  -V, --version                  Display version
```

## Examples

```bash
# Basic analysis (no validations enabled)
test-filestructure-linter -s ./src -t ./tests

# Enable specific validations
test-filestructure-linter -s ./src -t ./tests -d
test-filestructure-linter -s ./src -t ./tests -n
test-filestructure-linter -s ./src -t ./tests -m

# Enable all validations
test-filestructure-linter -s ./src -t ./tests -d -n -m

# Fix all directory structure issues
test-filestructure-linter -s ./src -t ./tests -d -a

# Fix specific file
test-filestructure-linter -s ./src -t ./tests -d -f ./tests/Wrong/Path/MyTests.cs

# Interactive mode
test-filestructure-linter -s ./src -t ./tests -d -i

# Custom file extension and suffixes
test-filestructure-linter -s ./src -t ./tests -e .vb --test-suffix Spec --test-project-suffix .Specs

# Ignore specific directories and files
test-filestructure-linter -s ./src -t ./tests -d --ignore-directories bin,obj,IntegrationTests --ignore-files AssemblyInfo.cs,Startup.cs

# Using relative or absolute paths
test-filestructure-linter -s ../../MyProject/src -t ../../MyProject/tests
test-filestructure-linter -s C:/Projects/MyApp/src -t C:/Projects/MyApp/tests

# Output JSON report to default location
test-filestructure-linter -s ./src -t ./tests -d -o

# Output JSON report to custom location
test-filestructure-linter -s ./src -t ./tests -d -o ./reports/my-report.json
```

## Validation Types

### File Name Validation
When enabled with `-n` or `--name`, checks if:
- Test files end with the configured suffix (default: "Tests.cs")
- File names match their contained test class names

### Directory Structure Validation
When enabled with `-d` or `--dir`, verifies that:
- Test files are in directories matching their source file structure
- Example: If source is at `src/Project/Feature/Class.cs`, test should be at `tests/Project.Tests/Feature/ClassTests.cs`

### Missing Test Validation
When enabled with `-m` or `--missing`, checks for:
- Source files that don't have corresponding test files

## Fix Modes

### Fix All
```bash
-a, --all
```
- Automatically moves all test files to their correct locations
- Creates necessary directories if they don't exist

### Fix Specific File
```bash
-f, --fix <path>
```
- Moves a single test file to its correct location
- Validates if the file can be fixed before attempting
- Reports error if fix is not possible

### Interactive Mode
```bash
-i, --interactive
```
- Displays a list of fixable files with:
  - 📄 Source file paths
  - 🧪 Current test file paths
  - ✨ Expected test file paths
- Allows selecting multiple files using checkboxes
- Shows fix operation results

## JSON Output Report

The tool can generate a detailed JSON report of the analysis results using the `-o` or `--output` option.

### Usage

```bash
# Generate report with default path
test-filestructure-linter -s ./src -t ./tests -d -o

# Generate report with custom path
test-filestructure-linter -s ./src -t ./tests -d -o ./my-reports/analysis.json
```

### Default Output Path

When `-o` is used without specifying a path, the report is saved to:
```
test-filestructure-linter-results/result-<datetime>.json
```

The `<datetime>` format is: `YYYYMMDD-HHMMSS` (e.g., `20231107-143025`)

### Report Format

The JSON report contains:
- Summary statistics (total files analyzed, files with errors, etc.)
- Detailed error information for each test file
- Expected vs. actual file paths
- Severity levels for each issue

## Filtering Options

### Ignore Directories
```bash
--ignore-directories <directories>
```
- Comma-separated list of directory names to exclude from analysis
- Directories at any level with these names will be skipped
- Useful for excluding build outputs, integration test projects, etc.
- Example: `--ignore-directories bin,obj,IntegrationTests`

### Ignore Files
```bash
--ignore-files <files>
```
- Comma-separated list of file names to exclude from analysis
- Files with these names will be skipped regardless of location
- Useful for excluding generated files, specific test cases, etc.
- Example: `--ignore-files AssemblyInfo.cs,GlobalSetup.cs`

## Notes
- Source and test root paths are required
- All validations are opt-in and must be explicitly enabled
- Fix operations require directory structure validation to be enabled
- The tool will create necessary directories when fixing file locations
- Works with both relative and absolute paths
- Supports Windows and Unix-style paths 

## Publishing

The npm publish workflow uses trusted publishing. In the npm settings for
`test-filestructure-linter-cli`, configure a GitHub Actions trusted publisher
with owner `GrzesiekP`, repository `TestsFilestructureLinter`, and workflow
filename `npm-publish.yml` (without an environment). Publishing runs only on
`master`. A successful publish requires this npm-side configuration.
