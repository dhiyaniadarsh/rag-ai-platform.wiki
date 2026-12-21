![Samarth eGov AI documentation banner](images/wiki-banner.svg)

[← Wiki home](Home)

# Tests

> **Purpose** — Run the automated suite and optionally generate a browsable Allure report.

## Run the test suite

Install the test tools and run the test suite:

```powershell
venv\Scripts\python.exe -m pip install -r requirements-test.txt
venv\Scripts\python.exe -m pytest -v
```

## Generate an Allure report

To write Allure result files as well:

```powershell
venv\Scripts\python.exe -m pytest -v --alluredir=allure-results --clean-alluredir
```

If the Allure command-line tool is installed, generate and view the report:

```powershell
.\scripts\allure.ps1 generate allure-results -Clean -Output allure-report
.\scripts\allure.ps1 open allure-report
```
