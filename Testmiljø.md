## Versjoner av programvare
For testmiljø trengs kun Visual Studio. De andre verktøyene er brukt for modellering.
Gratisversjonen Visual Studio Express skal kunne benyttes, uten at det er testet spesifikt for dette.

**_Programvare:_**
* Visual Studio 2015 eller 2017
* Enterprise Architect: Modellering UML og generering XSD
* Camunda Modeler: Modellering beslutningstre
* Bizagi Modeller: Modellering av prosess

## FIKS
FIKS benyttes for meldinger: SvarUt / SvarInn.
[FIKS](http://www.ks.no/fagomrader/utvikling/digitalisering/digitaliseringsstrategien/fiks/) er en plattform for digital samhandling i kommunal sektor.

## TESTKODE
Koden er skrevet i c# (.NET 4.6.1) med Visual Studio som utviklingsmiljø.
Kode finns [her](https://github.com/Arkitektum/Geointegrasjon.Matrikkelf-ring.Sample)

### Eksempel fra testkode:
Nivå 0 - kun beskjed om godkjent vedtak på rammesøknad med saksnummer - matrikkelfører må selv finne korrekt underlag i saken
            List<dokument> dokumenter = new List<dokument>();

            string xml = writeByggesakXML(byggesakG0);
            dokument byggesakxml = new dokument()
            {
                dokumentType = "Byggesak",
                data = System.Text.Encoding.UTF8.GetBytes(xml),
                filnavn = "byggesak.xml",
                mimetype = "application/xml"
            };
            dokumenter.Add(byggesakxml);

            var byggesakG0 = new GenerateN0().GenerateSample();

            //
            // G0: Saksnummer / url på vedtak
            //

            //Rammesøknad
            SendByggesakToSvarut(byggesakG0, dokumenter);
## Proxy-kode fra EA UML-modell via XSD
Det må gjøres noen tilpasninger av XSD-filen. Tor Kjetil…

