# Random Hex Generator (100 Million Bytes)

This Python script generates a very large secure random hexadecimal string using Python's built-in `secrets` module.

## Usage

Run the script:

```bash
python random_hex.py

By default, the script is set to:

import secrets
bruh = secrets.token_hex(100000000)
print(bruh)
```
This generates a string of 200 million characters (~200 MB).
⚠️ Printing directly in the terminal will almost certainly freeze or crash your system.

Save to File (Recommended)

Instead of printing to the console, save the output into a file:

import secrets

with open("output.txt", "w") as f:
    f.write(secrets.token_hex(100000000))

This will create a file output.txt with random hex data (~200 MB).

Important Notes

Do not commit or upload the generated output file to GitHub (limit is 100 MB per file).

Always use a .gitignore file to exclude large outputs:


output.txt
*.log
*.tmp

⚠️ Warning: Generating such a huge string requires a lot of memory and disk space. Use smaller values (e.g., 1000000) for safer testing (~2 MB).
