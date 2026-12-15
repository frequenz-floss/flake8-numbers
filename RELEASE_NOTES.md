# Flake Numbers Plugin Release Notes

## Summary

This is a bug fix release. It fixes several crashes, like the ones on numbers with an uppercase exponent marker (`1E10`), on code read from standard input, and on files with a non-UTF-8 source encoding. It also fixes numbers being misread after non-ASCII characters on the same line, so some code may now get `NUM01` warnings that were missed before.

## Enhancements

- Improved the docstring documentation of the project.

## Bug Fixes

- Fixed numbers after non-ASCII characters on the same line being misread, which could cause missed warnings or crashes. Such numbers may now get new `NUM01` warnings.
- Fixed numbers on the first line of a file that starts with a UTF-8 BOM being misread.
- Fixed typos and a broken admonition in docstrings.
- Fixed a crash on numbers in scientific notation with an uppercase `E`, like `1E10`.
- Fixed a wrong `NUM01` warning on numbers with a signed exponent of 3 digits, like `1e-100`, where the sign was counted as a digit.
- Fixed a crash when checking code from standard input (`flake8 -`).
- Fixed a crash on files with non-ASCII characters that declare a source encoding other than UTF-8, like `# -*- coding: latin-1 -*-`.
