
# Week 3 – Password Cracking Project
## Cybersecurity & Ethical Hacking | NetworkWalks

This repository documents the Week 3 project: recovering the password of the course-provided protected PDF file `My Locked PDF1.pdf` using two methods.

## Project Modules

| Module | Tool(s) | Folder |
|---|---|---|
| Project Module 1 | John the Ripper (JTR) and Johnny GUI | `module1-jtr/` |
| Project Module 2 | NetworkWalks Hash Calculator and Password Cracker | `module2-networkwalks-tools/` |

Both modules are essential Week 3 project tasks.

## Background

Password-cracking tools can be used by security professionals to assess password strength and demonstrate the risks of weak or predictable passwords.

A password-protected PDF uses encryption and password-verification data. A tool such as `pdf2john` can extract a cracking representation of that data. The extracted value commonly begins with `$pdf$` and can be supplied to compatible password-cracking tools.

The general workflow used in this project was:

1. Extract the PDF's cracking data.
2. Provide the extracted data to a password-cracking tool.
3. Run a dictionary attack using candidate passwords from a wordlist.
4. Use the recovered password to open the protected PDF and verify the result.

## Result

Both modules recovered the same password for the lab-provided file:

**Recovered password:** `password1`

The password successfully opened `My Locked PDF1.pdf`.

## Ethics and Scope

This exercise was performed for learning purposes against a file provided for the course lab. Password-cracking techniques must only be used on files, systems, or accounts that you own or have explicit authorization to test.

## Repository Structure

```text
Week3_networkwalks/
│
├── README.md
│
├── module1-jtr/
│   └── README.md
│
├── module2-networkwalks-tools/
│   └── README.md
│
└── sample-files/
    └── hash1.txt.example
```

---

# Project Module 1 – Password Cracking with John the Ripper

## Objective

Recover the password of `My Locked PDF1.pdf` using John the Ripper (JTR) and the Johnny graphical interface on Windows.

## Tools Used

- **John the Ripper (JTR):** A password-auditing tool that supports multiple password and file formats.
- **Johnny GUI:** A graphical front end for John the Ripper.
- **PDF hash extraction tool:** Used to extract PDF password-verification data in a format suitable for cracking. This step is conceptually equivalent to using `pdf2john` locally.

On Kali Linux, John the Ripper may already be installed. Verify its availability before installing or configuring it.

## Procedure

### 1. Install and Configure the Tools

- Download a suitable John the Ripper build. The Jumbo build is commonly used because it supports additional formats.
- Install or configure Johnny.
- In Johnny, open **Settings → Browse** and select `john.exe` from the JTR `run` directory.

### 2. Extract the PDF Cracking Data

- Use the lab's PDF hash-extraction method or a compatible `pdf2john` tool.
- Extract the cracking data from `My Locked PDF1.pdf`.
- Confirm that the output begins with `$pdf$`.
- If the copied output contains wrapper characters such as a leading `b'`, remove those characters only when they are not part of the actual hash representation.
- Save the complete extracted value in `hash1.txt`.

Keep the entire extracted string intact. Missing or altered characters can prevent the cracking tool from parsing it.

### 3. Load the Data into Johnny

- Open the password file in Johnny.
- Select `hash1.txt`.
- Confirm that Johnny recognizes the entry and identifies the PDF format.

### 4. Run the Attack

- Select **Start new attack**.
- Run the available cracking mode against the extracted PDF data.
- The result and runtime depend on the attack mode, candidate list, password complexity, and available hardware.

### 5. Retrieve and Verify the Result

- Read the recovered password from Johnny's result display.
- The recovered password was `password1`.
- Open `My Locked PDF1.pdf` in a PDF reader and enter the recovered password to verify that the file opens.

## Module 1 Notes

- `john.exe` is located in the JTR installation's `run` directory.
- Johnny must be configured with the correct path to the John executable.
- The extracted `$pdf$...` representation can also be used with compatible tools, including hashcat and the NetworkWalks password-cracking workflow.

---

# Project Module 2 – Password Cracking with NetworkWalks Tools

## Objective

Recover the password of `My Locked PDF1.pdf` using the NetworkWalks Hash Calculator and Password Cracker browser tools.

## Tools Used

- **NetworkWalks Hash Calculator:**  
  https://networkwalks.com/hash-calculator/

- **NetworkWalks Password Cracker:**  
  https://networkwalks.com/password-cracker/

The project workflow used the Hash Calculator's PDF functionality to extract PDF cracking data and the Password Cracker to test candidate passwords against that data.

## Procedure

### 1. Obtain the Lab File

Download `My Locked PDF1.pdf` from the course lab.

### 2. Extract the PDF Cracking Data

- Open the NetworkWalks Hash Calculator.
- Select its PDF functionality.
- Choose `My Locked PDF1.pdf`.
- Copy the complete extracted cracking data, which should begin with `$pdf$`.

The project documentation describes the tools as processing the file locally in the browser. Confirm the tool's current privacy and processing information before submitting any file, especially if it is not a course-provided lab file.

### 3. Run the Dictionary Attack

- Open the NetworkWalks Password Cracker.
- Paste the complete `$pdf$...` value into the input field.
- Select the built-in wordlist or provide an authorized custom wordlist.
- Start the cracking process.
- Review the reported result.

### 4. Verify the Result

The tool reported that the password was successfully cracked:

`password1`

Open `My Locked PDF1.pdf` and enter the recovered password to confirm that the file unlocks.

## Module 2 Notes

- The cracking process depends on the candidate passwords available in the selected wordlist.
- A small wordlist may quickly find a common password but is unlikely to contain a long, random password.
- The extracted PDF cracking representation is compatible with tools that support the relevant PDF format.

---

## Key Takeaway

The password `password1` is weak because it uses a common word followed by a predictable digit. Both the JTR/Johnny workflow and the NetworkWalks tools recovered it during this lab.

The exercise demonstrates that short, predictable passwords provide poor protection against dictionary attacks. Strong passwords should be long, unique, and difficult to guess.

## Week 3 Completion

- [x] Project Module 1 – Password Cracking with JTR
- [x] Project Module 2 – Password Cracking with NetworkWalks Tools

Both essential Week 3 modules were completed.
