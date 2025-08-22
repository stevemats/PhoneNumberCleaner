# Phone Number Cleaner

A lightweight PowerShell script to clean and format phone numbers from CSV or TXT files into a consistent US-style format:

```scss
(XXX) XXX-XXXX
```

![number format](https://assets.formsmarts.com/img/format-phone-number-online-form.jpg)

where (xxx) is the area code.

This is especially useful for cleaning messy exports from CRMs, spreadsheets, or text logs before importing them into standardized systems.

## Features

- Accepts CSV or TXT input.
- Cleans and formats phone numbers into (XXX) XXX-XXXX
- Handles extra characters, spaces, and symbols
- Works with both:
  - CSVs with a Phone column
  - TXT files (one number per line)
- Flexible output:
  - Provide a file path → saves to that file
  - Provide a folder path → script generates cleaned\_<inputname>.<ext>

## Installation

Clone or download this repository:

```ps1
git clone https://github.com/stevemats/PhoneNumberCleaner.git
```

```ps1
cd PhoneNumberCleaner
```

---

---

## ⚡ Usage

Run the script in PowerShell:

```ps1
./Clean-PhoneNumbers.ps1 -InputFile <path-to-input> -OutputFile <path-to-output>
```

### Examples

1. Clean a CSV with explicit output

```ps1
./Clean-PhoneNumbers.ps1 -InputFile "contacts.csv" -OutputFile "cleaned_contacts.csv"
```

2. Clean a TXT file into a folder (auto-named output)

```ps1
./Clean-PhoneNumbers.ps1 -InputFile "numbers.txt" -OutputFile "C:\OutputFolder\"
```

=> Output will be saved as:

```makefile
C:\OutputFolder\cleaned_numbers.txt
```

3. Clean a TXT file into the same folder

```ps1
./Clean-PhoneNumbers.ps1 -InputFile ".\numbers.txt" -OutputFile ".\"
```

=> Output will be:

```
.\cleaned_numbers.txt
```

---

## 📖 Help

The script includes built-in help. To view:

```ps1
Get-Help ./Clean-PhoneNumbers.ps1 -Detailed
```

## 📝 Input Format

CSV Example (contacts.csv)

```csv
Name,Phone,Email
Alice,(123)456-7890,alice@email.com
Bob,123.456.7890,bob@email.com
Charlie,1234567890,charlie@email.com
```

TXT Example (numbers.txt)

```scss
123-456-7890
(123) 456.7890
1234567890
```

✅ Output Format

All cleaned numbers will follow:

```scss
(123) 456-7890
```

Example (Cleaned TXT)

```scss
(123) 456-7890
(123) 456-7890
(123) 456-7890
```

Example (Cleaned CSV)

```csv
"Name","Phone","Email"
"Alice","(123) 456-7890","alice@email.com"
"Bob","(123) 456-7890","bob@email.com"
"Charlie","(123) 456-7890","charlie@email.com"
```

---

---

## ⚠️ Notes

- Only 10-digit numbers are reformatted (create an issue for an improvement)
- Invalid or non-10-digit numbers are left as-is
- Script requires PowerShell 5.1+

## 🤝 Contributing

- Pull requests are welcome!
- If you have ideas on how to improve the script, or pick up a to do from the list provided at [TODO.md](TODO.md), feel free to open an issue of it.
