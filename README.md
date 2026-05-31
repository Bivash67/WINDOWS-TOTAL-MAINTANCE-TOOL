# WINDOWS-TOTAL-MAINTANCE-TOOL
The tool checks drivers and apps and updates them (excluding explicit apps)  , then it runs dism scan-health cmd to check image health, if any corruption detected, runs restore-health. after done it runs a sfc/scannow for system file check. then it detects all available drive in the system and asks if the user wants to run chkdsk or not.
