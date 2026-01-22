# Security Policy

## Reporting a Vulnerability

If you discover a bug or a security issue, please open an issue in the [Issues tab](https://github.com/cristalwolffff/StarRaceAdvisor/issues) of this repository.

## False Positives (Antivirus)

This application is built using **PyInstaller**. It is known that some antivirus heuristics may flag uncertified Python executables as "False Positives".
The code does not contain any malicious functions, network sniffers, or data harvesters. It only writes to the local `starrace.db` file within its own folder.