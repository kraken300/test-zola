+++
title = "Introduction to Linux"
[extra]
display_published = true
toc = true
+++

Linux[^1] is a free and open-source operating system kernel that powers everything from smartphones to the world's fastest supercomputers. Originally created by Linus Torvalds in 1991, it serves as the foundation for hundreds of distributions tailored to different needs. Understanding its core structure gives you complete control over your computing environment.

# Understanding the Architecture
## The Kernel
### Hardware Management
#### Memory Allocation
##### Process Scheduling
###### Device Drivers

At the heart of every Linux system sits the kernel. It acts as a bridge between your physical hardware and the software applications you run. Without the kernel, programs would have no way to access the CPU, memory, or storage drives.

## Core Concepts

Popular Linux distributions:

- Ubuntu offers a beginner-friendly desktop experience and strong community support[^2].
- Fedora provides cutting-edge open-source software and developer tools.
- Arch Linux lets advanced users build a minimal system from the ground up.

Steps to get started with the terminal:

1. Open your terminal emulator using the application menu or keyboard shortcut.
2. Check your current working directory to see where you are in the filesystem.
3. List the files and folders inside your current location.
4. Navigate between directories using relative or absolute paths.

## Philosophy

The Unix philosophy[^3] shapes how Linux tools are designed and combined:

> Write programs that do one thing and do it well. Write programs to work together. Write programs to handle text streams, because that is a universal interface.

## Command Line Examples

Now some shell commands:

```bash
#!/bin/bash
SYSTEM_INFO=$(uname -srm)
echo "Running on: $SYSTEM_INFO"
```

```python
import os

print("Current user:", os.getenv("USER"))
```

And here is some `sudo apt update` inline code!

## Common Commands

Now a table:

| Command       | Purpose       | Example |
| ------------- |:-------------:| -------:|
| `ls`          | list files    | `ls -la` |
| `cd`          | change folder | `cd /etc` |
| `grep`        | search text   | `grep -i` |

## Images

{{<img id="https://wikimedia.org" alt="Tux the Linux mascot" />}}

Tux the Linux penguin mascot[^4]

## Multilanguage support
- 🐧 [This guide in French (translated version)](/fr/linux-intro)

## Webrings
  - 💻 {{<webring prev="#" webring="#" webringName="Open Source Webring" next="#" lang={lang} />}}

---

[^1]: Technically, Linux refers only to the kernel, while the full operating system is often called GNU/Linux.

[^2]: Ubuntu is based on Debian and uses the APT package manager.

[^3]: This quote is attributed to Doug McIlroy, the inventor of Unix pipes.

[^4]: Tux was created by Larry Ewing in 1996 after Linus Torvalds mentioned he was fond of penguins and wanted a friendly, relaxed mascot rather than an aggressive logo.
