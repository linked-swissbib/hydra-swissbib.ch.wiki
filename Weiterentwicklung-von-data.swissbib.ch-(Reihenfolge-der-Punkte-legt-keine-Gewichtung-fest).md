# flexiblere Abfragemöglichkeiten

### zur Zeit haben wir templatebasierte Abfragen. Diese bieten im wesentlichen die Möglichkeit, Felder des Entityobjekts festzulegen plus einzelne Terme, nach denen über die angegeben Felder gesucht werden soll.

Dies ist eine basic-Suche und nutzt die Möglichkeiten einer Suchmaschine kaum.

* Ziele: 
1. nutze (mehr)  Möglichkeiten der ES-DSL 




### Verknüpfung von Entitäten als Abfrageziel (vergleiche http://data.swissbib.ch/docs )

Ziel der Abfragen sind die definierten Entitäten (bibliographicResource, person, ….)

möchte ich nach Werken von Personen suchen so brauche ich jetzt die ID einer Person

```
http://data.swissbib.ch/bibliographicResource?q= http://data.swissbib.ch/person/04d720d4-c97c-3135-ba07-701b913f7fae&fields=contributor 
```
oder 

```
curl -X GET "http://data.swissbib.ch/bibliographicResource?q= http://data.swissbib.ch/person/04d720d4-c97c-3135-ba07-701b913f7fae&fields=contributor" -H  "accept: application/ld+json"
```


Können wir es ermöglichen, nach Namen von Personen zu suchen und als Ergebnis Personen mit ihren zugeordneten Werken zu erhalten?

Dies geht wohl nur, wenn wir entwder in die API-middleware oder den ES Adapter mehr logik hinterlegen

# Erstellen eines openrefine Endpoints auf Basis der Restschnittstelle

HBZ lobid bietet unterdessen einen solchen Endpoint an. 
https://lobid.org/gnd/api#openrefine 
http://blog.lobid.org/2018/06/07/lobid-gnd.html

Können wir das umsetzen?

# Möglichkeit  zur Abbildung von Subobjects (or related objects)

wir können keine related objects abbilden, z.B. Adresse bei Organisationen
http://data.swissbib.ch/organisation/ALEX-PSCH 

Diese ist aber vorhanden.

![ES structure organisations](https://github.com/linked-swissbib/hydra-swissbib.ch/blob/master/notes/subobjects.in.es.gif)




Mit den neuen Versionen der platform sollte das nicht so schwierig umzusetzen sein.


4) wie gehen wir mit den prefixes in den Terms (keys) um? Ich denke wir sollten diese anbieten. Was tun wir sonst zum Beispiel mit gleichnamigen Termen aus unterschiedlichen Vokabularien.

5) brauchen wir wirklich zwei Kontexte (einen API Kontext und einen aus dem RDF Datenmodell?) Können wir den vom RDF Datenmodell auch für api-platform verwenden?


6) Integration von GraphQL (wird von der Platform in der neuen Version angeboten) Gibt uns das mehr Flexibilität?

7) fixe kleinere aktuelle bugs (z.B. rdf/xml wird nicht angezeigt

8) können wir Massendownloads anbieten (z.B. basierend auf cursormodell von ES) Lobid scheint das zu können.

9) anstelle des eigenen template-Mechanismus den von ES verwenden?
→ bräuchten wir dan noch die Drittlibrary zum Erstellen der Queries?
(Definition der queries über Konfiguration -analog der searchspec in VuFind) sollte grundsätzlich erhalten bleiben, aber sollten wir es vielleicht zugunsten von mehr Flexibilität in der RDF Schnittstelle aufweichen oder aufgeben?
→ ursprüngliches Entwicklungs


# festgehaltene Fehler in github
https://github.com/linked-swissbib/hydra-swissbib.ch/issues