# Part 7 --- SQL Server-ի հիմունքներ (Windows Server միջավայրում)

## 18. SQL Server --- ինչ է

Microsoft SQL Server-ը relational database management system (RDBMS) է։
Այն պահում և կառավարում է տվյալները database-ների, table-ների, view-երի,
stored procedure-ների և այլ օբյեկտների միջոցով։

Կարևոր է տարբերել՝

- **SQL Server** --- database engine/service։
- **SQL** --- տվյալների հետ աշխատելու լեզու։
- **SSMS (SQL Server Management Studio)** --- SQL Server-ը կառավարելու
  graphical tool։
- **Database** --- տվյալների տրամաբանական հավաքածու։
- **Table** --- տողերով և սյունակներով կառուցված տվյալներ։

## 19. SQL Server Services

SQL Server-ը Windows-ում աշխատում է որպես service։

Օրինակ՝

```powershell
Get-Service -Name '*SQL*'
```

Կառավարման համար՝

```text
services.msc
```

Հաճախ հանդիպող բաղադրիչներ՝

- SQL Server Database Engine։
- SQL Server Agent --- job-երի և պլանավորված առաջադրանքների
  կառավարում, եթե տվյալ edition-ում հասանելի է։
- SQL Server Browser --- օգնում է client-ներին գտնել որոշ named
  instance-ներ և դրանց պորտերը։

Service-ը restart անելուց առաջ գնահատիր ազդեցությունը․ database
connection-ները կարող են ընդհատվել։

## 20. SQL Server Connectivity և Ports

SQL Server-ի default instance-ը հաճախ օգտագործում է TCP 1433, բայց
իրական պորտը կախված է configuration-ից։ Named instance-ները կարող են
օգտագործել dynamic port-եր, եթե static port չի սահմանվել։

Ստուգել՝

```powershell
Test-NetConnection DB01 -Port 1433
```

Ստուգիր նաև՝

- SQL Server service-ը աշխատո՞ւմ է։
- TCP/IP protocol-ը միացվա՞ծ է SQL Server Configuration Manager-ում։
- SQL Server-ը լսո՞ւմ է ճիշտ IP/port-ի վրա։
- Windows Firewall-ը թույլատրո՞ւմ է անհրաժեշտ connection-ը։
- Client-ը ճիշտ instance name կամ port է օգտագործո՞ւմ։

Մի բացիր SQL Server-ի պորտը ամբողջ ինտերնետի համար։ Թույլատրի՛ր միայն
անհրաժեշտ client subnet-ներից կամ application server-ներից։

## 21. SQL Server Authentication և Permissions

Հիմնական authentication տեսակները՝

- **Windows Authentication** --- օգտագործում է Windows account կամ
  domain identity։
- **SQL Server Authentication** --- օգտագործում է SQL Server-ում
  ստեղծված login և password։

Կարևոր է տարբերել՝

- **Login** --- instance-ի մակարդակի մուտք։
- **Database User** --- կոնկրետ database-ի ներսում identity։
- **Role** --- permissions-ի խմբավորում։

Օգտագործիր նվազագույն անհրաժեշտ իրավունքները։ Մի օգտագործիր `sysadmin`
role-ը սովորական application account-ների համար։

## 22. SQL Server Backup և Restore

Հիմնական backup տեսակներ՝

- **Full Backup** --- database-ի ամբողջական backup։
- **Differential Backup** --- փոփոխությունները վերջին full backup-ից
  հետո։
- **Transaction Log Backup** --- transaction log-ի backup՝
  համապատասխան recovery model-ի դեպքում։

Պետք է հասկանալ նաև՝

- Recovery Model՝ Simple, Full, Bulk-Logged։
- Backup schedule։
- Backup storage-ի պաշտպանություն։
- Restore sequence։
- Restore test և recovery objectives։

Backup ֆայլ ունենալը բավարար չէ․ պարբերաբար փորձարկիր restore-ը առանձին
test միջավայրում։

## 23. SQL Server Monitoring և Troubleshooting

Ստուգման ուղղություններ՝

1.  SQL Server service-ի վիճակը։
2.  CPU և Memory օգտագործումը։
3.  Disk space և disk latency։
4.  SQL Server error log։
5.  Client connection-ների հասանելիությունը։
6.  Firewall և port configuration։
7.  Backup job-երի հաջողությունը։
8.  Database-ի վիճակը և համապատասխան alert-երը։

SSMS-ում ուսումնասիրիր՝ Management → SQL Server Logs։

SQL հարցումների և database-ի աշխատանքի խորքային ուսումնասիրության համար
պետք է սովորել նաև T-SQL, execution plan-եր, indexing և locking։

---
