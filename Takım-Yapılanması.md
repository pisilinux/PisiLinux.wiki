# TAKIM PROTOKOLÜ

_Pisi Linux takımları ve bireysel geliştiriciler arası geliştirici prensipleri_
### Bu belgeyi kim okumalı
Bu belge mevcut katkıcılar veya Pisi Linux projesine katkı vermek isteyenlerden tarafından okunmalıdır.

## Bu belgenin amacı
İyi bir bakış açısına sahip olarak ve protokollere uyarak faydalı ve etkili bir takım çalışmasına geçmek
## Proje yapısına genel bir bakış
Pisi Linux teams are arranged according to other types of requests for collaboration should be conducted by the relevant team leader/s (where they exist). Team compositions with contact details are provided in this document.

Note: Due to limited manpower, individuals are likely to have several secondary roles and be members of several teams. However, where additional volunteers are found, then certain secondary roles can re-assigned.

Additionally, some teams may not yet have a team leader – or some teams may need to employ a revolving leadership system, depending on membership and their spare time.
# OVERSIGHT GROUP
## Technical Board
Contact Information
* IRC or Slack: #pisi-devel or #board
* Mailing List: do we need one?
* Issue tracker: https://github.com/pisilinux/PisiLinux/issues

## Composition
1. Serdar Soytetir (obsoleteman) – Team Leader
2. Marcin Bojara (marcin)
3. Yusuf Aydemir (yusuf)

## Amaç

To decide all technical policy relating to the technical direction that Pisi Linux takes.
## Sorumlulukları
* Packaging policy and guidelines
* Technical decisions regarding installation system and process, toolchain, kernel, X server
* Develop ideas to further refine or extend PiSi, YALI, COMAR, MUDUR, KAPTAN, USER MANAGER and PANDA functionality
* Creation or incorporation of additional tools

## Nasıl çalışılır?
See our procedures for details on ‘how we do things’ (Marcin to write this?). Most discussions regarding the Technical Board will happen in #pisi-devel or #board (IRC or Slack?). For requests please consult the contact above.

## Toplantılar
* The Technical Board holds regular meetings every ? at ? in #meetingroom on (IRC or Slack)
* Meetings agenda (URL)

### Mevcut etkinlikler
* See our ticket queue for the things we are working on.
* See releases for information about Pisi Linux releases.

## Proje Koordinatörü

### Contact Information
* at the moment groni contributor

IRC or Slack: #pisi-devel or #board

### Amaç

The Project Coordinator will focus particularly on project overview and facilitation

### Sorumluluklar

* Maintain an overview on all aspects of the Project
* Maintain a project management calendar
* Coordinate and facilitate individual and team effort
* Process agenda item submissions
* Chair the Committee meetings
* Develop project strategies
* Work with Core to establish schedules for releases including freeze dates, final release, slips, etc. Ensure all other relevant interaction takes place between teams regarding these schedules and their requirements (eg: PR, docs, branding/artwork, websites/forums etc, etc.)

# GELİŞTİRME GRUBU
# Çekirdek
### Contact Information
* IRC or Slack: #pisi-devel or #board
* Issue tracker: https://github.com/pisilinux/pisilinux-core/issues

### Composition
* Serdar Soytetir – (obsoleteman) (Team Leader)
* Marcin Bojara - (marcin)
* Yusuf Aydemir - (yusuf)

### Amaç

The Core Team maintains the base repository. installation system and process, toolchain, kernel, X server, library versions and dependencies, and implements Technical Board directives.

### Sorumlulukları
* Pisi Linux code-base and core packages
* Manage the git Core repository packages and process requests for the Core repo
* Administrate the build system
* Provide guidance and support to the Extra-Packages Team
* Report progress towards release from Feature Freeze on
* Publish reports on changes to processes
* Remove unmaintained packages from Pisi Linux
* Core Team will implement all Technical Board directives, including the development of PISI, YALI, COMAR, MUDUR, KAPTAN, USER MANAGER
* Blog about important changes, and keep a log of new features on the wiki.

### Nasıl çalışılır?
See our procedures for details on ‘how we do things’ (Marcin to write this?). Most discussions regarding the Core team will happen in #pisi-devel or #board (IRC or Slack?). For requests please consult the contact above.

If you want the to submit an issue or job request to the Core Team, please create a ticket in the issue tracker mentioned above. Please enter your Pisi Linux username or email address in the respective textbox, to make sure the team can contact you.

### Toplantılar
The Core team holds regular meetings every ? at ? in #meetingroom on (IRC or Slack)
Meetings agenda (URL)

### Mevcut etkinlikler
See our ticket queue for the things we are working on.

# Extra
### Contact Information
* IRC or Slack: #pisi-packaging
* Issue tracker: https://github.com/pisilinux/pisilinux-extra/issues

### Composition
1. Osman Erkan (Team Leader)
1. Ayhan Yalçınsoy (ayhanyalcinsoy )
1. Erkan Işık
1. İlker Manap (ilkermanap)
1. Kamil Atlı (suvari)
1. Sencer Hamarat
1. Sezai Yeniay (sezaiyeniay)
1. Stefan Gronewold (groni)
1. Vedat Demir (vedat)
1. Ertuğrul Erata (ertugrul)
1. Aydın Demirel (taurus)
1. Burak Fazıl Ertürk (BlackSEA-)
1. Ekin Dursun (onlined)
1. Alihan Öztürk (alihanozturk)
1. Varol Maksutoğlu (waroi)
1. Ergün Salman (poyraz76)

## Amaç
The Extra-Packages team is responsible for the pisi-extra github repo. Extra Packages team is a sub team of the core team. Extra team head reports to the core team head. 

## Sorumluluklar
* General responsibility of the Pisi Linux software selection
* Proposing new packages
* Updating existing packages
* Assuring that packages maintained do not break anything
* Use Github effectively for issue tracking, ensure that potential contributors can comprehend the latest status of the projects/issues.

### Toplantılar

## Kalite Kontrol/Test Takımı
### Contact Information
* IRC or Slack: #qa-testing

## Composition

1. Stefan Gronewold (groni) (Team Leader)
1. Ali Cengiz Kurt
1. Ayhan Yalçınsoy (ayhanyalcinsoy)
1. Berkay Yurdakul
1. İlker Manap (ilkermanap)
1. Kamil Atlı (suvari)
1. Osman Erkan (namso-01)
1. Sencer Hamarat
1. sezai yeniay (sezaiyeniay)
1. Süleyman Arıkan (slarikan)
1. Vedat Demir (vedat)

### Amaç
The Quality Assurance Team ensures all of the software that makes up Pisi Linux receives adequate testing, is fit-for-purpose, and contains no major bugs. It's our goal to continually improve the quality of Pisi Linux releases and updates.

As a side note, every package maintainer is responsible for checking whether his/her package breaks something.
### Sorumluluklar
* Testing of software as it is released into the farm repo
* Developing and executing test plans to test important functionality in a systematic way
* Running test days for specific feature or component
* Working with the Core and Extra-Packages teams to maintain the release criteria
* Highlight any aspect of Pisi Linux which appears to be sub-standard (via Committee meeting agendas?)

### Toplantılar

## Tasarım Ekibi/UX
### Contact Information
* IRC or Slack: #
## Composition
1. Mehmet SÜTCÜ (Team Leader)
1. Berkay Yurdakul
1. Erkan Işık
1. Stefan Gronewold (groni)
1. Onur Aslan
1. Osman Erkan (namso-01)
1. Paula (sapphireGD)
1. Sezai Yeniay (sezaiyeniay)

## Amaç
The Design Team is the design group of the Pisi Linux project. Our interests are not only in creating graphics for use by the Pisi Linux community, but also in advocating the use of the creative tools that are a part of Pisi Linux.
## Sorumluluklar
* Designing various user interface elements, icons, artwork, and branding material; ensuring consistency across all UI elements within Pisi Linux, respecting good typography and pleasant look without overusing skeumorphic or shiny materials.
* Ensuring that new or existing features respect general UX principles, and direct development process towards a UX-friendly one.
* Creating whiteboards, analyzing current elements, proposing new designs and guiding developers in implementation
* Follow and analyze current design trends, review current elements, and propose replacements
* Creating artwork, branding materials, and guidelines for these elements
* Migrate all available info to the wiki, assist Documentation team in this regard.

### Toplantılar

# TOPLULUK GRUBU
## Web siteleri
### Contact Information
* IRC or Slack: #
### Composition

1. Sezai Yeniay (Team Leader)
1. Ali Cengiz Kurt
1. Erkan Işık
1. Mehmet SÜTCÜ
1. Stefan Gronewold (groni)
1. Varol Maksutoğlu (waroi)

### Amaç
The Pisi Linux Website team aims to improve Pisi Linux image and to create the best possible online interface for users and contributors.

### Sorumluluklar
* Maintain the Pisi Linux and Pisi Linux World forum websites and forums
* Work in conjunction with Design/UX and QA teams for new features or changes to the existing parts. New features shall not be implemented without proper testing and confirmation from UX team.
* Migrate all available info to the wiki, assist Documentation team in this regard
* Bug fixing :) Keep the quality of the forum very good
* Update sections and items on the forum if needed
* Answer and give reaction on forum questions
* Follow web-design trends and use them

### Toplantılar

## Tanıtım/Pazarlama Takımı

### Contact Information
* IRC or Slack: #

### Composition
1. Stefan Gronewold (groni) (Team Leader)
1. Berkay Yurdakul
1. Erkan Işık
1. Varol Maksutoğlu (waroi)

### Amaç
The PR/Marketing Team ensures that people in pisi Linux can consistently explain to everyone what Pisi Linux is, why the project can help them, and how they can help the project.

### Sorumlulukları
* Act as official point-of-contact with outside agencies (DW etc)
* Use G+, Twitter and Facebook as primary sources for news and communication about Pisi Linux
* Follow and analyze current social media trends and translate these to Pisi Linux
* Follow news about Pisi Linux in the media and other Linux news
* Answer/Reaction about Pisi Linux on G+, Twitter and Facebook

### Toplantılar

## Belgelendirme
### Contact Information
* IRC or Slack: #

### Composition

1. Necmettin Begiter (Team Leader)
1. Ali Cengiz Kurt
1. Ayhan Yalçınsoy (ayhanyalcinsoy)
1. Berkay Yurdakul
1. Stefan Gronewold (groni)
1. Sezai Yeniay (sezaiyeniay)

### Amaç
The goal of the Pisi Linux Documentation team is to improve the overall experience of Pisi Linux users and contributors by providing clear and up to date documentation.

### Sorumlulukları

* Use wiki as primary information source available to everyone
* Make sure all the development related info is available on the wiki
* Use open file formats for documents (.html, .odf, .pdf, .md)
* Develop consistent document standards and templates
* Create “Introduction to Pisi Linux” documents and maintain them as version number progresses, make them available as printed copy
* Spell and grammar checking, ensure that the info available is in perfect shape
* Make use of old Pardus documentation, adapt for use within Pisi Linux

### Toplantılar

## Yerelleştirme
### Contact Information
* IRC or Slack: #
### Composition

1. Necmettin Begiter (Team Leader)
1. Ali Cengiz Kurt
1. Ayhan Yalçınsoy (ayhanyalcinsoy)
1. Erkan Işık
1. İlker Manap (ilkermanap)
1. Stefan Gronewold (groni)
1. Sencer Hamarat

### Amaç
The goal of the Pisi Linux Localization team is to ensure that all aspects of Pisi Linux (the Software, Documentation, Websites and culture) are equally accessible to local communities (countries, languages).

### Sorumlulukları
* Use transifex as primary tool for translations https://www.transifex.com/projects/p/PiSiLinux/.
* Provide translations via PO files
* Keep focus on the quality of the translations.

### Toplantılar