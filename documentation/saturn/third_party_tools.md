# Third-Party Tools
This is a list of software/tools other people have made for SATURN.  
Content here is not developed by yasu3d, and should be used at your own risk.

## SATURN CONSOLE
SATURN CONSOLE is an I/O Server that can communicate with the ORIGINAL SOFTWARE Arcade Machine hardware.

### Instructions:
1. Download SATURN CONSOLE from the link listed below.
2. Extract the downloaded ZIP file to an appropriate location.
3. Run `SaturnConsole.exe` (*before running SATURN*)
4. Run `SATURN.exe`

[SATURN CONSOLE on GitHub](https://github.com/yellowberryHN/SaturnConsole)  

<button type="submit" onclick="window.location.href='https://github.com/yellowberryHN/SaturnConsole/releases/latest/download/SaturnConsole.zip'">Download</button>
<span style="color: #959595; font-size: 0.85em;">github.com/yellowberryHN/SaturnConsole/releases/latest/download/SaturnConsole.zip</span>

## UIAutomationCore Shim
UIACShim is a workaround to run SATURN (which uses Unity 6.3) on Windows 10 Enterprise LTSB 2016, which is not officially supported by Unity 6 anymore.

The workaround replaces the original `UnityPlayer.dll` with a patched version, as well as a compatibility shim DLL, to avoid the unsupported system calls.

### Instructions:
1. Download UIACShim from the link listed below.
2. Extract the downloaded ZIP file.
3. Copy the contents of the extracted ZIP file to `/SATURN-Windows-x64/...`, and overwrite the original `UnityPlayer.dll`.

[UIAutomationCore Shim on GitHub](https://github.com/yellowberryHN/UIACShim)  


<button type="submit" onclick="window.location.href='https://github.com/yellowberryHN/UIACShim/releases/latest/download/UIACShim.zip'">Download</button>
<span style="color: #959595; font-size: 0.85em;">github.com/yellowberryHN/UIACShim/releases/latest/download/UIACShim.zip</span>