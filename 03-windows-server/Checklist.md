# Part 8 --- Sysadmin-ի գործնական լաբորատոր ծրագիր

Այս առաջադրանքները կատարիր հերթականությամբ։ Յուրաքանչյուր աշխատանքի
համար գրիր՝ ինչ արեցիր, ինչ արդյունք ստացար և ինչպես ստուգեցիր։

## Lab 1 --- Windows Server-ի նախնական կարգավորում

- [ ] Տեղադրել Windows Server VM։
- [ ] Փոխել hostname-ը։
- [ ] Կարգավորել static IP։
- [ ] Ստուգել DNS և gateway։
- [ ] Տեղադրել Windows updates։
- [ ] Ստեղծել երկրորդ test administrator account՝ սահմանափակ
      օգտագործման համար։
- [ ] Ստուգել Event Viewer-ը։

## Lab 2 --- Services և PowerShell

- [ ] Գտնել բոլոր Running services-ը։
- [ ] Ստուգել Print Spooler-ը։
- [ ] Restart անել test service։
- [ ] Export անել service list-ը CSV։
- [ ] Ստեղծել փոքր PowerShell report script։

## Lab 3 --- Users և File Permissions

- [ ] Ստեղծել local user և group։
- [ ] Ստեղծել թղթապանակ։
- [ ] Կարգավորել NTFS permissions։
- [ ] Ստեղծել SMB share։
- [ ] Միանալ client VM-ից։
- [ ] Փորձարկել Allow և Deny իրավիճակները։

## Lab 4 --- Active Directory

- [ ] Տեղադրել AD DS։
- [ ] Ստեղծել test domain։
- [ ] Ստեղծել OU-ներ։
- [ ] Ստեղծել users և groups։
- [ ] Domain join անել client VM։
- [ ] Ստուգել authentication-ը։
- [ ] Ստեղծել և կիրառել GPO։
- [ ] Ստուգել `gpresult`-ը։

## Lab 5 --- DNS և DHCP

- [ ] Ստեղծել Forward Lookup Zone։
- [ ] Ստեղծել A record։
- [ ] Ստեղծել Reverse Lookup Zone և PTR record։
- [ ] Ստեղծել DHCP Scope։
- [ ] Կարգավորել Gateway և DNS options։
- [ ] Client-ից ստանալ DHCP lease։
- [ ] Ստուգել DNS resolution-ը։

## Lab 6 --- Remote Administration և Security

- [ ] Կարգավորել RDP՝ միայն test միջավայրում։
- [ ] Ստուգել TCP 3389 հասանելիությունը։
- [ ] Կարգավորել Windows Firewall rule։
- [ ] Ստուգել Security log-երը։
- [ ] Ստուգել local Administrators group-ը։
- [ ] Փորձարկել PowerShell Remoting-ը լաբորատորիայում։

## Lab 7 --- Backup և Recovery

- [ ] Տեղադրել Windows Server Backup։
- [ ] Կատարել test backup։
- [ ] Ջնջել test ֆայլ։
- [ ] Restore անել ֆայլը։
- [ ] Փաստագրել արդյունքը։

## Lab 8 --- SQL Server

- [ ] Տեղադրել SQL Server Developer կամ Express՝ համապատասխան
      լաբորատոր կարիքին։
- [ ] Տեղադրել SSMS։
- [ ] Ստեղծել test database։
- [ ] Ստեղծել test table և մի քանի record։
- [ ] Ստուգել SQL Server service-ը։
- [ ] Ստուգել TCP connection-ը։
- [ ] Կատարել database backup։
- [ ] Restore անել backup-ը test database-ի անունով։

---

# Sysadmin-ի ամենօրյա ստուգման կարճ checklist

- [ ] Կրիտիկական սերվերները հասանելի՞ են։
- [ ] Կրիտիկական ծառայությունները Running վիճակո՞ւմ են։
- [ ] CPU և Memory օգտագործումը նորմա՞լ է։
- [ ] Disk space-ը բավարար է՞։
- [ ] Կա՞ն նոր Critical կամ Error event-եր։
- [ ] Backup job-երը հաջողվե՞լ են։
- [ ] Windows update-ները վերահսկվո՞ւմ են։
- [ ] AD, DNS և DHCP ծառայությունները նորմա՞լ են։
- [ ] Կա՞ն չսպասված login failure-ներ։
- [ ] Կա՞ն չպլանավորված configuration change-եր։

## Ինչը պետք է կարողանաս բացատրել աշխատանքի հարցազրույցում

1.  Ինչ տարբերություն կա Windows Service-ի և սովորական process-ի միջև։
2.  Ինչպես ես գտնում, թե ինչու է service-ը կանգնել։
3.  Ինչպես ես ստեղծում user և group։
4.  Ինչ տարբերություն կա Local User-ի և Domain User-ի միջև։
5.  Ինչ է Domain Controller-ը։
6.  Ինչու է Active Directory-ին DNS անհրաժեշտ։
7.  Ինչպես է աշխատում Group Policy-ն։
8.  Ինչ տարբերություն կա Share Permission-ի և NTFS Permission-ի միջև։
9.  Ինչպես ես ստուգում RDP կամ SMB connection-ը։
10. Ինչպես ես հասկանում, որ սերվերը դանդաղ է աշխատում։
11. Ինչ տարբերություն կա Backup-ի և Restore-ի միջև։
12. Ինչպես ես ստուգում SQL Server-ի հասանելիությունը։
13. Ինչպես ես պարզում՝ խնդիրը DNS-ի՞, Firewall-ի՞, Port-ի՞, թե Service-ի
    մեջ է։

---

## Սովորելու առաջնահերթություն

---

Առաջնահերթություն Թեմաներ

---

Շատ բարձր Services, Event Viewer, PowerShell,
Users/Groups, NTFS/Share
Permissions, AD DS, DNS, DHCP

Բարձր GPO, RDP, Windows Firewall, File
Server, Backup/Restore, Windows
Update/WSUS

Միջին Performance Monitoring, PowerShell
Remoting, Windows Security auditing

SQL-ի հիմքեր SQL Server Services, Connectivity,
Authentication, Backup/Restore,
Monitoring

---