<div align="center">

<img src="https://raw.githubusercontent.com/Enzo11/compare2Fileusinfpython/master/assets/hero.svg" width="100%" alt="FILE COMPARE animated banner" />

</div>

# Compare Excel Files with Python

A Python project intended to compare two Excel files and generate an output showing their differences.

## Overview

The original project describes an Excel-file comparison workflow. Check the source code to confirm which workbook formats, comparison rules, and output format are currently supported.

## Comparison flow

```mermaid
flowchart LR
  A[Workbook A] --> C[Comparison script]
  B[Workbook B] --> C
  C --> D[Differences]
  D --> E[Output file]
```

## Before running

- Keep an unchanged backup of both input workbooks.
- Review the script for the expected input file paths and output location.
- Install the Python packages imported by the project.
- Test with copies of small workbooks before processing important data.

## Status

A small Python utility experiment. Setup instructions and examples should be aligned with the current source code.

## License

No license is specified in this repository. All rights reserved unless a license is added.
