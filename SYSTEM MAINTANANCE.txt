@echo off
title Ultimate Windows Maintenance Suite
color 0A

:: =====================================================
:: Request Administrator Privileges
:: =====================================================

net session >nul 2>&1
if %errorLevel% neq 0 (
    echo Requesting Administrator Privileges...
    powershell -Command "Start-Process '%~f0' -Verb RunAs"
    exit
)

cls

echo =====================================================
echo         ULTIMATE WINDOWS MAINTENANCE
echo =====================================================
echo.
:: =====================================================
:: Windows Driver Updates
:: =====================================================

echo [1/6] Checking Windows Driver Updates...
echo -----------------------------------------------------

pnputil /scan-devices

UsoClient StartScan
UsoClient StartDownload
UsoClient StartInstall

echo.
echo Driver update scan completed.
echo.
echo =====================================================
echo.
:: =====================================================
:: Winget Updates
:: =====================================================

echo [2/6] Updating Installed Applications...
echo -----------------------------------------------------
winget upgrade --all --include-unknown --accept-source-agreements --accept-package-agreements --silent

echo.
echo =====================================================
echo.

:: =====================================================
:: DISM ScanHealth
:: =====================================================

echo [3/6] Checking Windows Component Store Health...
echo -----------------------------------------------------

DISM /Online /Cleanup-Image /ScanHealth > dism_result.txt

type dism_result.txt

findstr /C:"No component store corruption detected." dism_result.txt >nul

if %errorlevel%==0 (
    echo.
    echo No corruption detected.
) else (
    echo.
    echo Possible corruption detected.
    echo Running DISM RestoreHealth...
    echo -----------------------------------------------------
    DISM /Online /Cleanup-Image /RestoreHealth
)

del dism_result.txt

echo.
echo =====================================================
echo.

:: =====================================================
:: SFC Scan
:: =====================================================

echo [4/6] Running System File Checker...
echo -----------------------------------------------------
sfc /scannow

echo.
echo =====================================================
echo.

:: =====================================================
:: Detect Drives
:: =====================================================

echo [5/6] Detecting Drives...
echo -----------------------------------------------------

set "drives="

for /f "tokens=2,*" %%A in ('fsutil fsinfo drives') do (
    set "drives=%%A %%B"
)

echo.
echo ==========================================
echo Detected Drives:
echo %drives%
echo ==========================================
echo.

:: =====================================================
:: Ask to Run CHKDSK
:: =====================================================

set /p startchk=Want to run CHKDSK? (Y/N): 

if /I "%startchk%"=="N" goto optimize

if /I not "%startchk%"=="Y" (
    echo Invalid choice.
    pause
    exit
)

echo.

:: =====================================================
:: Select Auto or Manual
:: =====================================================

echo ==========================================
echo Choose Mode
echo ==========================================
echo 1. Auto
echo 2. Manual
echo.

set /p mode=Enter choice (1 or 2): 

echo.

:: =====================================================
:: Select CHKDSK Type
:: =====================================================

echo ==========================================
echo Select CHKDSK Type
echo ==========================================
echo 1. Scan Only  (/scan /perf)
echo 2. Full Repair (/f /r)
echo.

set /p chkmode=Enter choice (1 or 2): 

if "%chkmode%"=="1" (
    set "chkcmd=scan"
)

if "%chkmode%"=="2" (
    set "chkcmd=repair"
)

if not defined chkcmd (
    echo Invalid CHKDSK mode selected.
    pause
    exit
)

echo.

:: =====================================================
:: AUTO MODE
:: =====================================================

if "%mode%"=="1" (

    echo ==========================================
    echo Running Automatic CHKDSK...
    echo ==========================================
    echo.

    for %%D in (%drives%) do (

        echo ------------------------------------
        echo Checking %%~dD
        echo ------------------------------------

        if "%chkcmd%"=="scan" (
            chkdsk %%~dD /scan /perf
        ) else (
            echo Y|chkdsk %%~dD /f /r
        )

        echo.
    )

    goto optimize
)

:: =====================================================
:: MANUAL MODE
:: =====================================================

if "%mode%"=="2" (

    echo ==========================================
    echo Manual Drive Selection
    echo ==========================================
    echo.
    echo Example:
    echo D,E
    echo or
    echo D E
    echo.

    set /p selected=Enter drive letters to scan: 

    :: Convert commas to spaces
    set selected=%selected:,= %

    echo.
    echo ==========================================
    echo Running Manual CHKDSK...
    echo ==========================================
    echo.

    for %%D in (%selected%) do (

        echo ------------------------------------
        echo Checking %%~dD
        echo ------------------------------------

        if "%chkcmd%"=="scan" (
            chkdsk %%~dD /scan /perf
        ) else (
            echo Y|chkdsk %%~dD /f /r
        )

        echo.
    )

    goto optimize
)

echo Invalid mode selected.
pause
exit

:: =====================================================
:: Drive Optimization
:: =====================================================

:optimize

echo.
echo [6/6] Optimizing All Drives...
echo -----------------------------------------------------
defrag /C /O

echo.
echo =====================================================
echo             MAINTENANCE COMPLETE
echo =====================================================
echo.
echo NOTES:
echo - CHKDSK for system drives may run during reboot
echo - Full Repair mode may take several hours
echo - Scan mode is faster and SSD-friendly
echo - Restart recommended after completion
echo.

echo =====================================================
echo Press any key to restart your PC...
echo =====================================================
pause >nul

cls
echo System maintenance complete.
echo.

for /L %%i in (5,-1,1) do (
    echo Restarting in %%i...
    timeout /t 1 >nul
)

shutdown /r /t 0