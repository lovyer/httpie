# HTTPie Development Guide for AI Assistants

This document provides a comprehensive guide for AI assistants (like Claude) working on the HTTPie codebase. It explains the project structure, development workflows, and conventions to follow.

## Project Overview

**HTTPie** is a modern, user-friendly command-line HTTP client for the API era. It's written in Python and designed to make CLI interaction with web services as human-friendly as possible.

- **Version**: 3.1.1.dev0
- **Language**: Python 3
- **Main Purpose**: Command-line HTTP client with simple, intuitive syntax
- **License**: BSD
- **Repository**: https://github.com/httpie/httpie

## Repository Structure

```
httpie/
├── httpie/                 # Main package directory
│   ├── cli/                # Command-line interface handling
│   │   ├── definition.py   # CLI argument definitions and parser specs
│   │   ├── argparser.py    # Argument parsing logic
│   │   ├── argtypes.py     # Custom argument type validators
│   │   ├── constants.py    # CLI constants (output options, separators, etc.)
│   │   ├── options.py      # Parser options specification
│   │   ├── requestitems.py # Request item parsing (headers, data, files)
│   │   ├── nested_json.py  # JSON parsing utilities
│   │   ├── utils.py        # CLI utility functions
│   │   ├── dicts.py        # Dictionary utilities
│   │   └── exceptions.py   # CLI exceptions
│   ├── output/             # Output formatting and rendering
│   │   ├── formatters/     # Output formatters (JSON, HTML, XML, etc.)
│   │   ├── lexers/         # Syntax highlighters (Pygments-based)
│   │   ├── ui/             # Terminal UI components
│   │   ├── streams.py      # Output streaming
│   │   ├── writer.py       # Output writing logic
│   │   ├── models.py       # Output models
│   │   ├── processing.py   # Output processing
│   │   └── utils.py        # Output utilities
│   ├── manager/            # HTTPie manager functionality
│   ├── plugins/            # Plugin system
│   ├── legacy/             # Legacy code/compatibility layer
│   ├── core.py             # Core application logic and entry point
│   ├── client.py           # HTTP client wrapper and message collection
│   ├── context.py          # Execution context and environment
│   ├── config.py           # Configuration management
│   ├── sessions.py         # Session management
│   ├── downloads.py        # Download functionality
│   ├── uploads.py          # File upload handling
│   ├── models.py           # Data models
│   ├── ssl_.py             # SSL/TLS configuration
│   ├── compat.py           # Compatibility utilities
│   ├── cookies.py          # Cookie handling
│   ├── encoding.py         # Encoding utilities
│   ├── adapters.py         # HTTP adapters
│   ├── utils.py            # General utilities
│   └── __init__.py         # Package initialization (version info)
├── tests/                  # Test suite
│   ├── conftest.py         # Pytest configuration and fixtures
│   ├── fixtures/           # Test fixtures and data
│   ├── client_certs/       # SSL certificates for testing
│   ├── utils/              # Test utilities
│   └── test_*.py           # Test modules (40+ test files)
├── docs/                   # Documentation
│   ├── installation/       # Installation guides
│   ├── contributors/       # Contributor documentation
│   └── packaging/          # Packaging documentation
├── extras/                 # Extra resources
│   ├── scripts/            # Build and utility scripts
│   ├── profiling/          # Performance profiling utilities
│   └── man/                # Man page files
├── Makefile                # Development tasks and automation
├── setup.py                # Package setup configuration
├── CONTRIBUTING.md         # Contribution guidelines
├── CHANGELOG.md            # Version history
└── README.md               # Project readme

```

## Key Modules Explained

### CLI Module (`httpie/cli/`)
Handles command-line argument parsing and validation. This is where all CLI options are defined using `ParserSpec` objects.

- **definition.py**: Main file with all CLI arguments organized by groups (positional, HTTP method, output options, authentication, etc.)
- **argparser.py**: Builds the actual argparse parser from ParserSpec definitions
- **argtypes.py**: Custom validators for arguments (e.g., KeyValueArgType for header:value syntax)
- **requestitems.py**: Parses request items like headers, query params, JSON data, files

### Output Module (`httpie/output/`)
Handles formatting and displaying response data.

- **formatters/**: Separate formatters for different content types (JSON, XML, HTML, etc.)
- **lexers/**: Syntax highlighting using Pygments
- **writer.py**: Main output writing logic (handles piping, streaming, etc.)
- **streams.py**: Stream-based output handling

### Core Request Handling
- **core.py**: Main application flow and entry point
- **client.py**: Wraps requests library, collects request/response messages
- **context.py**: Environment and execution context
- **sessions.py**: Persistent session support
- **downloads.py**: File download handling
- **uploads.py**: Multipart form data and file uploads

## Development Setup

### Initial Setup
```bash
# Clone and enter the repository
git clone git@github.com:httpie/httpie.git
cd httpie

# Run the complete setup (creates venv, installs deps, runs tests)
make

# Or manually:
make install  # Creates venv and installs dependencies
make test     # Run the test suite
```

### Virtual Environment
```bash
# Activate the virtual environment
source venv/bin/activate

# The `http` command will point to your working copy
which http  # Should show: /path/to/httpie/venv/bin/http

# Or run directly without activation:
./venv/bin/http --version
```

### Common Development Commands
```bash
make test              # Run tests with coverage
make test-cover        # Run tests and generate coverage report
make codestyle         # Check PEP8 compliance (flake8)
make test-all          # Run comprehensive tests (code + docs + packaging)
make clean             # Clean up build artifacts and venv
make docs              # Build documentation (if available)
```

## Testing

### Test Framework
HTTPie uses **pytest** for testing. Tests are located in the `tests/` directory.

### Test Structure
- One test file per feature/module (e.g., `test_uploads.py`, `test_json.py`)
- Tests use pytest fixtures defined in `conftest.py`
- Integration with `pytest-httpbin` for mock HTTP server
- Tests use `pytest-lazy-fixture` for parametrized fixtures

### Running Tests
```bash
# Run all tests with coverage
make test

# Run specific test file
python -m pytest tests/test_uploads.py

# Run specific test class/function
python -m pytest tests/test_uploads.py::TestMultipartFormDataFileUpload
python -m pytest tests/test_uploads.py::TestMultipartFormDataFileUpload::test_upload_ok

# Run with verbose output
python -m pytest tests/ -v

# Run with keyword filtering
python -m pytest tests/ -k "json"
```

### Important Testing Conventions
1. **Always add tests for new features** - PRs without tests are generally not merged
2. **Add tests for bug fixes** - Helps prevent regressions
3. **Use descriptive test names** - Should clearly indicate what's being tested
4. **Tests must pass before PR merge** - GitHub Actions runs tests automatically

## Code Style and Standards

### Python Version
- Target: Python 3.7+
- Follow PEP 8 style guide
- Use type hints where appropriate

### Code Quality Tools
```bash
# Check PEP8 compliance (uses flake8)
make codestyle

# Tools configured in setup.py:
# - flake8 (style checker)
# - flake8-comprehensions
# - flake8-deprecated
# - flake8-mutable
# - flake8-tuple
```

### Naming Conventions
- **Classes**: PascalCase (e.g., `HTTPieArgumentParser`)
- **Functions/methods**: snake_case (e.g., `collect_messages()`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `DEFAULT_STYLE`)
- **Private**: prefix with underscore (e.g., `_internal_method`)

### Import Organization
1. Standard library imports
2. Third-party imports (requests, click, rich, etc.)
3. Local imports (from . or from httpie)

### Documentation
- Module docstrings for all modules
- Function docstrings for public functions
- Class docstrings explaining purpose and usage
- Inline comments for complex logic
- Type hints recommended for public APIs

## Key Architectural Patterns

### 1. ParserSpec System
The CLI uses a custom `ParserSpec` system (in `cli/options.py`) instead of raw argparse:
- Allows declarative definition of arguments
- Supports organizing arguments into groups
- Enables advanced features like option negation (--option and --no-option)

### 2. Environment Context
The `Environment` class (in `context.py`) encapsulates:
- Standard input/output/error streams
- Configuration directory and files
- Environment variables
- Color and formatting preferences

**Usage**: Always pass `Environment` through the call chain rather than using globals

### 3. Message-Based Architecture
HTTP interactions are represented as "messages":
- `RequestsMessage` - HTTP request
- `RequestsResponse` - HTTP response
- Both inherit from `RequestsMessageKind`

**Pattern**: The client collects these messages and the output writer processes them

### 4. Plugin System
HTTPie is highly extensible:
- Plugins in `httpie/plugins/`
- Plugin manager handles loading and registration
- Built-in auth plugins (Basic, Digest, Bearer)
- Custom transport, auth, and formatter plugins supported

### 5. Output Processing Pipeline
```
Raw Response → Streams (chunking) → Processing (filtering, sorting) → Formatters (syntax highlighting) → Writer (output)
```

## Common Development Workflows

### Adding a New CLI Option
1. Edit `httpie/cli/definition.py` - Add to appropriate ParserSpec group
2. Define any custom argument types in `httpie/cli/argtypes.py` if needed
3. Handle the argument in relevant module (e.g., `client.py`, `downloads.py`)
4. Add tests in `tests/test_cli.py` or a specific test file
5. Update documentation if user-facing

### Fixing a Bug
1. Create a test case that reproduces the issue first
2. Run the test to confirm it fails
3. Fix the issue in the appropriate module
4. Run tests to ensure they pass and no regressions
5. Consider adding to `CHANGELOG.md`

### Adding Output Formatting Support
1. Create formatter in `httpie/output/formatters/` (e.g., `json_formatter.py`)
2. Register formatter in `httpie/output/formatters/__init__.py`
3. Add corresponding lexer in `httpie/output/lexers/` for syntax highlighting
4. Add tests in `tests/test_output.py`

### Testing with Live HTTP
```bash
# Use the offline mode to test without sending requests
http --offline httpie.io/hello

# Run against the included test server
# Tests use pytest-httpbin which provides: http://httpbin.org/ mock

# Debug mode shows detailed information
http --debug example.com
```

## Important Files and Their Purposes

| File | Purpose |
|------|---------|
| `httpie/__init__.py` | Version and metadata |
| `httpie/core.py` | Main entry point and application flow |
| `httpie/cli/definition.py` | All CLI argument definitions |
| `httpie/cli/argparser.py` | Builds argparse parser from definitions |
| `httpie/client.py` | HTTP client logic, request/response handling |
| `httpie/context.py` | Environment and execution context |
| `httpie/output/writer.py` | Main output writing and formatting |
| `httpie/sessions.py` | Session persistence and management |
| `tests/conftest.py` | Pytest configuration and shared fixtures |
| `Makefile` | Development tasks automation |
| `setup.py` | Package dependencies and configuration |
| `CONTRIBUTING.md` | User-facing contribution guidelines |

## Common Pitfalls and Best Practices

### DO:
✅ Run tests before committing (`make test`)
✅ Check code style (`make codestyle`)
✅ Add tests for new features and bug fixes
✅ Use type hints in public APIs
✅ Pass `Environment` through call chains
✅ Use ParserSpec for CLI arguments
✅ Handle both piped and TTY output
✅ Consider backward compatibility

### DON'T:
❌ Commit code that breaks existing tests
❌ Use global variables instead of Environment
❌ Add raw argparse code (use ParserSpec)
❌ Assume colored output in all contexts
❌ Forget to handle binary data correctly
❌ Add features without tests or documentation

## Debugging and Logging

### Debug Mode
```bash
# Show detailed debug information
http --debug example.com/endpoint

# Includes:
# - Full request/response headers
# - Raw request/response bodies
# - HTTP version and status
# - Plugin information
# - Timing information
```

### Common Debug Techniques
1. Use `--print=HhBb` to see request and response details
2. Use `--offline` to test request building without sending
3. Check `ExitStatus` codes in `httpie/status.py`
4. Use environment variable `HTTPIE_CONFIG_DIR` to isolate config

## Release Process Notes

- Versions are defined in `httpie/__init__.py` (`__version__`)
- CHANGELOG.md should be updated for user-visible changes
- Tests must pass before release
- GitHub Actions validates builds automatically

## External Dependencies

### Key Dependencies
- **requests**: HTTP library
- **Pygments**: Syntax highlighting
- **rich**: Terminal formatting
- **click** (legacy): CLI framework (being phased out in favor of ParserSpec)
- **requests-toolbelt**: Advanced requests features
- **multidict**: Dictionary with multiple values per key

### For Development
- **pytest**: Testing framework
- **pytest-httpbin**: Mock HTTP server
- **responses**: HTTP mocking
- **flake8**: Style checking
- **coverage**: Code coverage

## Quick Reference: Working with HTTPie Code

### Running Tests
```bash
make test                          # Run all tests
pytest tests/test_uploads.py -v   # Run specific test file
pytest tests/ -k "upload" -v      # Run tests matching pattern
```

### Code Quality
```bash
make codestyle    # Check PEP8
make clean        # Clean build artifacts
```

### Development
```bash
source venv/bin/activate          # Activate venv
./venv/bin/http --version         # Test installation
python -m httpie --version        # Alternative
```

### Adding Features
1. Write test first (TDD recommended)
2. Implement feature in appropriate module
3. Run `make test` to verify
4. Run `make codestyle` to check style
5. Update CHANGELOG.md if user-visible
6. Commit with clear message

## Contact and Resources

- **Documentation**: https://httpie.io/docs
- **GitHub Issues**: https://github.com/httpie/httpie/issues
- **Discord**: https://httpie.io/discord
- **Contributing Guide**: See CONTRIBUTING.md in repository

---

**Last Updated**: March 2026
**For HTTPie Version**: 3.1.1.dev0
