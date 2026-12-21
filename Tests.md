[← Wiki home](Home)

# Tests

## Install test tools and run pytest

Install the test tools and run the test suite:

```powershell
venv\Scripts\python.exe -m pip install -r requirements-test.txt
venv\Scripts\python.exe -m pytest -v
```

## Write Allure results

```powershell
venv\Scripts\python.exe -m pytest -v --alluredir=allure-results --clean-alluredir
```

## Generate and view the report

If the Allure command-line tool is installed:

```powershell
.\scripts\allure.ps1 generate allure-results -Clean -Output allure-report
.\scripts\allure.ps1 open allure-report
```
