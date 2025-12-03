@echo off
title Network Diagnostic Tool
echo ============================================
echo   Network Diagnostic Tool - CMD Script
echo ============================================
echo.

REM === Membuat file log ===
set OUTPUT=hasil_diagnosa.txt
echo Hasil Diagnosa Jaringan > %OUTPUT%
echo =========================>> %OUTPUT%
echo. >> %OUTPUT%

echo [1] Mengecek konfigurasi IP...
echo --- IP Configuration --- >> %OUTPUT%
ipconfig /all >> %OUTPUT%
echo. >> %OUTPUT%

echo [2] Test koneksi internet ke 8.8.8.8 ...
echo --- Ping 8.8.8.8 --- >> %OUTPUT%
ping 8.8.8.8 >> %OUTPUT%
echo. >> %OUTPUT%

echo [3] Test koneksi ke google.com ...
echo --- Ping google.com --- >> %OUTPUT%
ping google.com >> %OUTPUT%
echo. >> %OUTPUT%

echo [4] Trace route ke google.com ...
echo --- Tracert google.com --- >> %OUTPUT%
tracert google.com >> %OUTPUT%
echo. >> %OUTPUT%

echo [5] Menampilkan koneksi aktif...
echo --- Netstat -an --- >> %OUTPUT%
netstat -an >> %OUTPUT%
echo. >> %OUTPUT%

echo ============================================
echo   Diagnosa selesai!
echo   Hasil disimpan di: %OUTPUT%
echo ============================================
pause
