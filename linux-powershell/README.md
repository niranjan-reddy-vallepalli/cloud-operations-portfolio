# Linux, Windows & PowerShell Operations

Status: Not started

## Linux starter commands
```bash
uptime
top
free -h
df -h
systemctl status <service>
journalctl -u <service> --since "1 hour ago"
grep "ERROR" application.log
tail -n 100 application.log
```

## PowerShell starter commands
```powershell
Get-Service
Get-Process
Get-ComputerInfo
Test-NetConnection example.com -Port 443
Get-Content .\sample.log -Tail 100
```

Practice safely on your own machine or a disposable lab. Do not run unfamiliar commands with elevated privileges.