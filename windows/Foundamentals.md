# Windows IT Support → Junior System Administrator

## Windows 11-ից մինչև Windows Server․ ուսումնական հերթականություն

**Նպատակ:** սովորել Windows-ի միջավայրը, կառավարման գործիքները,
օգտատերերի և ֆայլերի իրավունքները, պահեստավորումը, ցանցային
կարգավորումները և troubleshooting-ը։ Դրանից հետո անցնել Windows Server-ի
հիմնական ծառայություններին։

**Ուսումնասիրության ձևաչափ:** օրական մոտ 1.5--2 ժամ՝ տեսություն +
գործնական աշխատանք + իրական իրավիճակների վերլուծություն։

> Կարևոր․ սկզբում ուսումնասիրիր կարգավորումները՝ առանց պատահական
> փոփոխություններ անելու։ Registry, Disk Management, Services, Firewall
> և Security Policy բաժիններում փոփոխություններ արա միայն այն ժամանակ,
> երբ հասկանում ես դրանց ազդեցությունը։ Լաբորատոր փորձերի համար
> նախընտրիր VirtualBox-ի VM-երը։

------------------------------------------------------------------------

## Ինչպես օգտագործել այս README-ն

Յուրաքանչյուր թեմայի համար պահպանիր այս հերթականությունը.

1.  **Հասկացիր՝ ինչ է դա և ինչ խնդիր է լուծում։**
2.  **Գտիր Windows-ում նշված տեղը կամ գործիքը։**
3.  **Ուսումնասիրիր հիմնական բաժինները։**
4.  **Կատարիր գործնական առաջադրանքը։**
5.  **Փորձիր բացատրել՝ իրական IT Support-ի որ խնդրի ժամանակ կօգտագործես
    դա։**
6.  **Նշիր՝ ինչն արդեն կարողանում ես անել ինքնուրույն։**

### Առաջընթացի նշումներ

-   [ ] Փուլ 1 --- Windows Fundamentals
-   [ ] Փուլ 2 --- Windows Management Tools
-   [ ] Փուլ 3 --- Users, Groups և Permissions
-   [ ] Փուլ 4 --- Storage և File Management
-   [ ] Փուլ 5 --- Windows Networking
-   [ ] Փուլ 6 --- Windows Troubleshooting
-   [ ] Փուլ 7 --- CMD և PowerShell
-   [ ] Փուլ 8 --- Windows Server Fundamentals

------------------------------------------------------------------------

# Փուլ 1․ Windows Operating System Fundamentals

**Մոտավոր տևողություն՝ 3--4 օր**

**Նպատակ:** հասկանալ Windows-ի դերը, կառուցվածքը, բեռնումը, ֆայլային
համակարգը և հիմնական բաղադրիչները։

  ------------------------------------------------------------------------------------
  Հերթ              Թեմա              Ինչ պետք է հասկանաս  Որտեղ նայել / ինչ բացել
  ----------------- ----------------- -------------------- ---------------------------
  1                 Operating System  Ինչ է OS-ը, ինչ է    Տեսականորեն ուսումնասիրիր
                    (OS)              կառավարում՝ CPU,     OS-ի դերը, համեմատիր
                                      RAM, սկավառակ,       Windows-ը Linux-ի հետ
                                      ծրագրեր, սարքեր և    
                                      օգտատերեր            

  2                 Windows Editions  Windows 11 Home, Pro `Win + R` → `winver`;
                                      և Enterprise         Settings → System → About
                                      տարբերությունների    
                                      հիմնական գաղափարը    

  3                 Windows           Kernel, drivers,     Task Manager, Services,
                    Architecture      services և user-mode Device Manager
                                      ծրագրերի դերը        

  4                 Kernel և User     Ինչու են ծրագրերն ու Տեսական թեմա․ ուսումնասիրիր
                    Mode              kernel-ը աշխատում    Windows architecture-ը
                                      տարբեր               
                                      արտոնություններով    

  5                 Boot Process      Ինչպես է համակարգիչը Տեսություն՝ UEFI/BIOS →
                                      միացումից հասնում    Windows Boot Manager →
                                      Windows login        `winload.efi` → kernel →
                                      էկրանին              login

  6                 File System       Ինչպես են ֆայլերն ու File Explorer → This PC;
                                      պանակները            Disk Management
                                      կազմակերպվում և      
                                      պահվում              

  7                 NTFS, FAT32,      Ֆայլային համակարգերի Disk Management-ում
                    exFAT             տարբերությունները,   ուսումնասիրիր սկավառակների
                                      NTFS-ի permissions   ֆայլային համակարգերը
                                      հնարավորությունը     

  8                 Windows Folders   Համակարգային և       File Explorer՝
                                      օգտատիրոջ պանակների  `C:\Windows`,
                                      նշանակությունը       `C:\Program Files`,
                                                           `C:\Program Files (x86)`,
                                                           `C:\Users`,
                                                           `C:\ProgramData`

  9                 Drivers           Ինչպես է Windows-ը   `Win + X` → Device Manager
                                      աշխատում hardware    (`devmgmt.msc`)
                                      սարքերի հետ          s

  10                Windows Registry  Windows-ի և ծրագրերի `Win + R` → `regedit`․
                                      կենտրոնացված         միայն ուսումնասիրիր,
                                      կարգավորումների      պատահական փոփոխություններ
                                      տվյալների բազան      մի արա

  11                Windows Updates   Անվտանգության և      Settings → Windows Update
                                      որակի թարմացումների  
                                      դերը                 
  ------------------------------------------------------------------------------------
![alt text](image.png)



### Գործնական առաջադրանքներ

-   [ ] `winver` հրամանով գտիր Windows-ի edition-ը և build number-ը։
-   [ ] Settings → System → About բաժնում ուսումնասիրիր համակարգչի
    տվյալները։
-   [ ] Բացիր Device Manager-ը և գտիր Network adapters բաժինը։
-   [ ] Բացիր Services-ը և ուսումնասիրիր մի քանի ծառայություն՝ առանց
    անջատելու։
-   [ ] File Explorer-ում գտիր `C:\Windows`, `C:\Users` և
    `C:\ProgramData` պանակները։
-   [ ] Բացիր Event Viewer-ը և ծանոթացիր Windows Logs բաժիններին։

**Արդյունք:** կարողանում ես բացատրել Windows-ի հիմնական բաղադրիչները և
գտնել համակարգի կարևոր տեղեկությունները։

------------------------------------------------------------------------

# Փուլ 2․ Windows Management Tools

**Մոտավոր տևողություն՝ 3--4 օր**

**Նպատակ:** սովորել Windows-ի հիմնական կառավարման գործիքները և հասկանալ՝
որ խնդրի դեպքում որն օգտագործել։

  -----------------------------------------------------------------------------
  Հերթ              Գործիք            Ինչ ուսումնասիրել  Ինչպես բացել
  ----------------- ----------------- ------------------ ----------------------
  1                 Settings          System, Network &  `Win + I`
                                      Internet,          
                                      Bluetooth &        
                                      Devices, Accounts, 
                                      Apps, Windows      
                                      Update, Privacy &  
                                      Security           

  2                 Control Panel     Programs and       `control`
                                      Features, Network  
                                      and Sharing        
                                      Center, Devices    
                                      and Printers,      
                                      Power Options,     
                                      User Accounts,     
                                      Windows Defender   
                                      Firewall           

  3                 Task Manager      Processes,         `Ctrl + Shift + Esc`
                                      Performance,       
                                      Startup Apps,      
                                      Users, Services    

  4                 Device Manager    Display adapters,  `devmgmt.msc`
                                      Network adapters,  
                                      Disk drives,       
                                      Sound, USB, driver 
                                      status             

  5                 File Explorer     Drives, folders,   `Win + E`
                                      file extensions,   
                                      hidden files, file 
                                      paths              

  6                 Computer          System Tools,      `compmgmt.msc`
                    Management        Shared Folders,    
                                      Local Users and    
                                      Groups, Disk       
                                      Management,        
                                      Services           

  7                 Services          Running/Stopped,   `services.msc`
                                      Startup Type,      
                                      Dependencies       

  8                 Event Viewer      Windows Logs՝      `eventvwr.msc`
                                      Application,       
                                      Security, System;  
                                      Error, Warning,    
                                      Information        

  9                 Resource Monitor  CPU, Memory, Disk  `resmon`
                                      և Network-ի        
                                      մանրամասն          
                                      օգտագործում        

  10                System            Hardware           `msinfo32`
                    Information       resources,         
                                      Components,        
                                      Software           
                                      Environment        

  11                System            Boot և startup-ի   `msconfig`
                    Configuration     որոշ               
                                      կարգավորումներ     

  12                Network           Network adapters և `ncpa.cpl`
                    Connections       դրանց              
                                      կարգավորումներ     

  13                System Properties Computer Name,     `sysdm.cpl`
                                      Hardware,          
                                      Advanced, System   
                                      Protection, Remote 

  14                Windows Firewall  Firewall-ի վիճակն  `wf.msc`
                                      ու կանոնները       
  -----------------------------------------------------------------------------

### Գործնական առաջադրանքներ

-   [ ] Task Manager-ում գտիր ամենաշատ CPU և Memory օգտագործող
    գործընթացները։
-   [ ] Performance բաժնում ուսումնասիրիր CPU, Memory, Disk և Network-ը։
-   [ ] Startup Apps-ում պարզիր, թե որ ծրագրերն են միանում Windows-ի
    հետ։
-   [ ] Device Manager-ում ստուգիր Network adapter-ի վիճակը։
-   [ ] Computer Management-ում գտիր Services և Disk Management
    բաժինները։
-   [ ] Event Viewer-ում բացիր Windows Logs → System և գտիր Error կամ
    Warning գրառումներ։
-   [ ] Resource Monitor-ում ուսումնասիրիր ակտիվ գործընթացների
    ռեսուրսների օգտագործումը։
-   [ ] `msinfo32`-ով գտիր համակարգչի հիմնական hardware և software
    տվյալները։

**Արդյունք:** գիտես հիմնական գործիքների տեղը, նշանակությունը և
կարողանում ես ընտրել համապատասխան գործիքը՝ ըստ խնդրի։

------------------------------------------------------------------------

# Փուլ 3․ Users, Groups և Permissions

**Մոտավոր տևողություն՝ 3--4 օր**

**Նպատակ:** հասկանալ օգտատերերի հաշիվները, խմբերը և ֆայլերի
հասանելիության իրավունքները։

  ------------------------------------------------------------------------------
  Հերթ              Թեմա              Ինչ պետք է        Որտեղ նայել / ինչ բացել
                                      հասկանաս          
  ----------------- ----------------- ----------------- ------------------------
  1                 User Account      Ինչ է օգտատիրոջ   Settings → Accounts
                                      հաշիվը            

  2                 Administrator և   Ադմինիստրատորի և  Settings → Accounts;
                    Standard User     սովորական         Computer Management
                                      օգտատիրոջ         
                                      իրավունքների      
                                      տարբերությունը    

  3                 Local Account և   Տեղային և         Settings → Accounts
                    Microsoft Account Microsoft         
                                      հաշիվների         
                                      տարբերությունը    

  4                 User Profile      Որտեղ են պահվում  `C:\Users\<username>`;
                                      օգտատիրոջ         System Properties →
                                      տվյալներն ու      Advanced
                                      կարգավորումները   

  5                 Local Groups      Ինչու են          Computer Management →
                                      օգտատերերին       Local Users and Groups →
                                      խմբավորում        Groups; `lusrmgr.msc`

  6                 UAC               Ինչու է Windows-ը Control Panel → User
                                      պահանջում         Accounts
                                      ադմինիստրատիվ     
                                      հաստատում         

  7                 NTFS Permissions  Read, Write,      Folder → Properties →
                                      Modify և այլ      Security → Advanced
                                      իրավունքներ       

  8                 Share Permissions Ինչպես են         Folder → Properties →
                                      կարգավորվում      Sharing → Advanced
                                      ցանցով shared     Sharing
                                      folder-ի          
                                      իրավունքները      

  9                 Effective Access  Ինչ վերջնական     Properties → Security →
                                      իրավունք ունի     Advanced → Effective
                                      օգտատերը՝ հաշվի   Access
                                      առնելով խմբերն ու 
                                      ժառանգումը        

  10                Password Policy   Գաղտնաբառերի      `secpol.msc` կամ Domain
                                      կանոնները         GPO
  ------------------------------------------------------------------------------

> Կարևոր տարբերություն․ ցանցով Shared Folder մուտք գործելիս հաշվի են
> առնվում և՛ Share Permissions-ը, և՛ NTFS Permissions-ը։ Վերջնական
> հասանելիությունը կախված է դրանց համադրությունից։

### Գործնական առաջադրանքներ

-   [ ] Ստեղծիր `LabUser` և `LabAdmin` փորձնական հաշիվներ։
-   [ ] Ստեղծիր `LabUsers` խումբ։
-   [ ] Ավելացրու `LabUser`-ին այդ խմբում։
-   [ ] Ստեղծիր `C:\LabShare` պանակ։
-   [ ] Սահմանիր, որ որոշակի խումբ կարողանա կարդալ կամ փոփոխել պանակի
    բովանդակությունը։
-   [ ] Մուտք գործիր տարբեր հաշիվներով և ստուգիր հասանելիությունը։
-   [ ] Համեմատիր Share և NTFS Permissions-ները։

### Օգտակար հրամաններ

``` cmd
whoami
whoami /groups
net user
net localgroup
```

PowerShell:

``` powershell
Get-LocalUser
Get-LocalGroup
Get-LocalGroupMember -Group "Users"
```

**Նշում:** `lusrmgr.msc` և որոշ Local Security Policy հնարավորություններ
հասանելի չեն Windows-ի բոլոր editions-ում։ Եթե քո Windows 11 Home
տարբերակում բացակայում են, փորձիր դրանք Windows Pro VM-ում։

------------------------------------------------------------------------

# Փուլ 4․ Storage և File Management

**Մոտավոր տևողություն՝ 2--3 օր**

**Նպատակ:** հասկանալ սկավառակների կառուցվածքը, partition-ները,
volume-ները, ֆայլերի իրավունքները և պահեստավորման կառավարումը։

  --------------------------------------------------------------------------
  Հերթ              Թեմա              Ինչ պետք է հասկանաս  Որտեղ նայել / ինչ
                                                           բացել
  ----------------- ----------------- -------------------- -----------------
  1                 HDD և SSD         Տարբերությունները և  Task Manager →
                                      աշխատանքի սկզբունքը  Performance →
                                                           Disk; Device
                                                           Manager → Disk
                                                           drives

  2                 Disk, Partition,  Ֆիզիկական/վիրտուալ   `diskmgmt.msc`
                    Volume            սկավառակի, բաժանման  
                                      և volume-ի           
                                      տարբերությունը       

  3                 GPT և MBR         Partition table-ի    Disk Management →
                                      երկու ձևաչափերը      Disk Properties →
                                                           Volumes

  4                 NTFS Permissions  Ֆայլերի և պանակների  Folder →
                                      իրավունքները         Properties →
                                                           Security

  5                 File Sharing      Պանակի ցանցային      Folder →
                                      հասանելիությունը     Properties →
                                                           Sharing

  6                 BitLocker         Սկավառակի            Control Panel →
                                      կոդավորումը          BitLocker Drive
                                                           Encryption կամ
                                                           Settings

  7                 EFS               NTFS ֆայլերի         Folder →
                                      կոդավորումը          Properties →
                                      օգտատիրոջ            Advanced
                                      certificate-ով       

  8                 Disk Quotas       Օգտատիրոջ սկավառակի  Drive →
                                      օգտագործման          Properties →
                                      սահմանափակումները    Quota

  9                 Shadow Copies /   Ֆայլերի նախորդ       Folder →
                    Previous Versions տարբերակների         Properties →
                                      վերականգնումը        Previous Versions

  10                Storage           Ազատ և օգտագործված   Settings → System
                    Monitoring        տարածքի վերահսկումը  → Storage; File
                                                           Explorer
  --------------------------------------------------------------------------

### Գործնական առաջադրանքներ

-   [ ] VirtualBox-ում ստեղծիր լրացուցիչ virtual disk։
-   [ ] Disk Management-ով initialize արա այն։
-   [ ] Ստեղծիր նոր volume և ձևաչափիր NTFS-ով։
-   [ ] Ստեղծիր Shared Folder և կարգավորիր permissions-ը։
-   [ ] Ստուգիր ազատ տարածքը։
-   [ ] Գրանցիր՝ ինչ է Disk-ը, Partition-ը և Volume-ը։

### Օգտակար PowerShell հրամաններ

``` powershell
Get-Disk
Get-Partition
Get-Volume
Get-PSDrive -PSProvider FileSystem
```

**Զգուշացում:** Disk Management-ում սխալ սկավառակի partition կամ format
գործողությունը կարող է ջնջել տվյալները։ Փորձերը կատարիր միայն նոր
ստեղծված virtual disk-ի վրա։

------------------------------------------------------------------------

# Փուլ 5․ Windows Networking

**Մոտավոր տևողություն՝ 4--5 օր**

**Նպատակ:** սովորել Windows-ում ցանցային կարգավորումները ստուգել և
լուծել հիմնական կապի խնդիրները։

  -----------------------------------------------------------------------------
  Հերթ              Թեմա              Ինչ պետք է        Որտեղ նայել / ինչ բացել
                                      հասկանաս          
  ----------------- ----------------- ----------------- -----------------------
  1                 Network Adapter   Ethernet և Wi-Fi  Device Manager →
                                      ադապտերների դերը  Network adapters

  2                 IP Address        Ինչ IP հասցե ունի `ipconfig`
                                      համակարգիչը       

  3                 Subnet Mask       Ինչպես է որոշվում `ipconfig /all`
                                      ցանցի սահմանը     

  4                 Default Gateway   Ինչպես է          `ipconfig /all`
                                      համակարգիչը       
                                      հասնում այլ       
                                      ցանցերի           

  5                 DNS               Ինչպես է domain   `nslookup google.com`
                                      name-ը վերածվում  
                                      IP հասցեի         

  6                 DHCP              Ինչպես է          `ipconfig /all`
                                      համակարգիչը       
                                      ստանում IP        
                                      կարգավորումներ    

  7                 Network Adapter   Adapter-ի IP և    `ncpa.cpl`
                    Settings          DNS               
                                      կարգավորումները   

  8                 Connectivity      Հասանելիության    `ping`
                    Testing           ստուգում          

  9                 Route Tracing     Փաթեթի անցած      `tracert`
                                      երթուղու          
                                      ուսումնասիրում    

  10                Firewall          Մուտքային և       `wf.msc`
                                      ելքային կապերի    
                                      կանոններ          

  11                Network           Ակտիվ կապեր և     `netstat -ano`
                    Connections       պորտեր            

  12                Network Sharing   Ցանցային          `\\ComputerName`
                                      պանակների         
                                      հասանելիություն   
  -----------------------------------------------------------------------------

### Գործնական առաջադրանքներ

-   [ ] `ipconfig /all` հրամանով ուսումնասիրիր քո IP, Gateway և DNS
    տվյալները։
-   [ ] `ping 127.0.0.1` հրամանով ստուգիր loopback կապը։
-   [ ] `ping`-ով ստուգիր Default Gateway-ը։
-   [ ] `nslookup google.com` հրամանով ստուգիր DNS հարցումը։
-   [ ] `tracert google.com` հրամանով ուսումնասիրիր երթուղին։
-   [ ] Բացիր `ncpa.cpl` և ուսումնասիրիր Ethernet/Wi-Fi adapter-ները։
-   [ ] Ուսումնասիրիր Windows Firewall-ի կանոնները՝ առանց անհրաժեշտ
    կանոնները փոխելու։

### Իրական իրավիճակներ

-   Համակարգիչը ինտերնետ չունի։
-   IP հասցեն չի ստացվում DHCP-ից։
-   DNS-ը չի աշխատում։
-   Wi-Fi-ը չի միանում։
-   Համակարգիչը չի կարողանում հասնել gateway-ին։
-   Shared Folder-ը ցանցով հասանելի չէ։

------------------------------------------------------------------------

# Փուլ 6․ Windows Troubleshooting

**Մոտավոր տևողություն՝ 4--5 օր**

**Նպատակ:** սովորել խնդիրների պատճառները գտնել, ոչ թե պարզապես փորձել
պատահական լուծումներ։

  -----------------------------------------------------------------------
  Խնդիր                   Ինչ ստուգել             Գործիքներ
  ----------------------- ----------------------- -----------------------
  Համակարգիչը դանդաղ է    CPU, RAM, Disk          Task Manager, Resource
                          օգտագործում             Monitor

  Ծրագիրը չի բացվում      Error logs, process     Event Viewer, Task
                                                  Manager

  Wi-Fi չի աշխատում       Adapter և IP            Device Manager,
                          կարգավորումներ          `ipconfig`

  Ձայն չկա                Audio driver և service  Device Manager,
                                                  Services

  Windows-ը սխալ է        System files և logs     Event Viewer, SFC, DISM
  աշխատում                                        

  Սկավառակը լցված է       Ազատ տարածք և մեծ       Storage Settings, File
                          ֆայլեր                  Explorer

  Printer-ը չի տպում      Printer status և Print  Control Panel, Devices
                          Spooler                 and Printers, Services

  Blue Screen             System logs և crash     Event Viewer,
                          information             Reliability Monitor

  Service-ը չի աշխատում   Service status և        Services, Event Viewer
                          dependencies            
  -----------------------------------------------------------------------

### Հրամաններ, որոնք պետք է սովորել

CMD՝ Administrator իրավունքներով, երբ անհրաժեշտ է.

``` cmd
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
chkdsk
ipconfig /flushdns
ipconfig /release
ipconfig /renew
```

### Գործնական առաջադրանքներ

-   [ ] Task Manager-ով հայտնաբերիր ռեսուրսներ շատ օգտագործող ծրագիրը։
-   [ ] Event Viewer-ում գտիր Windows-ի error գրառումներ։
-   [ ] Ուսումնասիրիր Windows Update-ի խնդիրների լուծման եղանակները։
-   [ ] Սովորիր printer-ի հերթի և Print Spooler-ի աշխատանքը։
-   [ ] Ուսումնասիրիր SFC և DISM հրամանների նպատակը։
-   [ ] Յուրաքանչյուր խնդրի համար գրանցիր՝ ախտանիշ → ստուգում → պատճառ →
    լուծում։

------------------------------------------------------------------------

# Փուլ 7․ CMD և PowerShell

**Մոտավոր տևողություն՝ 3--4 օր**

**Նպատակ:** սովորել հրամանային տողով ստուգել և կառավարել Windows-ը։

  Հերթ   Թեմա                  Հրաման                     Նպատակ
  ------ --------------------- -------------------------- ------------------------------
  1      User Information      `whoami`                   Ընթացիկ օգտատիրոջ անունը
  2      Network Information   `ipconfig /all`            Ցանցային տվյալներ
  3      Connectivity          `ping`                     Կապի ստուգում
  4      DNS                   `nslookup`                 DNS հարցումներ
  5      Processes             `tasklist`                 Աշխատող գործընթացներ
  6      Services              `Get-Service`              Ծառայությունների կառավարում
  7      Processes             `Get-Process`              Գործընթացների ուսումնասիրում
  8      Local Users           `Get-LocalUser`            Տեղային օգտատերեր
  9      Local Groups          `Get-LocalGroup`           Տեղային խմբեր
  10     System Information    `Get-ComputerInfo`         Համակարգի տվյալներ
  11     Disks                 `Get-Disk`, `Get-Volume`   Սկավառակների տվյալներ
  12     Network Connections   `netstat -ano`             Ակտիվ կապեր և PID-ներ

### Գործնական առաջադրանքներ

-   [ ] Բացիր CMD և PowerShell։
-   [ ] Համեմատիր `ipconfig` և `Get-NetIPConfiguration` հրամանները։
-   [ ] Գտիր աշխատող գործընթացները։
-   [ ] Գտիր Windows ծառայությունները։
-   [ ] Գտիր տեղային օգտատերերին և խմբերին։
-   [ ] Փորձիր հրամաններով ստանալ համակարգի տվյալները։

------------------------------------------------------------------------

# Փուլ 8․ Windows Server Fundamentals

**Մոտավոր տևողություն՝ 5--7 օր՝ ներածական մակարդակով**

**Նպատակ:** Windows 11-ի հիմքերից անցնել սերվերային միջավայրի
կառավարմանը։

  -----------------------------------------------------------------------
  Հերթ              Թեմա              Ինչ պետք է        Որտեղ նայել / ինչ
                                      հասկանաս          օգտագործել
  ----------------- ----------------- ----------------- -----------------
  1                 Windows Server    Ինչպես տեղադրել   VirtualBox,
                    Installation      Windows Server    Windows Server
                                                        ISO

  2                 Server Manager    Ինչպես կառավարել  Server Manager
                                      server roles և    
                                      features          

  3                 Active Directory  Ինչ է Domain-ը և  Server Manager →
                    DS                Domain            Add Roles and
                                      Controller-ը      Features

  4                 Domain Controller Ինչպես է աշխատում Active Directory
                                      կենտրոնացված      Users and
                                      նույնականացումը   Computers

  5                 Organizational    Ինչպես են         Active Directory
                    Units             կազմակերպվում     Users and
                                      օգտատերերն ու     Computers
                                      համակարգիչները    

  6                 Group Policy      Ինչպես են         Group Policy
                    (GPO)             կենտրոնացված      Management
                                      կարգավորումները   
                                      կիրառվում         

  7                 DNS Server        Ինչպես է աշխատում DNS Manager
                                      ներքին DNS-ը      

  8                 DHCP Server       Ինչպես են IP      DHCP Manager
                                      հասցեները         
                                      բաշխվում          

  9                 File Server       Ինչպես են         Server Manager,
                                      ստեղծվում         Shared Folders
                                      ցանցային պանակներ 
                                      և իրավունքներ     

  10                Remote Desktop    Ինչպես է          Server Manager,
                                      կատարվում հեռավար Remote Desktop
                                      կառավարումը       Settings

  11                Windows Server    Ինչպես են         Windows Server
                    Backup            պահուստավորվում   Backup
                                      տվյալները         
  -----------------------------------------------------------------------

### Գործնական լաբորատորիա

-   [ ] VirtualBox-ում ստեղծիր Windows Server VM։
-   [ ] Կարգավորիր VM-ի ցանցը։
-   [ ] Տեղադրիր Active Directory Domain Services։
-   [ ] Ստեղծիր փորձնական Domain։
-   [ ] Ստեղծիր OU և մի քանի օգտատեր։
-   [ ] Ստեղծիր GPO։
-   [ ] Կարգավորիր DNS և DHCP լաբորատոր միջավայրում։
-   [ ] Ստեղծիր Shared Folder և կարգավորիր իրավունքները։

**Կարևոր:** Windows Server-ի այս փուլը ներածական է։ Իրական աշխատանքային
միջավայրում AD, DNS, DHCP կամ GPO փոփոխություններ կատարելուց առաջ պետք է
հասկանալ գործող ենթակառուցվածքը և ունենալ համապատասխան թույլտվություն։

------------------------------------------------------------------------

# Ամփոփիչ ստուգում․ ինչ պետք է կարողանաս

Այս ծրագրի ավարտին փորձիր առանց օգնության կատարել հետևյալ
առաջադրանքները.

-   [ ] Գտնել Windows-ի edition-ը, build-ը և hardware տվյալները։
-   [ ] Task Manager-ով հայտնաբերել բարձր CPU/RAM օգտագործող գործընթացը։
-   [ ] Device Manager-ով ստուգել driver-ի խնդիրը։
-   [ ] Services-ում ստուգել ծառայության վիճակը։
-   [ ] Event Viewer-ով գտնել համապատասխան error log-ը։
-   [ ] Ստեղծել տեղային user և group։
-   [ ] Կարգավորել NTFS և Shared Folder permissions։
-   [ ] Disk Management-ով ստեղծել և ձևաչափել virtual volume։
-   [ ] Ստուգել IP, Gateway, DNS և DHCP տվյալները։
-   [ ] Հասկանալ և լուծել ինտերնետի բացակայության հիմնական պատճառները։
-   [ ] Ստուգել և լուծել printer-ի հիմնական խնդիրները։
-   [ ] Օգտագործել CMD և PowerShell հիմնական հրամանները։
-   [ ] Հասկանալ Windows Server-ի AD, DNS, DHCP և GPO դերերը։

------------------------------------------------------------------------

## Ուսումնասիրության օգտակար կանոններ

1.  Մի անցիր հաջորդ թեմային, եթե չես կարող բացատրել նախորդի
    նշանակությունը։
2.  Յուրաքանչյուր նոր գործիք բացիր Windows-ում և ուսումնասիրիր։
3.  Յուրաքանչյուր թեմայի համար գրիր առնվազն մեկ իրական խնդիր, որը կարող
    է լուծել այդ գործիքը։
4.  Մի անջատիր Windows Services-ը կամ Firewall կանոնները պարզապես
    փորձարկելու համար։
5.  Registry և Disk Management փորձերը կատարիր միայն այն ժամանակ, երբ
    ունես backup կամ աշխատում ես VM-ում։
6.  Գործնական առաջադրանքները կրկնիր այնքան, մինչև կարողանաս կատարել
    առանց քայլ առ քայլ հրահանգի։

## Առաջարկվող պաշտոնական աղբյուր

-   Microsoft Learn --- Windows documentation:
    https://learn.microsoft.com/windows/
-   Microsoft Learn --- Windows Server documentation:
    https://learn.microsoft.com/windows-server/
-   Microsoft Learn --- PowerShell documentation:
    https://learn.microsoft.com/powershell/

**Հիշիր․ նպատակը Windows-ի բոլոր կոճակները անգիր իմանալը չէ։ Նպատակն է
հասկանալ խնդիրը, ընտրել ճիշտ գործիքը, գտնել պատճառը և անվտանգ լուծել
այն։**
