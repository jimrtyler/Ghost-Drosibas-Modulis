# 👻 Ghost Drošības Modulis
**PowerShell Bāzēts Windows un Azure Drošības Stiprināšanas Rīks**

> **Proaktīva drošības stiprināšana Windows galapunktiem un Azure vidēm.** Ghost nodrošina PowerShell bāzētas stiprināšanas funkcijas, kas var palīdzēt samazināt izplatītos uzbrukumu vektorus, atslēdzot nevajadzīgus pakalpojumus un protokolus.

## ⚠️ Svarīgi Brīdinājumi

**NEPIECIEŠAMA TESTĒŠANA**: Vienmēr vispirms pārbaudiet Ghost ne-ražošanas vidēs. Pakalpojumu atslēgšana var ietekmēt likumīgas biznesa funkcijas.

**NAV GARANTIJU**: Kaut arī Ghost mērķē uz izplatītiem uzbrukumu vektoriem, neviens drošības rīks nevar novērst visus uzbrukumus. Tas ir viens components visaptverošā drošības stratēģijā.

**DARBĪBAS IETEKME**: Dažas funkcijas var ietekmēt sistēmas funkcionalitāti. Rūpīgi pārskatiet katru iestatījumu pirms izvietošanas.

**PROFESIONĀLĀ NOVĒRTĒŠANA**: Ražošanas vidēm konsultējieties ar drošības speciālistiem, lai nodrošinātu, ka iestatījumi atbilst jūsu organizācijas vajadzībām.

## 📊 Drošības Ainava

Izpirkumprogrammatūras bojājumi sasniedza **57 miljardus dolāru 2025. gadā**, pētījumi norāda, ka daudzi veiksmīgi uzbrukumi izmanto pamata Windows pakalpojumus un nepareizas konfigurācijas. Izplatīti uzbrukumu vektori ietver:

- **90% izpirkumprogrammatūras incidentu** iesaista RDP izmantošanu
- **SMBv1 ievainojamības** iespējoja uzbrukumus kā WannaCry un NotPetya
- **Dokumentu makro** paliek primārā ļaunprogrammatūras piegādes metode
- **USB bāzēti uzbrukumi** turpina mērķēt uz gaisa spraugu tīkliem
- **PowerShell ļaunprātīga izmantošana** ir ievērojami palielinājusies pēdējos gados

## 🛡️ Ghost Drošības Funkcijas

Ghost nodrošina **16 Windows stiprināšanas funkcijas** plus **Azure drošības integrāciju**:

### Windows Galapunkta Stiprināšana

| Funkcija | Mērķis | Apsvērumi |
|----------|---------|----------------|
| `Set-RDP` | Pārvalda Attālās Darbvirsmas piekļuvi | Var ietekmēt attālo administrēšanu |
| `Set-SMBv1` | Kontrolē mantoto SMB protokolu | Nepieciešams ļoti vecām sistēmām |
| `Set-AutoRun` | Kontrolē AutoPlay/AutoRun | Var ietekmēt lietotāju ērtības |
| `Set-USBStorage` | Ierobežo USB uzglabāšanas ierīces | Var ietekmēt likumīgu USB izmantošanu |
| `Set-Macros` | Kontrolē Office makro izpildi | Var ietekmēt makro iespējotos dokumentus |
| `Set-PSRemoting` | Pārvalda PowerShell attālināšanu | Var ietekmēt attālo pārvaldību |
| `Set-WinRM` | Kontrolē Windows Attālo Pārvaldību | Var ietekmēt attālo administrēšanu |
| `Set-LLMNR` | Pārvalda nosaukumu izšķiršanas protokolu | Parasti droši atslēgt |
| `Set-NetBIOS` | Kontrolē NetBIOS pār TCP/IP | Var ietekmēt mantotās lietotnes |
| `Set-AdminShares` | Pārvalda administratīvos koplietojumus | Var ietekmēt attālo failu piekļuvi |
| `Set-Telemetry` | Kontrolē datu vākšanu | Var ietekmēt diagnostikas spējas |
| `Set-GuestAccount` | Pārvalda Viesa kontu | Parasti droši atslēgt |
| `Set-ICMP` | Kontrolē ping atbildes | Var ietekmēt tīkla diagnostiku |
| `Set-RemoteAssistance` | Pārvalda Attālo Palīdzību | Var ietekmēt palīdzības dienesta operācijas |
| `Set-NetworkDiscovery` | Kontrolē tīkla atklāšanu | Var ietekmēt tīkla pārlūkošanu |
| `Set-Firewall` | Pārvalda Windows Ugunsmūri | Kritisks tīkla drošībai |

### Azure Mākoņa Drošība

| Funkcija | Mērķis | Prasības |
|----------|---------|--------------|
| `Set-AzureSecurityDefaults` | Iespējo pamata Azure AD drošību | Microsoft Graph atļaujas |
| `Set-AzureConditionalAccess` | Konfigurē piekļuves politikas | Azure AD P1/P2 licencēšana |
| `Set-AzurePrivilegedUsers` | Auditē privilēģētos kontus | Globālā Administratora atļaujas |

### Uzņēmuma Izvietošanas Iespējas

| Metode | Lietošanas Gadījums | Prasības |
|--------|----------|--------------|
| **Tiešā Izpilde** | Testēšana, mazas vides | Vietējās administratora tiesības |
| **Grupas Politika** | Domēna vides | Domēna administrators, GP pārvaldība |
| **Microsoft Intune** | Mākoņa pārvaldītas ierīces | Intune licencēšana, Graph API |

## 🚀 Ātrs Sākums

### Drošības Novērtēšana
```powershell
# Ielādēt Ghost moduli
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1

# Pārbaudīt pašreizējo drošības stāvokli
Get-Ghost
```

### Pamata Stiprināšana (Vispirms Testēt)
```powershell
# Būtiska stiprināšana - vispirms testēt laboratorijas vidē
Set-Ghost -SMBv1 -AutoRun -Macros

# Pārskatīt izmaiņas
Get-Ghost
```

### Uzņēmuma Izvietošana
```powershell
# Grupas Politikas izvietošana (domēna vides)
Set-Ghost -SMBv1 -AutoRun -GroupPolicy

# Intune izvietošana (mākoņa pārvaldītas ierīces)
Set-Ghost -SMBv1 -RDP -USBStorage -Intune
```

## 📋 Instalēšanas Metodes

### 1. iespēja: Tiešā Lejupielāde (Testēšana)
```powershell
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1
```

### 2. iespēja: Moduļa Instalēšana
```powershell
# Instalēt no PowerShell Gallery (kad pieejams)
Install-Module Ghost -Scope CurrentUser
Import-Module Ghost
```

### 3. iespēja: Uzņēmuma Izvietošana
```powershell
# Kopēt uz tīkla vietu Grupas Politikas izvietošanai
# Konfigurēt Intune PowerShell skriptus mākoņa izvietošanai
```

## 💼 Lietošanas Gadījumu Piemēri

### Mazs Bizness
```powershell
# Pamata aizsardzība ar minimālu ietekmi
Set-Ghost -SMBv1 -AutoRun -Macros -ICMP
```

### Veselības Aprūpes Vide
```powershell
# HIPAA fokusēta stiprināšana
Set-Ghost -SMBv1 -RDP -USBStorage -AdminShares -Telemetry
```

### Finanšu Pakalpojumi
```powershell
# Augstas drošības konfigurācija
Set-Ghost -RDP -SMBv1 -AutoRun -USBStorage -Macros -PSRemoting -AdminShares
```

### Mākoņa Pirmā Organizācija
```powershell
# Intune pārvaldīta izvietošana
Connect-IntuneGhost -Interactive
Set-Ghost -SMBv1 -RDP -AutoRun -Macros -Intune
```

## 🔍 Funkciju Detaļas

### Pamata Stiprināšanas Funkcijas

#### Tīkla Pakalpojumi
- **RDP**: Bloķē attālās darbvirsmas piekļuvi vai randomizē portu
- **SMBv1**: Atslēdz mantoto failu koplietošanas protokolu
- **ICMP**: Novērš ping atbildes izlūkošanai
- **LLMNR/NetBIOS**: Bloķē mantoto nosaukumu izšķiršanas protokolus

#### Lietotņu Drošība
- **Macros**: Atslēdz makro izpildi Office lietotnēs
- **AutoRun**: Novērš automātisku izpildi no noņemamiem datu nesējiem

#### Attālā Pārvaldība
- **PSRemoting**: Atslēdz PowerShell attālās sesijas
- **WinRM**: Aptur Windows Attālo Pārvaldību
- **Remote Assistance**: Bloķē attālās palīdzības savienojumus

#### Piekļuves Kontrole
- **Admin Shares**: Atslēdz C$, ADMIN$ koplietojumus
- **Guest Account**: Atslēdz Viesa konta piekļuvi
- **USB Storage**: Ierobežo USB ierīču izmantošanu

### Azure Integrācija
```powershell
# Savienoties ar Azure nomnieku
Connect-AzureGhost -Interactive

# Iespējot drošības noklusējumus
Set-AzureSecurityDefaults -Enable

# Konfigurēt nosacīto piekļuvi
Set-AzureConditionalAccess -BlockLegacyAuth -RequireMFA

# Auditēt privilēģētos lietotājus
Set-AzurePrivilegedUsers -AuditOnly
```

### Intune Integrācija (Jauna v2)
```powershell
# Savienoties ar Intune
Connect-IntuneGhost -Interactive

# Izvietot caur Intune politikām
Set-IntuneGhost -Settings @{
    RDP = $true
    SMBv1 = $true
    USBStorage = $true
    Macros = $true
}
```

## ⚠️ Svarīgi Apsvērumi

### Testēšanas Prasības
- **Laboratorijas Vide**: Vispirms testēt visus iestatījumus izolētā vidē
- **Pakāpeniska Izvietošana**: Pakāpeniski izrullēt, lai identificētu problēmas
- **Atsaukšanas Plāns**: Nodrošināt, ka varat atsaukt izmaiņas, ja nepieciešams
- **Dokumentācija**: Ierakstīt, kuri iestatījumi darbojas jūsu vidē

### Potenciālā Ietekme
- **Lietotāju Produktivitāte**: Daži iestatījumi var ietekmēt ikdienas darbplūsmas
- **Mantotās Lietotnes**: Vecākas sistēmas var prasīt noteiktus protokolus
- **Attālā Piekļuve**: Apsveriet ietekmi uz likumīgu attālo administrēšanu
- **Biznesa Procesi**: Pārbaudiet, ka iestatījumi neplāisa kritiskās funkcijas

### Drošības Ierobežojumi
- **Dziļā Aizsardzība**: Ghost ir viens drošības slānis, nevis pilnīgs risinājums
- **Nepārtraukta Pārvaldība**: Drošībai nepieciešama nepārtraukta uzraudzība un atjaunojumi
- **Lietotāju Apmācība**: Tehniskā kontrole jāsavieno ar drošības apzināšanos
- **Draudu Evolūcija**: Jaunas uzbrukumu metodes var apiet pašreizējās aizsardzības

## 🎯 Uzbrukumu Scenāriju Piemēri

Kaut arī Ghost mērķē uz izplatītiem uzbrukumu vektoriem, konkrētā novēršana ir atkarīga no pareizas ieviešanas un testēšanas:

### WannaCry Stila Uzbrukumi
- **Mazināšana**: `Set-Ghost -SMBv1` atslēdz ievainojamo protokolu
- **Apsvērumi**: Nodrošināt, ka nevienai mantotajai sistēmai nav vajadzīgs SMBv1

### RDP Bāzēta Izpirkumprogrammatūra
- **Mazināšana**: `Set-Ghost -RDP` bloķē attālās darbvirsmas piekļuvi
- **Apsvērumi**: Var prasīt alternatīvas attālās piekļuves metodes

### Dokumentu Bāzēta Ļaunprogrammatūra
- **Mazināšana**: `Set-Ghost -Macros` atslēdz makro izpildi
- **Apsvērumi**: Var ietekmēt likumīgus makro iespējotos dokumentus

### USB Piegādātie Draudi
- **Mazināšana**: `Set-Ghost -USBStorage -AutoRun` ierobežo USB funkcionalitāti
- **Apsvērumi**: Var ietekmēt likumīgu USB ierīču izmantošanu

## 🏢 Uzņēmuma Funkcijas

### Grupas Politikas Atbalsts
```powershell
# Piemērot iestatījumus caur Grupas Politikas reģistru
Set-Ghost -SMBv1 -RDP -AutoRun -GroupPolicy

# Iestatījumi piemērojas visā domēnā pēc GP atjaunošanas
gpupdate /force
```

### Microsoft Intune Integrācija
```powershell
# Izveidot Intune politikas Ghost iestatījumiem
Set-IntuneGhost -Settings $GhostSettings -Interactive

# Politikas izvietojas pārvaldītajās ierīcēs automātiski
```

### Atbilstības Ziņošana
```powershell
# Ģenerēt drošības novērtēšanas ziņojumu
Get-Ghost | Export-Csv -Path "SecurityAudit-$(Get-Date -Format 'yyyy-MM-dd').csv"

# Azure drošības stāvokļa ziņojums
Get-AzureGhost | Out-File "AzureSecurityReport.txt"
```

## 📚 Labākās Prakses

### Pirms Izvietošanas
1. **Dokumentēt Pašreizējo Stāvokli**: Palaidiet `Get-Ghost` pirms izmaiņām
2. **Rūpīgi Testēt**: Validēt ne-ražošanas vidē
3. **Plānot Atsaukšanu**: Ziniet, kā atsaukt katru iestatījumu
4. **Ieinteresēto Personu Pārskatīšana**: Nodrošiniet, ka biznesa vienības apstiprina izmaiņas

### Izvietošanas Laikā
1. **Pakāpenisks Pieejas Veids**: Vispirms izvietot pilotgrupām
2. **Uzraudzīt Ietekmi**: Sekot lietotāju sūdzībām vai sistēmas problēmām
3. **Dokumentēt Problēmas**: Ierakstīt jebkuras problēmas turpmākai atsaucei
4. **Komunicēt Izmaiņas**: Informēt lietotājus par drošības uzlabojumiem

### Pēc Izvietošanas
1. **Regulārs Novērtējums**: Periodiski palaidiet `Get-Ghost`, lai pārbaudītu iestatījumus
2. **Atjaunot Dokumentāciju**: Uzturēt aktuālas drošības konfigurācijas
3. **Pārskatīt Efektivitāti**: Uzraudzīt drošības incidentus
4. **Nepārtraukts Uzlabojums**: Pielāgot iestatījumus, balstoties uz draudu ainavu

## 🔧 Problēmu Novēršana

### Biežās Problēmas
- **Atļauju Kļūdas**: Nodrošināt paaugstinātu PowerShell sesiju
- **Pakalpojumu Atkarības**: Dažiem pakalpojumiem var būt atkarības
- **Lietotņu Saderība**: Testēt ar biznesa lietotnēm
- **Tīkla Savienojamība**: Pārbaudīt, ka attālā piekļuve vēl darbojas

### Atgūšanas Iespējas
```powershell
# Atkārtoti iespējot konkrētus pakalpojumus, ja nepieciešams
Set-RDP -Enable
Set-SMBv1 -Enable
Set-AutoRun -Enable
Set-Macros -Enable
```

## 👨‍💻 Par Autoru

**Jim Tyler** - Microsoft MVP PowerShell
- **YouTube**: [@PowerShellEngineer](https://youtube.com/@PowerShellEngineer) (10,000+ sekotāji)
- **Jaunumu Vēstule**: [PowerShell.News](https://powershell.news) - Nedēļas drošības informācija
- **Autors**: "PowerShell for Systems Engineers"
- **Pieredze**: Dekādes PowerShell automatizācijas un Windows drošības

## 📄 Licence un Atbildības Ierobežojums

### MIT Licence
Ghost tiek nodrošināts saskaņā ar MIT licenci bezmaksas izmantošanai, modificēšanai un izplatīšanai.

### Drošības Atbildības Ierobežojums
- **Nav Garantiju**: Ghost tiek nodrošināts "kā ir" bez jebkāda veida garantijas
- **Nepieciešama Testēšana**: Vienmēr testēt ne-ražošanas vidēs vispirms
- **Profesionālas Vadlīnijas**: Konsultēties ar drošības speciālistiem ražošanas izvietojumiem
- **Darbības Ietekme**: Autori nav atbildīgi par jebkādiem darbības traucējumiem
- **Visaptveroša Drošība**: Ghost ir viens komponente pilnīgā drošības stratēģijā

### Atbalsts
- **GitHub Issues**: [Ziņot par kļūdām vai pieprasīt funkcijas](https://github.com/jimrtyler/Ghost/issues)
- **Dokumentācija**: Izmantojiet `Get-Help <function> -Full` detalizētai palīdzībai
- **Kopiena**: PowerShell un drošības kopienas forumi

---

**🔒 Stipriniet savu drošības stāvokli ar Ghost - bet vienmēr vispirms testējiet.**

```powershell
# Sāciet ar novērtēšanu, ne pieņēmumiem
Get-Ghost
```

**⭐ Dodiet zvaigzni šim repository, ja Ghost palīdz uzlabot jūsu drošības stāvokli!**