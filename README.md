# M-VAVE FM-1 na macOS

Zapiski o varnostnem kopiranju in obnovi sintetizatorja FM-1. Projekt je neodvisen od proizvajalca.

## Pred prvo spremembo

1. FM-1 poveži neposredno s podatkovnim kablom USB. Shrani delo na napravi, saj jo preklop v način za prenos ponovno zažene.
2. V [M-Flasherju](https://github.com/tidelands/m-flasher/releases) izberi **Download Mode**. Preveri zaznani model, firmware in zagonski nalagalnik. Če preklop ne uspe, ustavi postopek.
3. Izberi **Back up the whole flash → Save full backup**. Datoteki `.bin` in `.json` shrani skupaj zunaj repozitorija. Slika mora imeti 1.048.576 bajtov. Primerjaj SHA-256 z metapodatki in shrani dodatno zasebno kopijo.
4. Pred namestitvijo drugega firmwara preveri, ali se naprava po ponovnem zagonu odziva in ali je kopija popolna. Obnova lahko prepiše novejše zvoke in nastavitve.

## Obnova

Če je nameščen [m-bootloader](https://github.com/tidelands/m-bootloader), ob vklopu drži **PLAY** za obnovitveni meni ali **REC** za način prenosa. Pri tovarniškem zagonskem nalagalniku ti bližnjici nista na voljo. Po uradni nadgradnji znova preveri, kateri nalagalnik je nameščen.

[Navodila za M-Flasher](https://github.com/tidelands/m-flasher/blob/main/docs/usage.md) · [Možnosti obnove FM-1](https://fm1-dev.github.io/wiki/Recovery.html)

## Preizkus 28. 12. 2026

M-Flasher 0.13.0 na Macu z Apple silicon je zaznal FM-1 prek USB MIDI. Preklop v Download Mode se v 20 sekundah ni izvedel. Različici firmwara in zagonskega nalagalnika ostajata nepreverjeni. Kopija še ni izdelana.
