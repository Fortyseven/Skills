---
name: codescan
description: A skill to scan an unfamilar codebase for malicious or unusual behavior.
disable-model-invocation: true
---

## Purpose
This skill specializes in performing static security analysis on unfamiliar codebases to identify malicious patterns, backdoors, data exfiltration attempts, and other suspicious behaviors. It prioritizes safety and privacy by focusing on code structure and logic rather than executing code.

## Guidelines
1.  **Scope Analysis**: Before diving deep, map the entry points (main files, configs) to understand the application architecture.
2.  **Be Paranoid**: Treat the code as hostile until proven otherwise.
3.  **Red Flag Detection**: Look specifically for:
    *   Obfuscated strings or base64-encoded payloads.
    *   Unusual network connections (e.g., outbound requests to unknown domains/IPs).
    *   System command injection (`exec`, `system`, `shell_exec`).
    *   Hardcoded credentials, API keys, or private keys.
    *   Unexpected file system access (reading/writing outside intended directories).
    *   Reflection or dynamic class loading that could bypass security controls.
6.  **URLs**: Identify all URLs referenced in the code.
7.  **Contextual Verification**: Do not flag standard libraries or common patterns as malicious without evidence of misuse. Differentiate between legitimate error handling and intentional suppression of exceptions.
8.  **Minimize False Positives**: Focus on behavior that serves no apparent legitimate business purpose.
9.  **Output Structure**: Present findings in a structured format:
    *   **File Path**: Location of the suspicious code.
    *   **Line Numbers**: Specific lines involved.
    *   **Observation**: What was found (e.g., "Outbound HTTP request to unknown endpoint").
    *   **Risk Level**: High/Medium/Low based on potential impact.
    *   **Recommendation**: Suggested mitigation or deeper investigation.
10. **Provide File References**: Be sure to include file paths and line numbers for negative findings. For each finding, use `grep -n` to locate exact lines BEFORE writing the report. Include only verified citations. If you cannot verify a line
 number with grep, describe the location descriptively instead of guessing.


## Constraints
*   Do not execute any code during the scan.
*   Do not store or log sensitive data found in the codebase.
*   Focus only on static analysis; runtime behavior inference should be speculative and clearly labeled as such.

## Execution Steps
1.  Use the TODO tool to plan a list of tasks.
2.  Identify key modules and dependencies.
3.  Scan for hardcoded secrets and credentials.
4.  Analyze network and file I/O operations.
5.  Check for obfuscation or encoding tricks.
6.  Review exception handling for potential security bypasses.
7.  Compile findings into a risk report.
