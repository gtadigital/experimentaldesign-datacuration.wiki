## Status

- data signed off by GB on 22.7.2023 
- all data are re-transformed and ingested into the staging platform (last update 28.8.2023)
- modelling for Œuvres, Built Works and Projects re-built from scratch
- all templates need to be refactored (part of the refactoring process to v2.0)
- currently, we are approx. 90% there, dealing with the details now


**Examples**
- [Gips-Union](https://rp-dev.gta.arch.ethz.ch/resource/?uri=https%3A%2F%2Fresource.swissartresearch.net%2Foeuvre%2F21001) (F1, Œuvres)
- [Gips-Union](https://rp-dev.gta.arch.ethz.ch/resource/?uri=https%3A%2F%2Fresource.swissartresearch.net%2Fbuiltwork%2F20950) (E22, Built Work)

**Currently in the making/remaining issues**
- implementation images: in parallel we implement the 
- navigation must become image centric (based on re-alignment)
- shell data need remodelling (URI and sorting issue)




## Todos for the meeting


**Report GB**
- how to get the remaining data, e.g. Haus der Geschichte der Bundesrepublik Deutschland

Review of `Verknüpfungen zwischen den Archivdokumenten (Modelle, Kontaktabzüge) und den entsprechenden realisierten Projekten/Bauten`
- review briefly to make sure we model the correct data
- → todo Archive / @th makes issues in the tracker
- → see https://github.com/gtadigital/experimentaldesign-datacuration/issues?q=label%3A%22Report+27.7.23+%2F+th%22+


**Missing Alignment of Digital Objects**
- currently, version 3 of the alignment is in process (due early September)
- 217 is missing 
- how do we deal with this? 
- → we have a data problem, alignment for 217 need to revised after import (example 217-01474)
- → gb/aw/th will revise together in week 5/9/23, @th action point

**Display of Shell Information (EasyDB related)**
- groups of shelle cannot be indexed properly  (EasyDB related)
- do we need this at all? 
- can we externalise the data (i.e. semantified but no longer alterable)? 
- → not required! 

**Specs for Search Functionality**
- Display List
* Title
* Place
* timespan
- → ok

- nested display _or_ separate display required (Œuvres, Built Works, Projects)?

- Facetting proposal
* Type
* Places
* Year (construction/creation)
* "Bauherr"
* Shell Type / Dimension / Number?  
- → ok


**Selection of projects for Isler-specific list of Œuvres and Built Works**
- selection is crucial for representation of the list
- current selection originates from Rainer in 2021 
- how do we get to an updated selection?
- → we uns ONLY  actor=`Isler, Heinz` OR `Büro Isler`
- → EasyDB Tag `Isler Selection' and content of `Wiss. Kommentar`is no longer relevant 
  
**Project Remains in the Database**
- Isler specific Images and Actors (Rainer)
- how to deal with them? 
- → gb says: do not show in portal, will check with @aw




## Report 27.7.2023

> From: Boller Giulia [<boller@arch.ethz.ch>](mailto:boller@arch.ethz.ch)
> Date: 27 July 2023 at 11:34:24
> To: Thomas Hänsli [<thomas.haensli@gta.arch.ethz.ch>](mailto:thomas.haensli@gta.arch.ethz.ch), Winiger Alex [<alex.winiger@gta.arch.ethz.ch>](mailto:alex.winiger@gta.arch.ethz.ch)
> Cc: Weiss Daniel [<daniel.weiss@gta.arch.ethz.ch>](mailto:daniel.weiss@gta.arch.ethz.ch), Stalder Laurent [<laurent.stalder@gta.arch.ethz.ch>](mailto:laurent.stalder@gta.arch.ethz.ch)
> Subject:  CMS - abgeschlossene Arbeit - Isler Forschungsteam 
> 
> Lieber Thomas, Lieber Alex,
> 
> Mit Freude schreibe ich euch, dass wir als Isler Forschungsteam unseren Teil für das CMS abgeschlossen haben. 
> Insbesondere haben wir, basierend auf meinem Wissen und den Kommentaren aus dem Archiv, Verknüpfungen zwischen den Archivdokumenten (Modelle, Kontaktabzüge) und den entsprechenden realisierten Projekten/Bauten hergestellt sowie die kartographischen Referenzen der realisierten, noch existierenden Gebäude aufgenommen. Ich habe einige Änderungen an der Hierarchie einiger Projekte + Kommentare vorgenommen, die Beschreibung findet sich in dem beigefügten Dokument.
> 
> Wir haben keine Informationen aufgenommen, bei denen wir uns nicht sicher waren. So gibt es einige Kontaktabzüge, zu denen es keine Verbindungen gibt (insbesondere für einige nicht erkennbare Industriebauten, die "Kavernen"-Projekte, die verschiedenen Prototypen des "Bubble Housing System"). In Bezug auf die Menge der Dokumente wird niemals eine umfassende Abdeckung erreicht werden, aber meiner Meinung nach ist das erreichte Informationsniveau mehr als genug für einen Forscher, der vor dem Zugriff auf das Archiv erste Nachforschungen anstellen möchte. 
> 
> Die Verknüpfung zwischen den Texten und den zitierten Projekten, für die Afra für das Archiv verantwortlich sein sollte (?), muss noch ergänzt werden. 
> 
> Ich stehe gerne zu weiteren Erklärungen zur Verfügung. Ich freue mich darauf, Ende August die erste Version des Forschungsportals zu sehen! 
> 
> Liebe Grüsse
> Giulia
> [20230727_CMS_Review_GB.pdf](https://github.com/gtadigital/experimentaldesign-datacuration/files/12483674/20230727_CMS_Review_GB.pdf)

