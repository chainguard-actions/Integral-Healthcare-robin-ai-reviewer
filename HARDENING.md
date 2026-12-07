<!-- markdownlint-disable -->

# Hardening Report: Integral-Healthcare--robin-ai-reviewer/v.2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Integral-Healthcare--robin-ai-reviewer/v.2.0.0** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

src/main.sh: removed the `eval "$(docpars ...)"` argument parsing and replaced it with a plain while/case loop. It accepts both --opt=value and --opt value forms plus -h/--help, and assigns each value directly to its local variable, so input text is never evaluated as shell code. All option locals start out empty, as docpars left them. Unknown options and stray positional arguments stop the script with an error, like docpars did. I also added an integer check on max_diff_bytes and chunk_threshold_bytes, because bash evaluates expressions inside (( )), so a value like a[$(cmd)] there could run code. action.yml runs.args are unchanged: Docker args are passed as an argv array without a shell. The Dockerfile still installs docpars, which is now unused but harmless.

