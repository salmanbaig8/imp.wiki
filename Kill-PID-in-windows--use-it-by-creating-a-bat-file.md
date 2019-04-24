FOR /F "tokens=5 delims= " %%P IN ('netstat -a -n -o ^| findstr :9443.*LISTENING') DO taskkill /F /PID %%P
