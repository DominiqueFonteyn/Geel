# Roadmap

Een stevige route in zes stappen, van prototype naar spel dat je durft te publiceren:

1. **Speelgevoel testen en bijstellen.** Laat 5 tot 10 mensen het op hun eigen telefoon spelen en kijk waar ze haperen: tempo, strafpunten, valstrikken, hoe snel een auto "telt". Dit is de goedkoopste stap en bepaalt of de rest de moeite waard is.
2. **Naar een echt project verhuizen.** Nu is alles één HTML-bestand. Zet het om naar Vite + TypeScript (React voor de menu's) en splits het spelmodel van de weergave. Geef het spelmodel een vaste seed zodat je het kunt testen. Dat is ook de basis voor stap 4.
3. **Inhoud en variatie toevoegen.** Extra aanzichten (van voren, van achteren, alles tegelijk), dag/nacht en regen, meer voertuigen, moeilijkheidsniveaus en een dagelijkse uitdaging. Dit zijn de redenen om terug te komen.
4. **Een backend voor scores en multiplayer.** Jouw .NET-stack past hier goed bij: een API voor leaderboards en SignalR voor de multiplayer-stand uit de geparkeerde file. Een score die alleen de client berekent is makkelijk te vervalsen. Laat de server daarom het verloop nalopen (seed plus de drukmomenten) voordat een score in het leaderboard komt.
5. **Mobiel afwerken**. Eerst een PWA (installeerbaar, offline), later eventueel in een Capacitor-schil voor de app stores. Voeg muziek en betere geluidseffecten toe, test op goedkope toestellen en maak het spel beschikbaar in NL, FR en EN.
6. **Lanceren en bijsturen.** Hosting, privacyvriendelijke analytics (AVG), een winkelpagina en een manier om feedback te verzamelen.

Twee punten die je vroeg moet regelen:

- **Kleurenblindheid.** Een spel waarin je geel moet herkennen en oranje of crème een valstrik is, is voor sommige spelers onspeelbaar. Bedenk een optie, bijvoorbeeld een patroon of rand op gele voertuigen.
- **Omvang.** Beslis of het een leuk gratis spel blijft of iets met inkomsten wordt. Dat bepaalt hoeveel van stap 4 en 5 je nodig hebt.
