'''This page is in a draft state'''
(some of these sections should perhaps be moved to their own pages?)

'''Note:''' The [[Translation#wiki-Overview|Overview]] section below is automatically generated with the translation_wiki_helper.sh script in performous git tree, tools/scripts-directory. So instead of directly modifying the table, you should update it by running the script and copy-pasting the output here. Notes and other data are put to lang/TRANSLATORS-file. (This only applies to the overview section, rest of the page can be modified freely.)

= Overview =

{| border="1" cellspacing="0" cellpadding="5"
| rowspan="2" | '''Language'''                || colspan="5" align="center" | '''Progress''' || rowspan="2" | '''Current version''' || rowspan="2" | '''Comment'''
|-
|                                                '''%''' || '''Translated''' || '''Fuzzy''' || '''Untranslated''' || '''Total'''
|-
| [[Translations (Asturian)|Asturian (ast)]] || style="background-color: #CC0000;" | 26&nbsp;% || 99 || 30 || 242 || '''371''' || [https://github.com/performous/performous/tree/master/lang/ast.po ast.po] ||
|-
| [[Translations (Danish)|Danish (da)]] || style="background-color: #990000;" | 9&nbsp;% || 37 || 64 || 270 || '''371''' || [https://github.com/performous/performous/tree/master/lang/da.po da.po] ||
|-
| [[Translations (German)|German (de)]] || style="background-color: #00FF00; font-weight: bold;" | 100&nbsp;% || 371 || 0 || 0 || '''371''' || [https://github.com/performous/performous/tree/master/lang/de.po de.po] ||
|-
| [[Translations (Spanish)|Spanish (es)]] || style="background-color: #CC9900;" | 70&nbsp;% || 261 || 33 || 77 || '''371''' || [https://github.com/performous/performous/tree/master/lang/es.po es.po] ||
|-
| [[Translations (Persian)|Persian (fa)]] || style="background-color: #CC9900;" | 60&nbsp;% || 224 || 26 || 121 || '''371''' || [https://github.com/performous/performous/tree/master/lang/fa.po fa.po] || work in progress...
|-
| [[Translations (Finnish)|Finnish (fi)]] || style="background-color: #CC9900;" | 62&nbsp;% || 232 || 26 || 113 || '''371''' || [https://github.com/performous/performous/tree/master/lang/fi.po fi.po] ||
|-
| [[Translations (French)|French (fr)]] || style="background-color: #00FF00; font-weight: bold;" | 100&nbsp;% || 371 || 0 || 0 || '''371''' || [https://github.com/performous/performous/tree/master/lang/fr.po fr.po] ||
|-
| [[Translations (Hungarian)|Hungarian (hu)]] || style="background-color: #CC9900;" | 57&nbsp;% || 215 || 25 || 131 || '''371''' || [https://github.com/performous/performous/tree/master/lang/hu.po hu.po] ||
|-
| [[Translations (Italian)|Italian (it)]] || style="background-color: #CC0000;" | 39&nbsp;% || 146 || 42 || 183 || '''371''' || [https://github.com/performous/performous/tree/master/lang/it.po it.po] ||
|-
| [[Translations (Japanese)|Japanese (ja)]] || style="background-color: #CC0000;" | 39&nbsp;% || 148 || 25 || 198 || '''371''' || [https://github.com/performous/performous/tree/master/lang/ja.po ja.po] || Translations not ready for release.
|-
| [[Translations (Dutch)|Dutch (nl)]] || style="background-color: #00FF00; font-weight: bold;" | 100&nbsp;% || 371 || 0 || 0 || '''371''' || [https://github.com/performous/performous/tree/master/lang/nl.po nl.po] ||
|-
| [[Translations (Polish)|Polish (pl)]] || style="background-color: #CC9900;" | 63&nbsp;% || 234 || 26 || 111 || '''371''' || [https://github.com/performous/performous/tree/master/lang/pl.po pl.po] ||
|-
| [[Translations (Portuguese)|Portuguese (pt_BR)]] || style="background-color: #CC0000;" | 41&nbsp;% || 153 || 41 || 177 || '''371''' || [https://github.com/performous/performous/tree/master/lang/pt_BR.po pt_BR.po] ||
|-
| [[Translations (Slovak)|Slovak (sk)]] || style="background-color: #CCEE00;" | 93&nbsp;% || 347 || 5 || 19 || '''371''' || [https://github.com/performous/performous/tree/master/lang/sk.po sk.po] ||
|-
| [[Translations (Swedish)|Swedish (sv)]] || style="background-color: #CC0000;" | 38&nbsp;% || 142 || 40 || 189 || '''371''' || [https://github.com/performous/performous/tree/master/lang/sv.po sv.po] ||
|-
| [[Translations (Chinese)|Chinese (zh)]] || style="background-color: #CC0000;" | 38&nbsp;% || 142 || 42 || 187 || '''371''' || [https://github.com/performous/performous/tree/master/lang/zh.po zh.po] ||
|}
Table last updated: 2021-09-13 18:07:52+02:00 (based on git commit <tt>[https://github.com/performous/performous/commit/f6af6e531f780e6d7bf7d89e424bdb6accb3920f f6af6e53]</tt> @ 2021-09-13 17:58:44 +0200)

= Translating =

There is a README in the repository folder '''lang''' which contains additional information.  

We recommend using POEdit (http://www.poedit.net/). For Windows, download it from the website. Most Linux distros have it in their repositories.

== Updating existing translations ==
1. Open the .po file in POEdit.  
2. Hit the Synchronize to source button in the toolbar.  
3. Start translating.  
4. Remember to save.  

== Configuring the Performous XML parser ==
Sometimes there are new strings in the file '''config/data/schema.xml'''. They must be extracted with the help of the python script '''lang/xml_gettext.py'''. The following steps show how to setup POEdit to use the script:  
  
1. Click Edit -> Preferences  
2. Click the Parsers tab  
3. Click the New button and fill out the form like this:  
[[https://media.discordapp.net/attachments/273434633138470913/888926223944802314/Screen_Shot_2021-09-18_at_20.15.02.png?width=620&height=764]]
       Language: Performous XML  
       List of extensions: *.xml  
       Parser command: $SOURCE_ROOT/lang/xml_gettext.py %o %F  
       An item in keywords list:  
       An item in input files list: %f  
       Source code charset:  
     Where $SOURCE_ROOT is the path to the performous sources root.  
4. Click Okay


= General consistency stuff =
* ''Ctrl + K'' vs ''Ctrl+K'', ''Enter'' vs ''enter'' vs ''ENTER'', etc
* ''[START]'' vs ''Start/Enter'', etc
[[User:Scientica|scientica]]: I think we should go with <tt>[START]</tt>, etc and document it as beeing "Enter" on the keyboard, etc. Afaik it's not that uncommon in other games.
* Spaces, newlines and such in the strings - are they intentional?

= Notes =
* If possible (while maintaining a natural and good quality translation), try to aim to about the same string length as the English equivalent.<br/>Although in many places the text size or the UI layout can adapt to different text lengths, there are places where this is not true (and heavily zoomed-out text looks bad anyway). For that reason, you should check that the translation actually fits in and does not e.g. go out of screen.<br/>Also, problematic places should be reported so that developers can look into making the text rendering more robust in such places.
* Partial strings that cause problems with correct word order should be reported to the developpers.<br/>An example is the string <tt>"Highscore for %1%\n"</tt> which used to be just <tt>"Highscore for "</tt>.
* Pay attention to spelling & grammar!
* It's <u>always</u> a good idea to <u>verify that the translation fits the context in which it appears</u>, this by looking at how it looks in the game and/or looking at the source context.

= Semantics and ambiguities =
* the string <tt>"Visit performous.org\nfor free songs"</tt> refers to free as in ... (pending below)

= General questions = 
(this section needs some formatting love, just dumping my list here for now... possibly a simple template could be used to provide consistency? maybe how to in start of each question!)

=== How to run performous with another translation? ===
The easies way is to override all your localization by setting <tt>LC_ALL</tt>.
for example for Farsi language you can run the game by following command in terminal:

<tt>LC_ALL=fa_IR.utf8 performous</tt>

or for Finnish you can run:

<tt>LC_ALL=fi_FI.UTF-8 performous</tt>

you can find out about localization with <tt>locale</tt> command. <tt>locale -a</tt> help you find out all locales available in your system. For more information about locale refer to [https://help.ubuntu.com/community/Locale]
=== How to start a new translation? ===
You should first get the source code, create new file inside translation directory (translation file are located at ) then add your new file to your git master branch, commit and push your changes to remote server. for more information on pull, commit and push got to [link to git intro wiki page].

=== How to edit an existing translation? ===
You should first get the source code, edit the corresponding translation file (translation file are located at ) then commit and push your changes. for more information on pull, commit and push got to [link to git intro wiki page].
=== Does performous support RTL languages? ===
Technically performous has no RTL mode, but you can use performous with RTL translation (look at [[Translations (Persian)|fa]]).
== General ==
* '''game/instrumentgraph.cc[39]''':
 void InstrumentGraph::setupPauseMenu() {
 	m_menu.clear();
 	m_menu.add(MenuOption(_("Resume"), _("Back to performing!")));
 	m_menu.add(MenuOption(_("Rejoin"), _("Change selections"), &m_rejoin));
 	m_menu.add(MenuOption(_("Restart"), _("Start the song\nfrom the beginning"), "Sing"));
 	m_menu.add(MenuOption(_("Quit"), _("Exit to song browser"), "Songs"));
 }
Perhaps <tt>Rejoin</tt> should be changed to <tt>Change</tt> to make it a bit more clear, without the explanation the difference between <tt>Resume</tt> and <tt>Rejoin</tt> is very difficult to understand [[User:scientica|I]] think.

== Specific Strings ==
{| style="background: #FAFAFA; white-space: pre; margin-bottom: 1ex;" border="1" width="100%"
| '''String''':     ||  width="100%" |<tt>"Start the song\nfrom the beginning"</tt>
|-
| '''file[line]''': ||<tt>game/screen_sing.cc[120]</tt>
|-
| '''function''': ||<tt>void ScreenSing::enter()</tt>
|-
| '''Comment''': ||Is the "\n" intentional?
|-
| '''Discussion''': ||
|-
|}

{| style="background: #FAFAFA; white-space: pre; margin-bottom: 1ex;" border="1" width="100%"
| '''String''':     || width="100%" |<tt>"   ENTER to skip instrumental break"</tt><br/><tt>"   Remember to wait for grading!"</tt>
|-
| '''file[line]''': ||<tt>game/screen_sing.cc[457]</tt><br/><tt>game/screen_sing.cc[458]</tt>
|-
| '''function''': ||<tt>void ScreenSing::draw()</tt>
|-
| '''Comment''': ||Are the leading spaces intentional?
|-
| '''Discussion''': ||
|-
|}

{| style="background: #FAFAFA; white-space: pre; margin-bottom: 1ex;" border="1" width="100%"
| '''String''':     || width="100%" |<tt>"No playback devices could be used.\n"<br/>"\nPlease configure some before playing."</tt>
|-
| '''file[line]''': ||<tt>game/screen_intro.cc[22]</tt><br/><tt>game/screen_intro.cc[23]</tt>
|-
| '''function''': ||<tt>void ScreenIntro::enter()</tt>
|-
| '''Comment''': ||Are the "\n" fully intentional?
|-
| '''Discussion''': ||
|-
|}

{| style="background: #FAFAFA; white-space: pre; margin-bottom: 1ex;" border="1" width="100%"
| '''String''':     || width="100%" |<tt>"Visit performous.org\nfor free songs"</tt>
|-
| '''file[line]''': ||<tt>game/screen_songs.cc[197]</tt>
|-
| '''function''': ||<tt>void ScreenSongs::draw()</tt>
|-
| '''Comment''': ||Free as in "free beer" or "free speech"?
|-
| '''Discussion''': ||
|-
|}