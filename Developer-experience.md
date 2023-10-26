Naast dat ik voor spatwater een website in Gatsby heb gemaakt ben ik ook mijn portfolio gaan maken in het zelfde framework. [Hier](https://github.com/Knetters/Knetters) is de repo van dit project. Zo heb ik de afgelopen paar weken best wat ervaring opgedaan binnen het framework.

## Setup en uiterlijk

De setup van Gatsby was ook erg makkelijk. Je kan vanuit de website kiezen uit themas.Ik heb gekozen voor het hello world thema zodat ik een leeg maar wel werkende versie kreeg van mijn framework. De CLI was ook erg goed te lezen en was heel duidelijk. Het duurt wel een tijdje voordat je website gebuild is maar wanneer je de live versie eenmaal hebt hoef je het niet nog eens te builden als je veranderingen doet aan de code.

### Errors

Errors waren duidelijk, misschien wel een beetje te duidelijk want als je ook maar één error hebt in je project doet gelijk niks het meer ookal zal dit wel het geval zijn in SvelteKit. De warning kan je negeren maar vaak zijn er snelle oplossingen voor. Alle warnings worden namelijk in de CLI weergegeven en zijn erg duidelijk. Ze vertellen waar een fout zit en waarom dit niet helemaal goed gaat. Je kan dan makkelijk de warning oplossen. 

Er zijn ook momenten gehad waarin ik wat problemen had met mijn packages, volgens mij heeft dit niks te maken met Gatsby zelf maar ik vond het wel fijn dat ik alleen maar `npm audit fix --force` hoefde te typen en toen was alles opgelost.

## CSS

Waar ik al meteen tegen aan liep was het schrijven van CSS. In SvelteKit heeft iedereen in hun eigen componenten gewerkt en dus ook eigen CSS geschreven. In Gatsby werkt dat niet zo en moet je alles in één CSS document schijven. Ik kwam in de problemen omdat we bijvoorbeeld `section` op 5 verschillende manieren gestyled hebben. Je moet hier dus iets specifieker zijn. Daarboven op raden ze je aan om met `className=""` te werken in de plaats van `class=""`. Dit is volgens mij omdat react ook classes gebruikt en dat kan soms botsen met elkaar.

## Inladen normaal JavaScript

Ik wilde graag normale JavaScript code schrijven. Dit lukte niet omdat alle JavaScript code die je schrijft als react JavaScript wordt gezien. Ik heb hier best lang op vast gezeten tot dat ik las over helmet in [dit](https://stackoverflow.com/questions/54834930/how-to-include-local-javascript-on-a-gatsby-page) artikel.

Later ben ik er achter gekomen dat je iets soort gelijkt kan gebruiken als in SvelteKit. Je kan boven aan je component `useEffect` schrijven en daarbinnen kan je net als in `onMount()` in SvelteKit je JavaScript schrijven. Heel handig dus!

## Plugins

Een groot voordeel van Gatsby zijn plugins. Je kan het een beetje vergelijken met packages installeren alleen krijg je bij plugins een aantal opties die je kan configureren. Zo kan je de plugin installeren van het CMS wat je gebruikt. In mijn geval was dat Contentful. Je kan in de opties van de plugin het id van je CMS meesturen en de acces token. Dan wordt er vanzelf verbinding gemaakt met het CMS en hoef je alleen nog maar de data in te laden in de components.

Zo ziet bijvoorbeeld de configuratie van de contentful plugin er uit:

```javascript
{
  resolve: `gatsby-source-contentful`,
  options: {
    spaceId: `hm6h2w79hv52`,
    accessToken: `caiMI-M80qccTUrf1tR937C0GNfN_jRQKynLty4Hi5A`
  }
}
```

## Werken met queries

Gatsby werkt met queries als het gaat om afhandelen van data. Dit is een beetje anders van met SvelteKit omdat je daar data uit JSON inlaad en meestuurt. Gatsby heeft een ingebouwde query simpulator die best handig is. Je kan precies zien wat er allemaal binnen komt en waar je data uit kan halen. Als je klikt op een paar elementen kan je de perfecte query maken en die ook testen. Dit is hoe de Contentful query er uit ziet in de simpulator:

![image](https://github.com/Knetters/choices-choices-justify-your-tech-stack/assets/60781257/9a91df49-90a1-4b4c-9224-fe673e3653d9)

Ik vind het wel fijner op het op de SvelteKit manier te doen maar ik denk dat het een voorkeur is in de plaats van een minpunt. 