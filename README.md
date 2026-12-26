# -board

**Your Lab. Your Files. Your Dashboard.**

## Overview

`-board` (pronounced **“dash-board”**) is an offline-first, self-hosted dashboard for exploring and reading a local filesystem workspace through a clean, navigable interface. It is being designed for people who maintain technical labs, programming projects, research collections, documentation, and structured knowledge environments.

The filesystem remains the source of truth. Instead of moving work into another platform, `-board` provides a read-only window into directories and files that already exist. Users can navigate folders, open supported documents, and review their workspace while all creation, editing, movement, and deletion continue to happen through the operating system and terminal tools.

## Design Principles

- **Local-first:** workspace content stays on the machine; the dashboard is intended to work without cloud services, external APIs, CDNs, or an internet connection once installed.
- **Read-only by design:** the interface is for browsing and inspection, not filesystem administration.
- **Filesystem-native:** existing folders and files remain usable outside the dashboard. No proprietary workspace format is required.
- **Privacy and least privilege:** the local service should expose only an explicitly configured workspace, run with restricted permissions, validate file paths, and avoid executing viewed content.
- **Understandable technology:** the project favours a small, inspectable implementation over unnecessary frameworks and hidden dependencies.

## Planned Capabilities

The initial roadmap includes a directory-tree navigator, an in-browser reader for supported file types, refresh after terminal-side changes, and a local activity history. A service will mediate filesystem access; SQLite is planned for activity metadata, not as a replacement for files.

## First Use Case

The first implementation will use **Kali-Lab**, a structured cybersecurity and systems-learning workspace. It will serve as a practical development environment and reference use case—not as a requirement. The project is intended to support other local workspaces too, including software projects, administration notes, offline documentation, and research archives.

## Project Status

`-board` is at the start of development. Features described as planned are design goals, not claims of completed functionality. Security boundaries, supported file formats, installation, and platform compatibility will be documented and tested as implementation progresses.

**The goal:** make a user's own filesystem easier to explore without making their data dependent on somebody else's service.
