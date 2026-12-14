# Gemara Friction Log

## Environment

- OS: Windows 11 Pro, version 10.0.26200 (build 26200), x64
- Shell: Windows PowerShell and CMD, depending on the step
- Git version: 2.56.1.windows.2
- Docker version: 29.10.1, build c48360f
- Python version: 3.14.0
- CUE version: v0.15.4 (installed with `go install cuelang.org/go/cmd/cue@v0.15.4`)
- Go version: go1.27.5, windows/amd64

## Entries

| # | Date | Page or step | What I tried | What I expected | What happened | Category | Severity (week 3) | Status |
|---|------|--------------|--------------|-----------------|---------------|----------|-------------------|--------|
| 1 | 2026-12-13 | Step 1: Write the catalog, "Create a file called my-catalog.yaml" | Created the file in File Explorer, opened it in VS Code, pasted the example, and saved it as instructed | A clear instruction for where to create the file and which app to use | The tutorial doesn't say which app to use for creating the file, so I created it in File Explorer with the .yaml extension, then opened it in VS Code | Documentation | | Open |
| 2 | 2026-12-13 | Step 2: Validate it, command in cmd | Ran the tutorial's command in cmd with single quotes around `#ControlCatalog`, as written | The command validates the catalog, as the tutorial describes | Failed with "conflicting values '#ControlCatalog' and {...}". cmd passed the apostrophes as part of the value | Documentation | | Open: suggest double quotes for cmd |
| 3 | 2026-12-13 | Step 2: Validate it, command in PowerShell | Ran the tutorial's command with single quotes in VS Code's PowerShell terminal | No output and exit code 0 | Passed with no output. `echo "exit code: $LASTEXITCODE"` printed 0 | Documentation | | Shell-dependent: works in PowerShell, fails in cmd |
| 4 | 2026-12-13 | Step 2: Validate it, command in cmd | Re-ran with double quotes around `#ControlCatalog`, then checked the exit code | Same validation result, with a readable exit code | Passed. `echo exit code: %errorlevel%` printed 0 | Documentation | | Confirmed fix |
| 5 | 2026-12-13 | Step 3: Break it and read the error | Changed the group ID in the `groups:` section to `EXAMPLE.WEB.ACESS` instead of the first control's `group:` line, then ran the command | One error, for control 0, as the step describes | Two errors, for control 0 and control 1 (lines 27 and 36), because the typo was in the group declaration. The step says to change "the first control" but doesn't show that `group:` and `groups:` are different lines | Unclear wording | | Open |
| 6 | 2026-12-13 | Step 3: Break it and read the error | Changed only the first control's `group:` line to `EXAMPLE.WEB.ACESS` and restored the `groups:` declaration | One error, for control 0, at `my-catalog.yaml:27:12` | Matched the tutorial's expected output | | | Fixed |
| 7 | 2026-12-13 | Step 4: Fix it | Changed the group in the first control back to `EXAMPLE.WEB.ACCESS` and ran the command in VS Code's PowerShell terminal | No output, meaning the catalog is valid | No output, matching the tutorial. The single-quoted command still fails in cmd, as in row 2, and step 4 gives no shell guidance | Documentation | | Open: same cmd quoting issue as step 2 |
