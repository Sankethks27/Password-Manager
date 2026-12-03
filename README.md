# 🔐 Password Manager

A lightweight **command-line password manager built with Python**. Save website passwords locally, look them up when needed, and copy retrieved passwords to your clipboard.

> [!WARNING]
> **Educational project — not suitable for storing real passwords.** Passwords are currently saved as plain text in `passwords.txt`, without encryption or a master password. Use dummy credentials only.

## ✨ Features

- **Save passwords:** Enter a website and password to append a record to a local text file.
- **Retrieve passwords:** Search for a website and copy the first matching password to the clipboard.
- **Simple CLI menu:** Choose to save, retrieve, or exit.
- **Local storage:** No database or online account required.

## 🛠️ Tech Stack

- **Python 3** — application logic and command-line interface
- **[pyperclip](https://pypi.org/project/pyperclip/)** — clipboard integration
- **Text file** — local password storage

## 🚀 Getting Started

### Prerequisites

- Python 3 installed on your computer
- `pip` for installing the required package

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Sankethks27/Password-Manager.git
   ```

2. Navigate to the application directory:

   ```bash
   cd Password-Manager/password-manager
   ```

3. Install the dependency:

   ```bash
   python -m pip install pyperclip
   ```

4. Run the application:

   ```bash
   python main.py
   ```

   On some systems, use `python3` instead of `python`.

> **Note:** Run the script from the `password-manager` directory. The application reads and writes `passwords.txt` relative to the current working directory. Some Linux environments may require an additional clipboard utility for `pyperclip` to work.

## 💻 Usage

When the application starts, it displays:

```text
1. Save Password
2. Get Password
3. Exit
Choose an option:
```

### Save a password

Choose **1** and provide the website and password:

```text
Choose an option: 1
Enter website: example.com
Enter password: example-password
```

The application appends the values to `passwords.txt` in this format:

```text
example.com<||>example-password
```

### Retrieve a password

Choose **2** and enter a website:

```text
Choose an option: 2
Enter website: example.com
Password copied to clipboard!
```

The first matching password is copied to your clipboard. If no record matches, the program prints `Website not found.`

### Exit

Choose **3** to close the program.

## 📁 Project Structure

```text
Password-Manager/
├── README.md
└── password-manager/
    ├── main.py         # Command-line application
    └── passwords.txt   # Plain-text password records (demo data)
```

## ⚙️ How It Works

1. `main()` displays the menu and reads the user's selection.
2. `save_password()` takes a website and password and appends them to `passwords.txt`, separated by `<||>`.
3. `get_password()` reads the file line by line, looks for the supplied website text, and uses `pyperclip.copy()` to copy the first matching password.
4. The menu repeats until the user selects **Exit**.

## 🔒 Current Limitations

- **Passwords are not encrypted** and can be read directly from the text file.
- The website lookup uses **substring matching**, so similar website names may return unintended matches.
- Retrieval uses the **first matching record**, even when duplicates exist.
- The application does not currently provide editing or deletion of saved records.
- If `passwords.txt` is missing, retrieval may raise a `FileNotFoundError`.
- A supported clipboard environment is needed for copying passwords.

## 🧭 Possible Improvements

- Encrypt saved passwords and protect them with a master password.
- Add exact-match lookups, duplicate handling, and update/delete functionality.
- Add password generation and password-strength checks.
- Handle missing files and clipboard errors gracefully.
- Avoid committing user credentials to version control by adding appropriate `.gitignore` rules.
- Add automated tests and dependency documentation.

## 👤 Author

**[Sankethks27](https://github.com/Sankethks27)**

## 📌 Repository

[View the source code on GitHub](https://github.com/Sankethks27/Password-Manager)

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
