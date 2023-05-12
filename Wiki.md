# Performance matters

In dit project werken Amir, Mohamed en David aan een website voor een opdrachtgever van Oba. 

Deze opdracht gaat over alle fases van de DLC

## Analyseren

### samenwerken 
In deze fase bespreken we hoe wij willen gaan samenwerken, wat we precies gaan maken en maken we hiervoor een planning.

We beginnen door deze leertaak te forken en de repository klaar te zetten zodat iedereen met dezelfde codebase kan werken. Daarna vullen we een Teamcanvas in. We beginnen met het individuele deel en bespreken vervolgens onze persoonlijke doelen met elkaar. Vervolgens vullen we als team de andere vlakken van het Teamcanvas in.

Ook maken we afspraken over hoe wij gaan samenwerken:

* Niet vergeten te pushen
* Niet bang zijn om hulp te vragen mocht je ergens tegen aanlopen
* Niet aan andermans code zitten zonder overleg
* Blijf communiceren met elkaar
* Respecteer elkaar
* Probeer op school aanwezig te zijn bij standups & reviews
* Probeer in css de classes een specifieke naam te geven

### Planning
In deze fase bespreken wij als team welke werkzaamheden er zijn, wie wat gaat doen en maken we een planning. 

We beginnen met het maken van een project board op onze gezamenlijke repository om bij te kunnen houden wie wat doet en wanneer en of het gedaan is. 

Vervolgens plannen we voor de aankomende weken alle standups en reviews en noteer we de planning in onze project board. Maandag 8 mei na de les in de laatste week houden we een code review. Hierin geven we feedback en issues aan elkaars code. Woensdag 10 mei na de les houden we vervolgens een standup. Hierin vertellen we aan elkaar hoe we het samenwerken vonden gaan, wat eventueel beter kan en wat goed is gegaan. 

Daarna bekijken en bespreken we alle User Stories die wij aantrekkelijk vonden om te gaan maken. Een filter of zoeken functie sprak ons in het eerste oogomslag het meeste aan. Maar na overleg vonden we dit toch te weinig om hiermee een project te beginnen. Daarom kozen we uiteindelijk voor de user story #23 (Als student wil ik een studieplek kunnen reserveren). Deze user story is perfect voor ons omdat het groot genoeg is om voor ons de project op te verdelen tussen 3 taken onderling. Een overzichtspagina (David), een detail pagina (Mohamed) en een succes pagina (Amir).

 

## Ontwerpen
De homepagina:
<img width="516" alt="image" src="https://user-images.githubusercontent.com/34092733/233953930-bfba53ab-dfc1-415b-9e38-1b4640d09cf4.png">

De detail pagina:
<img width="458" alt="image" src="https://user-images.githubusercontent.com/34092733/233954026-014c337d-df7a-449f-975d-ca3c082852b7.png">

De succes pagina:
<img width="487" alt="image" src="https://user-images.githubusercontent.com/34092733/233954105-91cd2dd7-5e9f-4452-852d-23e5488a38dc.png">


![KEEP YOURSELF SAFE](https://user-images.githubusercontent.com/34092733/234543532-8ebb2716-56bd-4272-ab7a-be2b55b94e3e.jpg)

Hierbij de Miro link: [https://miro.com/app/board/uXjVMPdBpFw=/#tpicker-content](https://miro.com/app/board/uXjVMPdBpFw=/#tpicker-content)

## Bouwen

Wij hadden moeite om de details van een geselecteerde vestiging te laten zien. Hierbij hielp Krijn ons doormiddel van een voorbeeld te maken in de api.oba.fdnd.nl/docs. Hierdoor krijgen wij een beter beeld hoe het gebouwd moet worden.

![image](https://user-images.githubusercontent.com/112856021/236804535-7f382887-cbb3-401e-8c8d-d16c4dddda54.png)

Link: https://api.oba.fdnd.nl/docs/vestigingen#get

### Homepage (David)

**Backend**

In de homepage moet ik de overzicht van alle oba vestigingen laten zien. De gegevens zoals adres, naam en foto van de vestigingen word vest gesteld in een api. Door deze data in onze website te tonen moest ik fetchJson en response.render gebruiken. In de index.js file fetch ik de data van de vestingen uit de api, vervolgens response en render ik het naar de index. Ook geef ik de data een naam genaamd "vestigingen". Dit zorgt voor meer duidelijkheid nu dat we weten wat de data precies inhoud. 

![image](https://user-images.githubusercontent.com/112856021/236804132-ccf82edd-4d98-4b48-b263-30cae723f634.png)

**Frontend**

Nu dat ik de backend heb gebouwd ga ik over naar de frontend. Dit doe ik onze index.ejs file. Hierin roep ik de gedefineerde data (vestigingen) aan doormiddel van een forEach. In de forEach toon ik de specifieke data van de vestigingen zoals de naam, adres en een image. De naam toon ik in een h2, de adres in een p en de image in een src van een img element. Ook zorg ik ervoor dat je doorgestuurd kan worden naar een detail pagina waarin je een studieplek kan reserveren. Dit deed ik doormiddel van een a met daarin een href naar de detail.ejs. Ook gaf ik hierin de id erin mee om later daarvan de data op te vragen.

![image](https://user-images.githubusercontent.com/112856021/236804245-3cc02878-f670-4d55-9dcd-ff06db2dee52.png)

**CSS**

![image](https://user-images.githubusercontent.com/112856021/236803860-d7c516d6-17b9-4ea3-a44b-ae5b76fcbebf.png)

vormgeven dat de overzichtspagina is ook belangerijk om te doen. Dit zorgt er namelijk voor dat de website voor de gebruiker prettiger is om naar te kijken. 

Mijn plan was om de vestingen in een rij van 2 naast elkaar te tonen. Dit deed ik doormiddel van display flex. Flex zorgt ervoor dat het naast elkaar ligt, om er ook voor te zorgen dat het onder elkaar komt moest ik flex-wrap wrap gebruiken. Ook wou ik dat het in het midden  getoond zou worden. 

![image](https://user-images.githubusercontent.com/112856021/236804026-1a21d1d3-8d23-4a6a-8c77-731e8ee3c822.png)

Links zou de gegevens van de vestiging komen te staan (de naam en adres) en recht de image. De image en gegevens wou ik onderscheiden door bepaalde vormgeving. Ik kwam uiteindelijk op het idee om het te onderscheiden met een schuine uitlijning. Dit creeér ik doormiddel van een before. De before defineer ik als het voorwerp dat schuin moet gaan liggen. Dit deed ik door de before een width, height en een transform te geven. In de transform zeg ik dat het moet gaan rotate doormiddel van een translateY en rotate. Dit zorgt ervoor dat het schuin gaat vallen waardoor het een mooie uitlijning maakt tussen de gegevens en image van de vestiging. 

![image](https://user-images.githubusercontent.com/112856021/236803718-ed699889-58ae-4b74-a35e-f10c558c2723.png)


### Detail page(Mohamed)

** Frontend **

Ik heb gewerkt aan de detail pagina(detail.ejs). Hierin heb ik een for loop gemaakt en data opgehaald uit de API om de naam en plaatje te laten zien. Voor het plaatje heb ik de webP datatype gekozen om de performance te verbeteren.

<img width="658" alt="image" src="https://github.com/Davidvboxt/performance-matters-optimized-website/assets/34092733/afdf992c-6f83-4bd0-b8e0-17f1a731abed">

Ook heb ik in de Form een hidden value met het vestigingenID meegegeven om de push te laten werken:

<img width="495" alt="image" src="https://github.com/Davidvboxt/performance-matters-optimized-website/assets/34092733/b17662fd-abc3-4560-94b6-e433a430f450">


** Backend **

Ik heb het skelet van de index.js gemaakt en laten werken dat het project gestart kon worden op de localhost zodat iedereen te werk kon aan de individuele pagina's. Ik ben begonnen met het laten werken van express en de juiste OBA url:

```js
import express from "express";

const url = "https://api.oba.fdnd.nl/api/v1/vestigingen";
const urlDefault = "?first=100";

// Maak een nieuwe express app
const app = express();

// Stel in hoe we express gebruiken
app.set("view engine", "ejs");
app.set("views", "./views");
app.use(express.static("public"));

// Stel de afhandeling van formulieren in
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

Toen alles werkte ben ik begonnen aan het maken van mijn detail page route, die ziet er zo uit:

```js
// Maak een route voor de detail pagina
app.get("/detail", async (request, response) => {
  let id = request.query.id; 
  const uniqueUrl = url + "?id=" + id;

    const data = await fetch(uniqueUrl)
        .then((response) => response.json())
        .catch((err) => err);

    response.render("detail", data.vestigingen[0]); 
});
```

met de let id kon ik de url naar waar hij heen gaat compleet maken zodat elke vestiging zijn eigen ID had en dus ook de gegevens correct worden getoond voor die bepaalde vestiging. Omdat in de data attribuut vestiging zat en daarin nog een array heb ik daar [0] staan zodat hij de gegevens van de eerste item uit de array pakt. Als je dit niet doet werkt het niet of moet je dus in de html bij elke gegeven die je aanroept [0] zetten.

Ook heb ik gewerkt aan de POST. Ik heb de juiste url moeten opbouwen om de gepushte gegevens naar de juiste plek te brengen zodat je je gegevens kan inzien in de API. Ook heb ik een IF en ELSE om zo te zien of de push werkt en als het niet werkt wordt je geleid naar een error pagina. 

```js
//Hiermee reserveer ik en stuur ik data naar de API
app.post('/success', (request, response) => {
  //De gestuurde data gaat naar de volgende URL:
  const postUrl = 'https://api.oba.fdnd.nl/api/v1/'
  const url = `${postUrl}studieplekReserveringen`

  const newDate = new Date(request.body.beginTijd);
  request.body.beginTijd = newDate;

  postJson(url, request.body).then((data) => {
    let newStudiePlekReservering = { ... request.body }

    //In de data zit een data.id Hiermee check ik of er een ID aanwezig is voor een studieplek dat nog niet geresereerd is.
    if (data.data.id) {
      response.redirect('success') 
    } else {
      //Als het boek al gereserveerd is dan heeft data.data.id geen id meer en krijg je dus een error message.
      console.log("errorrrs")
        const errormessage = `${data.message}: Mogelijk komt dit door het id die al bestaat.`;
        const newData = {
          error: errormessage,
          values: newStudiePlekReservering,
        };
        //hiermee stuur ik de gebruiker daar de error pagina.
        response.render("error", newData);
      }
      //console.log(JSON.stringify(data.id));
  })
})
```

** CSS **



## Integreren


## Testen

![codereview](https://user-images.githubusercontent.com/112856021/236811553-24e0443d-1537-4516-874b-1e790d0ff2b3.jpg)

Wij hadden maandag 8-5 afgesproken om met elkaar een code design review te houden. Hierin vertellen we aan elkaar wat elkaars aandachtspunten zijn en eventuele issues wat betreft code.


### Lighthouse test

![image](https://github.com/Davidvboxt/performance-matters-optimized-website/assets/34092733/7d802f5b-50a4-4435-84ad-fbef08a9f835)

Onze lighthouse score was niet al te goed. We hadden op de button geen alt of name tag dus is het voor screen readers niet al te handig.
Ook is onze footer niet handig gestructureerd voor screen readers.

![image](https://github.com/Davidvboxt/performance-matters-optimized-website/assets/34092733/604aaf7e-9235-458e-8d02-11b10a6c8cde)

Voor de performance is het zo dat onze plaatjes veel te groot zijn en moeten op de juiste maten geconstrueerd zijn