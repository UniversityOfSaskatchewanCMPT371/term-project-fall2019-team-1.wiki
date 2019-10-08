Open up visual studios 2019

** IMPORTANT ensure you have NET packages installed with Visual studio 2019 **

head to Project/Reference Manager, inside the reference manager head to the COM tab. Once in the COM tab find the following file in file explorer: c:\Windows\System32\Speech\Common\sapi.dll

Once this is selected and activated you can use the SpeechLib library in C#. The installed DLL will be located in the asset folder through the following path: ./plugins/Interop.SpeechLib do not worry about this folder, unity will find it when the game runs the script. 

