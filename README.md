# Nonogram Solver

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-7C3AED)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](main.ts)

A fast, deterministic solver for Nonogram puzzles using line-solve + probing + backtracking.

## Build Info

- **Entry:** nonogram-solver-01-run-20261202
- **Date:** 2026-12-02
- **Score:** 600,000/1,000,000 — 6/10 practice instances solved (grade-local, verified), 35.4 s of the 60 s budget, deterministic; v1
- **Make.fun:** $150 bounty, closes 2026-12-04 19:00 WIB

## How to Run Locally

```bash
# Practice set
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts

# Full grade
node cli/makefun.mjs grade-local --kit . --bot . --driver docker
```

## Implementation Details

- **Algorithm:** Line-solve → fixed points → probing → backtracking
- **Memory:** stdlib-only, no external deps
- **Deterministic:** Same input always produces same output
