# Tests

Install the test tools and run the test suite:

```powershell
venv\Scripts\python.exe -m pip install -r requirements-test.txt
venv\Scripts\python.exe -m pytest -v
```

To write Allure result files as well:

```powershell
venv\Scripts\python.exe -m pytest -v --alluredir=allure-results --clean-alluredir
```

If the Allure command-line tool is installed, generate and view the report:

```powershell
.\scripts\allure.ps1 generate allure-results -Clean -Output allure-report
.\scripts\allure.ps1 open allure-report
```
