Om de survey data te kunnen opschonen, moest ik eerst zorgen dat ik toegang had tot de data. Ik heb van de .JSON file een .JS file gemaakt met daarin `const = data [{ alle resultaten stonden hierin...}]`

Daarna heb ik met behulp van de live coding sessie van Laurens verschillende code opties uitgeprobeerd om gegevens op te halen in de console. Ik begrijp vaak de code als ik het zie maar door het zelf te schrijven snap ik echt wat ik aan het doen ben. Ik ben begonnen met random data op te vragen in de console:

      const surveyAnswers = data;

      console.log(surveyAnswers[5].oogKleur)

Dit was leuk om op te vragen maar is niet handig om elke keer statische regels code te schrijven. Ik heb nu een variabele aangemaakt waarin je de columnnaam van de survey kan invullen en een lege array. Met `.push` zorg je er in dit geval voor dat de oogkleur in de nieuwe array `alleAtwoorden` komen.



     
       let onderwerpNaam = "oogKleur"
       let alleAntwoorden= [];

       for (answer of surveyAnswers){
         alleAntwoorden.push(answer.oogKleur)
    
        }

        console.log(alleAntwoorden)


Ik heb uiteindelijk de functie overgenomen met bijna dezelfde variabelen namen omdat ik het nog vrij lastig vind om zelf goede namen te bedenken...