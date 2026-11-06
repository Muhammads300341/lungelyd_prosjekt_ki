# Klassifisering av syntetiske lungelyder med maskinlæring

Dette prosjektet er utviklet som avsluttende prosjekt i IT6119 Health AI. Målet er å undersøke om en maskinlæringsmodell trent på syntetiske lungelyder kan skille mellom normale og unormale lyder.

## Innhold

Prosjektet omfatter:

- seks syntetiske prototyper av lungelyder
- generering og kvalitetskontroll av 600 lydfiler
- uttrekk av 40 MFCC-egenskaper
- trening av logistisk regresjon og Random Forest
- intern testing på syntetiske data
- ekstern pilottesting med 11 HLS-CMDS-filer

## Resultater

Modellen oppnådde 100 % nøyaktighet på det syntetiske testsettet, men 45,5 % nøyaktighet og 50 % balansert nøyaktighet på HLS-CMDS-pilottesten.

Resultatene viser at modellen sannsynligvis lærte egenskaper ved den syntetiske lydgeneratoren og ikke generaliserbare kjennetegn ved lungelyder.

## Filer

- `lungelyd_prosjekt_ki.ipynb` – komplett Colab-notatbok med kode, dokumentasjon og resultater

## Bruk

Åpne notatboken i Google Colab og kjør kodeblokkene i rekkefølge. HLS-CMDS-filene må lastes opp manuelt når den eksterne pilottesten skal gjennomføres.

## Begrensninger

Prosjektet er en teknisk prototype utviklet for undervisning. Modellen er ikke klinisk validert og skal ikke brukes til medisinske vurderinger.
