# 🔻تمرین عملی مباحث +Security

## 🔹محیط کار و توپولوژی

![Topology](Topology.png)
**GNS3**⬆️




## 🔹هدف

- با **استفاده از** مجازی‌سازی در GNS3 و VMWare Workstation محیطی طراحی کنیم که در 6 مرحله مختلف بخش خوبی از مباحث +Security رو پوشش بدیم.
    
- **هدف** از این سناریو اینه که +Security رو صرفا تئوری نگذرونده باشیم، و کلی قابلیت ریز اما مهمی که داخل دوره‌ها نیست رو یاد گرفت!




## 🔹اقدامات و کانفیگ‌ها

### 🔸اقدامات

#### ▫️مرحله 0 - Connectivity & Basics


|      قابلیت       | محل پیاده‌سازی | دلیل                             |
| :---------------: | :------------: | -------------------------------- |
|    IP Address     |    کل شبکه     | مشخصه                            |
|    DHCP Server    |    RouterOS    | دادن IP به Staff, Guests, Admins |
| Trunk Interfaces  |   CSW & ASWs   | نیاز برای ارتباطات اولیه         |
| Access Interfaces |      ASWs      | نیاز برای ارتباطات اولیه         |
|     Password      |    کل شبکه     | پایه‌ترین لایه دفاعی             |


#### ▫️مرحله 1 - Layer2 Security


|           قابلیت           | محل پیاده‌سازی | دلیل                              |
| :------------------------: | :------------: | :-------------------------------- |
| Port Security + Sticky MAC |  ASW1 و ASW2   | محدودکردن دستگاه‌های متصل به پورت |
|   Unused Ports Shutdown    |  هر سه Switch  | کاهش سطح حمله فیزیکی              |
|      STP (Rapid PVST)      |  هر سه Switch  | جلوگیری از اتصال سوئیچ غیرمجاز    |
|       DHCP Snooping        |  CSW و ASWها   | مقابله با Rogue DHCP              |
|   Dynamic ARP Inspection   |      ASW2      | مقابله با ARP Spoofing            |
|      IP Source Guard       | پورت‌های ASW2  | جلوگیری از IP Spoofing            |


#### ▫️مرحله 2 - Network Segmentation & Firewall


|      قابلیت       | محل پیاده‌سازی | دلیل                                    |
| :---------------: | :------------: | :-------------------------------------- |
| Stateful Firewall |  MikroTik CHR  | کنترل ارتباطات بر اساس وضعیت Connection |
|   Default Deny    |  MikroTik CHR  | مسدودکردن ارتباطات غیرضروری             |
| Egress Filtering  |  MikroTik CHR  | کنترل ارتباطات خروجی                    |
|  Guest Isolation  |    VLAN 30     | جلوگیری از دسترسی Guest به منابع داخلی  |
|        NAT        |  MikroTik CHR  | مدیریت دسترسی اینترنتی                  |
| Router Hardening  |  MikroTik CHR  | جلوگیری از دسترسی بی‌‌مورد به روتر      |


#### ▫️مرحله 3 - Secure Network Management


|           قابلیت           |  محل پیاده‌سازی  | دلیل                                |
| :------------------------: | :--------------: | ----------------------------------- |
|            SSH             | Cisco و MikroTik | مدیریت امن تجهیزات                  |
| AAA و Local Authentication | Cisco و MikroTik | کنترل هویت مدیران                   |
|       Management ACL       |   تجهیزات شبکه   | محدودکردن دسترسی مدیریتی به Lubuntu |
|           SNMPv3           |   تجهیزات شبکه   | مانیتورینگ امن                      |
|     NTP Authentication     |   تجهیزات شبکه   | اعتماد به منبع زمان                 |
|     Centralized Syslog     |     Lubuntu      | جمع‌آوری متمرکز لاگ‌ها              |
|    Configuration Backup    |   تجهیزات شبکه   | امکان بازیابی تنظیمات               |


#### ▫️مرحله 4 - Windows & Identity Security


|              قابلیت               |     محل پیاده‌سازی      | دلیل                           |
| :-------------------------------: | :---------------------: | ------------------------------ |
|         Active Directory          |     Windows Server      | مدیریت متمرکز هویت             |
|      User & Group Management      |     Windows Server      | کنترل دسترسی کاربران           |
|           Group Policy            |     Windows Server      | اعمال سیاست‌های امنیتی         |
| Account Lockout / Password Policy |     Windows Server      | کاهش ریسک دسترسی غیرمجاز       |
|     NTFS & Share Permissions      |     Windows Server      | حفاظت از اطلاعات               |
|     Windows Defender Firewall     |     Windows Client      | کنترل ارتباطات سیستم           |
|         Windows Auditing          |     Server و Client     | ثبت رویدادهای امنیتی           |
|               LAPS                | Windows Server و Client | مدیریت امن Local Administrator |


#### ▫️مرحله 5 - Security Assessment & Monitoring


|     ابزار / قابلیت     |   محل پیاده‌سازی   | دلیل                   |
| :--------------------: | :----------------: | ---------------------- |
|          Nmap          |      Lubuntu       | کشف پورت‌ها و سرویس‌ها |
|       Wireshark        |   Lubuntu / GNS3   | تحلیل ترافیک           |
| Vulnerability Scanning | Lubuntu یا VM مجزا | شناسایی آسیب‌پذیری‌ها  |
|      Log Analysis      |      Lubuntu       | تحلیل رخدادها          |
|   Incident Response    |      کل شبکه       | بررسی و پاسخ به رخداد  |


#### ▫️مرحله 6 - Cryptography, Recovery & Risk


|           قابلیت            |  محل پیاده‌سازی  | دلیل                           |
| :-------------------------: | :--------------: | ------------------------------ |
|     PKI و Certificates      |  Windows Server  | ایجاد زیرساخت اعتماد           |
|         TLS / HTTPS         | سرویس آزمایشگاهی | حفاظت از ارتباطات              |
| Hashing و Digital Signature |     Lubuntu      | بررسی Integrity و Authenticity |
|      Backup & Restore       |  Windows Server  | بازیابی اطلاعات                |
|          RPO / RTO          |  سناریوی سازمان  | تعیین اهداف بازیابی            |
|       Risk Assessment       |     کل پروژه     | شناسایی و اولویت‌بندی ریسک‌ها  |


### 🔸کانفیگ‌ها

#### ▫️کانفیگ‌های روی RouterOS

- دستورات وارد شده برای [RouterOS-Firewall](RouterOS-Firewall.md)


#### ▫️کانفیگ‌‌‌های روی SWها

 - دستورات وارد شده برای [IOSvL2-CSW](IOSvL2-CSW.md)
	
- دستورات وارد شده برای [IOSvL2-ASW1](./Sources/Configs/IOSvL2-ASW1.md)
	
- دستورات وارد شده برای [IOSvL2-ASW2](./Sources/Configs/IOSvL2-ASW2.md)


#### ▫️اقدامات روی Windows Server




#### ▫️کانفیگ‌های روی Lubuntu

- دستورات وارد شده برای [Lubuntu-Admin](./Sources/Configs/Lubuntu-Admin.md)




## 🔹راستی آزمایی

#### ▫️مرحله 0 - Connectivity

>**آزمایش**:
>برقراری ارتباط بین Endpointها.

اجرای`ping`بین Endpointها⬇️
![[0 - Ping.png]]


#### ▫️مرحله 1 - Layer2 Security

>**آزمایش:**
>اتصال MAC غیرمجاز، DHCP Server جعلی، ARP Spoofing و بررسی رفتار Switchها.

1. تست Port Security⬇️
![[1 - Port Security - ASW2.png]]

2. خاموش بودن Portهای بی‌مصرف⬇️
![[1 - Unused Ports Shutdown.png]]

3. تست Rapid PVST (تست BPDU Guard و Root Guard)⬇️
![[1 - Rapid PVST - ASW2.png]]

4. تست DHCP Snooping⬇️
![[1 - DHCP Snooping - ASW1.png]]
>**نکته**:
>برای تست روی، Lubuntu با`dnsmasq`یه DHCP Server **موقت** راه انداختم‼️

5. تست DAI⬇️
![[1 - DAI - ASW1.png]]
>**نکته**:
>برای تست، روی Lubuntu با **ChatGPT** یه Python Script نوشتیم که از **Scapy** استفاده میکرد؛ و ARP Packet جعلی میفرستاد‼️


#### ▫️مرحله 2 - Network Segmentation & Firewall

>**آزمایش:**
>بررسی اینکه Guest به Server یا Management دسترسی **نداشته** باشه، Staff فقط به سرویس‌های **مجاز** دسترسی داشته باشه و Admin امکان دسترسی به همه رو **داشته** باشه.

1. 














#### ▫️مرحله 3 - Secure Network Management

>**آزمایش:**
>تلاش برای مدیریت تجهیزات از VLAN 20 و 30، بررسی لاگ‌های مدیریتی و تست SNMPv3.




#### ▫️مرحله 4 - Windows & Identity Security

>**آزمایش:**
>تلاش برای دسترسی غیرمجاز به Shared Folder، ورود ناموفق، بررسی GPO و تحلیل Event Viewer.




#### ▫️مرحله 5 - Security Assessment & Monitoring

>**آزمایش:**
>شناسایی سرویس‌های غیرضروری، ایجاد چند رویداد آزمایشگاهی، بررسی لاگ‌ها و تهیه گزارش Incident.




#### ▫️مرحله 6 - Cryptography, Recovery & Risk

>**آزمایش:**
>راه‌اندازی HTTPS با Certificate آزمایشگاهی، اعتبارسنجی گواهی، تهیه Backup و بازیابی اطلاعات.






## 🔹چالش‌ها

**مشکل** کم نبود:

1. توی همون مرحله 1، فهمیدم که "آدرس‌های مک Virtual Interfaceهایی که **GNS3** داخل کامپیوتر خودم ساخته هم از ASWها عبور میکنن و چون من`sw po max 1`تنظیم کرده بودم، اینترفیس رو حالت`err-disable`میرفت"❌
	
2. 
	


 **راه‌حل** مشکلات:

1. **مجبور** به استفاده از`sw po max 2`شدم؛ اما جای نگرانی نبود و واقعا اگه یه Endpoint دیگه اضافه میشد اینترفیس رو حالت`err-disable`میرفت✅
	
2. 
	




## 🔹نتیجه

>

