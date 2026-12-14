# Gemara Friction Log

## Environment

- OS: Windows 11 Pro, version 10.0.26200 (build 26200), x64
- Shell: Windows PowerShell, run as Administrator
- Git version: 2.56.1.windows.2
- Docker version: 29.10.1, build c48360f
- Python version: 3.14.0

## Entries

| # | Date | Page or step | What I tried | What I expected | What happened | Category | Severity (week 3) | Status |
|---|------|--------------|--------------|-----------------|---------------|----------|-------------------|--------|
| 1 | 2026-12-13 | Step 1: Write the catalog, "Create a file called my-catalog.yaml" | Created the file in File Explorer, opened it in VS Code, pasted the example, and saved it as instructed | A clear instruction for where to create the file and which app to use | The tutorial doesn't say which app to use for creating the file, so I created it in File Explorer with the .yaml extension, then opened it in VS Code | Documentation | | Open |
| 2 | 2026-12-13 | Step 2: Validate it, command in cmd | Ran the tutorial's command in cmd with single quotes around `#ControlCatalog`, as written | The command validates the catalog, as the tutorial describes | Failed with "conflicting values '#ControlCatalog' and {...}". cmd passed the apostrophes as part of the value | Documentation | | Open: suggest double quotes for cmd |
| 3 | 2026-12-13 | Step 2: Validate it, command in PowerShell | Ran the tutorial's command with single quotes in VS Code's PowerShell terminal | No output and exit code 0 | Passed with no output. `echo "exit code: $LASTEXITCODE"` printed 0 | Documentation | | Shell-dependent: works in PowerShell, fails in cmd |
| 4 | 2026-12-13 | Step 2: Validate it, command in cmd | Re-ran with double quotes around `#ControlCatalog`, then checked the exit code | Same validation result, with a readable exit code | Passed. `echo exit code: %errorlevel%` printed 0 | Documentation | | Confirmed fix |
