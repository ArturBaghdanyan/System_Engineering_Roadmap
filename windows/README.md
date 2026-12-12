# Windows Administration — Ուսումնական Roadmap

Այս README-ն Windows Client և Windows Server Administration սովորելու հերթական ուղեցույցն է։ Նպատակն է հասկանալ Windows-ի կառուցվածքը, կառավարել համակարգիչներն ու սերվերները, լուծել տարածված խնդիրները և կառուցել փոքր կազմակերպության լաբորատոր ենթակառուցվածք։

> **Կարևոր․** թեմաները սովորիր հերթականությամբ։ Յուրաքանչյուր բաժնի համար նախ հասկացիր՝ ինչ խնդիր է լուծում, հետո գտիր գործիքը, կատարիր լաբորատոր աշխատանք և ստուգիր արդյունքը։ Արտադրական (production) միջավայրում փոփոխություններ մի արա առանց թույլտվության, backup-ի և փոփոխության պլանի։

## Ինչպես աշխատել այս ուղեցույցով

Յուրաքանչյուր թեմայի համար պահպանիր այս մոտեցումը.

1. **Understand** — բացատրիր քո բառերով՝ ինչ է և ինչի համար է։
2. **Locate** — գտիր Windows-ում համապատասխան գործիքը կամ կարգավորումը։
3. **Practice** — կատարիր անվտանգ փորձարկում VirtualBox-ի VM-ում։
4. **Verify** — ստուգիր արդյունքը հրամանով կամ Event Viewer-ով։
5. **Troubleshoot** — դիտավորյալ ստեղծիր փոքր խնդիր և գտիր պատճառը։
6. **Document** — գրիր՝ ինչ արեցիր, ինչ արդյունք ստացար և ինչպես վերականգնել նախկին վիճակը։

### Առաջարկվող լաբորատոր միջավայր

- Host computer՝ քո Windows համակարգիչը։
- VirtualBox՝ վիրտուալ մեքենաներ ստեղծելու համար։
- Windows 11 VM՝ Client փորձարկումների համար։
- Windows Server VM՝ Server փորձարկումների համար։
- Լաբորատոր ցանց՝ VirtualBox-ի **Internal Network** կամ **Host-only** ռեժիմով։
- Snapshot՝ կարևոր փոփոխություններից առաջ վերադարձի կետ ստեղծելու համար։

Սկզբում միացրու VM-երը միայն լաբորատոր ցանցին։ Եթե պետք է ինտերնետ, կարգավորիր առանձին NAT ադապտեր՝ գիտակցելով, թե որ ադապտերն ինչ նպատակ ունի։ Մի փորձարկիր անհայտ GPO-ներ, firewall կանոններ կամ սկրիպտներ իրական աշխատանքային համակարգչում։

---

# Մոդուլ 1․ Windows Operating System Fundamentals

**Նպատակ․** հասկանալ Windows-ի ներքին կառուցվածքը և հիմնական բաղադրիչները։

| Թեմա                  | Ինչ է և ինչի համար է     | Որտեղ գտնել / ինչպես օգտագործել                            |
-------------------------------------------------------------------------------------------------------         |
| Operating System (OS) | Կառավարում է սարքավորումները, հիշողությունը, ծրագրերը, ֆայլերը և օգտատերերի աշխատանքը։| Սովորիր OS-ի դերը՝ համեմատելով Windows-ը Linux-ի հետ։                                                        |
| Windows editions      | Windows 11 Home/Pro/Enterprise տարբերակներն ունեն տարբեր կառավարման և անվտանգության հնարավորություններ։     | `Settings → System → About` կամ `winver` հրաման։                                   |
| Windows Architecture  | Windows-ի բաղադրիչների կառուցվածքն է՝ kernel, drivers, services, user-mode ծրագրեր։   |
                                                                                                               Սկսիր Task Manager-ից, Services-ից և Device Manager-ից։                              
                                                                                                                |
| Kernel և User Mode    | Kernel-ը կառավարում է ցածր մակարդակի ռեսուրսները, 
                        | իսկ սովորական ծրագրերը հիմնականում աշխատում են User Mode-ում։                         | Տեսական թեմա․ ուսումնասիրիր Windows   architecture-ի պաշտոնական փաստաթղթերը։                                                  |
| Boot Process          | Բացատրում է, թե ինչպես է համակարգիչը միացումից հասնում 
                        |  Windows մուտքի էկրանին։                                         | Սովորիր UEFI/BIOS,                                                                Windows Boot Manager, `winload.efi`, kernel-ի բեռնում և login փուլերը։                   |
| File System           | Կազմակերպում է ֆայլերի պահպանումն ու հասանելիությունը։           | `File Explorer → This PC`; Disk Management։                                                                      |
| NTFS, FAT32, exFAT    | Ֆայլային համակարգեր են։ NTFS-ը Windows համակարգիչների և սերվերների
                        | հիմնական ընտրությունն է՝ permissions և այլ հնարավորություններով։ | `Disk Management → Format`; լաբորատորիայում համեմատիր                                                             ֆայլային համակարգերը։|
| Windows folders       | Համակարգային և ծրագրային ֆայլերի ստանդարտ տեղադրություններն են։  | Ուսումնասիրիր `C:\Windows`, `C:\Program Files`, `C:\Program Files (x86)`, `C:\Users`, `C:\ProgramData`։  |
| Drivers               | Օպերացիոն համակարգին թույլ են տալիս աշխատել սարքավորումների հետ։ | `Device Manager`; ստուգիր driver status-ը, թարմացումը կատարիր միայն վստահելի աղբյուրից։                              |
| Windows Registry      | Կենտրոնացված կարգավորումների տվյալների բազա է Windows-ի և ծրագրերի համար։ | `regedit`։ Նախքան փոփոխությունը export արա համապատասխան key-ը․ պատահական փոփոխություններ մի արա։      |
| Windows Updates       | Տեղադրում է անվտանգության և որակի թարմացումներ։                  | `Settings → Windows Update → Check for updates`։                                                               |

**Գործնական առաջադրանքներ**

- Գտիր Windows-ի edition-ը և build number-ը։
- Բացիր Device Manager, գտիր ցանցային ադապտերը և տես դրա driver-ի վիճակը։
- Բացիր Services և ուսումնասիրիր մի քանի ծառայություն՝ առանց դրանք անջատելու։
- Գտիր `C:\Windows`, `C:\Users` և `C:\ProgramData` պանակները։
- Բացիր Event Viewer և ծանոթացիր Windows Logs բաժիններին։

---

# Մոդուլ 2․ Users, Groups և Permissions

**Նպատակ․** կառավարել օգտատերերին և որոշել՝ ով ինչ գործողություն կարող է կատարել։

| Թեմա                              | Ինչ է և ինչի համար է                                                                                             | Որտեղ գտնել / ինչպես օգտագործել                                                                                       |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| User Account                      | Նույնականացնում է համակարգչից օգտվողին։                                                                          | `Settings → Accounts`; `Computer Management → Local Users and Groups` (հասանելի է համապատասխան Windows editions-ում)։ |
| Administrator և Standard User     | Administrator-ն ունի համակարգը կառավարելու բարձր իրավունքներ, Standard User-ը՝ սահմանափակ։                       | Ստեղծիր առանձին փորձնական հաշիվներ VM-ում և համեմատիր իրավունքները։                                                   |
| Local Account և Microsoft Account | Local account-ը տվյալ համակարգչի հաշիվ է, Microsoft account-ը կապված է Microsoft-ի online account-ի հետ։         | `Settings → Accounts`։                                                                                                |
| User Profile                      | Պահում է օգտատիրոջ անձնական կարգավորումները և տվյալները։                                                         | `C:\Users\<username>`; `System Properties → Advanced → User Profiles`։                                                |
| Local Groups                      | Միավորում են օգտատերերին՝ իրավունքները խմբով կառավարելու համար։                                                  | `Computer Management → Local Users and Groups → Groups`; `lusrmgr.msc`։                                               |
| UAC                               | Զգուշացնում կամ պահանջում է հաստատում այն գործողությունների համար, որոնք ադմինիստրատիվ իրավունքներ են պահանջում։ | `Control Panel → User Accounts → Change User Account Control settings`։                                               |
| NTFS Permissions                  | Սահմանում են՝ օգտատերը կամ խումբը ինչ կարող է անել ֆայլի/պանակի հետ։                                             | Folder → `Properties → Security → Advanced`։                                                                          |
| Share Permissions                 | Սահմանում են ցանցով հասանելի Shared Folder-ի թույլտվությունները։                                                 | Folder → `Properties → Sharing → Advanced Sharing → Permissions`։                                                     |
| Effective Access                  | Օգնում է հասկանալ՝ օգտատերը վերջնական արդյունքում ինչ իրավունք ունի՝ հաշվի առնելով խմբերը և ժառանգումը։          | `Properties → Security → Advanced → Effective Access`։                                                                |
| Password Policy                   | Սահմանում է գաղտնաբառի բարդության և ժամկետի կանոնները։                                                           | Local Security Policy (`secpol.msc`) կամ Domain GPO։                                                                  |

**Կարևոր տարբերություն․** ցանցով Shared Folder մուտք գործելիս կիրառվում են և՛ Share Permissions-ը, և՛ NTFS Permissions-ը։ Վերջնական հասանելիությունը որոշվում է դրանց համադրությամբ։

**Գործնական առաջադրանքներ**

- Ստեղծիր `LabUser` և `LabAdmin` հաշիվներ։
- Ստեղծիր `LabUsers` խումբ և ավելացրու `LabUser`-ին։
- Ստեղծիր `C:\LabShare` պանակ։
- Թույլ տուր միայն որոշակի խմբին կարդալ կամ փոփոխել պանակի բովանդակությունը։
- Ստուգիր հասանելիությունը՝ մուտք գործելով տարբեր հաշիվներով։

Օգտակար հրամաններ.

```cmd
whoami
whoami /groups
net user
net user LabUser *
net localgroup
```

PowerShell.

```powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group "Users"
```

---

# Մոդուլ 3․ Storage և File Management

**Նպատակ․** կառավարել սկավառակները, բաժինները, ծավալները և ֆայլերի պահպանումը։

| Թեմա                              | Ինչ է և ինչի համար է                                                                                                     | Որտեղ գտնել / ինչպես օգտագործել                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| HDD և SSD                         | Տվյալների պահպանման սարքեր են․ SSD-ն flash հիշողություն է օգտագործում, HDD-ն՝ պտտվող սկավառակներ։                        | `Task Manager → Performance → Disk`; `Device Manager → Disk drives`։                                           |
| Disk, Partition, Volume           | Disk-ը ֆիզիկական/վիրտուալ պահեստն է, Partition-ը՝ դրա բաժանումը, Volume-ը՝ Windows-ում օգտագործվող տրամաբանական պահեստը։ | `diskmgmt.msc` (Disk Management)։                                                                              |
| GPT և MBR                         | Սկավառակի partition table-ի տարբեր ձևաչափեր են։ GPT-ն ժամանակակից համակարգերում հիմնական ընտրությունն է։                 | Disk Management → Disk Properties → Volumes։                                                                   |
| NTFS permissions                  | Պաշտպանում են ֆայլերն ու պանակները։                                                                                      | Folder → Properties → Security։                                                                                |
| File Sharing                      | Թույլ է տալիս այլ համակարգիչներին ցանցով մուտք գործել պանակ։                                                             | Folder → Properties → Sharing։                                                                                 |
| BitLocker                         | Կոդավորում է սկավառակը՝ տվյալները պաշտպանելու համար։                                                                     | `Control Panel → BitLocker Drive Encryption` կամ Settings։ Հասանելիությունը կախված է Windows edition-ից։       |
| EFS                               | NTFS-ի ֆայլային կոդավորման հնարավորություն է՝ օգտատիրոջ վկայագրի հիման վրա։                                              | File/Folder → Properties → Advanced → Encrypt contents to secure data (եթե edition-ը և միջավայրը աջակցում են)։ |
| Disk Quotas                       | Սահմանափակում կամ վերահսկում է օգտատիրոջ սկավառակի օգտագործումը։                                                         | Drive → Properties → Quota։                                                                                    |
| Shadow Copies / Previous Versions | Կարող են թույլ տալ վերականգնել ֆայլի նախորդ տարբերակները, եթե համապատասխան պաշտպանությունը միացված է։                    | Folder → Properties → Previous Versions; Server-ում՝ Volume Shadow Copy կարգավորումներ։                        |
| Storage monitoring                | Օգնում է նկատել սկավառակի տարածքի սպառումը։                                                                              | Settings → System → Storage; File Explorer; PowerShell։                                                        |

**Գործնական առաջադրանքներ**

- Ստեղծիր լրացուցիչ virtual disk VM-ի համար։
- Disk Management-ով initialize արա, ստեղծիր volume և ձևաչափիր NTFS-ով։
- Ստեղծիր Shared Folder և կարգավորիր permissions-ը։
- Ստուգիր ազատ տարածքը և գրանցիր արդյունքը։

Օգտակար հրամաններ.

```powershell
Get-Disk
Get-Partition
Get-Volume
Get-PSDrive -PSProvider FileSystem
```

---

# Մոդուլ 4․ CMD և PowerShell

**Նպատակ․** կատարել կառավարում հրամանային տողով և ավտոմատացնել կրկնվող գործողությունները։

## 4.1 CMD-ի հիմնական հրամաններ

| Հրաման                                       | Ինչ է անում                                                                 | Երբ օգտագործել                                                                                                                            |
| -------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `ipconfig /all`                              | Ցույց է տալիս ցանցային ադապտերների IP կարգավորումները։                      | IP, DNS, DHCP և Gateway ստուգելիս։                                                                                                        |
| `ping <host>`                                | Ստուգում է ICMP հասանելիությունը։                                           | Ցանցային կապի նախնական ստուգում։ Ping-ի ձախողումը միշտ չէ, որ նշանակում է՝ ծառայությունն անհասանելի է․ ICMP-ն կարող է արգելափակված լինել։ |
| `tracert <host>`                             | Ցույց է տալիս դեպի նպատակակետ երթուղու միջանկյալ hop-երը։                   | Երթուղու խնդիրներ ուսումնասիրելիս։                                                                                                        |
| `nslookup <name>`                            | Հարցում է DNS-ին և ցույց տալիս անվան լուծման արդյունքը։                     | DNS խնդիրներ ստուգելիս։                                                                                                                   |
| `hostname`                                   | Ցույց է տալիս համակարգչի անունը։                                            | Համակարգիչը նույնականացնելիս։                                                                                                             |
| `whoami`                                     | Ցույց է տալիս ընթացիկ օգտատիրոջ ինքնությունը։                               | Հաշվի և համատեքստի ստուգման համար։                                                                                                        |
| `systeminfo`                                 | Ցույց է տալիս Windows-ի և սարքավորման մասին համակարգային տվյալներ։          | Սարքի մասին տեղեկություն հավաքելիս։                                                                                                       |
| `tasklist`                                   | Ցույց է տալիս աշխատող գործընթացները։                                        | Process-ներ ուսումնասիրելիս։                                                                                                              |
| `taskkill`                                   | Ավարտում է գործընթացը։                                                      | Միայն երբ հասկանում ես՝ ինչ գործընթաց ես կանգնեցնում։                                                                                     |
| `net user`                                   | Կառավարում/ցուցադրում է տեղային կամ հասանելի հաշիվները։                     | User account-ների հետ աշխատելիս։                                                                                                          |
| `net localgroup`                             | Ցույց է տալիս կամ կառավարում տեղային խմբերը։                                | Local group-ների կառավարման համար։                                                                                                        |
| `sfc /scannow`                               | Ստուգում և փորձում է վերականգնել Windows-ի պաշտպանված համակարգային ֆայլերը։ | Համակարգային ֆայլերի վնասման կասկածի դեպքում։                                                                                             |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Վերականգնում է Windows component store-ը։                                   | Windows image/component store խնդիրների դեպքում։                                                                                          |

## 4.2 PowerShell-ի հիմնական հրամաններ

| Հրաման                   | Ինչ է անում                            | Օգտագործում                                                            |
| ------------------------ | -------------------------------------- | ---------------------------------------------------------------------- |
| `Get-Help`               | Ցույց է տալիս հրամանի օգնությունը։     | `Get-Help Get-Service -Examples`                                       |
| `Get-Command`            | Գտնում է հասանելի հրամանները։          | `Get-Command *Net*`                                                    |
| `Get-ComputerInfo`       | Համակարգչի մասին տեղեկություն։         | OS և hardware տվյալներ։                                                |
| `Get-Service`            | Ցույց է տալիս ծառայությունները։        | `Get-Service`                                                          |
| `Start-Service`          | Գործարկում է ծառայություն։             | `Start-Service Spooler`                                                |
| `Stop-Service`           | Կանգնեցնում է ծառայություն։            | Միայն եթե անվտանգ է և թույլտվություն ունես։                            |
| `Restart-Service`        | Վերագործարկում է ծառայություն։         | `Restart-Service Spooler`՝ տպման խնդիրների լաբորատոր փորձարկման համար։ |
| `Get-Process`            | Ցույց է տալիս գործընթացները։           | `Get-Process`                                                          |
| `Get-LocalUser`          | Ցույց է տալիս տեղային հաշիվները։       | Local account audit։                                                   |
| `Get-NetIPConfiguration` | Ցույց է տալիս IP կարգավորումները։      | Network troubleshooting։                                               |
| `Get-NetIPAddress`       | Ցույց է տալիս IP հասցեները։            | Adapter/IP ստուգում։                                                   |
| `Get-WinEvent`           | Կարդում է Windows event log-երը։       | `Get-WinEvent -LogName System -MaxEvents 20`                           |
| `Get-ChildItem`          | Ցույց է տալիս պանակի պարունակությունը։ | Ֆայլերի որոնում/ուսումնասիրում։                                        |

**Գործնական առաջադրանքներ**

- Գտիր քո համակարգչի hostname-ը, IP-ն և DNS-ը։
- Գտիր `Spooler` ծառայությունը և ստուգիր վիճակը։
- Գտիր ամենաշատ հիշողություն օգտագործող գործընթացները։
- Կարդա վերջին 20 System event-երը։
- Ստեղծիր PowerShell script, որը ցույց կտա hostname-ը, ամսաթիվը, IP հասցեն և ազատ disk space-ը։

---

# Մոդուլ 5․ Windows Networking

**Նպատակ․** հասկանալ, թե ինչպես է Windows համակարգիչը միանում LAN-ին և Internet-ին։

| Թեմա                  | Ինչ է և ինչի համար է                                                         | Որտեղ գտնել / ինչպես օգտագործել                                                         |
| --------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Network Adapter / NIC | Համակարգչի Ethernet կամ Wi-Fi ցանցային ինտերֆեյսն է։                         | `Device Manager → Network adapters`; `ncpa.cpl`։                                        |
| Ethernet և Wi-Fi      | Ցանցին միանալու տարբեր տեխնոլոգիաներ են։                                     | Settings → Network & Internet։                                                          |
| IPv4 / IPv6           | Ցանցային հասցեավորման պրոտոկոլներ են։                                        | `ipconfig /all`; Adapter Properties։                                                    |
| IP Address            | Ցանցում ինտերֆեյսի հասցեն է, որով IP փաթեթները հասցեավորվում են։             | `ipconfig`; `Get-NetIPAddress`։                                                         |
| Subnet Mask / Prefix  | Որոշում է IP հասցեի ցանցային և host հատվածները։                              | `ipconfig /all`; սովորիր `/24` և այլ prefix-ների իմաստը։                                |
| Default Gateway       | Router-ի հասցեն է, որով սարքը հասնում է այլ ցանցերի։                         | `ipconfig`; `route print`։                                                              |
| DNS                   | Դոմեյն անունները լուծում է IP հասցեների։                                     | `nslookup`; `ipconfig /flushdns`։                                                       |
| DHCP                  | Ավտոմատ տրամադրում է IP և այլ network settings։                              | `ipconfig /release`, `ipconfig /renew`։                                                 |
| Static և Dynamic IP   | IP-ն կարող է ձեռքով կարգավորվել կամ DHCP-ով տրամադրվել։                      | Adapter → Properties → IPv4։                                                            |
| Network Discovery     | Թույլ է տալիս որոշ ցանցերում հայտնաբերել այլ սարքեր։                         | Control Panel → Network and Sharing Center → Advanced sharing settings։                 |
| Network Sharing       | Թույլ է տալիս ֆայլեր և տպիչներ հասանելի դարձնել ցանցով։                      | Advanced sharing settings; Folder/Printer Properties։                                   |
| Windows Firewall      | Կառավարում է inbound և outbound ցանցային կապերը։                             | `wf.msc`; Windows Security → Firewall & network protection։                             |
| VPN                   | Ստեղծում է պաշտպանված կապ հեռավոր ցանցի հետ։                                 | Settings → Network & Internet → VPN կամ կազմակերպության VPN client։                     |
| RDP                   | Թույլ է տալիս հեռակա աշխատել Windows համակարգչի/սերվերի desktop միջավայրում։ | `System Properties → Remote`; `mstsc`։ Միացրու միայն անվտանգ և թույլատրված միջավայրում։ |

Օգտակար հրամաններ.

```cmd
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
ping 192.168.1.1
tracert example.com
nslookup example.com
netstat -ano
route print
arp -a
```

**Troubleshooting-ի պարզ հերթականություն**

1. Ստուգիր՝ adapter-ը միացվա՞ծ է։
2. Ստուգիր IP հասցեն, Subnet Mask-ը, Gateway-ը և DNS-ը։
3. Ping արա `127.0.0.1`՝ տեղային TCP/IP stack-ի ստուգման համար։
4. Ping արա սեփական IP-ն։
5. Ping արա Default Gateway-ը։
6. Փորձիր հասնել հայտնի արտաքին IP-ի։
7. Կատարիր DNS lookup։
8. Եթե խնդիրը մնում է՝ ստուգիր firewall-ը, route-ը, adapter driver-ը և ISP/ցանցային սարքավորումները։

> Ping-ը և tracert-ը կարող են չստանալ պատասխան՝ ICMP filtering-ի պատճառով։ Մի եզրակացրու միայն մեկ թեստի հիման վրա։

---

# Մոդուլ 6․ Services, Processes և Performance

**Նպատակ․** կառավարել Windows-ի ֆոնային ծառայությունները և վերլուծել ռեսուրսների օգտագործումը։

| Թեմա                 | Ինչ է և ինչի համար է                                                     | Որտեղ գտնել / ինչպես օգտագործել                                                 |
| -------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Process              | Աշխատող ծրագրի օրինակն է՝ իր հիշողությամբ և ռեսուրսներով։                | Task Manager → Processes/Details; `Get-Process`։                                |
| Thread               | Process-ի ներսում կատարվող աշխատանքի կատարման միավոր է։                  | Task Manager → Details; ավելի խորքային ուսումնասիրություն՝ Process Explorer-ով։ |
| Windows Service      | Ֆոնային բաղադրիչ է, որը կարող է աշխատել առանց օգտատիրոջ բացած պատուհանի։ | `services.msc`; `Get-Service`։                                                  |
| Startup Type         | Որոշում է՝ ծառայությունը ինչպես է մեկնարկում։                            | Services → Properties։                                                          |
| Service Dependencies | Ցույց են տալիս՝ որ ծառայություններից է կախված տվյալ ծառայությունը։       | Services → Properties → Dependencies։                                           |
| Task Scheduler       | Ժամանակացույցով կամ event-ով առաջադրանք է գործարկում։                    | `taskschd.msc`։                                                                 |
| Startup Apps         | Մուտքի ժամանակ մեկնարկող ծրագրերն են։                                    | Task Manager → Startup apps; Settings → Apps → Startup։                         |
| Resource Monitor     | Ցույց է տալիս CPU, Memory, Disk և Network օգտագործումը։                  | `resmon`։                                                                       |
| Performance Monitor  | Հավաքում և ցուցադրում է performance counters։                            | `perfmon`։                                                                      |
| Event Viewer         | Գրանցում է Windows-ի, ծրագրերի և անվտանգության իրադարձությունները։       | `eventvwr.msc`։                                                                 |

**Գործնական առաջադրանքներ**

- Գտիր `Print Spooler` ծառայությունը։
- Ստուգիր դրա Status-ը և Startup Type-ը։
- Լաբորատոր VM-ում կանգնեցրու և վերագործարկիր ծառայությունը։
- Ստեղծիր Task Scheduler առաջադրանք, որը բացում է Notepad-ը։
- Event Viewer-ում գտիր System և Application log-երի Error/Warning իրադարձությունները։

Օգտակար PowerShell.

```powershell
Get-Service
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-WinEvent -LogName System -MaxEvents 50
Restart-Service Spooler
```

---

# Մոդուլ 7․ Windows Security և Troubleshooting

**Նպատակ․** պաշտպանել համակարգը և մեթոդական ձևով գտնել խնդիրների պատճառները։

| Թեմա                         | Ինչ է և ինչի համար է                                                                    | Որտեղ գտնել / ինչպես օգտագործել                                      |
| ---------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Microsoft Defender Antivirus | Պաշտպանում է վնասակար ծրագրերից։                                                        | Windows Security → Virus & threat protection։                        |
| Windows Firewall             | Կառավարում է ցանցային կապերի թույլտվությունները։                                        | `wf.msc`։                                                            |
| UAC                          | Սահմանափակում է առանց հաստատման բարձր իրավունքներով գործողությունները։                  | User Account Control settings։                                       |
| Local Security Policy        | Կառավարում է որոշ տեղային անվտանգության կանոններ։                                       | `secpol.msc`՝ եթե Windows edition-ը աջակցում է։                      |
| Authentication               | Ստուգում է՝ ով է փորձում մուտք գործել։                                                  | Windows sign-in, Event Viewer Security log, Domain-ում՝ AD/Kerberos։ |
| Authorization                | Որոշում է՝ հաստատված օգտատերը ինչ ռեսուրսների հասանելիություն ունի։                     | NTFS/Share permissions, groups, GPO։                                 |
| Safe Mode                    | Բեռնում է Windows-ը նվազագույն անհրաժեշտ բաղադրիչներով՝ troubleshooting-ի համար։        | Windows Recovery Environment → Startup Settings։                     |
| Windows Recovery Environment | Վերականգնման գործիքների միջավայր է։                                                     | Settings → System → Recovery → Advanced startup։                     |
| System Restore               | Կարող է վերադարձնել համակարգային կարգավորումների նախկին վիճակը restore point-ի միջոցով։ | `rstrui.exe`։                                                        |
| Startup Repair               | Փորձում է ուղղել Windows-ի մեկնարկի որոշ խնդիրներ։                                      | Windows Recovery Environment → Troubleshoot։                         |
| BSOD                         | Կրիտիկական system error է, որի դեպքում Windows-ը կանգնեցնում է աշխատանքը։               | Ստուգիր Stop Code-ը, minidump-ը, driver-ները և Event Viewer-ը։       |
| SFC / DISM                   | Ստուգում և վերականգնում են Windows-ի համակարգային ֆայլերն ու component store-ը։         | Elevated CMD/PowerShell։                                             |

**Troubleshooting-ի սցենարներ**

- Համակարգիչը դանդաղ է աշխատում։
- Օգտատերը չի կարողանում մուտք գործել։
- Ծրագիրը չի բացվում։
- Printer-ը չի տպում։
- Համակարգիչը չի միանում ցանցին։
- Disk-ը լցվել է։
- Windows Update-ը ձախողվում է։
- Service-ը չի մեկնարկում։
- Օգտատերը չունի պանակ մուտք գործելու իրավունք։
- Համակարգիչը հաճախ վերագործարկվում է կամ ցույց է տալիս BSOD։

Յուրաքանչյուր խնդրի համար գրանցիր՝ **Symptom → Scope → Evidence → Root Cause → Fix → Verification**։

---

# Մոդուլ 8․ Backup, Recovery և Updates

**Նպատակ․** պաշտպանել տվյալները և վերականգնել համակարգը կամ ֆայլերը խափանումից հետո։

| Թեմա                    | Ինչ է և ինչի համար է                                                                                                          | Որտեղ գտնել / ինչպես օգտագործել                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Backup                  | Տվյալների առանձին պատճեն է՝ կորուստից վերականգնվելու համար։                                                                   | Windows backup գործիքներ կամ կազմակերպության backup լուծում։                                                    |
| File History            | Կարող է պահպանել անձնական ֆայլերի տարբերակները։                                                                               | Control Panel → File History (հասանելիությունը կախված է Windows տարբերակից)։                                    |
| System Image            | Համակարգի ծավալների պատճեն է՝ ամբողջ համակարգը վերականգնելու համար։                                                           | Կիրառիր աջակցվող imaging/backup գործիք։                                                                         |
| System State Backup     | Windows Server-ի կարևոր համակարգային բաղադրիչների backup է։                                                                   | Windows Server Backup կամ համատեղելի backup լուծում։                                                            |
| Windows Server Backup   | Server-ի backup/restore հնարավորությունն է։                                                                                   | Server Manager → Add Roles and Features → Features → Windows Server Backup։                                     |
| Restore                 | Backup-ից տվյալների կամ համակարգի վերականգնումն է։                                                                            | Backup ծրագրի Restore workflow։                                                                                 |
| Windows Update          | Տեղադրում է Windows-ի թարմացումները։                                                                                          | Settings → Windows Update։                                                                                      |
| WSUS                    | Կազմակերպությանը թույլ է տալիս կենտրոնացված կառավարել Windows և այլ Microsoft product updates-ը՝ աջակցվող տարբերակների համար։ | Windows Server-ում WSUS role և համապատասխան client policy-ներ։ Նախ ստուգիր ընթացիկ արտադրանքի support status-ը։ |
| Update rings / policies | Սահմանում են՝ երբ և ինչպես են թարմացումները տեղադրվում։                                                                       | Group Policy կամ համապատասխան endpoint management լուծում։                                                      |

**Գործնական առաջադրանքներ**

- Պահպանիր VM snapshot։
- Ստեղծիր փորձնական ֆայլ և backup արա։
- Ջնջիր ֆայլը և վերականգնիր backup-ից։
- Ուսումնասիրիր Windows Update history-ն։
- Server VM-ում տեղադրիր Windows Server Backup feature-ը և կատարիր փորձնական backup/restore։

> Backup-ը հաջողված է համարվում ոչ միայն այն ժամանակ, երբ պատճենը ստեղծվել է, այլ երբ վերականգնումը փորձարկվել և ստուգվել է։

---

# Մոդուլ 9․ Windows Server Fundamentals

**Նպատակ․** տեղադրել և կառավարել Windows Server միջավայր։

| Թեմա                 | Ինչ է և ինչի համար է                                                                              | Որտեղ գտնել / ինչպես օգտագործել                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Windows Server       | Server օպերացիոն համակարգ է՝ կազմակերպության ծառայություններ և ենթակառուցվածք աշխատեցնելու համար։ | Տեղադրիր լաբորատոր VM-ում։                                                      |
| Server Editions      | Standard և Datacenter տարբերակները տարբեր լիցենզավորման և հնարավորությունների փաթեթներ ունեն։     | Ստուգիր Microsoft-ի ընթացիկ edition comparison-ը։                               |
| Server Core          | Windows Server-ի նվազագույն տեղադրման տարբերակն է՝ առանց ամբողջական desktop GUI-ի։                | Տեղադրման ընթացքում ընտրիր համապատասխան տարբերակը։                              |
| Desktop Experience   | Server-ի GUI տարբերակն է՝ գրաֆիկական կառավարման միջավայրով։                                       | Տեղադրման ընթացքում ընտրիր Desktop Experience։                                  |
| Server Manager       | Կառավարում է տեղային և ավելացված սերվերների roles/features-ը։                                     | Start → Server Manager։                                                         |
| Roles և Features     | Role-ը սերվերի հիմնական գործառույթն է, Feature-ը՝ լրացուցիչ հնարավորություն։                      | Server Manager → Manage → Add Roles and Features։                               |
| Windows Admin Center | Browser-based կառավարման գործիք է Windows Server և Windows համակարգերի համար։                     | Տեղադրիր Microsoft-ի պաշտոնական աղբյուրից և կարգավորիր անվտանգ հասանելիություն։ |
| RSAT                 | Remote Server Administration Tools՝ հեռակա AD, DNS, DHCP և այլ կառավարման կոնսոլների համար։       | Windows Features կամ Microsoft-ի պաշտոնական RSAT հրահանգներ։                    |
| Remote Management    | Թույլ է տալիս կառավարել սերվերը հեռակա կարգով։                                                    | PowerShell Remoting, Server Manager, Windows Admin Center։                      |
| Server Configuration | Hostname, IP, time zone, updates, remote access և այլ սկզբնական կարգավորումներ։                   | Server Manager → Local Server կամ `sconfig` (համապատասխան տեղադրման դեպքում)։   |

**Գործնական առաջադրանքներ**

- Ստեղծիր Windows Server VM։
- Սահմանիր hostname՝ օրինակ `LAB-DC01`։
- Տուր Static IP՝ օրինակ `192.168.10.10/24`։
- Կարգավորիր time zone-ը և updates-ը։
- Ուսումնասիրիր Server Manager-ը։
- Տեղադրիր և հեռացրու փորձնական Role/Feature։

---

# Մոդուլ 10․ Active Directory և Group Policy

**Նպատակ․** կենտրոնացված կառավարել կազմակերպության օգտատերերին, համակարգիչներին և անվտանգության կանոնները։

| Թեմա                      | Ինչ է և ինչի համար է                                                                               | Որտեղ գտնել / ինչպես օգտագործել                                                 |
| ------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Active Directory (AD)     | Directory service է՝ կազմակերպության օգտատերերի, համակարգիչների և այլ օբյեկտների կառավարման համար։ | Server Manager → Add Roles and Features → AD DS։                                |
| AD DS                     | Windows Server-ի Active Directory Domain Services role-ն է։                                        | Server Manager → AD DS։                                                         |
| Domain                    | Կենտրոնացված կառավարման և նույնականացման վարչական միջավայր է։                                      | AD DS տեղադրումից հետո ստեղծիր lab domain։                                      |
| Domain Controller (DC)    | Սերվեր է, որը սպասարկում է domain authentication-ը և AD տվյալները։                                 | Server Manager → AD DS; `Active Directory Users and Computers`։                 |
| Forest և Tree             | AD-ի տրամաբանական կառուցվածքի բաղադրիչներ են։                                                      | Սովորիր forest/domain trust և namespace հասկացությունները։                      |
| Organizational Unit (OU)  | AD օբյեկտները կազմակերպելու և GPO-ն թիրախավորելու կոնտեյներ է։                                     | `dsa.msc` → domain → New → Organizational Unit։                                 |
| Users և Groups            | Domain հաշիվներն ու խմբերն են։                                                                     | Active Directory Users and Computers (`dsa.msc`)։                               |
| Security Groups           | Օգտագործվում են իրավունքներ և հասանելիություն խմբով տրամադրելու համար։                             | ADUC → New → Group։                                                             |
| Domain Join               | Client համակարգիչը միացնում է domain-ին։                                                           | Windows Settings → System → About → Domain or workgroup; կամ System Properties։ |
| Group Policy Object (GPO) | Կենտրոնացված կանոնների փաթեթ է՝ user/computer կարգավորումների համար։                               | Group Policy Management (`gpmc.msc`)։                                           |
| Group Policy processing   | Սահմանում է՝ ինչպես են GPO-ները կիրառվում և ժառանգվում։                                            | `gpresult /r`, `gpresult /h report.html`, `gpupdate /force`։                    |
| LDAP                      | Directory տվյալներին հասնելու պրոտոկոլ է։                                                          | Սովորիր AD-ի հետ կապը և LDAP query-ի հիմունքները։                               |
| Kerberos                  | Domain միջավայրում տարածված authentication պրոտոկոլ է։                                             | Ուսումնասիրիր ticket-ների գաղափարը և time synchronization-ի կարևորությունը։     |
| FSMO Roles                | AD-ում որոշակի եզակի գործառույթներ սպասարկող դերեր են։                                             | PowerShell՝ `netdom query fsmo`։                                                |
| AD Replication            | Domain Controller-ների միջև directory փոփոխությունների տարածումն է։                                | `repadmin /replsummary`; `repadmin /showrepl`։                                  |

**Գործնական առաջադրանքներ**

- Տեղադրիր AD DS role-ը և promote արա սերվերը Domain Controller։
- Ստեղծիր լաբորատոր domain, օրինակ՝ `corp.test`։
- Ստեղծիր `Users`, `Computers`, `Servers` OU-ներ։
- Ստեղծիր փորձնական օգտատերեր և Security Groups։
- Միացրու Windows 11 VM-ը domain-ին։
- Ստեղծիր GPO, որը սահմանում է անվտանգ և պարզ փորձնական կարգավորում։
- Ստուգիր GPO-ի կիրառումը `gpresult`-ով։
- Փորձարկիր user-ի անջատումը և գաղտնաբառի reset-ը։

> Օգտագործիր լաբորատոր domain անուն, որը իրական կազմակերպության հանրային domain-ի հետ չի շփոթվի։ Production AD-ում փոփոխություններ կատարելուց առաջ պետք է հասկանալ replication-ը, DNS-ը, backup-ը և rollback-ի պլանը։

---

# Մոդուլ 11․ Windows Server Networking Services

**Նպատակ․** Windows Server-ով տրամադրել ցանցի հիմնական ծառայությունները։

## DNS Server

| Թեմա                | Ինչ է և ինչի համար է                              | Որտեղ գտնել / ինչպես օգտագործել                       |
| ------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| DNS Server Role     | Սպասարկում է DNS հարցումները։                     | Server Manager → Add Roles and Features → DNS Server։ |
| DNS Zone            | Պարունակում է որոշակի DNS namespace-ի records-ը։  | DNS Manager (`dnsmgmt.msc`)։                          |
| Forward Lookup Zone | Անունից ստանում է IP հասցե։                       | DNS Manager → Forward Lookup Zones։                   |
| Reverse Lookup Zone | IP հասցեից ստանում է անուն՝ PTR record-ի միջոցով։ | DNS Manager → Reverse Lookup Zones։                   |
| A / AAAA Record     | Անունը կապում է IPv4 / IPv6 հասցեի հետ։           | DNS Manager → Zone → New Host։                        |
| CNAME               | Ստեղծում է այլ DNS անունի alias։                  | DNS Manager → New Alias։                              |
| MX                  | Նշում է mail server-ի հասցեն։                     | DNS Manager → New Mail Exchanger։                     |
| PTR                 | Reverse DNS record է։                             | Reverse Lookup Zone։                                  |
| DNS Forwarder       | DNS հարցումները փոխանցում է այլ DNS resolver-ի։   | DNS Manager → Server Properties → Forwarders։         |

## DHCP Server

| Թեմա             | Ինչ է և ինչի համար է                                           | Որտեղ գտնել / ինչպես օգտագործել                        |
| ---------------- | -------------------------------------------------------------- | ------------------------------------------------------ |
| DHCP Server Role | Client-ներին ավտոմատ տալիս է IP կարգավորումներ։                | Server Manager → Add Roles and Features → DHCP Server։ |
| DHCP Scope       | Սահմանում է տրամադրվող IP հասցեների միջակայքը։                 | DHCP Manager (`dhcpmgmt.msc`) → IPv4 → New Scope։      |
| DHCP Exclusion   | Բացառում է որոշ հասցեներ տրամադրվող միջակայքից։                | Scope → Address Pool։                                  |
| DHCP Reservation | Որոշակի client-ի MAC/Client ID-ին ամրագրում է նույն IP-ն։      | Scope → Reservations → New Reservation։                |
| DHCP Lease       | Հասցեի ժամանակավոր տրամադրման ժամկետն է։                       | DHCP Manager → Address Leases։                         |
| DHCP Options     | Տրամադրում են լրացուցիչ կարգավորումներ, օրինակ՝ Gateway և DNS։ | Scope Options կամ Server Options։                      |

**Գործնական առաջադրանքներ**

- Տեղադրիր DNS role-ը և ստեղծիր Forward Lookup Zone։
- Ստեղծիր A record՝ `filesrv.corp.test`։
- Ստուգիր `nslookup filesrv.corp.test` հրամանով։
- Տեղադրիր DHCP role-ը և ստեղծիր փոքր scope՝ միայն lab ցանցի համար։
- Սահմանիր Router/Gateway և DNS options։
- Client VM-ում կատարիր `ipconfig /release` և `ipconfig /renew`։
- Ստուգիր DHCP lease-ը և DNS registration-ը։

**Կարևոր․** Domain Controller-ի և Domain Client-ների համար DNS-ը կարևոր կախվածություն է։ AD domain-ի client-ները պետք է օգտագործեն համապատասխան ներքին AD DNS-ը, ոչ թե ուղղակի հանրային DNS resolver-ը որպես իրենց միակ DNS։

---

# Մոդուլ 12․ Enterprise Windows Administration

**Նպատակ․** կառավարել կազմակերպության ֆայլային, տպման, վիրտուալացման, monitoring և անվտանգության ենթակառուցվածքը։

## 12.1 File Server

| Թեմա                     | Ինչ է և ինչի համար է                                                       | Որտեղ գտնել / ինչպես օգտագործել                        |
| ------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| File Server Role         | Սերվերից ցանցային ֆայլերի հասանելիություն է տրամադրում։                    | Server Manager → File and Storage Services։            |
| Shared Folders           | Թույլ է տալիս օգտատերերին ցանցով աշխատել ընդհանուր պանակների հետ։          | Server Manager → File and Storage Services → Shares։   |
| NTFS և Share Permissions | Միասին որոշում են ցանցային պանակի հասանելիությունը։                        | Folder Properties → Sharing և Security։                |
| Access-Based Enumeration | Օգտատիրոջը ցույց է տալիս միայն այն պանակները, որոնց հասանելիությունն ունի։ | File Server share settings։                            |
| FSRM                     | Կառավարում է file screening-ը, quotas-ը և storage reporting-ը։             | Add Roles and Features → File Server Resource Manager։ |

## 12.2 Print Server

| Թեմա                       | Ինչ է և ինչի համար է                                       | Որտեղ գտնել / ինչպես օգտագործել                                  |
| -------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------- |
| Print Server               | Կենտրոնացնում է ցանցային տպիչների կառավարումը։             | Server Manager → Print and Document Services։                    |
| Print Management           | Կառավարում է printers, drivers, ports և queues։            | `printmanagement.msc`։                                           |
| Printer Driver             | Windows-ին թույլ է տալիս հաղորդակցվել տպիչի հետ։           | Print Server Properties → Drivers կամ Device Manager։            |
| Print Spooler              | Կառավարում է տպման հերթը։                                  | `services.msc` → Print Spooler։                                  |
| Printer Deployment via GPO | Թույլ է տալիս domain client-ներին ավտոմատ միացնել տպիչներ։ | Group Policy Management և համապատասխան printer deployment մեթոդ։ |

## 12.3 Virtualization

| Թեմա            | Ինչ է և ինչի համար է                                         | Որտեղ գտնել / ինչպես օգտագործել                                                              |
| --------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Hyper-V         | Microsoft-ի virtualization platform-ն է։                     | Server Manager → Add Roles and Features → Hyper-V (համատեղելի hardware/edition պահանջներով)։ |
| Virtual Machine | Ծրագրային միջավայրում աշխատող առանձին համակարգիչ է։          | Hyper-V Manager (`virtmgmt.msc`)։                                                            |
| Virtual Switch  | VM-երին կապում է միմյանց, host-ին կամ արտաքին ցանցին։        | Hyper-V Manager → Virtual Switch Manager։                                                    |
| Virtual Disk    | VM-ի վիրտուալ պահեստն է, օրինակ՝ VHDX։                       | Hyper-V Manager → VM Settings → SCSI Controller։                                             |
| Checkpoint      | VM-ի վիճակի վերադարձի կետ է՝ լաբորատոր փորձարկումների համար։ | Hyper-V Manager → Checkpoints։                                                               |
| VM Backup       | Պաշտպանում է VM-ի տվյալներն ու վիճակը։                       | Hyper-V-aware backup լուծում։ Checkpoint-ը backup-ի փոխարինում չէ։                           |

## 12.4 Monitoring

| Թեմա                 | Ինչ է և ինչի համար է                                                                            | Որտեղ գտնել / ինչպես օգտագործել                                             |
| -------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Event Viewer         | Գրանցում է համակարգի և ծրագրերի իրադարձությունները։                                             | `eventvwr.msc`։                                                             |
| Performance Monitor  | Հետևում է performance counters-ին։                                                              | `perfmon`։                                                                  |
| Resource Monitor     | Ցույց է տալիս ընթացիկ ռեսուրսների օգտագործումը։                                                 | `resmon`։                                                                   |
| Windows Admin Center | Կենտրոնացված web-based կառավարման միջավայր է։                                                   | Տեղադրիր և կարգավորիր հասանելիությունը։                                     |
| Zabbix               | Արտաքին monitoring համակարգ է՝ server availability, CPU, RAM, disk և services դիտարկելու համար։ | Zabbix Server/Web UI և Windows Agent՝ ըստ կազմակերպության ճարտարապետության։ |
| Alerts               | Տեղեկացնում են շեմերի կամ խափանումների մասին։                                                   | Կարգավորիր monitoring համակարգում՝ փորձարկելով false positive-ները։         |

## 12.5 Security

- **Least Privilege** — օգտատիրոջը տրամադրիր միայն իր աշխատանքի համար անհրաժեշտ իրավունքները։
- **Windows Defender** — endpoint պաշտպանություն։
- **Firewall Rules** — վերահսկում են ցանցային կապերը։
- **Security Baselines** — Microsoft-ի առաջարկվող անվտանգության կարգավորումների հիմքեր։
- **LAPS** — կառավարում է տեղային Administrator հաշիվների գաղտնաբառերը՝ աջակցվող Windows/AD միջավայրերում։
- **Auditing** — գրանցում է անվտանգության կարևոր գործողությունները։
- **MFA** — բազմագործոն նույնականացում՝ աջակցվող identity համակարգերում։

Գտնելու տեղերը՝ Windows Security, `wf.msc`, Local Security Policy (`secpol.msc`), Group Policy Management (`gpmc.msc`) և կազմակերպության identity/security գործիքները։

## 12.6 Backup և Disaster Recovery

- **System State Backup** — պաշտպանում է Windows Server-ի կարևոր համակարգային վիճակը։
- **Bare Metal Recovery** — ամբողջ սերվերը վերականգնելու մեթոդ է։
- **Backup Scheduling** — պլանավորված backup աշխատանքներ։
- **Restore Testing** — պարբերաբար ստուգում է, որ backup-ից վերականգնումն աշխատում է։
- **Disaster Recovery Plan** — սահմանում է՝ ինչպես վերականգնել ծառայությունները խոշոր խափանումից հետո։

**Գործնական առաջադրանքներ**

- Ստեղծիր File Server share և փորձարկիր access-ը տարբեր domain user-ներով։
- Տեղադրիր Print Server role-ը լաբորատոր միջավայրում կամ ուսումնասիրիր Print Management-ը։
- Ստեղծիր Hyper-V VM, եթե hardware-ը աջակցում է։
- Միացրու Zabbix monitoring-ը փորձնական Windows Server-ի համար։
- Ստեղծիր backup և կատարիր restore test։
- Փորձարկիր, թե ինչպես ես գտնում և բացատրում Event Viewer-ի error-ը։

---

# Վերջնական Capstone Project․ փոքր կազմակերպության Windows ենթակառուցվածք

Այս նախագիծը պետք է միավորի սովորած թեմաները։

## Ցանցի օրինակ

```text
                 Internet (optional)
                         |
                    Lab Router
                         |
                  Lab Network
                  192.168.10.0/24
                         |
              +----------+----------+
              |                     |
        Windows Server          Windows Client
        LAB-DC01                LAB-PC01
        192.168.10.10           DHCP address
              |
       +------+------+
       |             |
    AD DS           DNS
       |
    DHCP (optional lab role)
       |
    File Share
```

Լաբորատոր պայմաններում կարող ես DHCP-ն աշխատեցնել Windows Server-ից։ Եթե իրական router-ը նույնպես DHCP է տրամադրում, համոզվիր, որ նույն broadcast domain-ում երկու DHCP server պատահաբար չեն մրցում։

## Նախագծի առաջադրանքները

- [ ] Տեղադրել Windows Server։
- [ ] Սահմանել hostname և Static IP։
- [ ] Տեղադրել AD DS։
- [ ] Ստեղծել `corp.test` lab domain։
- [ ] Ստեղծել OU-ներ՝ `Users`, `Computers`, `Servers`։
- [ ] Ստեղծել առնվազն 5 փորձնական User։
- [ ] Ստեղծել Security Groups։
- [ ] Միացնել Windows Client-ը domain-ին։
- [ ] Կարգավորել DNS Zone և records։
- [ ] Կարգավորել DHCP Scope՝ բացառելով static հասցեները։
- [ ] Ստեղծել GPO և ստուգել դրա կիրառումը։
- [ ] Ստեղծել File Server share։
- [ ] Կարգավորել NTFS և Share Permissions։
- [ ] Ուսումնասիրել Print Management-ը։
- [ ] Կատարել Backup և Restore։
- [ ] Կարգավորել monitoring։
- [ ] Գրանցել troubleshooting-ի առնվազն 5 սցենար և դրանց լուծումները։

---

# Ուսման առաջարկվող հերթականությունն ու ժամանակացույցը

Սա մոտավոր պլան է՝ օրական 1.5–2 ժամ սովորելու և գործնական աշխատանք կատարելու դեպքում։ Ժամանակը կարող է փոխվել՝ կախված նախնական գիտելիքներից և լաբորատոր աշխատանքի բարդությունից։

| Շաբաթներ | Թեմաներ                                          |
| -------- | ------------------------------------------------ |
| 1        | Windows Fundamentals                             |
| 2        | Users, Groups, Permissions, Storage              |
| 3–4      | CMD, PowerShell, Networking                      |
| 5–6      | Services, Performance, Security, Troubleshooting |
| 7        | Backup, Recovery, Updates                        |
| 8        | Windows Server Fundamentals                      |
| 9–10     | Active Directory և Group Policy                  |
| 11       | DNS և DHCP                                       |
| 12       | File Server, Print Server, Virtualization        |
| 13       | Monitoring, Security, Backup և Capstone          |

---

# Ինքնագնահատում․ ե՞րբ եմ պատրաստ Junior Windows Administrator աշխատանքի համար

Մի գնահատիր քեզ միայն նրանով, որ թեմայի մասին տեսանյութ ես դիտել։ Նշիր թեման որպես ավարտված միայն այն ժամանակ, երբ կարողանում ես ինքնուրույն կատարել առաջադրանքը և բացատրել արդյունքը։

## Windows Client

- [ ] Գիտեմ Windows-ի հիմնական կառուցվածքը։
- [ ] Կարողանում եմ կառավարել local users և groups։
- [ ] Հասկանում եմ NTFS և Share Permissions-ը։
- [ ] Կարողանում եմ ստուգել և կարգավորել IP/DNS/Gateway։
- [ ] Տիրապետում եմ CMD-ի և PowerShell-ի հիմնական հրամաններին։
- [ ] Կարողանում եմ կառավարել Services և Processes։
- [ ] Կարողանում եմ օգտագործել Event Viewer։
- [ ] Կարողանում եմ լուծել տարածված Windows խնդիրներ։

## Windows Server

- [ ] Կարողանում եմ տեղադրել և սկզբնական կարգավորել Windows Server։
- [ ] Հասկանում եմ Server Roles և Features։
- [ ] Կարողանում եմ տեղադրել և կառավարել AD DS։
- [ ] Կարողանում եմ կառավարել Domain Users, Groups և OU-ներ։
- [ ] Կարողանում եմ ստեղծել և troubleshoot անել GPO։
- [ ] Հասկանում եմ DNS և DHCP ծառայությունները։
- [ ] Կարողանում եմ ստեղծել և կառավարել File Share։
- [ ] Հասկանում եմ Print Server-ի աշխատանքը։
- [ ] Կարողանում եմ կատարել Backup և Restore։
- [ ] Կարողանում եմ ուսումնասիրել logs և monitoring տվյալները։

**Իրատեսական գնահատում․** այս checklist-ի ավարտը լավ հիմք է Junior Windows Administrator կամ Junior System Administrator աշխատանքի համար, բայց ինքնին աշխատանքի պատրաստ լինելը չի երաշխավորում։ Կարևոր են նաև իրական միջավայրում վերահսկվող փորձը, փաստաթղթավորումը, անվտանգ փոփոխությունները և խնդիրների ինքնուրույն ախտորոշումը։

---

# Օգտակար պաշտոնական ռեսուրսներ

Սկսիր Microsoft Learn-ից և Microsoft-ի պաշտոնական փաստաթղթերից։ Տարբերակների և հնարավորությունների մանրամասները կարող են փոխվել, ուստի միշտ ստուգիր տվյալ Windows/Windows Server տարբերակի համապատասխանությունը։

- [Microsoft Learn](https://learn.microsoft.com/)
- [Windows documentation](https://learn.microsoft.com/windows/)
- [Windows Server documentation](https://learn.microsoft.com/windows-server/)
- [PowerShell documentation](https://learn.microsoft.com/powershell/)
- [Active Directory Domain Services overview](https://learn.microsoft.com/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Group Policy documentation](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [DNS documentation](https://learn.microsoft.com/windows-server/networking/dns/dns-top)
- [DHCP documentation](https://learn.microsoft.com/windows-server/networking/technologies/dhcp/dhcp-top)

## Ինչպես օգտագործել README-ն

- Ամեն օր ընտրիր մեկ կամ երկու փոքր թեմա։
- Կարդա բացատրությունը և ուսումնասիրիր գործիքի գտնվելու վայրը։
- Կատարիր լաբորատոր աշխատանքը։
- Գրանցիր արդյունքը և խնդիրները։
- Checklist-ում նշիր միայն այն, ինչ իրականում կարողանում ես անել։
- Ամեն շաբաթ կրկնիր նախորդ թեմաները՝ առանց հրահանգներին նայելու։

**Վերջնական նպատակ՝** կարողանալ տեղադրել, կարգավորել, կառավարել և troubleshoot անել Windows Client և Windows Server միջավայր՝ հասկանալով ոչ միայն ինչ հրաման ես կատարում, այլ նաև ինչու։
