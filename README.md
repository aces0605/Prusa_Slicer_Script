So Prusa Slicer don't write T0 or T1 on M106 GCode. Which will cause the part cooling not turning on.
path_fan_speed.py is depand your tool changing like M108, it read the current Tool and apply the Fan Speed on it.
Install Python from Microsoft Store or CMD "Where Python" to locate your python.
"C:\YourUsersFolder\AppData\Local\Microsoft\WindowsApps\python.exe" "C:\YourUsersFolder\AppData\Roaming\PrusaSlicer\scripts\path_fan_speed.py";
