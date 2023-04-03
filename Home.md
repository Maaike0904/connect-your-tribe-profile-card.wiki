## Analyseren 👀
Voor deze opdracht hebben we het oude visitekaartje van semester 1, opnieuw vormgegeven en gebouwd met Node.js. Voordat ik ben begonnen heb ik mijn gegevens ingevuld op whois.fdnd.nl. Deze gegevens heb ik opgehaald en gekoppeld aan het visitekaartje. Ik heb dus ook gekeken naar welke informatie ik uit de API kon halen om te gebruiken.
<br><img width="616" alt="Scherm­afbeelding 2023-03-06 om 16 50 42" src="https://user-images.githubusercontent.com/112861144/223161099-54b01032-de22-47a0-bf35-55aafd930dfb.png">

## Ontwerpen 🎨 
Ik heb verschillende dingen geprobeerd. Ik wilde eigenlijk voor idee 2 gaan met informatie-titels die omstebeurt dik gedrukt animeren. Hier wilde ik een pop-up in verwerken als je op een titel klikt.
![WhatsApp Image 2023-03-06 at 17 13 33](https://user-images.githubusercontent.com/112861144/223181498-1d83a838-49b5-4549-8a02-e965503a2d91.jpeg)
<br> Ik wilde een pop-up maken, waarbij je bijvoorbeeld mijn woonplaats visueel in beeld hebt. Hier heb ik 2 versies van geprobeerd.
<br>![WhatsApp Image 2023-03-06 at 17 13 33](https://user-images.githubusercontent.com/112861144/223181403-d1722a5a-2dee-4e2b-9605-4a84163b8e39.jpeg)

### Nieuw ontwerp
Ik heb bosloten om mijn nieuwe ontwerp wat eenvoudiger te maken, en alles in 1 oogopslag te laten zien. Met behulp van de buttons kun je mijn pagina's bekijken om meer over mij te weten te komen of contact met mij op te zoeken.
![WhatsApp Image 2023-03-30 at 13 07 30](https://user-images.githubusercontent.com/112861144/228817686-5b51181a-1640-4639-84a8-ce453f5926b2.jpeg)


## Bouwen 🏗️ 
Index.ejs
<img width="1440" alt="Scherm­afbeelding 2023-02-09 om 11 48 30" src="https://user-images.githubusercontent.com/112861144/217792989-4d5105bc-5d75-42d0-ac05-9e0764c0695f.png">
<br> Ik heb mijn eerste ontwerp van mijn visitekaartje omgezet in Node js. 
<br> Ik heb daarna de overbodige pagina's verwijderd en alleen nog een head.ejs, footer.ejs en een index.ejs gebruikt. (Buiten de index.js, en alle andere benodigde pagina's van bijvoorbeeld de package.json)

In mijn H1 heb ik de volgende code gebruikt: [`<h1><%=member.name%> <%=member.surname%> :)</h1>`](https://github.com/Maaike0904/connect-your-tribe-profile-card/blob/7d13b5cb7911082d0febaff0dcc4fcff1baa9e53/views/index.ejs#L11) Hiermee kun je de Naam en achternaam uit de API halen.

Hierbij heb je ook een stukje [Javascript](https://github.com/Maaike0904/connect-your-tribe-profile-card/blob/7d13b5cb7911082d0febaff0dcc4fcff1baa9e53/index.js#L6-L8) nodig om het op te kunnen halen uit de API. 

Ik heb [port 8001](https://github.com/Maaike0904/connect-your-tribe-profile-card/blob/7d13b5cb7911082d0febaff0dcc4fcff1baa9e53/index.js#L38) gebruikt, omdat port 8000 al in gebruik was.

## Integreren 🖊️ 
Ik heb een live link voor de pagina gemaakt op Cyclic. Dit is de link: https://rose-cloudy-duckling.cyclic.app/ Deze link heb ik in mijn about section ook geplaatst, zodat hij makkelijk te vinden is.

## Testen 🧪 
Op mobiel ziet het visitekaartje er oke uit, maar je kunt wel naar links, rechts, omhoog en omlaag scrollen. Ik wilde ook testen wat de lichtbal voor effect zou hebben op de telefoon, aangezien je geen muis hebt. De lichtvlek volgt je vinger, dus dat is wel grappig. Dit zou alleen nog soepeler kunnen of gewoon uit, zodat je makkelijker op de buttons kunt klikken. Deze issues heb ik ingeschoten, en kun je [**hier**](https://github.com/Maaike0904/connect-your-tribe-profile-card/issues) teruglezen.
<br>
![WhatsApp Image 2023-03-06 at 18 16 24](https://user-images.githubusercontent.com/112861144/223184522-4f67b184-d5d8-48c3-ab63-5baaa5dc826c.jpeg)

### Lighthouse test
Uit de test komt een resultaat van 95%. Er is iets mis met het contrast. Dit komt denk ik door de donkere overlay van de schijnwerper.
<br><img width="522" alt="Scherm­afbeelding 2023-03-30 om 13 29 55" src="https://user-images.githubusercontent.com/112861144/228822858-eaeaac05-8d95-4ed6-b325-b3d336f97169.png">
<img width="904" alt="Scherm­afbeelding 2023-03-30 om 13 30 29" src="https://user-images.githubusercontent.com/112861144/228822860-4d4d8884-c5be-4159-bd24-69a83604a704.png">
<img width="904" alt="Scherm­afbeelding 2023-03-30 om 13 30 39" src="https://user-images.githubusercontent.com/112861144/228822864-6ce44a10-e841-4db3-b23e-186a8c7bc3d3.png">

