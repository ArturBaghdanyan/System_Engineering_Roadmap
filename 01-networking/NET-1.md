# Networking for System Administrators --- Լրացուցիչ ուղեցույց

## 1. OSI Model և TCP/IP Model

### Ինչ է

OSI-ն ցանցային հաղորդակցությունը նկարագրող 7-շերտանոց մոդել է։ Այն
օգնում է հասկանալ՝ տվյալների փոխանցման որ փուլում կարող է խնդիր
առաջանալ։

---

Շերտ Անվանում Ինչ է անում Օրինակներ

---

# 7 Application Ծառայությունների HTTP, DNS, SMTP
հետ աշխատող  
 մակարդակ

# 6 Presentation Տվյալների TLS, encoding
ներկայացում,  
 կոդավորում,  
 գաղտնագրում

# 5 Session Հաղորդակցման Session control
սեսիայի կառավարում

# 4 Transport Տվյալների TCP, UDP
փոխանցում, պորտեր,
հուսալիություն

# 3 Network IP հասցեավորում և IPv4, IPv6,
routing Router

# 2 Data Link Տեղային ցանցում Ethernet, Switch,
frame-երի VLAN
փոխանցում, MAC  
 հասցեներ

# 1 Physical Ֆիզիկական Cable, Fiber,
ազդանշանների Radio
փոխանցում

---

TCP/IP մոդելը հաճախ ներկայացվում է 4 շերտով՝ Application, Transport,
Internet և Network Access։

### Օրինակ՝ 
եթե IP հասցեով սերվերը հասանելի է, բայց կայքը չի բացվում, 
խնդիրը կարող է լինել ոչ թե ֆիզիկական կապի, այլ TCP պորտի, 
TLS-ի կամ հենց Application-ի մակարդակում։

### Գործնական օրինակ

1.  Ստուգել՝ ցանցային ինտերֆեյսը միացվա՞ծ է։
2.  Ստուգել IP հասցեն և subnet-ը։
3.  Ստուգել Gateway-ին հասանելիությունը։
4.  Ստուգել DNS resolution-ը։
5.  Ստուգել անհրաժեշտ TCP պորտը։
6.  Ստուգել ծառայության աշխատանքը։

---

## 2. MAC Address և ARP

### MAC Address --- ինչ է

MAC հասցեն ցանցային ինտերֆեյսի Layer 2 նույնականացուցիչն է։ Ethernet
ցանցում այն օգտագործվում է նույն տեղային ցանցի շրջանակում frame-երը
համապատասխան սարքին հասցնելու համար։

Օրինակ՝ `00:1A:2B:3C:4D:5E`։

IP հասցեն օգտագործվում է Layer 3 հասցեավորման համար, իսկ MAC հասցեն՝
տեղային Ethernet հատվածում փոխանցման համար։

### ARP --- ինչ է

ARP-ը (Address Resolution Protocol) IPv4 ցանցում օգնում է գտնել տվյալ IP
հասցեին համապատասխան MAC հասցեն։

Օրինակ՝ համակարգիչը ցանկանում է տվյալներ ուղարկել նույն subnet-ում
գտնվող `192.168.1.20` սարքին, բայց գիտի միայն դրա IP-ն։ Այն ARP հարցում
է ուղարկում տեղային ցանցում՝ հարցնելով, թե ով ունի այդ IP հասցեն։
Համապատասխան սարքը պատասխանում է իր MAC հասցեով։

Եթե destination-ը այլ subnet-ում է, համակարգիչը սովորաբար ARP-ով գտնում
է ոչ թե հեռավոր սարքի, այլ իր Default Gateway-ի MAC հասցեն։

### Ինչու է կարևոր

- Օգնում է հասկանալ, թե ինչպես են IP և MAC հասցեները միասին աշխատում։
- Կարող է օգնել հայտնաբերել IP conflict կամ ARP-related խնդիրներ։
- Կարևոր է Switch-ի MAC address table-ը հասկանալու համար։

### Գործնական հրամաններ

Windows:

```powershell
ipconfig /all
arp -a
getmac
```

Linux:

```bash
ip link
ip neigh
```

---

## 3. Ethernet, Frames և Switch-ի աշխատանքը

### Ethernet Frame --- ինչ է

Ethernet frame-ը Layer 2 մակարդակում փոխանցվող տվյալների միավորն է։ Այն
պարունակում է, ի թիվս այլ դաշտերի՝

- Source MAC --- ուղարկողի MAC հասցեն
- Destination MAC --- ստացողի MAC հասցեն
- EtherType --- ցույց է տալիս վերին մակարդակի պրոտոկոլը
- Payload --- փոխանցվող տվյալները
- FCS --- սխալների հայտնաբերման համար նախատեսված դաշտ

### Ինչպես է աշխատում Switch-ը

Switch-ը սովորում է, թե որ MAC հասցեն որ ֆիզիկական պորտից է հասանելի։

1.  Frame է ստանում որևէ պորտից։
2.  Կարդում է Source MAC հասցեն։
3.  Այդ MAC հասցեն և մուտքային պորտը գրանցում է MAC address table-ում։
4.  Ստուգում է Destination MAC հասցեն։
5.  Եթե հասցեն հայտնի է, frame-ը ուղարկում է համապատասխան պորտով։
6.  Եթե հասցեն անհայտ է, սովորաբար frame-ը flood է անում տվյալ VLAN-ի
    համապատասխան պորտերով՝ բացառելով մուտքային պորտը։

Broadcast frame-երը տարածվում են համապատասխան broadcast domain-ի
ներսում։

### Ինչ պետք է իմանա Sysadmin-ը

- Ինչպես ստուգել Switch-ի պորտի վիճակը։
- Ինչպես գտնել սարքի MAC հասցեն։
- Ինչպես հասկանալ՝ որ պորտին է միացված տվյալ սարքը։
- Ինչ է նշանակում MAC address table-ի փոփոխությունը։

---

## 4. VLAN --- Virtual LAN

### Ինչ է

VLAN-ը ֆիզիկական Switch-ի ներսում ստեղծվող տրամաբանական ցանցային
բաժանում է։ Այն թույլ է տալիս նույն ֆիզիկական ենթակառուցվածքում ստեղծել
առանձին Layer 2 broadcast domain-ներ։

### Ինչ խնդիր է լուծում

Օրինակ՝ ընկերությունում կան հետևյալ բաժինները.

- VLAN 10 --- Management
- VLAN 20 --- Employees
- VLAN 30 --- Servers
- VLAN 40 --- Guest Wi-Fi

Այս բաժանումը նվազեցնում է broadcast domain-ի չափը և օգնում է ցանցերը
մեկուսացնել։

Կարևոր է․ VLAN-ը ինքնին ամբողջական անվտանգության սահման չէ։ Տարբեր
VLAN-ների միջև հաղորդակցությունը սովորաբար կատարվում է Layer 3
routing-ով և պետք է վերահսկվի ACL կամ Firewall կանոններով։

### Access Port և Trunk Port

**Access Port**

- Սովորաբար պատկանում է մեկ VLAN-ի։
- Հաճախ օգտագործվում է սովորական համակարգիչների, տպիչների կամ
  վերջնական սարքերի միացման համար։

**Trunk Port**

- Կարող է փոխանցել մի քանի VLAN-ի traffic։
- Օգտագործվում է Switch-to-Switch կամ Switch-to-Router կապերում։
- Ethernet-ում VLAN-ների նույնականացման համար սովորաբար կիրառվում է
  IEEE 802.1Q tagging։

### Գործնական առաջադրանք

Ստեղծել երեք VLAN՝

- VLAN 10 --- Office
- VLAN 20 --- Servers
- VLAN 30 --- Guest

Միացնել համապատասխան սարքերը Access Port-երով, իսկ երկու Switch-երի միջև
կարգավորել Trunk։ Ստուգել, որ տարբեր VLAN-ների սարքերը միմյանց հետ
չշփվեն, մինչև չկարգավորվի անհրաժեշտ routing-ը։

---

## 5. STP --- Spanning Tree Protocol

### Ինչ է

STP-ն Layer 2 պրոտոկոլ է, որը կանխում է Ethernet ցանցում switching
loop-երի առաջացումը։

### Ինչ խնդիր է լուծում

Պատկերացրու՝ երկու Switch միացված են միմյանց երկու առանձին մալուխով։ Եթե
ցանցում loop prevention չկա, broadcast frame-երը կարող են անվերջ պտտվել
ցանցում՝ առաջացնելով broadcast storm և ցանցի խափանում։

STP-ն հայտնաբերում է ավելորդ ուղիները և որոշ պորտեր դնում blocking
վիճակում՝ թողնելով ակտիվ, loop-free topology։

Եթե ակտիվ ուղին խափանվի, STP-ն կարող է վերակազմավորել topology-ն և
ակտիվացնել պահուստային ուղին։

### Ինչ պետք է իմանա Sysadmin-ը

- Ինչ է Root Bridge-ը։
- Ինչ են Root Port-ը և Designated Port-ը։
- Ինչու է պորտը հայտնվում Blocking/Discarding վիճակում։
- Ինչպես ստուգել STP topology-ն Switch-ում։

RSTP (Rapid Spanning Tree Protocol, IEEE 802.1w)՝ STP-ի ավելի արագ
convergence ապահովող տարբերակն է։

---

## 6. Routing Table, Static և Dynamic Routing

### Routing Table --- ինչ է

Routing Table-ը կանոնների աղյուսակ է, որով համակարգիչը կամ Router-ը
որոշում է՝ դեպի որ ցանց ուղարկի IP packet-ը և ինչ հաջորդ քայլով (next
hop)։

Routing table-ի գրառումը կարող է ներառել՝

- Destination network
- Subnet/prefix
- Next hop
- Outgoing interface
- Metric կամ route priority

### Static Routing

Ադմինիստրատորը ձեռքով ավելացնում է երթուղին։

Օգտագործվում է փոքր կամ կայուն ցանցերում, երբ երթուղիները շատ չեն
փոխվում։

### Dynamic Routing

Router-ները routing protocol-ների միջոցով փոխանակում են հասանելի ցանցերի
մասին տեղեկությունը և թարմացնում routing table-ները։

Հիմնական օրինակներ՝

- OSPF --- հաճախ կիրառվում է կազմակերպությունների ներքին ցանցերում։
- BGP --- օգտագործվում է տարբեր Autonomous System-ների միջև և մեծ
  ցանցերում։
- RIP --- հին և սահմանափակ հնարավորություններով routing protocol։

### Գործնական հրամաններ

Windows:

```powershell
route print
Get-NetRoute
```

Linux:

```bash
ip route
ip route get 8.8.8.8
```

### Troubleshooting

Եթե սերվերը հասնում է իր subnet-ի սարքերին, բայց չի հասնում այլ
subnet-ի՝ ստուգիր routing table-ը, gateway-ը և միջանկյալ Router-ների
երթուղիները։

---

## 7. Firewall և ACL

### Firewall --- ինչ է

Firewall-ը վերահսկում է ցանցային traffic-ը՝ սահմանված անվտանգության
կանոնների հիման վրա։

Կանոնները կարող են որոշել՝

- Որ source IP-ից թույլատրել կամ արգելել կապը։
- Որ destination IP-ին թույլատրել կապը։
- Որ TCP/UDP port-ը բացել կամ փակել։
- Որ protocol-ը թույլատրել։
- Որ ուղղությամբ թույլատրել traffic-ը՝ inbound կամ outbound։

### ACL --- Access Control List

ACL-ը կանոնների ցանկ է, որը որոշում է՝ տվյալ traffic-ը թույլատրվո՞ւմ է,
թե՞ մերժվում։ Այն կարող է կիրառվել Router-ների, Layer 3 Switch-երի կամ
Firewall-ների վրա։

### Օրինակ

Կազմակերպության ներսում PostgreSQL սերվերը պետք է հասանելի լինի միայն
Backend սերվերից։

- Allow: Backend IP → Database IP, TCP 5432
- Deny: Այլ աղբյուրներից → Database IP, TCP 5432

### Windows Firewall

```powershell
Get-NetFirewallProfile
Get-NetFirewallRule
```

### Linux UFW

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw deny 23/tcp
```

Անվտանգության կանոններ փոխելիս զգույշ եղիր․ SSH-ի կամ Remote Desktop-ի
գործող կապը կարող է փակվել։ Նախ ապահովիր, որ կառավարման համար անհրաժեշտ
պորտը թույլատրված է։

---

## 8. VPN --- Virtual Private Network

### Ինչ է

VPN-ը ստեղծում է պաշտպանված կապ երկու ցանցերի կամ հեռավոր օգտատիրոջ և
կազմակերպության ցանցի միջև։ Շատ VPN տեխնոլոգիաներ օգտագործում են
գաղտնագրում և նույնականացում։

### Հիմնական տեսակներ

**Remote Access VPN**

Աշխատակիցը տնից կամ այլ վայրից անվտանգ միանում է կազմակերպության ներքին
ցանցին։

**Site-to-Site VPN**

Երկու գրասենյակների կամ երկու ցանցերի միջև ստեղծվում է պաշտպանված կապ։

### Հաճախ հանդիպող տեխնոլոգիաներ

- IPsec
- OpenVPN
- WireGuard
- SSL/TLS VPN լուծումներ

### Ինչ պետք է հասկանա Sysadmin-ը

- VPN client-ի տեղադրում և կարգավորում։
- User authentication և access permissions։
- VPN-ից հետո հասանելի ներքին subnet-ների ստուգում։
- Routing և DNS խնդիրների ախտորոշում։
- Split tunneling-ի և full tunneling-ի տարբերությունը։

---

## 9. Network Interface, NIC, Duplex և Link Speed

### NIC --- Network Interface Card

NIC-ը համակարգչի կամ սերվերի ցանցային ինտերֆեյսն է՝ ֆիզիկական կամ
վիրտուալ, որով սարքը միանում է ցանցին։

Սերվերը կարող է ունենալ մի քանի NIC՝ տարբեր ցանցերին կամ VLAN-ներին
միանալու համար։

### Link Speed

Ցույց է տալիս ցանցային կապի բանակցված արագությունը, օրինակ՝ 100 Mbps, 1
Gbps կամ 10 Gbps։

### Duplex

- Half Duplex --- միաժամանակ հնարավոր չէ ուղարկել և ստանալ տվյալներ։
- Full Duplex --- հնարավոր է միաժամանակ ուղարկել և ստանալ տվյալներ։

Ժամանակակից Ethernet կապերում սովորաբար կիրառվում է Full Duplex։

### Գործնական ստուգումներ

Windows:

```powershell
Get-NetAdapter
Get-NetAdapterStatistics
```

Linux:

```bash
ip link
ip -s link
ethtool eth0
```

Եթե կապը դանդաղ է, ստուգիր link speed-ը, duplex-ը, interface error-ները,
մալուխը և Switch-ի պորտը։

---

## 10. MTU և Fragmentation

### MTU --- Maximum Transmission Unit

MTU-ն ցույց է տալիս, թե տվյալ ցանցային ինտերֆեյսով փոխանցվող IP packet-ի
առավելագույն չափը որքան կարող է լինել առանց fragmentation-ի։

Սովորական Ethernet ցանցերում հաճախ հանդիպում է 1500 byte MTU։

### Ինչ խնդիր կարող է առաջանալ

Եթե երկու ցանցային հատվածների MTU-ները տարբեր են, կամ VPN tunnel-ը
լրացուցիչ header-ներ է ավելացնում, որոշ մեծ packet-եր կարող են չանցնել։

Սա կարող է բերել այնպիսի իրավիճակի, երբ՝

- Փոքր հարցումները աշխատում են։
- Որոշ կայքեր կամ ֆայլերի փոխանցումներ կախվում են։
- VPN-ի միջոցով որոշ ծառայություններ չեն աշխատում։

### Գործնական ստուգումներ

Windows:

```powershell
netsh interface ipv4 show subinterfaces
ping 8.8.8.8 -f -l 1472
```

Linux:

```bash
ip link show
ping -M do -s 1472 8.8.8.8
```

Ping-ի payload-ի չափը և IP/ICMP header-ները միասին պետք է հաշվի առնել։
Հրամանների արդյունքը կախված է destination-ի և ճանապարհի MTU-ից։

---

## 11. Packet Capture և Wireshark

### Ինչ է

Wireshark-ը ցանցային traffic-ը գրանցելու և ուսումնասիրելու գործիք է։ Այն
թույլ է տալիս տեսնել packet-երը և հասկանալ՝ ինչ է տեղի ունենում ցանցում։

### Ինչ խնդիր է լուծում

Օգնում է հայտնաբերել՝

- DNS հարցումների ձախողում։
- TCP connection-ի խնդիրներ։
- Retransmission և packet loss-ի նշաններ։
- DHCP գործընթացի խնդիրներ։
- ARP հարցումներ և պատասխաններ։
- Չգաղտնագրված traffic։

### Օգտակար display filters

```text
dns
arp
icmp
tcp
udp
tcp.port == 443
ip.addr == 192.168.1.10
tcp.flags.syn == 1
```

### Գործնական առաջադրանք

1.  Բացիր Wireshark-ը։
2.  Ընտրիր ակտիվ network interface-ը։
3.  Սկսիր capture-ը։
4.  Բացիր որևէ կայք։
5.  Filter արա `dns` և ուսումնասիրիր հարցումն ու պատասխանը։
6.  Filter արա `tcp` և գտիր TCP handshake-ը՝ SYN, SYN-ACK, ACK։

Մի գրանցիր կամ մի ուսումնասիրիր այլ անձանց traffic-ը առանց համապատասխան
թույլտվության։ Գաղտնագրված HTTPS traffic-ի բովանդակությունը սովորաբար չի
երևում որպես պարզ տեքստ։

---

## 12. Network Monitoring և SNMP

### Ինչ է Network Monitoring-ը

Ցանցային մոնիթորինգը սարքերի և կապերի վիճակի շարունակական վերահսկումն է։

Կարելի է վերահսկել՝

- Router և Switch availability։
- Interface utilization։
- Packet errors և drops։
- Bandwidth usage։
- Latency։
- Packet loss։
- CPU և memory utilization։

### SNMP --- Simple Network Management Protocol

SNMP-ն թույլ է տալիս monitoring համակարգին տվյալներ հավաքել
Router-ներից, Switch-երից, սերվերներից և այլ սարքերից։

Հիմնական տարբերակներ՝

- SNMPv1 --- հին տարբերակ։
- SNMPv2c --- լայնորեն հանդիպող, բայց community string-ի պատճառով
  անվտանգության սահմանափակումներով։
- SNMPv3 --- աջակցում է authentication և encryption մեխանիզմներ։

### Գործնական կիրառություն

Zabbix-ի միջոցով կարելի է ավելացնել Switch կամ Router, կարգավորել SNMP-ը
և հետևել՝

- Սարքը հասանելի՞ է։
- Որքան traffic է անցնում յուրաքանչյուր պորտով։
- Պորտը up է, թե down։
- Արդյոք interface errors են առաջանում։

SNMP-ի համար նախընտրելի է SNMPv3-ը, երբ սարքերն ու monitoring համակարգը
աջակցում են դրան։

---

## 13. Load Balancer և Reverse Proxy

### Load Balancer --- ինչ է

Load Balancer-ը մուտքային հարցումները բաշխում է մի քանի backend
սերվերների միջև։

Օրինակ՝

```text
             Users
               |
               v
         Load Balancer
          /    |    \
         v     v     v
       App1   App2   App3
```

### Ինչ խնդիր է լուծում

- Բաշխում է ծանրաբեռնվածությունը։
- Բարձրացնում է հասանելիությունը։
- Կարող է դադարեցնել traffic-ի ուղարկումը չաշխատող սերվերին՝ health
  check-երի հիման վրա։

### Reverse Proxy --- ինչ է

Reverse Proxy-ն միջնորդ է հաճախորդի և backend սերվերների միջև։ Այն կարող
է իրականացնել TLS termination, routing, caching և այլ գործառույթներ։

Օրինակներ՝ NGINX, HAProxy, Envoy։

**Տարբերությունը.** Load balancing-ը traffic-ի բաշխման գործառույթ է, իսկ
reverse proxy-ն միջնորդի դեր է կատարում։ Նույն ծրագիրը կարող է կատարել
երկու գործառույթն էլ։

---

## 14. Wi-Fi և Wireless Networking

### Հիմնական հասկացություններ

- **SSID** --- Wi-Fi ցանցի անունը։
- **Access Point (AP)** --- սարք, որը wireless սարքերին միացնում է
  ցանցին։
- **2.4 GHz / 5 GHz / 6 GHz** --- Wi-Fi-ի օգտագործվող
  հաճախականությունների տիրույթներ։
- **Channel** --- հաճախականության տիրույթի որոշակի հատված։
- **WPA2 / WPA3** --- Wi-Fi անվտանգության մեխանիզմներ։

### Ինչ պետք է իմանա Sysadmin-ը

- Ստեղծել և կարգավորել Wi-Fi SSID։
- Տարանջատել Guest Wi-Fi-ը ներքին ցանցից։
- Օգտագործել WPA2/WPA3։
- Հասկանալ channel interference-ի ազդեցությունը։
- Ստուգել signal strength-ը և roaming-ի խնդիրները։
- Access Point-երը միացնել համապատասխան VLAN-ներին։

---

## 15. Network Topology և ֆիզիկական ենթակառուցվածք

### Ինչ է Network Topology-ն

Network Topology-ն նկարագրում է, թե ինչպես են ցանցի սարքերը ֆիզիկապես
կամ տրամաբանորեն միացված միմյանց։

Հաճախ հանդիպող տեսակներ՝

- **Star** --- սարքերը միացված են կենտրոնական Switch-ին։
- **Mesh** --- սարքերի միջև կան մի քանի այլընտրանքային կապեր։
- **Tree** --- ցանցը կառուցված է հիերարխիկ ձևով։
- **Hybrid** --- տարբեր topology-ների համադրություն։

### Ֆիզիկական մաս

Sysadmin-ը պետք է ճանաչի՝

- UTP Ethernet մալուխներ և RJ45 միակցիչներ։
- Fiber Optic մալուխներ։
- SFP/SFP+ transceiver-ներ։
- Patch Panel։
- Rack և cable management։
- UPS և ցանցային սարքերի սնուցում։

### Գործնական ստուգում

Եթե սարքը ցանցին չի միանում, ստուգիր՝

1.  Մալուխը ճիշտ միացվա՞ծ է։
2.  Switch-ի պորտի link LED-ը վառվո՞ւմ է։
3.  NIC-ը enabled վիճակո՞ւմ է։
4.  Switch-ի պորտը administratively disabled չէ՞։
5.  Ճիշտ VLAN-ում է՞ պորտը։

---

## 16. High Availability, Redundancy և Link Aggregation

### High Availability (HA)

HA-ն համակարգի կամ ծառայության հասանելիությունը բարձր պահելու մոտեցում
է՝ խափանումների դեպքում այլընտրանքային բաղադրիչների միջոցով։

### Redundancy

Կրիտիկական բաղադրիչների կրկնօրինակում է՝ մեկ բաղադրիչի խափանումը ամբողջ
ծառայությունը չկանգնեցնելու համար։

Օրինակներ՝

- Երկու Switch։
- Երկու Router։
- Երկու Internet connection։
- Երկու NIC՝ տարբեր Switch-երի հետ։
- Պահուստային Firewall։

### Link Aggregation

Մի քանի ֆիզիկական Ethernet կապեր միավորվում են մեկ տրամաբանական կապի
մեջ։ Սովորաբար կիրառվում է LACP (IEEE 802.1AX, նախկինում 802.3ad)։

Օգուտները՝

- Ընդհանուր հասանելի bandwidth-ի ավելացում՝ կախված traffic
  distribution-ից։
- Կապերից մեկի խափանման դեպքում շարունակվող աշխատանք՝ եթե մնացած կապը
  բավարար է։

Կարևոր է․ մեկ առանձին հոսքի արագությունը պարտադիր չէ, որ հավասարվի բոլոր
կապերի արագությունների գումարին։

---

## 17. NTP --- Network Time Protocol

### Ինչ է

NTP-ն օգտագործվում է ցանցում սարքերի ժամացույցները համաժամեցնելու համար։

### Ինչու է կարևոր Sysadmin-ի համար

Սերվերների ժամերի տարբերությունը կարող է խնդիրներ առաջացնել՝

- Active Directory authentication-ի ժամանակ։
- Kerberos-ի աշխատանքի ժամանակ։
- Log-երի համեմատության և incident investigation-ի ժամանակ։
- Certificate-ների վավերության ստուգման ժամանակ։
- Distributed համակարգերում։

### Գործնական հրամաններ

Windows:

```powershell
w32tm /query /status
w32tm /query /source
```

Linux:

```bash
timedatectl
timedatectl timesync-status
```

---

## 18. Network Troubleshooting --- գործնական հերթականություն

Երբ օգտատերը հայտնում է, որ «ինտերնետը չի աշխատում» կամ «սերվերը
հասանելի չէ», մի սկսիր պատահական կարգավորումներ փոխելուց։ Աշխատիր
հերթականությամբ։

### Քայլ 1 --- Ֆիզիկական կապ

- Մալուխը միացվա՞ծ է։
- NIC-ը enabled է՞։
- Switch-ի պորտը up է՞։
- Կա՞ link կամ interface error։

### Քայլ 2 --- IP Configuration

Windows:

```powershell
ipconfig /all
```

Linux:

```bash
ip addr
ip route
```

Ստուգիր IP, subnet mask/prefix, gateway և DNS։

### Քայլ 3 --- Local Network

```bash
ping <local-device-ip>
```

Ստուգիր՝ արդյոք հասանելի են նույն subnet-ի սարքերը։

### Քայլ 4 --- Gateway

```bash
ping <gateway-ip>
```

Եթե gateway-ը հասանելի չէ, ստուգիր VLAN-ը, IP configuration-ը, ARP-ը,
Switch-ի պորտը և Gateway-ի վիճակը։

### Քայլ 5 --- External IP

```bash
ping 1.1.1.1
```

Եթե Gateway-ը հասանելի է, բայց արտաքին IP-ն՝ ոչ, ստուգիր routing-ը,
NAT-ը, Firewall-ը և ISP կապը։ Հիշիր՝ որոշ սերվերներ չեն պատասխանում ICMP
ping-ին։

### Քայլ 6 --- DNS

Windows:

```powershell
nslookup example.com
```

Linux:

```bash
dig example.com
```

Եթե IP-ով կապ կա, բայց domain-ով՝ ոչ, ստուգիր DNS resolver-ը և DNS
record-ները։

### Քայլ 7 --- Port և Service

Windows:

```powershell
Test-NetConnection <server-ip> -Port 443
```

Linux:

```bash
nc -vz <server-ip> 443
ss -tulpn
```

Ստուգիր՝ անհրաժեշտ պորտը հասանելի՞ է, և սերվերի վրա համապատասխան
ծառայությունը լսո՞ւմ է այդ պորտին։

### Քայլ 8 --- Route Path և Packet Capture

```bash
traceroute <destination>
```

Windows-ում՝

```powershell
tracert <destination>
```

Ավելի խորքային վերլուծության համար օգտագործիր Wireshark կամ tcpdump։

---

# System Administrator-ի Networking Practice Checklist

Ստորև նշված առաջադրանքները կատարիր լաբորատոր միջավայրում՝ VirtualBox,
VMware կամ ֆիզիկական սարքավորումներով։

## Հիմնական ցանցային կոնֆիգուրացիա

- [ ] Windows-ում գտնել IP, MAC, Gateway և DNS։
- [ ] Linux-ում գտնել IP, interface և routing table։
- [ ] Ձեռքով կարգավորել Static IP։
- [ ] DHCP-ով ստանալ IP։
- [ ] Ստուգել DNS resolution-ը։
- [ ] Գտնել սարքի MAC հասցեն ARP table-ում։

## Switching և VLAN

- [ ] Հասկանալ Switch-ի MAC address table-ը։
- [ ] Ստեղծել առնվազն երկու VLAN։
- [ ] Կարգավորել Access Port։
- [ ] Կարգավորել Trunk Port։
- [ ] Ստուգել տարբեր VLAN-ների միջև հաղորդակցությունը։
- [ ] Հասկանալ STP-ի Root Bridge և blocking port գաղափարները։

## Routing և Security

- [ ] Դիտել Windows և Linux routing table-ները։
- [ ] Ավելացնել և հեռացնել Static Route։
- [ ] Կարգավորել Firewall rule։
- [ ] Փորձարկել թույլատրված և արգելված TCP պորտերը։
- [ ] Կարգավորել VPN լաբորատոր միջավայրում։
- [ ] Հասկանալ NAT և Port Forwarding-ի գործնական տարբերությունը։

## Monitoring և Troubleshooting

- [ ] Wireshark-ով դիտել DNS հարցում։
- [ ] Wireshark-ով դիտել TCP 3-way handshake։
- [ ] Wireshark-ով դիտել ARP request/reply։
- [ ] Zabbix-ում ավելացնել սարք SNMP-ով։
- [ ] Ստուգել interface utilization-ը։
- [ ] Արհեստականորեն ստեղծել DNS կամ Gateway խնդիր և գտնել պատճառը։
- [ ] Ստուգել MTU-ի հետ կապված խնդիրների նշանները։

---
