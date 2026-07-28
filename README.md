
# QA Authentication Module - Selenium + Pytest

This project is a complete QA Automation assignment for testing a User Authentication module with Registration, Login, and Dashboard access.  
Built using **Selenium WebDriver + Pytest + Page Object Model**.

## 📌 Project Objective
To design and automate test cases for user authentication covering:
- Functional Testing
- Boundary Value Analysis 
- Data-Driven Testing with CSV
- JWT Authentication flow
- Negative and Edge case validation

## 🛠 Tech Stack & Tools
- **Language**: Python 3.12.10
- **Automation**: Selenium WebDriver 4.25.0
- **Framework**: Pytest 9.1.1
- **Design Pattern**: Page Object Model (POM)
- **Reporting**: pytest-html, pytest-csv
- **Driver Manager**: webdriver-manager

## 📂 Project Structure
Ananya_QAAuthAssignment/
├── Automation/
│   ├── pages/              # POM classes
│   ├── tests/              # Test scripts
│   ├── utils/              # Config + Data Reader
│   └── screenshots/        # Failure screenshots
├── Evidence/               # TestData.csv + Execution Screenshots
├── ManualTestCases.md      # 26 Manual test cases
├── BoundaryCases.md        # BVA test cases
├── AutomationPlan.md       # Strategy + Scope
├── Assumptions.md          # Project assumptions
├── TestData.csv            # 10 data-driven test sets
└── requirements.txt        # Dependencies

## ✅ Test Coverage
### 1. Registration
- Valid registration
- Duplicate email check - case insensitive
- Invalid email format
- Weak password validation
- Name boundary: 4, 5, 24, 25 chars
- Password boundary: 11, 12 chars
- Unicode + Trimming validation

### 2. Login
- Valid login with JWT token
- Invalid credentials
- Token expiry handling

### 3. Dashboard
- Access with valid JWT
- Redirect to login when no token

### 4. Non-Functional
- Rate limiting: 10 attempts allowed, 11th = 429

## 🚀 How to Run
1.  **Clone repo**
    ```bash
    git clone <your-repo-link>
    cd Ananya_QAAuthAssignment
2.  *Install dependencies*
    pip install -r requirements.txt
3.  *Run all tests*
    pytest Automation/tests -v --html=report.html
4.  *Run with CSV data*
    python -m pytest Automation/tests/test_registration.py -v
## 📊 Test Data
All test data is maintained in `Evidence/TestData.csv` and loaded using `pytest.mark.parametrize`.  
10 scenarios: Valid, Duplicate, Invalid, Boundary, Unicode, Edge cases.

## 📸 Evidence
Screenshots of test execution are stored in `Evidence/TestExecution.png`

## 📝 Assumptions
- App runs locally at `http://localhost:3000`
- Backend uses Spring Boot + JWT
- Token stored in localStorage
- Database is reset before test runs



Just replace `<your-repo-link>` with your github link.

Want me to also give you a 1-line description for the GitHub repo?
