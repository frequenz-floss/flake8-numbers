# Flake Numbers Plugin Release Notes

## Summary

<!-- Here goes a general summary of what this release is about -->

## Upgrading

<!-- Here goes notes on how to upgrade from previous versions, including deprecations and what they should be replaced with -->

## New Features

<!-- Here goes the main new features and examples or instructions on how to use them -->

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
