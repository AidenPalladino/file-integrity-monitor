# File Integrity Monitor

A Python script that tells you when files in a folder were added, changed, or deleted. It works by saving a SHA-256 hash of every file and comparing against it later.

I built this after reading about how tools like Tripwire and Wazuh catch attackers who edit config files or add user accounts.

## How it works

- **Option 1** hashes every file in `watched_folder` and saves the results to `baseline.txt`.
- **Option 2** hashes the files again and compares them to the baseline. Anything new, changed, or missing gets reported.

## Running it

```
python integrity_monitor.py
```

Type `1` to save a baseline, change some files in `watched_folder`, then run it again and type `2`. It only uses Python's built-in `hashlib` and `os`.

The files in this repo are left in the "after" state from my test, so running option 2 right away shows the three changes below.

## Test

Baseline with no changes:

![baseline](screenshot-baseline.png)

Then I made three changes an attacker might make: added a `hacker` account with UID 0 to `users.txt`, deleted `budget.txt`, and created `suspicious_file.txt`. All three were caught:

![after tampering](screenshot-tampered.png)

## Limitations

- It only checks when you run it. It doesn't watch the folder continuously.
- It says a file changed but not what changed inside it.
- `baseline.txt` sits right next to the files it protects, so an attacker could just edit it. Real tools keep the baseline somewhere else.
- It doesn't look inside subfolders.
