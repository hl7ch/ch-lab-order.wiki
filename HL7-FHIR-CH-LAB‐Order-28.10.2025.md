See also for news on google [group hl7ch-fhir](https://groups.google.com/forum/?#!forum/hl7ch-fhir) and on [fhir zulip switzerland channel](https://chat.fhir.org/#narrow/stream/214781-switzerland).

Note: Agenda items from participants are very welcome and can be communicated in advance to Marcel Hanselmann, project manager 'Laborprojektgruppe'.

### VideoConference Tue 28.10.2025, 1:30 PM - 2:30 PM

#### Agenda
1. Begrüssung
2. Laborprojektgruppe
     * neue Mitglieder:
     * Austritte:
3. Veranstaltungen
      
4. Projektstand: 

    [CI-Build develop](https://build.fhir.org/ig/hl7ch/ch-lab-order/branches/develop/index.html)

    [CI-Build develop](https://build.fhir.org/ig/hl7ch/ch-lab-order/branches/issue-385/index.html)

    * negative-comment STU 2 Ballot
        
        * [Examples needed that indicate request of analyses and linked information (Corina von Känel) #282](https://github.com/hl7ch/ch-lab-order/issues/282): >>> resolved

            a. delivered Example [Anticoagulation control](https://build.fhir.org/ig/hl7ch/ch-lab-order/branches/develop/Bundle-0-best-practice-document-with-sr.html#hcServiceRequest_0-best-practice-service-request-1); not rendered in FHIR Publisher:

                * reasonCode.coding.code = #250361003
                * reasonCode.coding.system = $sct
                * reasonCode.coding.display = "Heparin control test (procedure)"
                * reasonCode.text = "Patient gets Heparin injections"
                * reasonReference = Reference(ConditionAnticoagulation)

            b. delivered Example [Vitamin D Limitation: Renal Insufficiency](https://build.fhir.org/ig/hl7ch/ch-lab-order/branches/develop/Bundle-1-tvt-document-with-sr.html#hcServiceRequest_1-tvt-service-request-5); not rendered in FHIR Publisher:

                * reasonCode.coding.code = #723190009
                * reasonCode.coding.system = $sct
                * reasonCode.coding.display = "Chronic renal insufficiency (disorder)"
                * reasonCode.text = "Limitation of Vit. D Lab Analyse"
                * reasonReference = Reference(ConditionRenalInsufficiency)            
        
        * [Management Summary Change - rewording (Corina von Känel, CISTEC AG) #277](https://github.com/hl7ch/ch-lab-order/issues/277): >>> resolved

            a. Renamed 'Management Summary' with 'Requirements' and replaced 'order system' with 'order' : [Implementation guide Home](https://build.fhir.org/ig/hl7ch/ch-lab-order/branches/develop/index.html#requirements)

5. Open issues 
  
     * [Patient Id, 2.00 Ballot #321](https://github.com/hl7ch/ch-lab-order/issues/321)
     * [Grafik 2.0.0 Ballot #322](https://github.com/hl7ch/ch-lab-order/issues/322)
5. Besprechung [CH LAB-Result](https://github.com/hl7ch/ch-lab-report/wiki/HL7-FHIR-CH-LAB%E2%80%90Result-11.06-2024)

6. Timetable (HL7 Ballot)
     
     * 05.08.2024 - End of registration for voting
     * 06.08.2024 - Start of ballot
     * 30.09.2024 - End of voting procedure
     * 18.10.2024 - Publication of interim result of voting procedure to participants
     * 29.11.2024 - Publication of result of voting procedure, start of objection period
     * 13.12.2024 - End of objection period
  [HL7 Balloting:](https://confluence.hl7.org/display/HL7/HL7+Balloting)


<!--
    * FHIR Implementationsguide Labor Katalog
        * Die Labore halten ihre Kataloge im eigenen LIS vor, wahrscheinlich besteht vorderhand eine geringe Motivation für ein Austauschformat.
    * FHIR Implementationsguide Labor Auftrag (Weiterentwicklung)
        * Nach Ablauf der Objection Period wird eine Einladung für einen ersten VideoCall verschickt und das Interesse an einer Weiterentwicklung des IG diskutiert.
-->
8. Teilnehmer:  Corina von Känel, Marcel Hanselmann,  Florian Schachlitz, Mathias Maitrejean (?), Elena Dumont, Peter Keller (?), Reinhold Sojer (?), Simon Walter (?),
9. Entschuldigt: Petra Wohler, Thomas Weilenmann, Andreas Buser, Patrick Jolo, Mathias Walker, Verena Pflieger, Christof Schneider


*Google Meet:*

*[Join the video meeting](https://meet.google.com/zkw-qdbc-yov)*

*Otherwise, to join by phone, dial +41 43 430 94 04 and enter this PIN: 872 385 939‬# [view more phone numbers](https://tel.meet/zkw-qdbc-yov?pin=6272626449881&hs=1)*

Use the current version of one of these browsers: Google Chrome, Mozilla Firefox, Microsoft Edge, Apple Safari
