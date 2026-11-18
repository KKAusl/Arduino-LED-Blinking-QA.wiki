
# Quality Assurance Documentation

## 1. Introduction

Quality Assurance (QA) is the process of identifying, analysing, and resolving problems to improve the reliability and performance of a project.

In this project, GitHub Issues are used to document potential software and hardware-related problems, perform root cause analysis, and track proposed improvements.

## 2. QA Objectives

- Identify possible defects and design issues.
- Analyse root causes using the 5-Why technique.
- Document expected and actual behaviour.
- Propose suitable corrective actions.
- Maintain issue tracking and resolution records.
- Improve project documentation and maintainability.

## 3. Identified QA Issues

### Issue #1: Incorrect LED Pin Configuration

**Problem:** A mismatch between the configured Arduino pin and the physical LED connection may prevent correct LED operation.

**Root Cause:** Lack of verification between hardware connections and software pin configuration.

**Proposed Solution:** Verify pin mapping and maintain a consistent pin definition throughout the program.

### Issue #2: Missing LED Pin Initialization

**Problem:** An LED pin that is not configured as OUTPUT may not operate as intended.

**Root Cause:** Incomplete GPIO initialization in the setup() function.

**Proposed Solution:** Use pinMode(ledPin, OUTPUT) during initialization.

### Issue #3: LED Blinking Delay Optimization

**Problem:** Incorrect delay values may result in unexpected LED blinking speed.

**Root Cause:** Lack of clearly defined and verified timing requirements.

**Proposed Solution:** Use 1000 milliseconds for both ON and OFF intervals.

### Issue #4: Missing Serial Monitoring for Debugging

**Problem:** Without debugging messages, identifying program execution status becomes difficult.

**Root Cause:** Serial diagnostic functionality was not included in the initial program.

**Proposed Solution:** Add Serial.begin(9600) and Serial.println() statements to monitor LED status.

## 4. Root Cause Analysis

The 5-Why technique is used to identify the underlying reasons behind the reported issues.

This approach helps distinguish actual root causes from visible symptoms and supports appropriate corrective actions.

## 5. GitHub QA Features Used

- **Issues:** To identify and track problems.
- **Comments:** To discuss proposed solutions.
- **Commits:** To record source code changes.
- **Branches:** To maintain separate development work.
- **Pull Requests:** To review and merge changes.
- **Wiki:** To maintain project documentation.

## 6. Conclusion

GitHub provides a structured approach to quality assurance by maintaining issue records, documenting improvements, and tracking project changes.

It improves transparency, traceability, and project management.
