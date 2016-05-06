# Vispārējā informācija
Tiek importēti XML faili, failu struktūra atvasināta no Telema e-dokumentu struktūras.
Faila struktūra saskaņota ar Agoru un Amber.

## Pārdošanas rēķinu importa process pa soļiem:
1. Kopējais agora failu imports (TODO:Link) importē rēķina XML failu;
Ja dokumenta tips ir rekins, tad XML saturs 'iekrīt' tabulās - ESalesOrderInvoice un ESalesOrderInvoiceLines;
*par parejiem dokumenta tipiem skatit seit (Kopejais agora failu imports) //TODO: Link
2. Ja imports veiksmigs fails tiek parvietots uz Agora failu importa iestatijumos (TODO:Link) attiecigajam formatam atbilstoso inArchive (arhiva mapi);
3. Ja imports neizdevas, tad fails tiek parvietots uz inError(kludaino failu) mapi;
4. Kad importetais rekins saglabats tiek apstradats attiecigais pardosanas pasutijums (skat shemu):
  4.1. Tiek uzstaditi piegadat tulit daudzumi pec <AmountInvoiced> rekina lauka;
4.2. Tiek veikta Agora pardosanas rekinu importa daudzumu parbaude; //TODO:Link
4.2. Ja parbaude neveiksmiga (atgriez false) - Tiek mainits pardosas pasutijuma statuss (SPISalesOrderStatuss) //TODO:Link
uz Kluda agora rekina (Error in agora invoice) *Par parejiem statusiem skatit seit //TODO:Link
4.3. Ja daudzumi ir ok (parbaude atgriez true) Tiek veikta pardosanas pasutijumu daudzumu rezervacija (//TODO:Link) pret 'piegadat tulit' daudzumiem;
4.4. Tiek veikta Agora pardosanas rekinu importa kopsummu parbaude //TODO: Link
4.5. Ja parbaude neveiksmiga- Statuss = Kluda agora rekina
4.6. Ja parbaude veiksmiga- Statuss = Agora rekins
4.7. Notiek pardosanas pasutijuma gramatosana pret 
![Pec importa process](https://github.com/indrox/ERPPRO-Wiki/blob/master/Salesinvoice_postImportProcess.png)


