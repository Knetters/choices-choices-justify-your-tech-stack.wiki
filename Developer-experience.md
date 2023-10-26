Naast dat ik voor spatwater een website in Gatsby heb gemaakt ben ik ook mijn portfolio gaan maken in het zelfde framework. [Hier](https://github.com/Knetters/Knetters) is de repo van dit project. Zo heb ik de afgelopen paar weken best wat ervaring opgedaan binnen het framework.

## Inladen normaal JavaScript

Ik wilde graag normale JavaScript code schrijven. Dit lukte niet omdat alle JavaScript code die je schrijft als react JavaScript wordt gezien. Ik heb hier best lang op vast gezeten tot dat ik las over helmet in [dit](https://stackoverflow.com/questions/54834930/how-to-include-local-javascript-on-a-gatsby-page) artikel.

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