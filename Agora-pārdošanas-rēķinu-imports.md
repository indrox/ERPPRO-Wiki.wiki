# Vispārējā informācija
Tiek importēti XML faili, failu struktūra atvasināta no Telema e-dokumentu struktūras.
Faila struktūra saskaņota ar Agoru un Amber.

## Pārdošanas rēķinu importa process pa soļiem:
1. [Kopējais agora failu imports](https://github.com/indrox/ERPPRO-Wiki/wiki/Agora-failu-imports) importē rēķina XML failu;
Ja dokumenta tips* ir rēķins, tad XML saturs 'iekrīt' tabulās - ESalesOrderInvoice un ESalesOrderInvoiceLines;
<br>_*par parējiem dokumenta tipiem skatīt [šeit](https://github.com/indrox/ERPPRO-Wiki/wiki/Agora-importa-dokumentu-tipi)_
2. Ja imports veiksmīgs fails tiek pārvietots uz [Agora failu importa iestatījumos](https://github.com/indrox/ERPPRO-Wiki/wiki/Agora-failu-importa-iestat%C4%ABjumi) attiecīgajam formātam atbilstošo inArchive (arhīva mapi);
3. Ja imports neizdevās, tad fails tiek pārvietots uz inError(kļūdaino failu) mapi;
4. Kad importētais rēķins saglabāts tiek apstrādats attiecīgais pārdošanas pasūtījums (skat. shēmu zemāk):
  1. Tiek uzstādīti "piegādāt tūlīt" daudzumi pēc rēķina lauka "Nosūtītais daudzums" (QtyDespatched) (XML: AmountInvoiced);
  2. Tiek veikta Agora pārdošanas rēķinu importa [daudzumu pārbaude](https://github.com/indrox/ERPPRO-Wiki/wiki/Agora-p%C4%81rdo%C5%A1anas-r%C4%93%C4%B7inu-importa-daudzumu-p%C4%81rbaude);
  3. Ja pārbaude neveiksmīga (atgriež false) - Tiek mainīts [pārdošanas pasūtījuma statuss](https://github.com/indrox/ERPPRO-Wiki/wiki/SPI-P%C4%81rdo%C5%A1anas-pas%C5%ABt%C4%ABjuma-statuss-(SPISalesOrderStatus)) (SPISalesOrderStatuss) uz "Kļūda agora rēķinā" ("Error in agora invoice") 
  4. Ja daudzumi ir ok (pārbaude atgriež true) Tiek veikta pārdošanas pasūtījuma daudzumu [rezervācija](https://github.com/indrox/ERPPRO-Wiki/wiki/P%C4%81rdo%C5%A1anas-pas%C5%ABt%C4%ABjuma-daudzumu-rezerv%C4%81cija) pret "piegādāt tūlīt" daudzumiem;
  5. Tiek veikta Agora pārdošanas rēķinu importa [kopsummu pārbaude](https://github.com/indrox/ERPPRO-Wiki/wiki/Agora-p%C4%81rdo%C5%A1anas-r%C4%93%C4%B7inu-importa-kopsummu-p%C4%81rbaude) //TODO: Link
  6. Ja pārbaude neveiksmīga- Statuss = "Kļūda agora rēķinā"
  7. Ja pārbaude veiksmiga- Statuss = "Agora rēķins"
  8. Notiek pārdošanas pasūtījuma grāmatošana pret "piegādāt tūlīt" daudzumu un rēķina datums tiek ņemts no pārdošanas pas. lauka "Grāmatošanas datums" (InvoiceDate_W) - Ja nav aizpildīts, tad no importētā rēķina (ESalesOrderInvoice) lauka 
rēķina datums (InvoiceDate), taču, ja arī tāds nav- programma izmet kļūdu un grāmatošanas process tiek apturēts.

![Pēc importa process](https://github.com/indrox/ERPPRO-Wiki/blob/master/Salesinvoice_postImportProcess.png)

Ja rēķins veiksmīgi iegrāmatots un pārdošanas pasūtījumā nav nevienas rindas, kur būtu atlicis "piegādāt tūlīt" daudzums, tad tiek izpildīta Pārdošanas pasūtījuma statusa maiņa uz pabeigts (Funkcijas->Statuss- Pabeigts). Process noslēdz visas rindas, kur palikuši kādi daudzumi kā "pasūtīts" un nomaina statusu uz Pabeigts (Complete) (SPIDSalesOrderStatus::Invoiced)
<br>
#Lietotāju instrukcija