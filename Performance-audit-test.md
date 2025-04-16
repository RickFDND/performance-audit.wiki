# Kleine Sluis
De website is van mijn oude voetbalvereniging echter voetbal ik hier niet zo vaak meer, maar ik drink hier wel altijd in de kantine.

## Mobile:
Zoals je ziet heb de kleine sluis website een score van 49/100 dit is een hele slechte score. 
### Metrics: 
Vooral op de first contentful paint en de largest contentful paint scoren ze slecht namelijk 4.7  en 8.6 seconden. Dit houdt in dat de afbeeldingen en svg's heel langzaam inladen. Verder scoren ze prima bij total blocking time. Dit houdt in dat de website snel reageerd wanneer er ergens op geklikt word. Verder is de cumulatieve layout shift ook niet al te best deze is 0.262 seconden. Tot slot is de speed index 5.1 seconden dat is niet goed maar ook niet slecht. Dit houdt in dat de inhoudt niet super snel visueel wordt weergegeven.

![Schermafbeelding 2025-04-16 100244](https://github.com/user-attachments/assets/7dcc6b6a-cd07-428a-8c5a-0ab7e079eba5)
### Diagnostics:
Zoals hieronder te zien is, waren er meerdere problemen die zorgen voor de traagheid van de website. De Largest Contentful Paint (LCP) duurt lang, en dat komt vooral door de grote afbeelding op de achtergrond. Verder geeft Enable Text Compression aan dat tekstbestanden zoals HTML, CSS en JavaScript nog niet gecomprimeerd zijn – door dit wél te doen, wordt er minder data verstuurd en laadt de site sneller. Bij Eliminate Render-Blocking Resources gaat het erom dat bepaalde CSS- en JS-bestanden het tonen van de pagina blokkeren; dit kun je oplossen door alleen de belangrijkste (critical) resources meteen te laden en de rest later. Dan heb je ook nog Reduce Unused CSS en Reduce Unused JavaScript, wat betekent dat er code in de site zit die nergens gebruikt wordt – door die overbodige stukken weg te halen, wordt alles sneller en efficiënter. Tot slot wordt bij Minify CSS aangeraden om je CSS-bestanden te verkleinen door onnodige witruimtes en tekens te verwijderen, zodat die bestanden minder zwaar zijn en sneller geladen kunnen worden.
![Schermafbeelding 2025-04-16 100316](https://github.com/user-attachments/assets/4818c05f-3cb6-4423-8d51-303844050da3)
![Schermafbeelding 2025-04-16 100342](https://github.com/user-attachments/assets/d0ad82bb-f5d4-4089-a8db-62bb9c4a1240)

## Desktop:
Zoals je hieronder ziet is de score van de desktop wel iets beter dan die van de mobile namelijk 81/100. Verder zijn er geen rode metrics meer en is alles dus een stuk beter op de desktop.
![Schermafbeelding 2025-04-16 095451](https://github.com/user-attachments/assets/203d9f07-56ac-4374-bb44-a17bde828391)

### Diagnostics:
Dit zijn dezelfde als bij mobile.
![Schermafbeelding 2025-04-16 095511](https://github.com/user-attachments/assets/641b5560-ec31-43e3-8d3e-0afd318ffc31)
![Schermafbeelding 2025-04-16 095526](https://github.com/user-attachments/assets/b0238ada-7f57-417b-a425-f98aeb340fa0)

# Pagespeed Insights:
## Mobile: 
De resultaten zijn redelijk gelijk aan de lighthousetest.
![Schermafbeelding 2025-04-16 120056](https://github.com/user-attachments/assets/428020fa-5309-48f7-82e0-11974e059686)
## desktop:
Deze resultaten zijn ook redelijk gelijk aan de lighthousetest.
![Schermafbeelding 2025-04-16 120109](https://github.com/user-attachments/assets/0ab64835-db05-4b9c-ba2c-1d646e0d04d7)

#WebPageTest:
Zoals je ziet ligt het vooral aan de afbeeldingen deze laden later in. Verder zijn er kleine dingen met javascript en css maar vooral zit het in de HTML.
![Schermafbeelding 2025-04-16 124140](https://github.com/user-attachments/assets/9fbdc110-fce1-467d-bb55-316325e7d812)

