# My Experience Developing Unit Tests for finance.py

## 📝 Introduction

This document recounts my process of developing a complete unit test suite for the `finance.py` module, achieving 100% coverage. This work was completed as part of the testing activity for the AI with GitHub Copilot course.

## 🎯 Task Objective

Develop a complete unit testing system for a financial functions module, with the following requirements:
- Create at least 15 test cases
- Achieve a minimum coverage of 95%
- Cover normal and edge cases
- Document the process and learnings

## 📋 Table of Contents

1. [Project Context](#project-context)
2. [Initial Setup](#initial-setup)
3. [Code Analysis](#code-analysis)
4. [Test Development](#test-development)
5. [Challenges Encountered](#challenges-encountered)
6. [Final Results](#final-results)
7. [Learnings](#learnings)
8. [Useful Commands](#useful-commands)

---

## 🏁 Project Context

When I started this task, I had a `finance.py` file with three financial functions:
- `calculate_compound_interest()` - Calculates compound interest
- `calculate_annuity_payment()` - Calculates annuity payments
- `calculate_internal_rate_of_return()` - Calculates IRR using the Newton-Raphson method

My goal was to create an exhaustive test suite that not only covered the lines of code but also validated the correct behavior of these functions in different scenarios.

## ⚙️ Initial Setup

### Work Environment

I started by preparing my development environment on Windows with PowerShell:

**1. Created a Python virtual environment:**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**2. Installed necessary dependencies:**

Created a `requirements.txt` file with:
```
pytest>=6.0
pytest-cov>=2.10
```

And executed:
```powershell
pip install -r requirements.txt
```

**3. Configured VS Code:**
- Installed GitHub Copilot and GitHub Copilot Chat extensions
- Selected Claude Sonnet 4.5 as the AI model
- Configured the Python interpreter to use my virtual environment

### Tools Used

- **Python 3.14.0**: Programming language
- **pytest**: Testing framework
- **pytest-cov**: To measure code coverage
- **GitHub Copilot**: AI assistant with Claude Sonnet 4.5
- **VS Code**: Code editor

---

## 🔍 Code Analysis

Before writing the tests, I analyzed each function in detail to understand what needed to be tested:

### `calculate_compound_interest(principal, rate, periods)`

**Formula:** `principal * (1 + rate) ** periods`

**Cases to consider:**
- ✅ Normal positive values
- ✅ Principal = 0
- ✅ Rate = 0  
- ✅ Periods = 0
- ✅ Negative values
- ✅ Very large values
- ✅ Decimal values

### `calculate_annuity_payment(principal, rate, periods)`

**Formula:** `principal * (rate * (1 + rate) ** periods) / ((1 + rate) ** periods - 1)`

**Special case:** When `rate = 0`, returns `principal / periods`

**Cases to consider:**
- ✅ Normal values with rate > 0
- ✅ Rate = 0 (special case)
- ✅ Principal = 0
- ✅ Periods = 1
- ✅ Negative values
- ✅ Numerical precision

### `calculate_internal_rate_of_return(cash_flows, iterations=100)`

**Algorithm:** Newton-Raphson method

**Cases to consider:**
- ✅ Typical cash flows
- ✅ Different numbers of iterations
- ✅ Convergence cases
- ✅ All positive/negative flows
- ✅ Division by zero (derivative = 0)
- ✅ Empty lists
- ✅ Single element

---

## 💻 Test Development

### My Strategy

I decided to organize my tests in a structured way, grouping them by function. I used GitHub Copilot to accelerate the process, but always reviewing and validating each generated test.

### Step 1: Base Structure

Created the `test_finance.py` file with the basic structure:

```python
import pytest
import math
from finance import (
    calculate_compound_interest,
    calculate_annuity_payment,
    calculate_internal_rate_of_return
)
```

### Step 2: Tests for calculate_compound_interest

I used GitHub Copilot to generate the first tests. I asked:

> "Generate exhaustive tests for calculate_compound_interest covering normal cases, edge cases, and boundary values"

Copilot generated an excellent base that I refined. I created tests for:

- ✅ Typical values (1000, 0.05, 10)
- ✅ Principal = 0
- ✅ Rate = 0  
- ✅ Periods = 0
- ✅ Negative values
- ✅ Very large values

**Example of a test:**
```python
def test_compound_interest_normal():
    """Test compound interest calculation with normal values"""
    result = calculate_compound_interest(1000, 0.05, 10)
    expected = 1000 * (1.05 ** 10)
    assert math.isclose(result, expected, rel_tol=1e-9)
```

### Step 3: Tests for calculate_annuity_payment

The most interesting case here was the special handling when `rate = 0`. I asked Copilot:

> "Generate tests for calculate_annuity_payment, especially the case when rate=0"

This helped me identify and properly test the conditional logic:

```python
def test_annuity_payment_zero_rate():
    """Test when the rate is zero (special case in the code)"""
    result = calculate_annuity_payment(1200, 0, 12)
    assert result == 100.0  # 1200 / 12
```

### Step 4: Tests for calculate_internal_rate_of_return

This was the most complex function. I used several prompts with Copilot:

> "Generate tests for the IRR function, including convergence cases, division by zero, and real cash flows"

I created tests for:
- ✅ Typical investment flows
- ✅ Different numbers of iterations
- ✅ Cases where derivative = 0
- ✅ All positive/negative flows
- ✅ Empty lists and single element

**Important test - Division by zero:**
```python
def test_irr_derivative_zero():
    """Test when derivative is zero to avoid division by zero"""
    # Flows designed so derivative is close to zero
    cash_flows = [100, 100, 100]
    result = calculate_internal_rate_of_return(cash_flows, iterations=1)
    assert result == 0.1  # Returns the initial guess
```

### Step 5: Ran the Tests

I ran for the first time:

```powershell
pytest test_finance.py -v
```

**Initial result:** ✅ 70 tests passed

### Step 6: Measured Coverage

```powershell
pytest test_finance.py --cov=finance --cov-report=term-missing
```

**Initial result:**
```
Name        Stmts   Miss  Cover   Missing
-----------------------------------------
finance.py     15      0   100%
-----------------------------------------
```

I achieved 100% coverage on the first try! This was due to:
1. Careful code analysis before writing tests
2. Strategic use of GitHub Copilot
3. Specific tests for each code branch

---

## 🚧 Challenges Encountered

### Challenge 1: Numerical Precision in Financial Calculations

**Problem:** Floating-point calculations don't always give exact results.

**Solution:** I used `math.isclose()` and `pytest.approx()` for comparisons:

```python
assert math.isclose(result, expected, rel_tol=1e-9)
# Or alternatively:
assert result == pytest.approx(expected, rel=1e-9)
```

### Challenge 2: Understanding the Newton-Raphson Algorithm for IRR

**Problem:** I didn't fully understand how the iterative method worked.

**Solution:** 
1. Asked Copilot to explain the algorithm
2. Researched real IRR calculation cases
3. Created tests with known values to validate
4. Used the prompt: "Explain step by step how the Newton-Raphson method works in this function"

### Challenge 3: Covering the Division by Zero Branch

**Problem:** The IRR function has an `if derivative == 0` that was difficult to trigger.

**Solution:** I experimented with different cash flows until I found one that produced a derivative close to zero:

```python
cash_flows = [100, 100, 100]  # All equal
result = calculate_internal_rate_of_return(cash_flows, iterations=1)
```

### Challenge 4: Test Organization

**Problem:** Initially I had disorganized tests.

**Solution:** I grouped them logically:
- Tests for each function together
- Normal case tests first
- Edge case tests after
- Descriptive comments in each test

---

## 📊 Final Results

### Metrics Achieved

| Metric | Result | Goal |
|---------|-----------|----------|
| **Total Tests** | 70 | ≥ 15 ✅ |
| **Tests Passed** | 70/70 | 100% ✅ |
| **Statement Coverage** | 100% | ≥ 95% ✅ |
| **Branch Coverage** | 100% | - ✅ |
| **Function Coverage** | 100% | - ✅ |

### Test Distribution by Function

- **calculate_compound_interest:** 17 tests
  - Normal cases: 5
  - Parametrized tests: 5
  - Edge cases: 7
  
- **calculate_annuity_payment:** 17 tests
  - Normal cases: 6
  - Parametrized tests: 5
  - Special case (rate=0): 1
  - Edge cases: 5

- **calculate_internal_rate_of_return:** 16 tests
  - Typical cases: 3
  - Convergence cases: 4
  - Edge cases: 9

- **Validation and Advanced Edge Case Tests:** 20 tests
  - Type validation: 7
  - Numerical precision: 3
  - Mathematical edge cases: 4
  - Integration scenarios: 2
  - Branch coverage: 4

### Verification Commands

```powershell
# Run all tests
pytest test_finance.py -v

# View coverage in terminal
pytest test_finance.py --cov=finance --cov-report=term-missing

# Generate HTML report
pytest test_finance.py --cov=finance --cov-report=html

# Verify minimum threshold
pytest test_finance.py --cov=finance --cov-fail-under=95
```

### Coverage Report

```
---------- coverage: platform win32, python 3.14.0 -----------
Name        Stmts   Miss  Cover   Missing
-----------------------------------------
finance.py     15      0   100%
-----------------------------------------
TOTAL          15      0   100%
```

---

## 🎓 Learnings

### Technical

1. **Exhaustive Testing:** I learned that testing the "happy path" alone is not enough. Edge cases are where real bugs occur.

2. **Coverage vs Quality:** Achieving 100% coverage doesn't mean the code is perfect, but it's a good indicator that it was thoroughly tested.

3. **Numerical Precision:** Financial calculations require special attention to floating-point precision.

4. **Advanced Pytest:** I discovered useful features like:
   - `pytest.approx()` for numerical comparisons
   - `@pytest.mark.parametrize` for parametrized tests
   - Fixtures for setup/teardown
   - Coverage reports

### Using GitHub Copilot

1. **Copilot as Accelerator:** It doesn't replace critical thinking, but it greatly accelerates writing repetitive code.

2. **Effective Prompts:** Being specific in prompts generates better results. Compare:
   - ❌ "make tests"
   - ✅ "Generate exhaustive tests for calculate_compound_interest covering normal cases, zero values, negative values, and very large values"

3. **Critical Review:** I always reviewed the generated code. In some cases I adjusted:
   - Incorrect expected values
   - Unclear comments
   - Poorly descriptive test names

4. **Iteration:** I used Copilot in cycles:
   - Generate → Review → Adjust → Execute → Repeat

### Development Process

1. **Analysis First:** Investing time in understanding the code before writing tests saves time later.

2. **Incremental Tests:** Writing and running tests continuously (not waiting until the end) allows detecting problems early.

3. **Documentation:** Well-commented tests serve as documentation of expected behavior.

4. **Objective Metrics:** Coverage gives objective visibility of progress.

---

## 🛠️ Useful Commands

### Basic Testing

```powershell
# Run all tests
pytest

# Verbose mode (see each test)
pytest -v

# Run a specific file
pytest test_finance.py

# Run a specific test
pytest test_finance.py::test_compound_interest_normal

# Stop on first failure
pytest -x

# Show prints
pytest -s
```

### Coverage

```powershell
# Basic coverage
pytest --cov=finance

# Coverage with missing lines
pytest --cov=finance --cov-report=term-missing

# HTML coverage (visual report)
pytest --cov=finance --cov-report=html
start htmlcov/index.html

# Verify minimum threshold
pytest --cov=finance --cov-fail-under=95
```

### Combined Commands

```powershell
# My favorite command for development
pytest -v --cov=finance --cov-report=term-missing --cov-report=html

# For CI/CD
pytest --cov=finance --cov-report=xml --cov-fail-under=95
```

---

## 📁 Project Files

```
finance_tir/
├── finance.py              # Module with financial functions
├── test_finance.py         # Test suite (70 tests)
├── requirements.txt        # Project dependencies
├── README.md              # This document (Spanish)
├── README_EN.md           # This document (English)
├── run_tests.ps1          # Script to run tests on Windows
└── htmlcov/               # Coverage reports in HTML
    └── index.html         # Main report view
```

---

## 🎯 Final Reflection

This task taught me that testing is not just writing code that verifies other code. It's a process of:

1. **Deeply understanding** what the code does
2. **Anticipating** what can go wrong
3. **Documenting** expected behavior
4. **Validating** that the implementation meets specifications

GitHub Copilot was an invaluable tool that allowed me to:
- Accelerate writing repetitive tests
- Discover edge cases I hadn't considered
- Learn pytest best practices
- Keep focus on business logic

### Success Metrics

✅ **70 tests created** (goal: ≥15)  
✅ **100% coverage** (goal: ≥95%)  
✅ **All tests pass**  
✅ **Well-documented code**  
✅ **Process documented in README**

### Next Steps

To further improve this project, I could:
- [ ] Add integration tests
- [ ] Implement performance tests
- [ ] Configure CI/CD with GitHub Actions
- [ ] Add regression tests
- [ ] Document real use cases

---

## 👥 Team

**Lead Developer:** Gerardo Luis Kilmurray  
**Technical Mentor:** SoyHenry Staff  
**Program:** AI with GitHub Copilot

---

**Last update:** November 22, 2025  

---

## 🙏 Acknowledgments

- To **SoyHenry** for the excellent educational program
- To **GitHub Copilot** (Claude Sonnet 4.5) for being an exceptional assistant
- To the **pytest** community for creating such powerful tools

---

**Thank you for reading my experience! I hope this document serves as a guide for your own testing projects.**

---

*This README was written from my personal perspective as a developer who successfully completed the task of creating a test suite with 100% coverage for finance.py*
