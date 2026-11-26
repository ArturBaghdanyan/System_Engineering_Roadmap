# Part 6 --- Performance Monitoring և Troubleshooting

## 16. Performance Monitoring

### Ինչ պետք է վերահսկել

---

Resource Ինչ դիտել Ինչ խնդիր կարող է ցույց
տալ

---

CPU Utilization, process CPU saturation կամ ծանր
CPU process

Memory Available memory, Memory pressure
committed memory

Disk Free space, latency, Disk bottleneck կամ
queue լցված volume

Network Throughput, errors, Network congestion կամ
drops interface issue

Services Running/Stopped state Կանգնած ծառայություն

---

### Գործիքներ

```text
taskmgr.exe       # Task Manager
resmon.exe        # Resource Monitor
perfmon.exe       # Performance Monitor
```

PowerShell՝

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-Volume
Get-Counter '\Processor(_Total)\% Processor Time'
```

`Get-Counter` counter-ների անունները կարող են տարբեր լինել Windows-ի
լեզվից և տարբերակից կախված։

### Երբ սերվերը դանդաղ է

Մի եզրակացրու միայն Task Manager-ի մեկ ցուցանիշից։ Համեմատիր՝

1.  Ներկայիս ցուցանիշները սովորական baseline-ի հետ։
2.  CPU-ի օգտագործումը՝ կոնկրետ process-ների հետ։
3.  Memory pressure-ը և paging-ը։
4.  Disk free space-ը և latency-ն։
5.  Network throughput-ը և errors-ը։
6.  Վերջին update-ներն ու configuration change-երը։
7.  Event Viewer-ի համապատասխան event-երը։

---

## 17. Windows Networking Troubleshooting

### Հիմնական հրամաններ

```powershell
ipconfig /all
Get-NetIPConfiguration
Get-NetAdapter
Get-NetRoute
Get-DnsClientServerAddress
```

### DNS

```powershell
nslookup server01.corp.example.test
Resolve-DnsName server01.corp.example.test
ipconfig /flushdns
```

### Port և connection

```powershell
Test-NetConnection SERVER01 -Port 445
Get-NetTCPConnection
```

### Route

```powershell
route print
tracert 8.8.8.8
```

### Troubleshooting-ի հերթականություն

1.  Ստուգիր ֆիզիկական կամ virtual NIC-ի վիճակը։
2.  Ստուգիր IP, subnet, gateway և DNS։
3.  Ստուգիր նույն subnet-ի հասանելիությունը։
4.  Ստուգիր gateway-ը։
5.  Ստուգիր արտաքին IP հասանելիությունը։
6.  Ստուգիր DNS resolution-ը։
7.  Ստուգիր անհրաժեշտ TCP port-ը։
8.  Ստուգիր սերվերի ծառայությունը։
9.  Ստուգիր Windows Firewall-ը և միջանկյալ firewall-ները։
10. Դիտիր Event Viewer-ը և համապատասխան service log-երը։

### Օրինակ՝ File Share-ը չի բացվում

```powershell
Test-NetConnection SERVER01 -Port 445
Resolve-DnsName SERVER01
Get-Service LanmanServer
Get-SmbShare
```

Եթե 445 պորտը փակ է, դա դեռ չի ապացուցում, որ խնդիրը միայն Windows
Firewall-ն է․ ստուգիր նաև routing-ը, միջանկյալ firewall-ները և SMB
ծառայության վիճակը։

---
