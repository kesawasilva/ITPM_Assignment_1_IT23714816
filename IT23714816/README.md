**Assignment:** IT3040 – ITPM, Year 3, Semester 1, Assignment 1

**Student ID:** IT23714816

# Singlish to Sinhala Test Automation Project

This project automates the testing of the Pixels Suite Chat Translator using Playwright and Python.

## Test Coverage
- **50 Negative Functional Test Cases**

## Prerequisites
* Python 3.11 or higher installed on Windows.
* The Excel file `Assignment 1 - Test cases.xlsx` must be in the project root directory.

## Installation
1. Install the required Python libraries:
   ```bash
   py -m pip install playwright openpyxl
2.Install the Playwright browser binaries:

Bash
py -m playwright install

##How to Run

Run the following command in your terminal to start the automation:

Bash
py test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "[https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)" --wait-ms 5000 --save-every 1 --keep-open

##Project Structure

test_automation.py: The main Python script containing the automation logic.

Assignment 1 - Test cases.xlsx: The input file containing Singlish test cases and the final output report.