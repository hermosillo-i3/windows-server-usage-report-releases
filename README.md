# MyProject Releases

This repository contains the official release artifacts for **windows-server-usage-report-lib**.

Its purpose is to provide a stable location for installers and update metadata used by the application's automatic update system.

## Contents

Each release may include one or more of the following files:

* `scripts.zip` – Portable or compressed distribution (when available).
* `manifest.json` – Metadata consumed by the automatic updater.
* Additional release assets, when required.

## Source Code

The source code is maintained in a separate private repository and is **not** included here.

## Automatic Updates

Applications configured to use the automatic update system will download `manifest.json` to determine whether a newer version is available. If an update exists, the corresponding release assets will be downloaded from this repository.

## Releases

To install or update manually, download the latest release from the **Releases** section of this repository.
