### This page is in a draft state

<!-- Translation:TranslationInfo|Status=active|LANG=sv|PERCENT=98|STRINGS=183 / 185|FUZZY=0|NOTRANS=2|Updated=2010-10-24|Contact=[[User:Scientica|scientica]] (Swedish native speaker) -->

# Translators notes
(this is only of interest for $$LOCALE speakers)

# Fixa
* "   ENTER to skip instrumental break" blir för lång, tillfällig lösning nu.

# Requests for comment
* (note: see comments in the PO file for more, the PO is authorative as it's in the src. tree)
* _konfigurera_ vs _ställa in_
* _låt_ vs _sång_
* _spelstil_ vs _gameplay_
* _gradering_ vs _betygsättning_
* Är _lead_ ett låneord innom musikbranchen?
* _God Mode_ duger det oöversatt?
* _Drum Fill_ har säkert någon bättre översättning hos trummisar
* _...for free songs_ - _fri_ eller _gratis_? Tysköversättningen kör på _freie_
* _Highscore_, känns som tillräckligt etablerat låneord tycker jag.
* _STOP!_, _stanna_ eller _sluta_?
* _%d items_, kör på _alternativ_, passar bäst med använding i koden tror jag...
* _autodetektering_, kanske _automatisk upptäckt_ är bättre?
* _FPS_, låta vara _FPS_ eller köra på _ramar/s_ (eller värre: _RPS_)?
* _round-trip_, finns nån "bra" översättning?

### `Rejoin` kontra `Resume`
game/instrumentgraph.cc[39]:
```
 void InstrumentGraph::setupPauseMenu() {
 	m_menu.clear();
 	m_menu.add(MenuOption(_("Resume"), _("Back to performing!")));
 	m_menu.add(MenuOption(_("Rejoin"), _("Change selections"), &m_rejoin));
 	m_menu.add(MenuOption(_("Restart"), _("Start the song\nfrom the beginning"), "Sing"));
 	m_menu.add(MenuOption(_("Quit"), _("Exit to song browser"), "Songs"));
 }
```
Nuvarande översättning ger: 
*Fortsätt
*Välj om
*Börja om
*Avsluta
Tycker menyn är något virrig på engelska, föreslår Rejoin -> Change i källan. (Vilket skulle ge en mer naturlig en-ords översättning "Ändra")

## Policy beslut
### web vs webb
web - inte två b'n, antingen "web" (med bindessträck om ej vedertaget) eller översätt till "nät".
(ja, jag vet tejp borde stavas tape och genre borde fortsatt inte skrivas schanger :P )
### En liten ordlista
* _**user interface**_
    * användargränssnitt
* _**instrumental break**_
    * instrumentalt mellanspel
* _**hoofer**_
    * dansare?
* _**pitch wave**_
    * tonhöjdsvågor
* _**Fullscreen (mode)**_
    * Helskärm(släge)
* _**render**_
    * rendera
* _**Framerate**_
    * Ramhastighet
* _**lag**_
    * eftersläpet, om inte lag passar som låne ord i sammanhanget (=nätverk)
* **_latency_**
    * fördröjning