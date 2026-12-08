# Lab 2 — Linux Navigation and File Management: individual report

- Student name/ID: THON LEANGHOR / e20230197
- Ubuntu username: gic-thon-leanghor
- My values (`oslab values lab2`): file1 = `audit notes.txt`, file2 = `payroll may.txt`, owner = `Audit`, reader = `Marketing`, third = `HR`
- Files: `evidence/paths.txt`, `evidence/tree.txt`, `evidence/checkpoint.txt` (+ `evidence/plus.txt`, `evidence/challenge.txt`)
- Result: `oslab check lab2` → `milestones: 5/5`

## What I Did

| Step | My command | Current folder when I ran it |
|---|---|---|
| Move the first file (relative destination) | `mv -- "$file1" ../reports/` | `~/oslab-work/lab2/incoming` |
| Move the second file (absolute paths) | `mv -- "$OSLAB_WORKSPACE/lab2/incoming/$file2" "$OSLAB_WORKSPACE/lab2/reports/"` | `~/oslab-work/lab2` |
| Read the report from my reader department (relative path) | `cat "../$owner/$file1"` | `~/oslab-work/lab2/TechCorp/Marketing` |
| The path error I made on purpose, and its message | `cat "reports/$file1"` → `cat: 'reports/audit notes.txt': No such file or directory` | `~/oslab-work/lab2/TechCorp/Marketing` |
| The relative path that fixed it | `cat "../../reports/$file1"` → `amount,152` | `~/oslab-work/lab2/TechCorp/Marketing` |

## Explanation

A relative path always starts from the current folder (`pwd`), not from the lab folder or my home.
So `reports/audit notes.txt` is a correct file name, but from `TechCorp/Marketing` the shell looks for
`TechCorp/Marketing/reports/...`, which does not exist, and `cat` says "No such file or directory".
I had to go up two levels with `../..` to reach the lab folder first. `mv` moves the one file:
after `mv`, `audit notes.txt` was no longer in `incoming/`, only in `reports/`. `cp` makes a second file:
after `cp`, `audit notes.txt` was in both `reports/` and `TechCorp/Audit/`, and the original stayed.

## What My Tests Do Not Prove

`ls` and `find` only show that a file with the right name is in the right place; `cmp` printing nothing
proves the bytes are identical at that moment. Neither proves the original report itself was correct,
or that nobody changes the files later.

## Plus / Challenge

- Plus: from `mess/c`, `mv -- "../a/b/lost file.txt" ./found.txt` (one command, no `cd`).
  From `mess/a/b`, `cp -- ../../c/found.txt "../../../TechCorp/$third/"` — I needed **3** `..`.
- Challenge: `cp -- reports/*.txt "TechCorp/$third/"`. With quotes, `"reports/*.txt"` is not expanded,
  so `cp` looks for a file literally named `*.txt` and fails. `reports/.hidden.txt` is not copied,
  because `*` does not match names that start with a dot.

## AI Note (optional)

An AI tool suggested `cat "../../reports/$file1"` as the fix from `TechCorp/Marketing`.
I tested it by running it from that folder: it printed `amount,152`, and `oslab check lab2` passed milestone 5.
