# Požadavky na aktualizování záznamů v reliefu pro Průzkum novodobých fondů (CZBRD) pomocí X-Serveru Alephu
Pokud je u záznamu uloženo sysNo pokračuje se na volbu [1](https://github.com/NKCR-INPROVE/czbrd/wiki/AktualizaceAleph#1-zn%C3%A1me-sysno-z%C3%A1znamu), jinak se pokračuje na volby [2](https://github.com/NKCR-INPROVE/czbrd/wiki/AktualizaceAleph#2-sysno-z%C3%A1znamu-je-nezn%C3%A1m%C3%A9-ale-zn%C3%A1me-%C4%8Darov%C3%BD-k%C3%B3d-%C4%8Di-%C4%8D%C3%ADslo-%C4%8Cnb).
<br>
## 1. Známe sysNo záznamu

1a. Pro aktualizování záznamů, u kterých je uložen sysNo (identifikační systémové číslo záznamu) se používá funkce: http://..webAdresaAlephServeru../X/?op=ill_get_doc&doc_number=..docNumber..&library=..library..<br>
Výsledkem je pak následující XML dokument:<br>
`<?xml version = "1.0" encoding = "UTF-8"?>`<br>
`<ill-get-doc>`<br>
 `<record xmlns="http://www.loc.gov/MARC21/slim/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.loc.gov/MARC21/slim http://www.loc.gov/standards/marcxml/schema/MARC21slim.xsd">` <br>
  `<leader>-----xxx-x00--------0000</leader>` <br>
  `<controlfield tag="001">angl00000</controlfield>` <br>
  `<controlfield tag="003">CZ-XXXX</controlfield>` <br>
  `<controlfield tag="005">00000000000000.0</controlfield>` <br>
  `<controlfield tag="007">xx</controlfield>` <br>
  `<controlfield tag="008">000000s0000----xr------------0|0-0-eng--</controlfield>` <br>
  `<datafield tag="015" ind1=" " ind2=" ">` <br>
   `<subfield code="a">cnb000000000</subfield>` <br>
  `</datafield>` <br>
  `<datafield tag="020" ind1=" " ind2=" ">` <br>
   `<subfield code="a">00-00000-00-0</subfield>` <br>
   `<subfield code="q">(brož.)</subfield>` <br>
  `</datafield>` <br>
  `<datafield ......>` <br>
   `.......` <br>
  `</datafield>` <br>
 `</record>` <br>
 `<session-id>......</session-id>` <br>
`</ill-get-doc>` <br>
 <br>
1b. <br>
Záznam exempláře 	- https://..webAdresaAlephServeru../X?op=item-data&doc_number=..docNumber..&base=..base.. <br>
Výsledkem je pak následující XML dokument: <br>
`<item-data>` <br>
 `<item>` <br>
  `<rec-key>000000000000000</rec-key>` <br>
  `<barcode>0000000000</barcode>` <br>
  `<sub-library>XXXX</sub-library>` <br>
  `<collection/>` <br>
  `<item-status>00</item-status>` <br>
  `<note/>` <br>
  `<call-no-1>Xx000000</call-no-1>` <br>
  `<call-no-2/>` <br>
  `<description/>` <br>
  `<chronological-i/>` <br>
  `<chronological-j/>` <br>
  `<chronological-k/>` <br>
  `<enumeration-a/>` <br>
  `<enumeration-b/>` <br>
  `<enumeration-c/>` <br>
  `<library>XXXX</library>` <br>
  `<on-hold>N</on-hold>` <br>
  `<requested>N</requested>` <br>
  `<expected>N</expected>` <br>
 `</item>` <br>
 `<session-id>.................</session-id>` <br>
`</item-data>` <br>
  <br>
## 2. SysNo záznamu je neznámé, ale známe čarový kód či číslo ČNB.
V tomto případě se používá následující sekvence linků. <br>
2a. známe čČnb 		- http://..webAdresaAlephServeru../X/?op=find&request=cnb=..ccnb..&base=..base.. <br>
2b. známe čarovýKód	- http://..webAdresaAlephServeru../X/?op=find&request=bar=..carovyKod..&base=..base.. <br>
Výsledkem je následující XML dokument: <br>
`<find>` <br>
 `<set_number>000000</set_number>` <br>
 `<no_records>000000001</no_records>` <br>
 `<no_entries>000000001</no_entries>` <br>
 `<session-id>.................</session-id>` <br>
`</find>` <br>
Z XML dokumentu se vezmou hodnoty v set_number, no_record a no_entries, ze kterých se skládá další link, použitý v bodu 3.<br>
 <br>
## 3. Načítání pomocí setu a čísla záznamu
3a. známe setNumber a noRecord - http://..webAdresaAlephServeru../X/?op=present&set_no=..setNumber..&set_entry=..noRecord..&base= <br>
3b. známe setNumber, noRecord a noEntries (je různé od noRecord) - http://..webAdresaAlephServeru../X/?op=present&set_no=..setNumber..&set_entry=..noRecord..,..noEntries..&base=..base.. <br>
Výsledkem je následující XML dokument, z něj nás zajímá pouze hodnota v poli doc_number, ta se použije ve volání v 1a, čímž získáme záznam titulu a následně v 1b získáme záznam(y) exempláře(ů): <br>
`<present>` <br>
 `<record>` <br>
  `<record_header>` <br>
   `<set_entry>000000001</set_entry>` <br>
  `</record_header>` <br>
  `<doc_number>00000000</doc_number>` <br>
  `<metadata>` <br>
   `<oai_marc>` <br>
    `.......` <br>
   `</oai_marc>` <br>
  `</metadata>` <br>
 `</record>` <br>
 `<session-id>.................</session-id>` <br>
 `</present>`	 <br>
 <br>
## 4. Popis proměnných použitých v příkladech linků
 - ..webAdresaAlephServeru.. - adresa serveru, kde je zpřístupn X-Server Alephu s následujícími funkcemi: <br>
	- ill_get_doc <br>
	- find <br>
	- present <br>
	- item-data <br>
 - ..docNumber.. 	- číslo záznamu <br>
 - ..library.. 		- označení knihovny <br>
 - ..base.. 		- base knihovny <br>
 - ..setNumber.. 	- číslo setu <br>
 - ..noRecord.. 	- číslo záznamů <br>
 - ..noEntries.. 	- počet záznamů (nepovinné) <br>
