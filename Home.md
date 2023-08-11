# Järjestelmädokumenttien luominen
Järjestelmädokumenttien tarkoitus on kertoa toiselle ammattilaiselle, miten järjestelmävoidaan tarvittaessa asentaa uudelleen. Se ei ole yksityiskohtainen asennusohje: oletetaan, että ammattilainen osaa perusasiat. Tärkeää on kertoa oletusasetuksista poikkeavat asetukset.


| Asetus | Arvo |
|---|---|
RAM | 4 GB
FDD | 60GB
CPU Core | 4

```powershell
$Tiedosto = "C:\Users\ADM\Documents\newusers.csv
$UudetKäyttäjät = Get-ADUser -filter *

```