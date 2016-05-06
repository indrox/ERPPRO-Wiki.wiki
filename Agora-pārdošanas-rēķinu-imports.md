# Vispārējā informācija
Tiek importēti XML faili, failu struktūra atvasināta no Telema e-dokumentu struktūras.
Faila struktūra saskaņota ar Agoru un Amber.

## Pārdošanas rēķinu importa process pa soļiem:
1. Kopējais agora failu imports (TODO:Link) importē rēķina XML failu;
Ja dokumenta tips ir rēķins, tad XML saturs 'iekrīt' tabulās - ESalesOrderInvoice un ESalesOrderInvoiceLines;
*par parējiem dokumenta tipiem skatīt šeit (Kopejais agora failu imports) //TODO: Link
2. Ja imports veiksmīgs fails tiek pārvietots uz Agora failu importa iestatījumos (TODO:Link) attiecīgajam formātam atbilstošo inArchive (arhīva mapi);
3. Ja imports neizdevās, tad fails tiek pārvietots uz inError(kļūdaino failu) mapi;
4. Kad importētais rēķins saglabāts tiek apstrādats attiecīgais pārdošanas pasūtījums (skat. shēmu zemāk):
  1. Tiek uzstādīti "piegādāt tūlīt" daudzumi pēc <AmountInvoiced> rēķina lauka;
  2. Tiek veikta Agora pardosanas rekinu importa daudzumu parbaude; //TODO:Link
  3. Ja parbaude neveiksmiga (atgriez false) - Tiek mainits pardosas pasutijuma statuss (SPISalesOrderStatuss) //TODO:Link
uz Kluda agora rekina (Error in agora invoice) *Par parejiem statusiem skatit seit //TODO:Link
  4. Ja daudzumi ir ok (parbaude atgriez true) Tiek veikta pardosanas pasutijumu daudzumu rezervacija (//TODO:Link) pret 'piegadat tulit' daudzumiem;
  5. Tiek veikta Agora pardosanas rekinu importa kopsummu parbaude //TODO: Link
  6. Ja parbaude neveiksmiga- Statuss = Kluda agora rekina
  7. Ja parbaude veiksmiga- Statuss = Agora rekins
  8. Notiek pardosanas pasutijuma gramatosana pret 
![Pec importa process](https://github.com/indrox/ERPPRO-Wiki/blob/master/Salesinvoice_postImportProcess.png)

