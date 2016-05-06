# Vispārējā informācija
Tiek importēti XML faili, failu struktūra atvasināta no Telema e-dokumentu struktūras.
Faila struktūra saskaņota ar Agoru un Amber.

## Pārdošanas rēķinu importa process pa soļiem:
1. Kopējais agora failu imports (TODO:Link) importē rēķina XML failu;
Ja dokumenta tips ir rēķins, tad XML saturs 'iekrīt' tabulās - ESalesOrderInvoice un ESalesOrderInvoiceLines;
<br>_*par parējiem dokumenta tipiem skatīt šeit (Kopejais agora failu imports) //TODO: Link_
2. Ja imports veiksmīgs fails tiek pārvietots uz Agora failu importa iestatījumos (TODO:Link) attiecīgajam formātam atbilstošo inArchive (arhīva mapi);
3. Ja imports neizdevās, tad fails tiek pārvietots uz inError(kļūdaino failu) mapi;
4. Kad importētais rēķins saglabāts tiek apstrādats attiecīgais pārdošanas pasūtījums (skat. shēmu zemāk):
  1. Tiek uzstādīti "piegādāt tūlīt" daudzumi pēc <AmountInvoiced> rēķina lauka;
  2. Tiek veikta Agora pārdošanas rēķinu importa daudzumu pārbaude; //TODO:Link
  3. Ja pārbaude neveiksmīga (atgriež false) - Tiek mainīts pārdošanas pasūtījuma statuss (SPISalesOrderStatuss) //TODO:Link uz "Kļūda agora rēķinā" ("Error in agora invoice") 
_*Par pārējiem statusiem skatīt šeit; //TODO:Link_
  4. Ja daudzumi ir ok (pārbaude atgriež true) Tiek veikta pārdošanas pasūtījuma daudzumu rezervācija (//TODO:Link) pret "piegādāt tūlīt" daudzumiem;
  5. Tiek veikta Agora pārdošanas rēķinu importa kopsummu pārbaude //TODO: Link
  6. Ja pārbaude neveiksmīga- Statuss = "Kļūda agora rēķinā"
  7. Ja pārbaude veiksmiga- Statuss = "Agora rēķins"
  8. Notiek pārdošanas pasūtījuma grāmatošana pret 
![Pec importa process](https://github.com/indrox/ERPPRO-Wiki/blob/master/Salesinvoice_postImportProcess.png)

