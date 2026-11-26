# 06 --- Windows Server Administration

# Part 1 --- Windows Server-ի հիմունքներ

## 1. Windows Server և Server Manager

### Ինչ է Windows Server-ը

Windows Server-ը Microsoft-ի սերվերային օպերացիոն համակարգն է։ Այն
նախատեսված է կազմակերպության ենթակառուցվածքային ծառայություններ
գործարկելու և կենտրոնացված կառավարում ապահովելու համար։

Օրինակ՝ մեկ կազմակերպությունում Windows Server-ները կարող են ապահովել՝

- Active Directory Domain Services (AD DS) --- օգտատերերի և
  համակարգիչների կենտրոնացված կառավարում։
- DNS Server --- անունների լուծում IP հասցեների։
- DHCP Server --- IP կարգավորումների ավտոմատ տրամադրում։
- File Services --- ֆայլերի և shared folder-ների տրամադրում։
- Print Services --- տպիչների կենտրոնացված կառավարում։
- Windows Server Update Services (WSUS) --- Windows update-ների ներքին
  կառավարում։
- Remote Desktop Services --- հեռավար աշխատանքային միջավայր։

### Server Manager

Server Manager-ը Windows Server-ի գրաֆիկական կառավարման վահանակն է։

Բացել՝

```text
ServerManager.exe
```

Այստեղ կարող ես՝

- Ավելացնել և հեռացնել Roles և Features։
- Կառավարել մի քանի սերվեր։
- Տեսնել որոշ ծառայությունների և role-երի վիճակը։
- Բացել համապատասխան կառավարման գործիքները։

### Roles և Features տարբերությունը

- **Role** --- սերվերի հիմնական դեր կամ ծառայություն, օրինակ՝ AD DS,
  DNS, DHCP։
- **Feature** --- լրացուցիչ բաղադրիչ կամ գործիք, օրինակ՝ Windows
  Server Backup կամ որոշ administration tools։

### Գործնական առաջադրանք

1.  Բացիր Server Manager։
2.  Դիտիր Local Server բաժինը։
3.  Գտիր Server Name, IP configuration, Windows Update և Remote
    Management կարգավորումները։
4.  Փոխիր VM-ի անունը, եթե անհրաժեշտ է։
5.  Restart-ից հետո ստուգիր, որ նոր անունը կիրառվել է։

---

## 2. Windows Services

### Ինչ է Service-ը

Windows Service-ը ֆոնային ծառայություն է, որը կարող է աշխատել առանց
օգտատիրոջ բացած ինտերակտիվ ծրագրի։ Օրինակ՝ Print Spooler-ը կառավարում է
տպման հերթը, իսկ Windows Update ծառայությունը մասնակցում է update-ների
աշխատանքին։

### Կառավարում

GUI:

```text
services.msc
```

PowerShell:

```powershell
Get-Service
Get-Service -Name Spooler
Get-Service -Name Spooler | Format-List *
Start-Service -Name Spooler
Stop-Service -Name Spooler
Restart-Service -Name Spooler
```

Startup type-ը դիտելու և փոխելու համար՝

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName

Set-Service -Name Spooler -StartupType Manual
```

Հնարավոր startup type-եր՝ Automatic, Manual, Disabled։ Որոշ
ծառայություններ ունեն նաև Automatic (Delayed Start) տարբերակ։

### Ինչ պետք է ստուգել, երբ Service-ը չի աշխատում

1.  Service-ի State-ը։
2.  Startup Type-ը։
3.  Որ account-ով է աշխատում (`StartName` / Log On As)։
4.  Կախվածություններն ու անհրաժեշտ այլ ծառայությունները։
5.  Event Viewer-ի համապատասխան log-երը։
6.  Service-ի սեփական log-երը, եթե կան։
7.  Վերջին փոփոխությունները՝ update, configuration կամ password change։

Կախված ծառայության տեսակից՝ պատճառը կարող է լինել սխալ credential,
բացակայող ֆայլ, permission, port conflict կամ dependency։

### Գործնական առաջադրանք

1.  Բացիր `services.msc`։
2.  Գտիր Print Spooler-ը։
3.  Ստուգիր վիճակը և Startup Type-ը։
4.  PowerShell-ով restart արա ծառայությունը։
5.  Event Viewer-ում ստուգիր՝ արդյոք գործողության հետ կապված event կա։

> Զգուշացում․ production սերվերի վրա մի կանգնեցրու անհայտ
> ծառայություններ։ Դա կարող է խափանել AD, DNS, backup կամ այլ կարևոր
> ծառայություններ։

---

## 3. Event Viewer և Windows Logs

### Ինչ է

Event Viewer-ը Windows-ի իրադարձությունների գրանցամատյաններն
ուսումնասիրելու գործիք է։ Windows-ը գրանցում է համակարգային, ծրագրային և
անվտանգության հետ կապված իրադարձություններ։

Բացել՝

```text
eventvwr.msc
```

### Հիմնական log-երը

---

Log Ինչ է պարունակում

---

Application Ծրագրերի և application-ների
իրադարձություններ

System Օպերացիոն համակարգի, driver-ների և
ծառայությունների իրադարձություններ

Security Անվտանգության audit event-եր՝
կախված audit policy-ից

Setup Windows installation և servicing
իրադարձություններ

Forwarded Events Այլ համակարգերից փոխանցված
event-եր, եթե forwarding-ը
կարգավորված է

---

### Event-ի կարևոր դաշտերը

- **Level** --- Information, Warning, Error, Critical։
- **Source** --- որ բաղադրիչն է գրանցել event-ը։
- **Event ID** --- իրադարձության նույնացուցիչ։
- **Date and Time** --- երբ է տեղի ունեցել։
- **General** --- event-ի նկարագրությունը։
- **Details** --- լրացուցիչ տեխնիկական տվյալներ։

### PowerShell

```powershell
Get-WinEvent -LogName System -MaxEvents 30

Get-WinEvent -LogName Application -MaxEvents 30

Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 2
} -MaxEvents 20
```

`Level = 2`-ը Error event-երն է։ Event ID-ն ինքնուրույն բավարար չէ
խնդիրը հասկանալու համար․ պետք է դիտել նաև Source-ը, ամբողջական
հաղորդագրությունը և ժամանակային համատեքստը։

### Troubleshooting օրինակ

Եթե ծառայությունը անսպասելի կանգնում է՝

1.  Նշիր մոտավոր ժամը։
2.  Բացիր System և Application log-երը։
3.  Filter արա այդ ժամանակահատվածով։
4.  Համեմատիր Service Control Manager event-երը ծառայության սեփական
    event-երի հետ։
5.  Ստուգիր՝ նույն պահին update, restart կամ configuration change եղե՞լ
    է։

---

## 4. PowerShell Administration

### Ինչ է

PowerShell-ը command-line shell և scripting լեզու է։ Այն օգտագործվում է
Windows Server-ը կառավարելու, տվյալներ ստանալու և կրկնվող աշխատանքներն
ավտոմատացնելու համար։

### Հիմնական հրամաններ

```powershell
# Համակարգչի անուն և օպերացիոն համակարգ
hostname
Get-ComputerInfo

# Ծառայություններ
Get-Service
Get-Service -Name Spooler

# Գործընթացներ
Get-Process
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10

# Ցանց
Get-NetIPConfiguration
Get-NetAdapter
Get-NetTCPConnection

# Սկավառակներ
Get-Volume
Get-PSDrive -PSProvider FileSystem

# Օգնություն
Get-Help Get-Service
Get-Help Get-Service -Examples
```

### PowerShell-ի կարևոր գաղափարներ

**Pipeline (`|`)** --- մեկ հրամանի արդյունքը փոխանցում է հաջորդ
հրամանին։

```powershell
Get-Service | Where-Object Status -eq 'Running'
```

**Filtering** --- ընտրում է համապատասխան օբյեկտները։

```powershell
Get-Process | Where-Object CPU -gt 100
```

**Selecting** --- ընտրում է անհրաժեշտ դաշտերը։

```powershell
Get-Service | Select-Object Name, Status, StartType
```

**Export** --- արդյունքը պահում է ֆայլում։

```powershell
Get-Service | Export-Csv C:\Temp\services.csv -NoTypeInformation
```

### Remote PowerShell

Կազմակերպության միջավայրում հնարավոր է հեռակա կառավարել այլ Windows
համակարգեր՝ PowerShell Remoting-ի միջոցով։ Այն պետք է ճիշտ կարգավորված
լինի և պաշտպանված լինի համապատասխան authentication ու firewall
կանոններով։

Օրինակ՝

```powershell
Test-WSMan SERVER01
Enter-PSSession -ComputerName SERVER01
```

Միացումն աշխատելու համար անհրաժեշտ է, որ Remoting-ը, ցանցային
հասանելիությունը և թույլտվությունները ճիշտ կարգավորված լինեն։

### Գործնական առաջադրանք

Ստեղծիր script, որը՝

1.  Ստանում է համակարգչի անունը։
2.  Ցուցադրում է Running ծառայությունների քանակը։
3.  Ցուցադրում է սկավառակների ազատ տարածքը։
4.  Արդյունքը պահում է `C:\Temp\server-report.txt` ֆայլում։

---

## 5. Local Users, Groups և Permissions

### Local User և Local Group

Local user-ը տվյալ համակարգչի կամ սերվերի տեղային օգտատեր է։ Local
group-ը թույլ է տալիս մի քանի օգտատերերի տալ ընդհանուր իրավունքներ։

Կառավարում՝

```text
lusrmgr.msc
```

PowerShell՝

```powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group Administrators

New-LocalUser -Name "labuser" -Password (Read-Host -AsSecureString)
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "labuser"
```

### NTFS Permissions

NTFS permissions-ը որոշում է, թե օգտատերը կամ խումբը ինչ
գործողություններ կարող է կատարել ֆայլի կամ թղթապանակի վրա։

Հիմնական իրավունքներ՝

- Read
- Write
- Modify
- Read & Execute
- Full Control

Կարևոր հասկացություններ՝

- **Inheritance** --- parent folder-ից permission-ների ժառանգում։
- **Explicit permission** --- տվյալ օբյեկտի վրա ուղղակի սահմանված
  permission։
- **Allow / Deny** --- թույլատրում կամ արգելում է գործողությունը։

### Գործնական առաջադրանք

1.  Ստեղծիր `C:\CompanyData` թղթապանակ։
2.  Ստեղծիր `LabUsers` local group։
3.  Ավելացրու փորձնական user։
4.  Թղթապանակին տուր միայն անհրաժեշտ իրավունքները։
5.  Մուտք գործիր փորձնական user-ով և ստուգիր՝ ինչ գործողություններ է
    թույլատրվում կատարել։

> Սկզբունք․ օգտատիրոջը տուր միայն իր աշխատանքին անհրաժեշտ նվազագույն
> իրավունքները (Least Privilege)։

---

# Part 2 --- Active Directory

## 6. Active Directory Domain Services (AD DS)

### Ինչ է

Active Directory Domain Services-ը directory service է, որը կենտրոնացված
կերպով պահում և կառավարում է domain-ի օբյեկտները՝ users, computers,
groups և այլ օբյեկտներ։

### Հիմնական հասկացություններ

- **Domain** --- ընդհանուր կառավարման և authentication սահման։
- **Domain Controller (DC)** --- սերվեր, որի վրա աշխատում է AD DS-ը։
- **Forest** --- մեկ կամ մի քանի domain-ների ընդհանուր AD կառուցվածք։
- **Tree** --- ընդհանուր DNS namespace ունեցող domain-ների հիերարխիա։
- **OU (Organizational Unit)** --- օբյեկտների կազմակերպման և Group
  Policy-ի կիրառման համար օգտագործվող container։
- **User** --- օգտատիրոջ account։
- **Group** --- օգտատերերի կամ համակարգիչների հավաքածու՝ permissions
  կառավարելու համար։
- **Group Policy** --- կենտրոնացված կարգավորումներ կիրառելու մեխանիզմ։

### Ինչպես է աշխատում մուտքը

1.  Օգտատերը մուտք է գործում domain-joined համակարգչից։
2.  Համակարգիչը գտնում է համապատասխան Domain Controller-ը՝ DNS-ի
    միջոցով։
3.  Օգտատիրոջ credentials-ը ստուգվում է domain authentication
    մեխանիզմներով։
4.  Հաջող authentication-ից հետո օգտատերը ստանում է համապատասխան access
    token։
5.  Հասանելիությունը որոշվում է group membership-ով և resource
    permissions-ով։

### AD-ի կառավարման գործիքներ

```text
dsa.msc       # Active Directory Users and Computers
dssite.msc    # Active Directory Sites and Services
gpmc.msc      # Group Policy Management
```

PowerShell Active Directory module-ի միջոցով՝

```powershell
Get-ADUser -Filter *
Get-ADComputer -Filter *
Get-ADGroup -Filter *
Get-ADDomain
```

### Գործնական առաջադրանք

Լաբորատորիայում՝

1.  Տեղադրիր AD DS role-ը։
2.  Ստեղծիր նոր Forest և Domain, օրինակ՝ `corp.example.test`։
3.  Ստեղծիր OU-ներ՝ `Users`, `Computers`, `Servers`։
4.  Ստեղծիր test user և security group։
5.  Միացրու Windows client VM-ն domain-ին։
6.  Մուտք գործիր domain user-ով։
7.  Ստուգիր user-ի group membership-ը։

> Իրական կազմակերպության մեջ Domain Controller-ի տեղադրումը և domain-ի
> կառուցվածքի փոփոխությունը պետք է պլանավորվեն։ Domain-ի անունը, DNS-ը,
> ժամանակի համաժամեցումը և backup-ը կարևոր նախապայմաններ են։

---

## 7. Group Policy (GPO)

### Ինչ է

Group Policy-ն թույլ է տալիս կենտրոնացված կերպով կարգավորել domain-ի
user-ների և computer-ների Windows settings-ը։

Կառավարում՝

```text
gpmc.msc
```

### Օրինակներ

- Password և account lockout policy։
- Windows Firewall settings։
- Windows Defender settings։
- Desktop և Control Panel restrictions։
- Windows Update-ի որոշ կարգավորումներ։
- Login script-եր։
- Drive mapping։
- Security options։

### GPO-ի կիրառման ընդհանուր տրամաբանությունը

GPO-ն կարող է կապվել Site-ի, Domain-ի կամ OU-ի հետ։ Կիրառման արդյունքը
կախված է scope-ից, inheritance-ից, security filtering-ից և այլ
կարգավորումներից։

### Ստուգման հրամաններ

```powershell
gpupdate /force
gpresult /r
gpresult /h C:\Temp\gpresult.html
```

### Troubleshooting

Եթե GPO-ն չի կիրառվում՝

1.  Համակարգիչը domain-ի մե՞ջ է։
2.  Օգտատերը կամ համակարգիչը ճիշտ OU-ում է՞։
3.  GPO-ն link արված է՞ համապատասխան OU-ին։
4.  Security Filtering-ը թույլատրո՞ւմ է կիրառումը։
5.  Կա՞ replication կամ DNS խնդիր։
6.  `gpresult`-ում ինչ է ցույց տրվում։
7.  Event Viewer-ում կա՞ GroupPolicy error։

---

## 8. Active Directory Users, Groups և Password Management

### User management

Ադմինը կարող է՝

- Ստեղծել և անջատել user account-ներ։
- Reset անել password։
- Unlock անել account։
- Կառավարել group membership-ը։
- Տեղափոխել user-ը համապատասխան OU։
- Ստուգել account-ի վիճակը։

PowerShell օրինակներ՝

```powershell
Get-ADUser -Identity jsmith -Properties *
Unlock-ADAccount -Identity jsmith
Set-ADAccountPassword -Identity jsmith -Reset
Disable-ADAccount -Identity jsmith
Enable-ADAccount -Identity jsmith
```

Password reset-ի համար իրական միջավայրում պետք է պահպանել
կազմակերպության identity verification ընթացակարգը։

### Security Groups և Distribution Groups

- **Security Group** --- օգտագործվում է permissions տրամադրելու համար։
- **Distribution Group** --- հիմնականում օգտագործվում է email
  distribution-ի համար։

### Group scope

- **Global**
- **Domain Local**
- **Universal**

Դրանց կիրառությունը կախված է domain/forest կառուցվածքից և access
design-ից։ Իրական միջավայրում group-երը նախագծիր ըստ կազմակերպության
դերերի և ռեսուրսների, ոչ թե պատահական user-by-user permission-ներով։

---

# Part 3 --- Windows DNS և DHCP

## 9. Windows DNS Server

### Ինչ է

DNS Server-ը domain name-երը թարգմանում է IP հասցեների և հակառակը՝
համապատասխան record-ների միջոցով։

Active Directory միջավայրում DNS-ը կարևոր է, քանի որ domain-joined
համակարգիչները DNS-ի միջոցով գտնում են Domain Controller-ները և այլ
ծառայությունները։

### Հիմնական record-ներ

Record Նպատակ

---

A Hostname → IPv4
AAAA Hostname → IPv6
CNAME Alias դեպի այլ անուն
MX Mail server
PTR IP → Hostname (reverse lookup)
SRV Ծառայության տեղորոշում, օրինակ՝ AD-ի համար
TXT Տեքստային տվյալներ և verification

### DNS Zones

- **Forward Lookup Zone** --- անունից IP գտնելու համար։
- **Reverse Lookup Zone** --- IP-ից անուն գտնելու համար։
- **Primary Zone** --- zone-ի հիմնական writable պատճենը։
- **Secondary Zone** --- zone-ի read-only պատճենը։
- **AD-integrated Zone** --- Active Directory-ում պահվող և AD
  replication-ի միջոցով տարածվող zone։

### Ստուգման հրամաններ

```powershell
nslookup server01.corp.example.test
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.example.test
ipconfig /displaydns
ipconfig /flushdns
```

### Troubleshooting

Եթե domain user-ը չի կարողանում գտնել Domain Controller-ը՝

1.  Ստուգիր client-ի DNS Server հասցեն։
2.  Համոզվիր, որ client-ը օգտագործում է կազմակերպության ներքին DNS-ը, ոչ
    թե պատահական public DNS։
3.  Ստուգիր AD-ի SRV record-ները։
4.  Ստուգիր DNS Server service-ը։
5.  Ստուգիր client-ի և DC-ի միջև ցանցային հասանելիությունը։

---

## 10. Windows DHCP Server

### Ինչ է

DHCP Server-ը client-ներին ավտոմատ տրամադրում է IP configuration՝ IP
address, subnet mask, gateway, DNS և lease time։

### DHCP DORA գործընթացը

1.  **Discover** --- client-ը փնտրում է DHCP server։
2.  **Offer** --- server-ը առաջարկում է IP configuration։
3.  **Request** --- client-ը խնդրում է օգտագործել առաջարկված հասցեն։
4.  **Acknowledge** --- server-ը հաստատում է lease-ը։

### Հիմնական հասկացություններ

- **Scope** --- IP հասցեների տիրույթ, որը DHCP-ն կարող է տրամադրել։
- **Lease** --- հասցեի ժամանակավոր տրամադրում։
- **Reservation** --- կոնկրետ client-ին MAC/client identifier-ի հիման
  վրա նույն IP-ն տրամադրելու կարգավորում։
- **Exclusion** --- scope-ից հանված հասցեների տիրույթ։
- **Option** --- լրացուցիչ կարգավորում, օրինակ՝ Router (003) կամ DNS
  Servers (006)։

### Ստուգման հրամաններ

```powershell
Get-Service DHCPServer
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
```

Client-ում՝

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

### Troubleshooting

Եթե client-ը IP չի ստանում՝

1.  Ստուգիր DHCP Server service-ը։
2.  Ստուգիր՝ Scope-ը Active է՞։
3.  Կա՞ ազատ հասցե Scope-ում։
4.  Client-ը ճիշտ VLAN-ում է՞։
5.  Եթե DHCP server-ը այլ subnet-ում է, Router-ում կա՞ DHCP Relay / IP
    Helper։
6.  Firewall-ը չի՞ արգելափակում DHCP traffic-ը։
7.  Ստուգիր DHCP Server-ի event-երը։

---

# Part 4 --- File Server և Remote Administration

## 11. Shared Folders և File Server

### Ինչ է

File Server-ը կենտրոնացված տեղ է, որտեղ օգտատերերը կարող են պահել և
կիսվել ֆայլերով՝ ըստ իրենց թույլտվությունների։

### Share Permissions և NTFS Permissions

Երկու տեսակի permission-ներն էլ կարող են ազդել ցանցով shared folder
մուտքի վրա։

- **Share permissions** --- գործում են ցանցային share-ի միջոցով մուտքի
  ժամանակ։
- **NTFS permissions** --- գործում են NTFS filesystem-ի մակարդակում՝
  local և network access-ի համար։

Network share-ի միջոցով մուտք գործելիս երկու սահմանափակումների
համադրությունն է որոշում վերջնական հասանելիությունը։ Պետք է հաշվի առնել
inheritance-ը և explicit Deny կանոնները։

### Ստեղծել Share

GUI՝ Server Manager → File and Storage Services → Shares։

PowerShell՝

```powershell
New-Item -Path C:\Shares\Public -ItemType Directory

New-SmbShare -Name "Public" -Path "C:\Shares\Public" `
    -FullAccess "Administrators" -ReadAccess "Domain Users"

Get-SmbShare
Get-SmbShareAccess -Name "Public"
```

### Client-ից միանալ

```text
\\SERVER01\Public
```

Կամ map անել drive՝

```powershell
New-PSDrive -Name Z -PSProvider FileSystem `
    -Root "\\SERVER01\Public" -Persist
```

### Troubleshooting

Եթե user-ը չի կարողանում բացել share-ը՝

1.  Server-ը հասանելի՞ է։
2.  DNS անունը ճիշտ է՞ լուծվում։
3.  SMB service-ը և TCP 445-ը հասանելի՞ են։
4.  Share-ը գոյություն ունի՞։
5.  User-ը ճիշտ group-ո՞ւմ է։
6.  Share և NTFS permissions-ը թույլատրո՞ւմ են մուտքը։
7.  Firewall-ը չի՞ արգելափակում SMB-ը։

> SMB share-երը մի բացիր ամբողջ ինտերնետի համար։ Սովորաբար SMB-ն պետք է
> հասանելի լինի միայն վստահելի ներքին ցանցերից կամ անվտանգ VPN-ից։

---

## 12. Remote Desktop Protocol (RDP)

### Ինչ է

RDP-ն թույլ է տալիս հեռակա կերպով աշխատել Windows համակարգի graphical
desktop-ի հետ։

Միացման համար սովորաբար օգտագործվում է TCP 3389, իսկ ժամանակակից RDP-ում
կարող է օգտագործվել նաև UDP։

Բացել՝

```text
mstsc.exe
```

### Ինչ պետք է ստուգել, եթե RDP-ն չի աշխատում

1.  Remote Desktop-ը միացվա՞ծ է։
2.  User-ը թույլտվություն ունի՞ Remote Desktop մուտքի համար։
3.  User-ը Administrators կամ Remote Desktop Users համապատասխան խմբում
    է՞։
4.  Firewall-ը թույլատրո՞ւմ է RDP։
5.  TCP 3389-ը հասանելի՞ է։
6.  Սերվերը հասանելի՞ է ցանցով։
7.  NLA (Network Level Authentication)-ի կարգավորումները համատեղելի՞ են
    client-ի հետ։

Ստուգում՝

```powershell
Test-NetConnection SERVER01 -Port 3389
```

### Անվտանգություն

- Մի բացիր RDP-ն անմիջապես ամբողջ ինտերնետի համար։
- Օգտագործիր VPN կամ անվտանգ Remote Access Gateway։
- Օգտագործիր ուժեղ authentication և սահմանափակիր թույլատրված
  user-ներին։
- Պահպանիր թարմացումները և հետևիր login event-երին։

---

# Part 5 --- Windows Updates, Backup և Security

## 13. Windows Update և WSUS

### Windows Update

Windows Update-ը Microsoft-ի update-ների ներբեռնման և տեղադրման
մեխանիզմն է։

### WSUS

Windows Server Update Services-ը թույլ է տալիս կազմակերպությանը
կենտրոնացված կառավարել Windows update-ների հաստատումը և բաշխումը։

Ադմինը կարող է՝

- Ընտրել update products և classifications։
- Synchronize անել update-ները Microsoft Update-ից։
- Approve կամ Decline անել update-ները։
- Կազմել Computer Groups։
- Հետևել client-ների update status-ին։

### Ինչ պետք է վերահսկել

- Վերջին synchronization-ի վիճակը։
- Update-ների approval-ը։
- Client-ների վերջին contact time-ը։
- Failed կամ needed update-ները։
- WSUS content storage-ի ազատ տարածքը։
- WSUS Server-ի և client-ների համապատասխան log-երը։

### Գործնական առաջադրանք

1.  Ստեղծիր WSUS լաբորատոր միջավայր։
2.  Կարգավորիր synchronization։
3.  Ստեղծիր test computer group։
4.  Approve արա մեկ փորձնական update։
5.  Ստուգիր՝ client-ը ստացե՞լ է policy-ն և report արե՞լ է իր վիճակը։

---

## 14. Windows Server Backup

### Ինչ է Backup-ը

Backup-ը տվյալների կամ համակարգի վերականգնման համար պահվող պատճենն է։

Windows Server-ում պետք է տարբերել՝

- File/folder backup։
- Volume backup։
- System State backup։
- Bare Metal Recovery։

**System State**-ը պարունակում է Windows-ի կարևոր system components։
Domain Controller-ի դեպքում այն ներառում է նաև AD DS-ի վերականգնման
համար անհրաժեշտ տվյալներ։

### Windows Server Backup

Feature-ը կարելի է տեղադրել Server Manager-ից կամ PowerShell-ով՝

```powershell
Install-WindowsFeature Windows-Server-Backup
```

Հետո գործարկել՝

```text
wbadmin.msc
```

### Backup-ի կարևոր սկզբունքներ

- Պահիր backup-ը նույն սերվերից անկախ վայրում։
- Սահմանիր backup schedule և retention։
- Պաշտպանիր backup-ը չարտոնված մուտքից և ransomware-ից։
- Պարբերաբար փորձարկիր restore-ը։
- Փաստագրիր՝ ինչն է backup արվում և ինչպես վերականգնել։

### Գործնական առաջադրանք

1.  Ստեղծիր test folder և ֆայլեր։
2.  Կազմիր backup։
3.  Ջնջիր test ֆայլը։
4.  Restore արա այն։
5.  Փաստագրիր՝ որքան ժամանակ տևեց վերականգնումը և արդյոք տվյալները ճիշտ
    վերադարձան։

> Backup-ի հաջող ավարտը դեռ չի ապացուցում, որ տվյալները վերականգնելի են։
> Restore test-ը պարտադիր է։

---

## 15. Windows Server Security

### Հիմնական ուղղություններ

- **Least Privilege** --- օգտատերերին և ծառայություններին տրամադրել
  նվազագույն անհրաժեշտ իրավունքները։
- **Windows Defender** --- malware protection և համապատասխան security
  controls։
- **Windows Firewall** --- վերահսկել inbound և outbound network
  traffic-ը։
- **Patch Management** --- պարբերաբար տեղադրել անվտանգության
  թարմացումները։
- **Audit Policy** --- գրանցել կարևոր security events։
- **Account Security** --- ուժեղ password policy, MFA այնտեղ, որտեղ
  աջակցվում է, և անպետք account-ների անջատում։
- **Remote Access Security** --- սահմանափակել RDP/PowerShell remote
  access-ը։
- **Service Account Security** --- ծառայությունների համար օգտագործել
  համապատասխան սահմանափակ իրավունքներով account-ներ։

### Օգտակար հրամաններ

```powershell
Get-MpComputerStatus
Get-NetFirewallProfile
Get-NetFirewallRule -Enabled True
Get-LocalGroupMember -Group Administrators
```

### Security audit

Security log-ում կարող ես ուսումնասիրել login success/failure և այլ
audit event-եր, եթե համապատասխան auditing-ը միացված է։

```powershell
Get-WinEvent -LogName Security -MaxEvents 50
```

Անվտանգության event-երը վերլուծելիս հաշվի առ՝ audit policy-ն, Windows-ի
տարբերակը և տվյալ event-ի աղբյուրը։

---
