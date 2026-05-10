# VHALINOR IAG - Build and Installer Report

Date: 2026-05-03

## Inspection Summary

- Java files found: 69
- TypeScript/React files found under `src`: 23
- Maven configuration found: `pom.xml`
- Existing package found: `target/vhalinor-iag-3.0.0-fat.jar`
- Critical issue found: the previous fat jar did not contain the application classes under `com/vhalinor`.

## Build Decision

The root directory contains many legacy/generated Java files with package declarations and syntax corruption. A full `javac *.java` build currently fails with thousands of errors in legacy files such as:

- `AdvancedDecisionAlgorithmsApp.java`
- `AdvancedArbitrageTradingStrategy.java`
- other dashboard and experimental modules

The production entry point is `VhalinorIAG.java` (`com.vhalinor.VhalinorIAG`). The Maven build now compiles and packages this production entry point explicitly while leaving legacy files available for future cleanup.

## Fixes Applied

- Fixed invalid imports in `VhalinorIAG.java`.
- Replaced invalid logger handler implementation.
- Prevented duplicate parent logger output.
- Added `--version` and `--check` CLI modes.
- Fixed one-shot command execution so commands exit cleanly.
- Updated `pom.xml` to compile the real production source and package resources.
- Created Windows installer scripts.

## Build Command

```powershell
powershell -ExecutionPolicy Bypass -File installer\build-installer.ps1
```

## Installer Output

```text
dist\VHALINOR-IAG-3.0.0-windows.zip
```

## Install Command

Extract the ZIP and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\install.ps1 -AddToPath
```

Validation:

```powershell
vhalinor --check
```

Without PATH:

```powershell
"%LOCALAPPDATA%\VHALINOR-IAG\bin\vhalinor.bat" --check
```
