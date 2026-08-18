# Useful Scripts

A small collection of handy scripts I use on my desktop and in my development workflow.

Most scripts are written in Bash or Python and are designed to automate small, repetitive tasks or provide quick command-line utilities.

## Scripts

| Script | Description | Language |
| --- | --- | --- |
| `code-narrator` | Combines multiple Python files into a single file, separating them by filename. | Python |
| `cpush` | Commits changes with a provided message and pushes to the `main` branch. | Bash |
| `hash` | Hashes a password using SHA-256, SHA-512, or MD5. | Python |
| `make_all_txts_md` | Renames files in the current directory by changing their extensions to `.md`. | Bash |
| `passgen` | Generates a random password containing lowercase, uppercase, digits, and symbols. | Python |
| `shecan` | Configures the system DNS servers to Shecan's DNS addresses. | Bash |
| `whatport` | Quickly shows the default port commonly associated with a service. | Python |

## Installation

Clone the repository:

```bash
git clone https://github.com/mamarezak22/useful-scripts.git
cd useful-scripts
```

Make the scripts executable:

```bash
chmod +x bash-scripts/*
```

You can then run a script directly, for example:

```bash
./bash-scripts/cpush "update README"
./bash-scripts/passgen
./bash-scripts/whatport PostgreSQL
```

Python scripts can also be run directly with Python 3:

```bash
python3 bash-scripts/hash "my-password"
python3 bash-scripts/code-narrator output.py file1.py file2.py
```

## Notes

These scripts are primarily personal utilities, so they may be opinionated or tailored to my own Linux setup. Feel free to modify them for your workflow.

Be careful when using scripts that modify system configuration. In particular, `shecan` changes `/etc/resolv.conf` and requires root privileges.

## License

Use these scripts freely for personal or educational purposes. No specific license has been added yet.
