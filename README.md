# OTA Examples - API and Test Automation Examples

A collection of API testing and test automation examples demonstrating various frameworks, design patterns, and best practices across multiple programming languages. All API examples use the public [Zippopotamus API](http://api.zippopotam.us/) for consistent comparison across different technologies.

## 📚 Table of Contents

- [Overview](#overview)
- [Examples Included](#examples-included)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Example Details](#example-details)
- [About the Test API](#about-the-test-api)
- [Contributing](#contributing)

## 🎯 Overview

This repository serves as a comprehensive reference for:
- **API Testing**: Examples demonstrating API testing with various HTTP client libraries
- **Test Automation**: Web UI automation using Selenium
- **Design Patterns**: Implementation of software design patterns (Singleton pattern)
- **Testing Approaches**: Unit testing, data-driven testing, BDD-style testing
- **Multi-language Comparison**: Same testing scenarios implemented across different programming languages

## 📂 Examples Included

| Directory | Language | Framework | Description |
|-----------|----------|-----------|-------------|
| [RestSharpDataDriven](#restsharp-c) | C# | RestSharp + NUnit | Data-driven API testing with attributes and test case sources |
| [golang-resty](#golang-resty) | Go | resty + testify | HTTP client testing with Go's testing framework |
| [python-requests](#python-requests) | Python | requests + pytest | Comprehensive API testing examples including mocking |
| [python-introduction-to-tavern](#python-tavern-bdd) | Python | Tavern | BDD-style API testing using YAML test definitions |
| [python-tdd-singleton](#python-tdd-singleton) | Python | pytest | TDD approach to implementing the Singleton design pattern |
| [readable-selenium](#readable-selenium) | Java | Selenium + Maven | Web UI automation with readable test code |

## 🛠 Technologies Used

### Languages
- **C#** (.NET Framework)
- **Go** (Golang)
- **Python** 3.x
- **Java** 8+

### Testing Frameworks
- **NUnit** (C#)
- **Go testing** + testify
- **pytest** (Python)
- **JUnit** (Java)

### HTTP/API Libraries
- **RestSharp** (C#)
- **resty** (Go)
- **requests** (Python)
- **REST Assured** (Java)

### Other Tools
- **Tavern** - YAML-based BDD testing for APIs
- **Selenium WebDriver** - Browser automation
- **responses** - Python library for mocking HTTP responses
- **Maven** - Java build tool

## 🚀 Getting Started

### Prerequisites

Depending on which example you want to run, you'll need:

- **.NET Framework** (for C# examples)
- **Go 1.13+** (for Go examples)
- **Python 3.6+** (for Python examples)
- **Java 8+** and **Maven** (for Java examples)

### Quick Start

Clone the repository:

```bash
git clone https://github.com/gsantosh-clgx/ota-examples.git
cd ota-examples
```

Then navigate to any example directory and follow the setup instructions below.

## 📖 Example Details

### RestSharp (C#)

**Location:** `RestSharpDataDriven/`

**What it demonstrates:**
- API testing using RestSharp library
- Data-driven testing with NUnit attributes
- Data-driven testing with TestCaseSource
- Verifying status codes, headers, and response bodies

**Setup & Run:**
```bash
cd RestSharpDataDriven
# Open RestSharpDataDriven.sln in Visual Studio
# Restore NuGet packages
# Build and run tests using Test Explorer
```

**Key Files:**
- `NonDataDrivenTests.cs` - Basic API test examples
- `DataDrivenUsingAttributesTests.cs` - Data-driven tests using attributes
- `DataDrivenUsingTestCaseSourceTests.cs` - Data-driven tests using test case sources

---

### Golang Resty

**Location:** `golang-resty/`

**What it demonstrates:**
- HTTP client testing using Go's resty library
- Using testify for assertions
- Testing with and without assertion libraries
- JSON response parsing and validation

**Setup & Run:**
```bash
cd golang-resty
go mod init golang-resty-examples  # if go.mod doesn't exist
go get github.com/go-resty/resty
go get github.com/stretchr/testify/assert
go test -v
```

**Key Files:**
- `zippopotamus_api_test.go` - API test examples
- `locationresponse.go` - Response model structure
- `zippopotamus_api_suite_test.go` - Test suite setup

---

### Python Requests

**Location:** `python-requests/`

**What it demonstrates:**
- API testing using the requests library
- Basic HTTP request testing
- Data-driven testing with pytest parametrize
- Working with XML responses
- Mocking HTTP responses using the responses library

**Setup & Run:**
```bash
cd python-requests
pip install -r requirements.txt
pytest -v
```

**Key Files:**
- `tests/01_basic_tests.py` - Basic API testing examples
- `tests/02_data_driven_tests.py` - Parameterized test examples
- `tests/03_working_with_xml.py` - XML response handling
- `tests/04_mocking_responses.py` - HTTP mocking examples

**Dependencies:**
- pytest==5.4.2
- requests==2.23.0
- responses==0.10.14

> **Note:** These versions are specified in the repository's requirements.txt. Consider updating to newer versions as needed for your environment.

---

### Python Tavern (BDD)

**Location:** `python-introduction-to-tavern/`

**What it demonstrates:**
- BDD-style API testing using YAML
- Declarative test definitions
- Parameterized tests in YAML
- Testing REST APIs without writing Python code

**Setup & Run:**
```bash
cd python-introduction-to-tavern
pip install tavern
pytest -v
```

**Key Files:**
- `zippopotamus_api_tests/test_examples.tavern.yaml` - YAML-based test definitions

**Example Test:**
```yaml
test_name: Get location for US zip code 90210 and check response status code
stages:
  - name: Check that HTTP status code equals 200
    request:
      url: http://api.zippopotam.us/us/90210
      method: GET
    response:
      status_code: 200
```

---

### Python TDD Singleton

**Location:** `python-tdd-singleton/`

**What it demonstrates:**
- Test-Driven Development (TDD) approach
- Implementation of the Singleton design pattern
- Unit testing design patterns
- Ensuring single instance creation

**Setup & Run:**
```bash
cd python-tdd-singleton
pip install -r requirements.txt
pytest -v
```

**Key Files:**
- `singleton/` - Singleton pattern implementation
- `tests/` - Unit tests for singleton pattern

**Dependencies:**
- pytest==5.4.2

> **Note:** This version is specified in the repository's requirements.txt. Consider updating to newer versions as needed for your environment.

---

### Readable Selenium

**Location:** `readable-selenium/`

**What it demonstrates:**
- Web UI automation using Selenium WebDriver
- Writing readable and maintainable Selenium tests
- Java-based browser automation
- Maven project structure

**Setup & Run:**
```bash
cd readable-selenium
mvn clean test
```

**Dependencies (from pom.xml):**
- JUnit 4.13.1
- Selenium 3.141.59
- REST Assured 4.2.0
- Lombok 1.18.12
- AssertJ 3.15.0
- JavaFaker 1.0.2

> **Note:** These versions are specified in the repository's pom.xml. Consider updating to newer versions as needed for your environment.

**Prerequisites:**
- Java 8+
- Maven
- Chrome/Firefox browser (for Selenium tests)

---

## 🌐 About the Test API

Most examples in this repository use the **Zippopotamus API** - a free public API for postal and zip code data.

**Base URL:** `http://api.zippopotam.us/`

**Example endpoint:** `http://api.zippopotam.us/us/90210`

**Sample Response:**
```json
{
  "post code": "90210",
  "country": "United States",
  "country abbreviation": "US",
  "places": [
    {
      "place name": "Beverly Hills",
      "longitude": "-118.4065",
      "state": "California",
      "state abbreviation": "CA",
      "latitude": "34.0901"
    }
  ]
}
```

**API Format:** `http://api.zippopotam.us/{country-code}/{postal-code}`

**Supported Country Codes:** us, ca, nl, de, and many more

## 🤝 Contributing

Contributions are welcome! If you'd like to add more examples or improve existing ones:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-example`)
3. Commit your changes (`git commit -am 'Add new example'`)
4. Push to the branch (`git push origin feature/new-example`)
5. Open a Pull Request

## 📝 License

This repository is intended for educational purposes and demonstration of testing techniques.

## 📧 Contact

For questions or suggestions, please open an issue in this repository.

---

**Happy Testing! 🚀**
