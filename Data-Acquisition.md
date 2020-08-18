# ediarum

## ediarum and DEPCHA

The software can be used to mark up TEI documents in Oxygen Author. For this purpose an customizable input with registers can be created. Its using an eXist DB in the background. 

## What is needed?

An XML schema derived from the Bookkeeping Ontology, and which further uses a restricted tag set of the TEI. The tag set contains all TEI-Elements needed to describe accounting documents. Further index lists of currencies, persons, organizations, goods and units of measurement (which are part of the `t:teiHeader` in form of `t:listPerson`, `t:taxonomy` etc.) can be used to make the process of annotation more efficent.


## Set up ediarum
[Basis-Setup](https://www.ediarum.org/docs/set-up/ediarum_uebergreifend/concepts/c_ueberblick_setup.html)

1. Clone these GitHub-Repositories:
   * https://github.com/MarekSlo/ediarum.BASE.edit
   * https://github.com/MarekSlo/ediarum.REGISTER.edit
   * https://github.com/MarekSlo/ediarum.DB

2. Install [Oxygen](https://www.oxygenxml.com/) and XML Author

3. Install [eXist](https://www.oxygenxml.com/) Database (local)
   * check your Java Version and update it if necessary
   * install eXist locally on your machine
   * use following version: eXist-db 4.4.0
   * the password you during install is needed later
   * on Windows you can start eXist via Command Prompt (Eingabeaufforderung)
   * therefore go to `C:\eXist-db` and write `java -jar start.jar`
   * (dont start eXist as a service when Windwos asks you; had problems with it)

4. Install ediarum.DB App
   * go to your eXist Dashboard

   ![](https://github.com/chpollin/UVA_DCP/blob/master/Docs/exist_doc1.JPG)
   
   * log in as _admin_ (PW set during install)
   * open the package manager / "add a package"
   * drag and drop `ediarum.db-3.2.6.446.xar` (or other version) into "Upload". You find `ediarum.db-3.2.6.446.xar` in `ediarum.DB\release` (https://github.com/MarekSlo/ediarum.DB) 

![](https://www.ediarum.org/docs/set-up/img/dashboard_ediarum.png)

   * You can now open ediarum.DB-App

***
