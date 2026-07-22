# Automated G-code Optimizer for CNC Cycle Time Reduction

Built during Automation Internship at KVTS Automotive Private Limited (June–July 2026)

## Overview
An automated tool that analyzes CNC G-code programs and restructures/optimizes toolpaths to reduce machining cycle time, with measurable results applied to live production operations.

## Problem
Manually written G-code often contains redundant rapid moves, non-optimal tool paths, and inefficient sequencing — all of which add up to wasted cycle time at scale on a production floor.

## How It Works
- Parses existing G-code line by line, identifying move types (rapid, linear, arc), redundant repositioning, and idle time
- Applies optimization rules (path re-sequencing, redundant move elimination, feed/rapid consolidation)
- Outputs an optimized G-code file preserving the original machining intent
- Benchmarked against original programs to quantify cycle time reduction

## Tech Stack
- **Language:** Python
- **Domain knowledge:** CNC machining, G-code standards, AutoCAD-based part drawings

## Repo Structure (suggested)
```
/optimizer        - core parsing + optimization scripts
/samples          - sample input/output G-code (anonymized)
/benchmarks       - before/after cycle time comparison
README.md
```

## Impact
Delivered measurable cycle time reduction, independently developed and applied within the Design & Development team's production workflow.

## Author
A Anush Kumar — B.Tech Mechatronics & Automation, VIT Chennai
