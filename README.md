# Path

The companion P6 never had.

Path is Kritical's desktop app for Primavera P6 schedules. Pick a folder of XER files, and Path lines up the baseline and every update in data-date order, draws the Gantt, compares any two updates, flags what's worth a look in each file, and answers questions about the project in Ask.

This repo holds Path's installers.

## Download

Get Path from **[kritical.com/path](https://kritical.com/path)**. Each installer is about 1.7 GB, because Ask's model comes built in.

## What you need

- **Windows:** Windows 10 or 11 (64-bit), an Intel Core i5 11th gen or AMD Ryzen 5 5000 or newer, and 16 GB of memory.
- **Mac:** macOS 13 or later on Apple silicon (M1 or later), and 8 GB of memory.
- **Disk:** 2 GB for Path, and 2 GB free besides.

The memory is for Ask's own model. Path works with less, and Settings, under This computer, shows how yours measures up. With less, your own AI key is a good choice for Ask.

## Installing

Path isn't signed yet, so Windows and macOS show a warning the first time you open it. The warning is about who made the app, not about your schedules, and it appears once.

**On Windows:** open `Path-Setup.exe`. When Windows says **Windows protected your PC**, click **More info**, then **Run anyway**.

**On a Mac:** open `Path.dmg` and drag Path onto Applications. Open Path, and when macOS says it can't check the app, press **Done**. Then open **System Settings**, choose **Privacy & Security**, scroll to **Security**, and press **Open Anyway** next to Path.

## Your schedules stay on your computer

- Path reads your XER files on your computer and never sends them anywhere.
- Ask answers with Path's own model, on your computer. If you'd rather, add your own OpenRouter or OpenAI key in Settings and turn it on for the projects you choose: their questions then go to that provider, under your account.
- Path sends anonymous counts of which features are used. They never hold anything from your files or anything you type.
- Each time it opens, Path checks this repo for a new version.

## New versions

- **On Windows,** Path downloads a new version while you work and installs it when you close Path.
- **On a Mac,** press **Download new version** above Settings, then drag Path onto Applications over the old one. Your projects and settings stay.
