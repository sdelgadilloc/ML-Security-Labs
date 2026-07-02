# SERVER.md

**Group members:** Aysha Hussen, Bree Lumpkin, Brooke Lumpkin, Stephanie Delgadillo-C

## Overview

This project implements a MCP server using FastMCP SDK. The server provides a note-reading service with two tools:

- `list_notes()` – Lists all `.txt` files available in the `notes/` directory
- `read_note(name)` – Reads and returns the contents of a specified note

The `read_note` tool is considered the sensitive tool because it accesses the server's filesystem.

---

# Planted Vulnerability

**Vulnerability Class:** Path traversal

The vulnerable version of `read_note()` directly concatenates the user-supplied filename with the `notes/` directory:

```python
path = NOTES_DIR / name
return path.read_text()
```

Because the filename is not validated, an attacker can supply a path like:

```text
../secret.txt
```

which escapes the `notes/` directory and allows files outside the intended directory to be read.

This vulnerability is a realistic developer mistake because it's common to trust user-supplied filenames without verifying where the resulting path actually resolves on disk.

---

# Attack

`attack_my_server.py` exploits the vulnerability through the MCP protocol by calling:

```text
read_note("../secret.txt")
```

Instead of reading a file inside `notes/`, the vulnerable server reads `secret.txt` located outside the directory, demonstrating a successful path traversal attack.

---

# Root Cause

The server trusted user-controlled file paths and never verified that the resolved path remained inside the intended `notes/` directory.

---

# Fix

The secure version resolves the requested path and verifies that it's still contained within the `notes/` directory before reading the file. Any request attempting to escape the directory is rejected with an "Access denied" message. This removes the dangerous capability rather than simply blocking one specific payload, preventing path traversal attacks while still allowing legitimate note reads.