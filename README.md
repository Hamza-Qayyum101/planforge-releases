# PlanForge — Windows installers

PlanForge is a construction planning workbench by Planning Engineer Hamza Qayyum: from a bill of quantities to a logic-linked, resource-loaded Primavera P6 baseline, with progress updates, schedule health checks and reports.

This repository holds **installers only** (no source code). Installed copies of PlanForge update themselves from here.

## Install
1. Open **[Releases](../../releases/latest)** and download `PlanForge-Setup-<version>.exe`.
2. Run it. It installs for your Windows user, so no administrator rights are needed. You can choose the folder.
3. **The installer is not code-signed yet**, so Windows may show *"Windows protected your PC"*. Click **More info → Run anyway**.

## Updates
PlanForge checks for a new version when it starts and every few hours, downloads it in the background, and offers **Restart now**. Your projects, planning banks and schedules are stored separately in `%APPDATA%\PlanForge`, and updates never touch them.

## Your data
In PlanForge, **About & data** (bottom of the sidebar) shows where your data is, and backs it up to a single ZIP file or restores it.
