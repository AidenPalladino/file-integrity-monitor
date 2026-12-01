> This project has moved to my [detection-labs](https://github.com/AidenPalladino/detection-labs/tree/main/File-Integrity-Monitor) repo, along with my other detection labs.

# File Integrity Monitor

A Python script that tells you when files in a folder were added, changed, or deleted. It works by saving a SHA-256 hash of every file and comparing against it later.

I built this after reading about how tools like Tripwire and Wazuh catch attackers who edit config files or add user accounts.

## 1. How it works

[`integrity_monitor.py`](integrity_monitor.py) has two options. It only uses Python's built-in `hashlib` and `os`.

- **Option 1** hashes every file in `watched_folder` and saves the results to `baseline.txt`.
- **Option 2** hashes the files again and compares them to the baseline. Anything new, changed, or missing gets reported.

```
python integrity_monitor.py
```

## 2. Save a baseline

I ran option 1 to save the "known good" hashes of the three files in `watched_folder`: `users.txt`, `config.txt`, and `budget.txt`.

![Baseline saved for 3 files](screenshot-baseline.png)

## 3. Simulate an attacker

I made three changes an attacker might make:

- Added a `hacker` account with UID 0 (root) to `users.txt`
- Deleted `budget.txt`
- Created `suspicious_file.txt`

## 4. Check again

All three changes were caught: one modified file, one new file, and one deleted file.

![All three changes detected](screenshot-tampered.png)

The files in this repo are left in this "after" state, so running option 2 right away shows the same three changes.

## Limitations

- It only checks when you run it. It doesn't watch the folder continuously.
- It says a file changed but not what changed inside it.
- `baseline.txt` sits right next to the files it protects, so an attacker could just edit it. Real tools keep the baseline somewhere else.
- It doesn't look inside subfolders.
