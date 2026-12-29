# Changelog

Tutte le novità di Energy Grid Tycoon, una versione per volta, dalla più recente.
Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it-IT/1.1.0/); numeri di versione secondo il
[versionamento semantico](https://semver.org/lang/it/) (vedi la sezione «Versioni» del [README](README.md)).

Ogni versione ha queste sezioni, quando servono:
- **Novità**: cose nuove da provare;
- **Modifiche**: cose che funzionano diversamente da prima;
- **Correzioni**: errori sistemati;
- **Da sapere**: salvataggi non compatibili, problemi noti, avvertenze.

## [Non ancora pubblicata]

## [0.19.0-alpha.1] - 2026-12-29

Undici livelli per imparare il gioco, sette scenari, mappe più grandi con fiumi e ponti, incendi e disastri naturali, quartieri
più alti, riciclo e depuratore, e sei lingue nuove. *Eleven levels that teach the game, seven scenarios, larger maps with rivers
and bridges, fires and natural disasters, taller districts, recycling and sewage treatment, and six new languages.*

### Novità
- **Impara a giocare**: undici livelli, dal menu iniziale, ognuno con poche costruzioni nuove. Ogni livello
  comincia dai suoi obiettivi, con un consiglio per ciascuno, e a ogni obiettivo raggiunto dice che cosa manca. Il primo ha una
  **guida** passo per passo; una scheda spiega ogni costruzione nuova e un riquadro spiega che cosa fare quando qualcosa va storto. Due stelle
  facoltative per livello. Al primo avvio il gioco chiede se vuoi cominciare da lì. *Learn to play: eleven levels from the start
  menu, with a step-by-step guide in the first one.*
- **Scenari**: sette partite con una città già avviata, regole proprie e medaglie di bronzo, argento e oro: Nuovi arrivi, Inverno
  lungo, Crisi del gas, Pochi manutentori, Città da ricostruire, L'isola e, dopo gli undici livelli, Addio al carbone. *Seven
  scenarios with their own rules and medals.*
- **Mappe nuove**: in «Nuova partita» scegli fra piccola (32 × 24), media (64 × 48) e grande (128 × 96), diverse a ogni partita, con
  l'anteprima e il seme per rigiocarle; la mappa delle versioni precedenti resta come «Classica». Le mappe media e grande hanno
  **fiumi** da attraversare con i **ponti**, giacimenti lontani e una **minimappa** (tasto **N**). *Small, medium and large maps, a
  new one every game, with rivers, bridges and a minimap.*
- **Incendi e pompieri**: le costruzioni possono prendere fuoco, più spesso se sono consumate. L'autopompa della **caserma dei
  pompieri** (da paese) parte da sola e viaggia nel traffico. La vista nuova **Pompieri** mostra in quante ore arriva. *Fires, and
  a fire station whose engine has to get through the traffic.*
- **Proteste**: una città infelice per dieci giorni di fila si ferma per un giorno. L'avviso arriva al quinto. *A town unhappy for
  ten days in a row will protest.*
- **Disastri naturali**, se li scegli in «Nuova partita»: uragani, terremoti e maremoti, rari o frequenti. *Hurricanes, earthquakes
  and tsunamis, only if you choose them.*
- **Quartieri più alti**: si potenziano ai livelli II e III e alloggiano 16 e 24 persone nella stessa casella. Anche **ospedale** e
  **scuole** hanno i livelli II e III. *Districts, hospitals and schools can be upgraded to levels II and III.*
- **Riciclo, termovalorizzatore e depuratore**: tre costruzioni nuove della scheda Servizi, da sbloccare con la ricerca. Il primo
  ricava plastica e rame dai rifiuti, il secondo dà corrente e calore, il terzo pulisce gli scarichi. *Recycling, waste-to-energy
  and sewage plants, unlocked by research.*
- **Bonifica**: centrali a carbone, raffinerie e pozzi di petrolio lasciano il terreno inquinato; una squadra lo può ripulire, e può
  togliere una discarica piena. *Polluted land can be cleaned up.*
- **Sei lingue nuove**: portoghese (Brasile), polacco, russo, cinese semplificato, giapponese e coreano. Le traduzioni sono nuove e
  non ancora rilette da persone di madrelingua: segnalaci gli errori. *Six new languages: Portuguese (Brazil), Polish, Russian,
  Simplified Chinese, Japanese and Korean. Please report any mistakes.*

### Modifiche
- **Scarichi**: oltre i 200 abitanti gli scarichi non depurati inquinano. Un avviso arriva poco prima. *Above 200 residents,
  untreated sewage pollutes.*
- Le ricerche sono **30**.
- **Android**: la partita si salva da sola quando esci dall'app o passi a un'altra. *The game saves by itself when you leave the app.*
- **Linux**: le impostazioni stanno ora in `preferenze.json`, accanto ai salvataggi. *Settings are now stored next to the saves.*

### Correzioni
- **Pannelli sovrapposti**: aprendo un pannello dai pulsanti in alto, quello di prima ora si chiude sempre. *Opening a panel from the
  top bar now always closes the previous one.*
- **«Sconfitta» sopra una partita nuova**: la schermata poteva restare aperta dopo averne cominciata un'altra. *The defeat screen could
  stay on top of a new game.*
- **Campanella degli eventi**: il numero si fermava quando il registro era pieno. *The event counter got stuck once the log was full.*
- **Barra in alto**: i valori a quattro cifre finivano sopra l'icona, la data sotto l'ingranaggio e la freccia sull'ultima cifra.
  *Numbers, date and arrows no longer overlap in the top bar.*
- **Casella** schiacciata quando il pannello degli obiettivi era lungo. *The Tile panel no longer gets squashed.*
- **Windows**: il programma ha ora la sua icona e la versione giusta. *The Windows program now has its own icon and version.*

### Da sapere
- I salvataggi hanno un formato nuovo: quelli delle versioni precedenti si caricano, con la mappa di prima, i disastri spenti e i
  terreni puliti; un salvataggio della 0.19.0 non si apre nelle versioni precedenti. *Older saves load; 0.19.0 saves won't open in
  earlier versions.*
- La mappa grande può andare a scatti sui telefoni e sui computer meno recenti: in quel caso scegli la media. *The large map can
  stutter on phones and older computers.*
- La versione per macOS non è ancora stata provata su un Mac vero. *The macOS version hasn't been tested on a real Mac yet.*

## [0.18.1-alpha.1] - 2026-12-26

Solo correzioni: le città grandi tornano fluide. *Fixes only: large towns run smoothly again.*

### Correzioni
- **Città grandi fluide**: più la città cresceva, più il gioco andava a scatti, anche in pausa. Ora la fluidità resta la
  stessa con centinaia di costruzioni. *Large towns no longer slow the game down, even while paused.*
- **Previsione degli obiettivi**: il suo calcolo non blocca più il gioco al cambio di giorno. *The goal forecast no longer
  makes the game stutter when a new day starts.*
- **Tastiera nei menu**: Invio poteva aprire una voce diversa da quella evidenziata, o due insieme. *In menus, Enter could
  open a different item from the highlighted one, or two at once.*
- **Pozzi e miniere di rame esauriti**: quando si smontavano da soli restavano disegnati sulla mappa. *Depleted wells and
  copper mines stayed on the map after being dismantled.*
- **macOS**: l'app ora comprende anche la versione per i Mac con processore Intel; prima c'era solo quella per i chip Apple.
  Non è ancora stata provata su un Mac vero. *The app now also includes an Intel build; earlier versions were Apple silicon
  only. Not yet tested on a real Mac.*

### Da sapere
- I salvataggi della 0.18.0 e delle versioni precedenti si caricano come prima.

## [0.18.0-alpha.1] - 2026-12-24

Le costruzioni si consumano e le squadre le riparano; arrivano guasti, tempeste, scioperi, il reattore modulare, le miniere
di rame e nuovi modi di scaldare la città. *Buildings now wear out and crews repair them; faults, storms, strikes, the modular
reactor, copper mines and new ways to heat the town.*

### Novità
- **Usura e riparazioni**: centrali, batterie, industrie e impianti dell'acqua hanno una **condizione**, che cala col tempo,
  col lavoro e con vento forte, gelo, caldo, mare vicino e collina. Fino all'80 % rendono come nuove, poi sempre meno, mai
  sotto la metà. Le **squadre riparano da sole**, con denaro e materiali; **Ripara ora** nella Casella anticipa il lavoro.
  Nel pannello **Lavoro** scegli la **manutenzione**: bassa, normale o alta. La vista nuova **Condizione** mostra che cosa è
  consumato.
- **Guasti**: sotto il 60 % una costruzione può fermarsi per qualche ora, fino a un giorno.
- **Tempeste**: vento forte per 6–12 ore, annunciato dalla previsione; può interrompere un tratto di linea per qualche ora.
  Una rete ad anello tiene la città collegata.
- **Distacco a rotazione**: se manca un po' di corrente si fermano a turno le industrie e le miniere, poi fino a metà delle
  case, invece del blackout di tutta la città. Ospedali, acqua e cibo non si staccano mai. Si spegne dal pannello Lavoro.
- **Oltre il massimo**: una centrale a carbone o a gas può dare il 20 % in più, con più combustibile, più inquinamento e
  un'usura molto più veloce.
- **Scioperi**: felicità bassa, tasse alte e ritardi nel traffico fanno salire il **malcontento** dei lavoratori. Oltre la
  soglia un settore annuncia uno sciopero con 3 giorni di preavviso: puoi togliere le cause, **trattare** (stipendi più alti
  per 15 giorni) o resistere per 4 giorni con il personale ridotto.
- **Miniera di rame** (scheda Industria, da paese) sui giacimenti di rame, che trovi nella vista **Giacimenti**. Le
  **batterie** nuove vogliono anche il **litio**, che si importa da fuori a un prezzo che cambia ogni mese.
- **Reattore modulare** (scheda Energia, da città, dopo la ricerca **Reattori modulari**): 40 MW per modulo, fino a tre
  moduli, senza inquinare. Cambia potenza lentamente, vuole ingegneri e tecnici e **combustibile** comprato, si ferma a turno
  per la ricarica e in un blackout si spegne da solo in sicurezza. Con altre due ricerche le ricariche sono più rade e il
  reattore scalda le case vicine.
- **Calore**: **accumulo di calore** (scheda Energia, da cittadina, dopo Cogenerazione), che tiene il calore in più e lo ridà
  alle case nelle ore fredde; anche **raffineria** e **cementificio** scaldano le case vicine; ricerca **Pompe ad alto
  rendimento**, stesso calore con meno corrente; gas anche dalle **discariche** vicine a un impianto a biogas; le fattorie
  accanto a un impianto a biogas raccolgono il 10 % in più.
- **Livelli II e III** anche per miniera di carbone, miniera di rame, cava, segheria, pozzi di petrolio e di gas, raffineria
  e centrale a gas.
- **Viste nuove**: Inquinamento, Salute, Lavoro, Condizione, Merci, Vicinato e **Vento**, che si apre da sola quando
  scegli un parco eolico. La vista Rete mostra anche quanta energia si perde.

### Modifiche
- **L'aria non è più uguale dappertutto**: vicino alle fonti di inquinamento è peggiore, e salute e felicità dipendono da
  quella che respirano le case. Tieni i quartieri ad almeno 6 caselle da centrali, industrie pesanti e discariche.
- Le ricerche sono **27**.
- In difficoltà **facile** l'usura è dimezzata e non ci sono né guasti né scioperi.
- Il pannello **Lavoro** è su due colonne.

### Da sapere
- I salvataggi della **0.18.0** hanno un formato nuovo: quelli delle versioni precedenti si caricano (tutte le costruzioni
  partono come nuove e cominciano a consumarsi da lì), ma un salvataggio della 0.18.0 non si apre nelle versioni precedenti.
- Il trailer è ancora quello della 0.17.0.

## [0.17.0-alpha.1] - 2026-12-18

La transizione energetica: pompe di calore, calore dalle centrali, biogas ed elettrolizzatore. In più le quattro risorse
della città sempre in vista nella barra in alto. *The energy transition: heat pumps, heat from power plants, biogas and
an electrolyser. Plus the town's four key resources always in view in the top bar.*

### Novità
- **Transizione energetica**, con quattro ricerche nuove (23 in tutto):
  - **Pompe di calore** (Città, dopo Isolamento delle case, da paese): un quartiere con la pompa si scalda con la
    **corrente** invece del gas. La pompa si installa dalla **Casella** del quartiere, oppure in tutti i quartieri con
    **Installa in tutti** nel pannello **Famiglie**: costa 180 e 2 di rame per quartiere ed è un cantiere di 6 ore delle
    squadre. Rende di più col tiepido e meno col gelo, quindi d'inverno la sera la città chiede più energia. **Non c'è
    una caldaia di riserva**: senza corrente quelle case restano al freddo;
  - **Cogenerazione** (Energia, dopo Caldaie efficienti, da paese): le centrali a gas e a carbone scaldano le case
    **senza pompa entro 4 caselle**, prima della legna e delle caldaie a gas. Una centrale a gas resta accesa almeno
    quanto serve a scaldare quelle case, anche se la corrente non manca: quella in più va alle batterie o si vende;
  - **Biogas** (Città, da paese): sblocca l'**impianto a biogas** (scheda Industria, 900, 20 di cemento e 2 di rame),
    che fa **gas per la scorta** dalle fattorie entro 3 caselle, anche d'inverno: fino a 8 all'ora con quattro fattorie
    vicine. Due impianti sulle stesse fattorie non raddoppiano;
  - **Elettrolisi** (Energia, dopo Batterie capienti, da cittadina): sblocca l'**elettrolizzatore** (scheda Energia,
    2 200, 30 di cemento, 10 di rame e 6 di plastica), che trasforma la **corrente in più** in gas per la scorta, fino a
    5 MW. Lavora solo con l'energia che avanza;
  - la vista nuova **Calore** (pulsante **Viste**, tasto **I**) colora le case scaldate da una pompa, dalla rete di una
    centrale, dalla legna o dal gas, e segna quelle al freddo;
  - in **crisi del gas** il rincaro della bolletta del riscaldamento vale solo per il calore fatto con **gas comprato**:
    legna, pompe, calore delle centrali e gas della scorta non rincarano;
  - nei grafici le serie nuove delle pompe di calore (scheda Energia) e del calore per fonte (scheda Città); nella
    Casella del quartiere da dove arriva il calore.
- **Risorse in vista**: nella barra in alto **energia, cibo, acqua e abitanti**, ognuna con il valore, una **freccia**
  che dice se nelle ultime 24 ore sale, scende o resta ferma, e un **colore**: verde se va tutto bene, giallo se sta
  peggiorando, rosso se la città ne sta già soffrendo. Il tooltip (sul telefono il tocco lungo) dice il perché; il clic
  porta dove si risolve: la scheda Energia del grafico, le costruzioni del cibo, il pannello Acqua e rifiuti, la scheda
  Città del grafico. Quando una risorsa diventa rossa arrivano un avviso e una voce nel registro, e resta fra i problemi
  in corso finché non torna a posto. Gli occupati sono passati nel tooltip degli abitanti.

### Correzioni
- Dopo un clic su un pulsante della barra, lo **Spazio** non lo ripreme più: mette solo in pausa o fa ripartire il
  tempo.
- La **mappa** si sposta un po' oltre i bordi, così le caselle vicine al bordo non restano sotto i pannelli.
- Nella **versione web sul telefono** la voce «Schermo intero» delle Impostazioni dice lo stato vero.
- La **Casella del municipio** restava vuota quando una squadra lavorava su una strada.
- La versione **Android** ha un numero di versione nuovo: l'APK si installa sopra quello vecchio come sempre.

### Da sapere
- I salvataggi della **0.17.0** hanno un formato nuovo: quelli delle versioni precedenti si caricano (nessuna pompa di
  calore installata, le ricerche nuove da fare), ma un salvataggio della 0.17.0 non si apre nelle versioni precedenti.
- Su Android alcuni suggerimenti citano ancora i tasti del computer, come Spazio o F5; sul telefono, nelle tessere delle
  costruzioni bloccate, il lucchetto copre una cifra del costo.

## [0.16.0-alpha.1] - 2026-12-10

Petrolio e gas da estrarre, una raffineria, edifici che salgono di livello, una schermata di avvio tutta nuova con i
Crediti. *Oil and gas to extract, a refinery, buildings that level up, and a brand-new start screen with Credits.*

### Novità
- **Petrolio e gas**:
  - sotto la mappa ci sono **giacimenti di petrolio e di gas**, blocchi di 2×2 caselle di pianura a qualche casella dal
    municipio: almeno uno per tipo in ogni partita, a volte due. Sulla mappa sembrano pianura: li mostra la vista nuova
    **Giacimenti** (pulsante **Viste**, tasto **I**), che fa vedere anche i giacimenti di carbone e quelli esauriti, e
    che si apre da sola quando scegli un pozzo. La Casella dice che cosa c'è sotto la casella;
  - **pozzo di petrolio** e **pozzo di gas** (scheda Industria, da paese): si posano solo sul giacimento del loro tipo,
    lavorano giorno e notte e vogliono personale, un operaio compreso. Il pozzo di petrolio estrae **greggio** (3 all'ora),
    quello di gas **gas** (20 all'ora); i camion li portano in città come gli altri materiali;
  - un giacimento si **esaurisce**: il pozzo si ferma, dopo 3 giorni la squadra lo smonta da sola e la casella torna
    pianura libera. Prima puoi demolirlo tu, con il rimborso normale. Con la ricerca **Prospezione** la vista e la
    Casella mostrano anche quanto resta;
  - la **raffineria** (scheda Industria, da cittadina, dopo la ricerca **Raffinazione**; una per città) trasforma 6 di
    greggio all'ora in 3 di **carburante** e 2 di **bitume**. Consuma 3 MW, vuole undici persone fra cui operai, tecnici
    e un ingegnere, e inquina parecchio;
  - il **serbatoio** (scheda Trasporti, da paese) tiene più gas, greggio e carburante: il municipio da solo tiene 300 di
    gas, 60 di greggio e 30 di carburante, ogni serbatoio ne aggiunge 600, 120 e 60. A serbatoi pieni i camion non
    raccolgono e i pozzi si fermano;
  - caldaie, centrali a gas e camion usano **prima il gas e il carburante della città**, e comprano solo quello che
    manca. Il gas dei tuoi serbatoi non risente della crisi;
  - materiali nuovi: il **bitume** serve alle strade (una strada asfaltata usa 1 di cemento e 1 di bitume, un viale 3 e
    3) e la **plastica** ai livelli II di impianti solari, parchi eolici e batterie. Chi non ha la raffineria li compra
    da fuori, come gli altri materiali;
  - quattro **ricerche nuove**, per un totale di 19: **Raffinazione** (sblocca la raffineria), **Petrolchimica** (la
    raffineria fa anche plastica, al posto di parte del carburante), **Rilievi sismici** (mostra i **giacimenti
    profondi**, 3×3, più ricchi di due volte e mezzo: il pozzo costa il 60 % in più e consuma il doppio) e
    **Fertilizzanti** (le fattorie usano un po' di gas e raccolgono il 20 % in più);
  - **guasto al gasdotto**: all'improvviso, al più due volte l'anno e più spesso d'inverno, il gas da fuori non arriva
    per due-quattro giorni. Le case usano solo il gas dei serbatoi e dei pozzi, le centrali a gas restano ferme. Mai
    insieme alla crisi dei prezzi;
  - **Mercato**: greggio, bitume e plastica si comprano e si vendono come gli altri materiali; gas e carburante si
    vendono e si comprano anche per fare scorta, con la soglia «Compra sotto», fino a riempire i serbatoi. Durante la
    crisi e durante il guasto non si compra per fare scorta. Nel traffico le autocisterne hanno un colore loro;
  - Scorte, grafici, avvisi e problemi in corso hanno le righe nuove.
- **Livelli degli edifici**: impianti solari, parchi eolici, batterie, centrali a carbone, cementifici e fattorie salgono
  al **livello II** (da paese) e al **livello III** (da cittadina) con **Potenzia**, l'icona con la freccia nella
  Casella:
  - il livello II produce il **25 %** in più e vuole un tecnico in più, il III il **50 %** in più e anche un ingegnere;
  - costa denaro e materiali e apre un cantiere che aspetta le squadre come gli altri; durante i lavori l'edificio
    produce un quarto del solito;
  - alcuni livelli vogliono una ricerca: il solare II **Pannelli efficienti** e il III **Pannelli avanzati**, l'eolico II
    **Turbine più alte**, la batteria II **Batterie capienti**, la centrale a carbone II **Caldaie efficienti**. Il
    cementificio potenziato consuma più corrente;
  - gli edifici potenziati hanno un **disegno proprio** per livello;
  - nella Casella il livello attuale e le ore del potenziamento; nel tooltip di Potenzia costo, materiali, durata,
    effetto e che cosa manca.
- **Schermata di avvio**: il gioco si apre con il logo di Voltvale, una barra che segue il caricamento vero e un
  **consiglio di gioco** a caso. Resta almeno due secondi e mezzo, il tempo di leggerlo; un clic o un tasto la salta
  appena il caricamento è finito.
- **Crediti**: voce nuova nel menu iniziale, con l'autore, i caratteri, la musica, gli strumenti usati e Unity.

### Modifiche
- **Le costruzioni si posano solo dove una squadra può arrivare su strada**: serve una strada, un cantiere di strada
  già aperto o almeno un passaggio libero da cui una strada potrebbe arrivarci. Altrimenti la posa è rifiutata con «Nessuna strada può
  arrivare qui». Le linee elettriche restano libere; le batterie seguono la regola.
- La **crisi del gas** è più dura: il gas costa **4 volte** tanto invece di 2,7, perché ora i serbatoi possono
  attenuarla.
- Le strade asfaltate e i viali usano metà cemento e metà bitume; i livelli II di solare, eolico e batteria usano anche
  la plastica.
- All'avvio non c'è più il logo di Unity.

### Correzioni
- Le partite salvate con la **0.14 o prima** ora si caricano con la dotazione iniziale di operai, tecnici e ingegneri:
  scuole e laboratorio tornano ad avere personale.

### Da sapere
- I salvataggi della **0.16.0** hanno un formato nuovo: quelli delle versioni precedenti si caricano (le costruzioni
  restano al livello I, nessun guasto in corso), ma un salvataggio della 0.16.0 non si apre nelle versioni precedenti.
- Le costruzioni già posate in una partita vecchia restano dove sono anche se una squadra non potrebbe più arrivarci.

## [0.15.0-alpha.1] - 2026-12-05

Scuole e lavoratori qualificati, la ricerca con quindici tecnologie, e le strade che si fanno di notte. *Schools and
skilled workers, research with fifteen technologies, and roadworks done at night.*

### Novità
- **Istruzione**: i lavoratori hanno quattro livelli, **non qualificati**, **operai**, **tecnici** e **ingegneri**.
  - Un posto si copre con una persona dello stesso livello o di uno più alto: un tecnico può fare l'operaio, non il
    contrario.
  - Alcune costruzioni vogliono personale qualificato: per esempio la centrale a carbone un operaio, l'ospedale e
    l'Officina due tecnici, il pompaggio e il desalinizzatore un tecnico.
  - La città parte con una piccola dotazione di qualificati. Chi arriva in città non è qualificato: i qualificati
    vengono **solo dalle scuole**.
  - Tre scuole nuove nella scheda **Servizi**: la **scuola professionale** (da villaggio) forma gli operai, l'**istituto
    tecnico** (da paese) i tecnici, l'**università** (da cittadina) gli ingegneri. Gli studenti non lavorano mentre
    studiano, e servono settimane di lezioni: conviene aprire le scuole presto.
  - Le scuole prendono i loro **insegnanti prima di ogni altra costruzione**, così non restano mai vuote perché centrali
    e industrie si sono prese tutti i tecnici.
  - I posti qualificati hanno uno stipendio più alto.
  - La Casella mostra i posti per livello e, per le scuole, studenti e diplomati al mese; il pannello **Lavoro** e il
    tooltip del lavoro dicono quante persone ci sono di ogni livello e quante sono a scuola. Problemi nuovi nel registro
    degli eventi: «Mancano tecnici» (o operai, o ingegneri) e la scuola senza insegnanti. La scheda **Città** dei
    grafici ha operai, tecnici e ingegneri.
- **Ricerca**:
  - il **laboratorio** (scheda Servizi, da paese) vuole due ingegneri e un tecnico e consuma 1 MW; ogni ingegnere al
    lavoro dà punti alla ricerca in corso. Al massimo due laboratori per città;
  - pannello **Ricerca** (tasto **C** o il pulsante con la provetta in alto; sul telefono dal foglio «Altro»): **15
    ricerche** in tre colonne, Energia e rete, Città, Industria e trasporti, con la ricerca in corso, la barra, i giorni
    che mancano e la coda;
  - una ricerca alla volta, con una coda fino a quattro. Avviarla costa i suoi punti e un po' di denaro, pagato subito.
    Alcune vogliono il municipio di livello II o III, o un'altra ricerca prima;
  - le ricerche **sbloccano** il pompaggio, il desalinizzatore, le linee di livello III e il viale, e **migliorano**
    tutte le costruzioni di un tipo: più produzione da solari ed eolici, batterie più capienti, meno combustibile per
    le centrali, case che chiedono meno calore, meno malattie, meno rifiuti, camion più capienti, miniere e cave più
    ricche, e la riserva di una miniera o di una cava visibile prima di costruirla;
  - nella lista le costruzioni ancora da ricercare hanno il lucchetto e «Serve la ricerca …», e lo dicono anche i
    tooltip di Migliora strada e Migliora linea;
  - «Ricerca avviata» e «Ricerca completata» nel registro degli eventi, con un avviso; fra i problemi in corso i
    laboratori senza ingegneri e quelli fermi perché non c'è nessuna ricerca da fare; i punti ricerca nella scheda
    Città dei grafici.

### Modifiche
- **Le strade si costruiscono di notte**: le squadre lavorano alle strade dalle 22 alle 6, agli edifici sempre dalle 8
  alle 17. Di giorno una strada da migliorare resta aperta al livello di prima; è chiusa solo nelle ore in cui la
  squadra ci lavora. Chi resta senza accesso solo per un cantiere di strada non perde il posto né l'esperienza. Una
  squadra che ha cominciato una strada la porta a termine: di giorno aspetta la notte.
- **Viale**, **pompaggio**, **desalinizzatore** e **linee di livello III** vogliono, oltre al livello del municipio,
  la loro ricerca.
- La categoria del lavoro «Ospedali, calore e acqua» ora comprende anche le scuole e si chiama **«Ospedali, scuole e
  servizi»**; i laboratori stanno con le industrie.
- L'equilibrio del gioco è stato rivisto con l'istruzione, la ricerca e i cantieri di notte: giocando bene si vince
  ancora in poco più di un anno di gioco.

### Correzioni
- La data nella barra in alto non si taglia più quando il denaro arriva a sei cifre.
- Un salvataggio fatto subito dopo un'azione, per esempio uno scambio al Mercato, non perde più la sua voce nel
  registro degli eventi.

### Da sapere
- I salvataggi della 0.15.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: le ricerche di quello che hai già costruito (viali, pompaggio,
  desalinizzatori, linee di livello III) risultano già fatte, così non perdi niente.
- Le partite salvate con la **0.14 o prima** si caricano **senza lavoratori qualificati** (operai, tecnici, ingegneri): scuole e laboratorio restano senza personale. Per l'istruzione e la ricerca conviene cominciare una partita nuova; la correzione arriva nella prossima versione. *Games saved with 0.14 or earlier load without qualified workers (skilled workers, technicians, engineers): schools and the laboratory stay unstaffed. To enjoy education and research, start a new game; the fix comes in the next version.*
- Su Android alcuni suggerimenti citano ancora i tasti del computer, come Spazio o F5; sul telefono, nelle tessere delle
  costruzioni bloccate, il lucchetto copre una cifra del costo.

## [0.14.0-alpha.1] - 2026-11-30

Le strade si costruiscono in cantiere, e tante correzioni dell'interfaccia, soprattutto sul telefono. *Roads are now
built by work crews, plus many interface fixes, especially on phones.*

### Novità
- **Cantieri delle strade**: posare o migliorare una strada non è più immediato.
  - Paghi subito, e sulla casella si apre un **cantiere** (con i coni arancioni). Una **squadra** del municipio o
    dell'Officina lo lavora per **1 ora** (sterrata), **2 ore** (strada asfaltata) o **4 ore** (viale), dalle 8 alle 17
    come per gli edifici.
  - Durante un miglioramento la strada è **chiusa**: niente traffico, e le costruzioni che si affacciavano solo lì
    restano senza strada finché il cantiere non finisce. Conviene migliorare le strade quando le squadre sono libere
    e passando da un'altra parte.
  - Edifici e strade aspettano le squadre **nella stessa fila**, nell'ordine in cui li hai aperti.
  - Gli strumenti **Strada** e **Migliora strada** mostrano le ore di lavoro accanto al costo. Un clic su un cantiere
    di strada dice nella Casella se è in fila, se la squadra arriva o lavora e quante ore mancano. Nella vista
    Traffico le strade in cantiere hanno il loro colore.
  - Un cantiere di strada si demolisce con il clic destro, con il rimborso di metà della spesa; se era un
    miglioramento, la strada torna aperta al livello di prima.
- **Previsioni a 24 ore**: un pulsante nella testata del Meteo apre le previsioni ora per ora (nuvole, vento e
  temperatura).

### Modifiche
- **Casella** più grande, con il testo più piccolo e più spazio sotto il titolo; dopo **Rinomina** mostra subito il nome
  nuovo.
- **Pannello Eventi** ridisegnato: testo più piccolo, storico in tabella divisa per giorni, pallini di gravità.
- Tutti i pannelli (Famiglie, Acquedotto e rifiuti, Scorte, Trasporti, Lavoro, Mercato) hanno i testi in riquadri,
  come gli Eventi.
- Gli **obiettivi del livello** del municipio sono schede con la barra di avanzamento, come quelli della partita.
- Una costruzione chiusa per orario mostra **«Chiusa»** invece di «Senza personale».
- **Migliora strada** resta grigio, con il motivo nel tooltip, finché il municipio non è di livello 2.
- Nella barra in alto le frecce stanno accanto ai valori, e i valori hanno una larghezza fissa: la barra non si sposta
  più.
- La legenda delle viste della mappa è in alto a destra.
- **Sul telefono**:
  - menu iniziale, menu di pausa e Impostazioni rifatti a due colonne, con pulsanti più grandi;
  - la mappa riempie tutto lo schermo;
  - il foglio della Casella è più basso, con il nome nel titolo e i comandi nella stessa riga;
  - ogni foglio ha la **×** per chiuderlo;
  - le tessere delle costruzioni mostrano costo, materiali e ore; quelle bloccate hanno il lucchetto e il motivo;
  - la barra in alto mostra anche lavoro, cibo, salute e inquinamento, quando c'è spazio;
  - il **tocco lungo** su icone e righe mostra la spiegazione che sul computer è nel tooltip;
  - Potenzia chiede conferma; il salvataggio dice com'è andato.
- L'equilibrio del gioco è stato rivisto con le strade in cantiere: giocando bene si vince ancora in poco più di un
  anno di gioco.

### Correzioni
- **Carica partita** non si apriva quando c'erano salvataggi di più partite.
- Alcune voci delle **Impostazioni** restavano nella lingua di prima dopo averla cambiata.
- Nel registro degli eventi «Cantiere finito» dice il nome della costruzione.
- La rotellina del mouse sopra un pannello o un popup non ingrandisce più la mappa.
- Sul telefono i grafici restano aperti, e un tocco con una vista accesa apre la Casella.
- Gli angoli arrotondati di «Inizia» e delle voci dei menu scelte con la tastiera non hanno più il rettangolo pieno dietro.
- Sul telefono lo **zoom con due dita** funziona di nuovo: con la mappa a tutto schermo era rimasto bloccato.
- Nel **browser di un telefono** il gioco riempie lo schermo e si apre con la disposizione per telefono; è sparito il
  vecchio avviso rosso «pensato per computer».

### Da sapere
- I salvataggi della 0.14.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: le strade già posate restano finite, senza cantieri.

## [0.13.0-alpha.1] - 2026-11-26

Acqua e rifiuti, viste della mappa e priorità del lavoro scelte da te. *Water and waste, map views and work priorities
you choose.*

### Novità
- **L'acqua delle case**: gli abitanti hanno bisogno d'acqua ogni ora, di più al mattino e alla sera e di più col
  caldo, sopra i 18 °C. L'acqua serve solo alle case (quartieri e municipio): industrie e servizi ne fanno a meno.
  - Una casa riceve l'acqua solo se sta nel **raggio** di una fonte, un quadrato attorno alla fonte: 3 caselle in
    ogni direzione al livello I, cioè un quadrato di 7×7. Le tubature non si posano: il raggio è la rete.
  - Il **municipio** ha già un **pozzo** (1,6 d'acqua all'ora) e un **serbatoio** da 8; il suo raggio cresce con il
    livello del municipio, da 3 a 6 caselle. Basta alle prime case; quando la città cresce servono altre fonti.
  - **Pozzo** (scheda Servizi, da villaggio): 3 d'acqua all'ora, d'estate un po' meno. Costa 350 e 5 di cemento, si
    costruisce in 8 ore.
  - **Torre dell'acqua** (da paese): tiene fino a 60 d'acqua e la dà alle case entro 4 caselle. La riempiono le pompe
    che la hanno nel loro raggio, mai un'altra torre. Costa 500 e 20 di cemento, 12 ore.
  - **Presa dal lago** (da paese): si costruisce accanto a un lago nato da una miniera esaurita; 8 d'acqua all'ora con
    poca energia. Costa 900 e 15 di cemento, 16 ore.
  - **Desalinizzatore** (da cittadina, sulla costa): 6 d'acqua all'ora in ogni stagione, ma consuma molta energia e
    vuole una persona sempre al lavoro. Costa 2 200, 40 di cemento e 5 di rame, 40 ore.
  - **Potenzia** nella Casella di pozzi, prese dal lago e desalinizzatori: il livello **II** (da paese) porta il raggio
    a 5 caselle e l'acqua a una volta e mezza, il livello **III** (da cittadina) a 7 caselle e al doppio. Costa una parte
    del prezzo della costruzione, più cemento e rame; la fonte non si ferma.
  - Le **pompe consumano energia**, e in blackout danno meno acqua. Nel pannello Acquedotto e rifiuti scegli come
    lavorano: **«Seguono il consumo»** (di partenza) oppure **«Con l'energia in più»**. Nel secondo modo le torri danno
    l'acqua per prime, tenendo un quarto di riserva, e le pompe le riempiono con l'energia che avanza, dopo le batterie
    e prima di venderla: la sera le pompe pesano meno sulla rete. Serve almeno una torre.
  - L'acqua che manca toglie fino a **15 punti di felicità** («Senz'acqua» nel tooltip) e peggiora la **salute**.
  - Le famiglie pagano al comune la **bolletta dell'acqua**, con la tariffa scelta nel pannello Famiglie.
- **I rifiuti**: la città produce rifiuti ogni ora, più abitanti ha e più ne produce.
  - Li raccolgono le **squadre del municipio**, dalle 8 alle 17, e i **centri di raccolta** (scheda Servizi, da
    villaggio: 3 tonnellate all'ora, 4 posti di lavoro, aperti dalle 8 alle 17 tutti i giorni; costano 500 e 20 di
    legname).
  - I rifiuti raccolti vanno nelle **discariche** (da villaggio, costano 400, tengono 5 000 tonnellate). Quando sono
    piene si portano **fuori città** dalla strada statale, a 3 la tonnellata, finché c'è denaro.
  - Una discarica **puzza**: i quartieri entro 2 caselle perdono un po' di felicità. Inquina anche la **falda**: un
    pozzo entro 2 caselle si ferma («falda inquinata»). Più è piena, più inquina l'aria. Non si demolisce finché
    contiene rifiuti.
  - I **rifiuti per strada**, oltre un giorno di raccolta mancata, tolgono fino a **10 punti di felicità** e peggiorano
    la salute.
  - Le famiglie pagano la **tassa sui rifiuti**, fissa per abitante.
- **Pannello «Acquedotto e rifiuti»** (tasto **U** o il pulsante con il rubinetto in alto; sul telefono dal foglio
  «Altro»): acqua richiesta e fornita, serbatoi, portata e consumo delle pompe, il pulsante delle pompe, case fuori dal
  raggio; rifiuti prodotti, raccolti, per strada, nelle discariche e portati fuori città.
- **Scheda «Servizi»** nella lista delle costruzioni, con le sei costruzioni nuove; il tooltip dice il raggio di ogni
  fonte. Nei **grafici** c'è la scheda **Servizi** (acqua richiesta e fornita, energia delle pompe, rifiuti per strada),
  e nella scheda Denaro la bolletta dell'acqua e la tassa sui rifiuti.
- **Acqua e rifiuti da tenere d'occhio**: problemi in corso nel registro degli eventi (senz'acqua, case fuori dal
  raggio, pozzo con la falda inquinata, discarica piena, rifiuti per strada, rifiuti portati fuori città), avvisi sopra
  la mappa e tre icone nuove: **goccia barrata** sui quartieri senz'acqua, **goccia torbida** sui pozzi fermi per la
  falda, **cumulo con la freccia** sulle discariche piene. La Casella mostra raggio, livello e acqua pompata di ogni
  fonte, il contenuto delle torri (e quante pompe le riempiono) e delle discariche, e per ogni quartiere quanta
  acqua riceve, oppure che è fuori dal raggio.
- **Viste della mappa**: il pulsante **Viste** in alto a sinistra sulla mappa (tasto **I**) colora la mappa per
  **Traffico**, **Rete elettrica**, **Acqua** o **Rifiuti e discariche**, con una legenda in basso a sinistra che dice
  anche cosa c'è sotto il mouse. **Esc** spegne la vista. I colori si leggono anche da chi non distingue il rosso dal
  verde.
  - **Durante la posa la vista giusta si apre da sola**: strade per il traffico, linee e trasformatori per la rete,
    fonti d'acqua e quartieri per l'acqua, discariche e centri di raccolta per i rifiuti; finita la posa torna quella di
    prima. Si spegne nelle Impostazioni, voce «Viste automatiche durante la posa».
  - Scegliendo una fonte d'acqua, il quadrato del suo raggio segue il mouse e la legenda dice quante case entrerebbero
    e quante oggi sono senz'acqua.
- **Priorità del lavoro**: pannello **Lavoro** (tasto **P** o il pulsante con il casco in alto; sul telefono dal
  foglio «Altro») con le sei categorie, da **Energia e trasporti** a **Quartieri e parchi**, e i posti coperti di
  ognuna. Con le **frecce** scegli chi riceve per primo i lavoratori; **Ripristina** torna all'ordine di partenza.
  - Nella Casella di una costruzione che senza personale si ferma ci sono due comandi nuovi. **Sospendi**: niente
    lavoratori e niente produzione, ma la manutenzione si paga (per esempio, il cementificio fermo d'inverno per dare
    personale all'ospedale). **Priorità alta**: riceve i lavoratori, e le consegne nel silo, prima delle altre della
    sua categoria.
  - Sulla mappa le costruzioni sospese hanno un distintivo grigio con la pausa, quelle con priorità alta uno verde con
    due frecce.

### Modifiche
- **La mappa del traffico è diventata una vista**: il tasto **G** e il pulsante nel pannello Trasporti accendono la
  vista Traffico, con i colori nuovi e la legenda.
- **Sconfitta per città abbandonata**: se la città resta sotto i 5 abitanti per 14 giorni di gioco di fila, la
  partita è persa. Prima una città svuotata poteva restare aperta fino alla fine dei due anni.
- **Il cementificio inquina**, in proporzione a quanto produce: a pieno ritmo quanto un quarto di una centrale a
  carbone; fermo, niente.
- La **crisi del gas** è più dura: il gas costa **2,7 volte** tanto invece di 2,5.
- Ordine di partenza dei lavoratori: i desalinizzatori stanno con ospedali e centrali termiche, i centri di raccolta
  con le industrie.
- L'equilibrio del gioco è stato rivisto con acqua, rifiuti e cementificio: giocando bene si vince ancora in poco più
  di un anno di gioco.
- Il pannello dei grafici ha sette schede e la lista delle costruzioni sette categorie.

### Correzioni
- Nella legenda dei grafici, quando va a capo, ogni pallino resta accanto alla sua scritta (prima in inglese, a
  1920×1080, una scritta poteva finire sulla riga dopo e il suo pallino restare sopra).

### Da sapere
- I salvataggi della 0.13.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: il serbatoio del municipio parte pieno, le pompe «seguono il
  consumo», le strade sono pulite e i lavoratori seguono l'ordine di partenza. Le partite salvate prima dell'acqua
  ricevono **7 giorni di autobotti**, gratis, che portano tutta l'acqua che serve alle case: il tempo di posare i pozzi
  vicino ai quartieri. Un avviso lo dice all'inizio e il giorno prima della fine, e il pannello Acquedotto e rifiuti
  mostra quanti giorni restano.

## [0.12.0-alpha.1] - 2026-11-23

Calore e gas, una lista delle costruzioni più compatta e i salvataggi del browser recuperati. *Heat and gas, a more
compact building list and browser saves recovered.*

### Novità
- **Il calore delle case**: quando la temperatura scende sotto i 15 °C le case chiedono calore, tanto più quanto fa
  freddo e quanti più abitanti ci sono. La partita comincia in autunno: il calore serve già dalle prime notti.
  - Lo danno prima le **centrali termiche a legna**, poi le **caldaie a gas** dei quartieri, che non si costruiscono:
    ci sono già e comprano il gas da fuori.
  - Il calore che manca toglie **felicità**, fino a 20 punti (il fattore «Freddo nelle case» nel tooltip), e
    peggiora la **salute**. I quartieri al freddo mostrano un fiocco di neve, e l'avviso «Case al freddo» compare
    sopra la mappa e nel registro degli eventi.
  - Le famiglie pagano al comune la **bolletta del riscaldamento**, con la tariffa scelta nel pannello Famiglie.
  - Nel pannello **Famiglie** c'è l'interruttore **Riscaldamento a gas: sì/no**. Spento, si risparmia il gas, ma le
    case restano al freddo.
- **Centrale termica a legna** (scheda Città, da paese): scalda la città bruciando legname, prima del gas. A pieno dà
  15 unità di calore all'ora e brucia 3,75 di legname, che i camion portano nel suo silo; d'estate non brucia niente.
  Costa 800 e 20 di cemento, si costruisce in 20 ore, è sempre aperta e ha bisogno di personale. Senza legname si ferma.
- **Centrale a gas** (scheda Energia, da paese): 15 MW, costa 900 e 30 di cemento, si costruisce in 24 ore e ha 2 posti
  di lavoro. Si accende **solo quando manca energia**, dopo le batterie e prima di comprare corrente: copre i picchi
  della sera e le ore senza vento, e non produce per vendere. A pieno brucia 42 di gas all'ora e inquina meno del
  carbone.
- **Carbone lento**: una centrale a carbone cambia potenza al più di **un quarto della sua capacità all'ora**. Una
  centrale nuova, o rimasta senza carbone, ci mette 4 ore ad arrivare al massimo. Quando la rete non sa dove mettere
  l'energia (batterie piene, vendita al massimo) la centrale scende e brucia meno carbone, ma poi la sera non risale
  subito: servono batterie, gas o corrente comprata. La Casella dice se è «in salita» o «in discesa».
- **Gas e carburante dalla terraferma**: si comprano ora per ora, solo quanto serve, attraverso la **strada statale**,
  finché c'è denaro. Il gas costa 1,20 all'unità e il carburante 6; con un Mercato in città costano meno, senza
  sovrapprezzo. Il pannello **Mercato** mostra i prezzi di oggi nel riquadro «Combustibili importati», anche quando il
  Mercato non è ancora costruito. Gas e carburante non si tengono in magazzino e non si vendono.
- **I camion consumano carburante**: più strada fanno, più ne bruciano. Senza denaro o con la strada statale
  scollegata tutta la flotta si ferma: avviso «Camion fermi: niente carburante» e un'icona sugli autoparchi.
- **Crisi del gas**: una volta per inverno, fra metà novembre e fine gennaio e mai nei primi due mesi di partita, per
  due o tre settimane il gas costa **2,5 volte** tanto e il carburante 1,5 volte.
  - Tre giorni prima arriva l'avviso «Tensioni sul gas»; inizio e fine compaiono sopra la mappa e nel registro degli
    eventi, e finché dura la crisi è fra i problemi in corso, con il giorno in cui finisce.
  - Metà del rincaro del riscaldamento lo pagano le famiglie, nella bolletta, e metà il comune.
  - In crisi spesso conviene comprare la corrente invece di accendere la centrale a gas, posare una centrale termica a
    legna o spegnere il riscaldamento a gas per qualche giorno.
- **Calore e gas da tenere d'occhio**:
  - grafici: «dal gas» nella scheda Energia, «gas comprato» nella scheda Denaro, «calore richiesto» e «calore fornito»
    nella scheda Città;
  - icone sulla mappa: **senza gas** (fiamma barrata) sulle centrali a gas, **al freddo** (fiocco di neve) sui
    quartieri, **senza carburante** (tanica barrata) sugli autoparchi;
  - Casella: produzione, gas e costo al MWh della centrale a gas; potenza attuale e rampa del carbone; calore e legname
    della centrale termica; calore e fonte di ogni quartiere, oppure quanto calore manca;
  - il tooltip della lista dice quanto consuma a pieno regime una centrale a gas o a legna;
  - nelle **Scorte** il legname bruciato dalle centrali termiche entra fra le uscite.

### Modifiche
- **Scheda compatta delle costruzioni**: nella lista a sinistra ogni costruzione occupa due righe (tre quando costo e
  ore non stanno accanto), con l'icona in una cornice e il lucchetto nell'angolo, il costo, le ore di cantiere e i
  materiali. Nella lista entrano circa il doppio delle costruzioni senza scorrere.
- **Colonna destra più ordinata**: le righe della previsione sotto ogni obiettivo stanno su una riga sola, con «→»;
  l'andamento (in linea, a rischio, fuori strada) sta accanto alle schede del pannello Obiettivi, o diventa un pallino
  colorato quando la parola non ci sta; mentre la previsione si ricalcola si attenua invece di scrivere «aggiorno…».
  Quando manca spazio scorre la Casella, e Meteo e Obiettivi restano interi.
- L'equilibrio del gioco è stato rivisto con il calore e i combustibili: giocando bene si vince ancora in poco più di
  un anno di gioco. Il cemento comprato da fuori costa 22 invece di 20.

### Correzioni
- Nelle finestre alte 800 punti, come 1280×800, quando la previsione degli obiettivi era pronta la colonna destra non
  ci stava più: il Meteo veniva schiacciato e l'andamento usciva dal titolo del pannello Obiettivi.
- **Versione web**: le partite salvate nel browser al vecchio indirizzo del gioco, prima che il repository cambiasse
  nome, ora si **recuperano da sole** la prima volta che apri il nuovo indirizzo con lo stesso browser, e si trovano in
  **Carica partita** e con **Continua**.

### Da sapere
- I salvataggi della 0.12.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: il riscaldamento a gas parte acceso e le centrali a carbone
  ripartono dalla potenza che avevano. Calore e combustibili valgono subito: se riprendi una partita d'inverno, le case
  chiedono calore dalla prima ora.

## [0.11.0-alpha.1] - 2026-11-22

Obiettivi e sblocchi, cantieri e squadre, collegamenti con la terraferma. *Goals and unlocks, construction sites and
crews, links to the mainland.*

### Novità
- **Livelli del municipio**: la città parte come **villaggio** e può diventare **paese**, **cittadina** e **città**.
  - Ogni livello ha **4 obiettivi**, per esempio «100 abitanti», «5 quartieri collegati», «nessun blackout per 3
    giorni» o «un deposito»; ognuno, quando lo compi, dà un **premio in denaro**, con un avviso e un suono.
  - Quando gli obiettivi del livello sono tutti compiuti, nella Casella del municipio si accende **Potenzia**
    (l'icona con la freccia): costa denaro e materiali, e dopo da uno a tre giorni di lavori il municipio sale di
    livello. Non succede mai da solo.
  - Le costruzioni si **sbloccano per livello**. Da villaggio: linee, sterrate, quartieri, solare, eolico, centrali e
    miniere di carbone, batterie, fattorie e parchi. Da paese: strade asfaltate, depositi, autoparchi, segherie,
    cave, serre, frigoriferi, pescherecci, Mercato e Officina. Da cittadina: viali, cementifici, trasformatori,
    ospedali e pompaggio. Nella lista le costruzioni ancora bloccate sono spente, con il lucchetto e il livello che
    serve.
  - Il pannello **Obiettivi** ha due schede: **Partita** (l'obiettivo finale e la previsione) e **Livello** (gli
    obiettivi del livello, con l'avanzamento). Alcuni obiettivi si controllano a mezzanotte, e il pannello lo dice.
  - Il **Mercato** si costruisce una volta sola per città: dopo il primo, nella lista diventa grigio.
- **Schermata «Nuova partita»**: scegli il **nome della città** (il gioco ne propone uno, il dado ne propone un
  altro) e la **difficoltà**: facile (più denaro all'inizio, manutenzione più bassa), normale o difficile. Il
  municipio porta il nome della città.
- **Dopo la vittoria si continua**: la schermata della vittoria ha il pulsante **Continua a giocare**. La vittoria
  resta nel registro e da lì in poi non c'è più limite di tempo, così si può arrivare all'ultimo livello del
  municipio.
- **Cantieri e squadre**: le costruzioni non compaiono più all'istante.
  - Quando posi un edificio paghi subito e si apre un **cantiere**: una **squadra** parte dal municipio, arriva e
    lavora per le ore del cantiere, dalle 8 alle 17. L'edificio funziona quando la squadra ha finito.
  - Ogni costruzione ha il suo **tempo di costruzione**, scritto nella lista e nel riquadro accanto al costo: da 8 ore
    per un parco a 48 per una centrale a carbone o un ospedale. Linee e strade restano immediate.
  - Il municipio ha **2 squadre**; se ci sono più cantieri, si mettono **in fila**. L'**Officina** (scheda Città, da
    paese) aggiunge 2 squadre che partono da lì.
  - Le squadre fanno **esperienza**: più lavorano, più sono veloci, fino al 50 % in più.
  - Un clic su un cantiere mostra nella Casella se è in coda, se la squadra è in arrivo o al lavoro e quante ore
    mancano; nel municipio e nell'Officina si vedono le squadre. Un cantiere si può demolire come una costruzione,
    con il rimborso di metà della spesa.
- **Collegamenti con la terraferma**: la mappa è un'isola, unita alla terraferma da un **ponte a ovest**.
  - Accanto al ponte ci sono la **linea di confine** e la **strada statale**, già collegate al municipio da una fila di
    linee e da una sterrata.
  - La corrente in più si **vende** dalla linea di confine; quella che manca si **compra**, al doppio del prezzo,
    finché ci sono soldi. Così la partita **non comincia più al buio** mentre si aspettano i primi cantieri.
  - Si scambia solo fino alla **portata** della linea, che cresce con il livello del municipio: si vende fino a 40 MW
    e si compra fino a 20 MW da villaggio, fino a 120 e 60 MW da città. Se non basta, c'è il blackout.
  - Nella Casella della linea di confine ci sono i due interruttori **Vendi** e **Compra**, le portate, il prezzo e
    quanto si è scambiato nell'ultima ora. Con «Compra: no» la città va in blackout quando la produzione non basta,
    come prima.
  - Le **merci da fuori** (cibo importato, rame, scambi del Mercato) arrivano solo se la strada statale è collegata
    alle strade della città.
  - Sulla mappa un'icona sopra la linea di confine dice quando si compra o si vende; il grafico **Energia** ha la
    serie «comprata».

### Modifiche
- Per il traffico il municipio conta come una strada asfaltata, e come un viale da cittadina.
- L'equilibrio del gioco è stato rivisto per i livelli, i cantieri e la corrente comprata: si vince ancora in poco più
  di un anno di gioco, giocando bene. Se non costruisci niente, comprare tutta la corrente porta presto in debito.

### Correzioni
- Un clic molto rapido, con pressione e rilascio quasi insieme, a volte andava perso e il clic successivo spostava la
  mappa.
- Mentre la previsione si ricalcolava, la scritta copriva in parte il titolo del pannello Obiettivi.
- Il titolo della Casella si tagliava dopo poche lettere.
- Nel pannello Mercato, il messaggio che compare quando il Mercato non è ancora costruito non andava a capo.
- Sul telefono il foglio delle famiglie aveva un nome diverso dal pannello in inglese, tedesco e francese.
- Il pulsante Demolisci compariva nella Casella anche senza nessuna casella scelta.

### Da sapere
- I salvataggi della 0.11.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: il municipio parte dal livello che contiene già tutto quello che
  hai costruito, e la mappa riceve ponte, strada statale e linea di confine, collegati alla città.

## [0.10.0-alpha.1] - 2026-11-21

Musica e suoni, Mercato, stipendi e famiglie, registro degli eventi, interfaccia per telefono, previsione degli
obiettivi e una mappa più viva. *Music and sound, the Market, wages and households, an event log, a phone layout, a
goal forecast and a livelier map.*

### Novità
- **Musica ed effetti sonori**: un brano per il giorno, uno per la notte e un tema con i cori per il menu iniziale.
  Fra giorno e notte la musica cambia alla fine del brano, senza stacchi. Effetti per le pose, le strade, le
  demolizioni, i blackout, i clic, i pannelli, la vittoria e la sconfitta. Musica ed effetti sono composti nota per
  nota da un programma scritto apposta, **senza intelligenza artificiale**.
- **Barra in alto più semplice**: il pulsante **⚙** apre il menu (salvataggi, impostazioni, uscita) al posto di
  Salva e Carica; accanto a ▶/❚❚ c'è **un solo pulsante di velocità**, che passa da 1× a 2× a 4× come il tasto **F**.
- **Impostazioni**, dal menu iniziale e dal menu di pausa: schermo intero, lingua, **salvataggio automatico** ogni 1,
  3 o 7 giorni o spento, **dimensione dell'interfaccia** 90, 100 o 110 %, **disposizione** (automatica, computer o
  telefono), **animazioni** sì o no, volume della **musica** e degli **effetti sonori**. Le scelte restano salvate.
- **Lista delle costruzioni a schede**: sei categorie, **Energia, Rete, Trasporti, Città, Cibo e Industria**. Il
  gioco ricorda l'ultima scheda aperta, e i tasti delle costruzioni aprono la scheda giusta.
- **Registro degli eventi** (tasto **E** o la campanella in alto):
  - in cima i **problemi in corso**: debito, costruzioni scollegate, senza personale o senza strada, piazzali pieni,
    miniere quasi esaurite, cibo importato;
  - sotto, lo **storico** di quello che è successo, con i filtri per tipo;
  - un clic su una riga mostra il posto sulla mappa e apre la Casella;
  - la campanella conta gli eventi nuovi, in rosso se uno è grave.
- **Stipendi e famiglie**:
  - il comune paga uno **stipendio** per ogni posto coperto, un po' di più di notte;
  - il personale fa **esperienza**: chi resta nello stesso lavoro rende fino al 15 % in più e guadagna di più; quando
    il personale cambia, l'esperienza cala. La Casella mostra esperienza e stipendi di ogni costruzione;
  - le famiglie pagano al comune l'**imposta sul reddito**, la **bolletta della luce** dei quartieri, il **cibo** e
    l'**affitto**; chi non ha lavoro riceve un **sussidio**;
  - pannello **Famiglie** (tasto **H**): entrate e spese delle famiglie nelle ultime 24 ore, quanto resta a ogni
    abitante, stipendio medio e **tariffa dell'energia** (bassa, normale, alta);
  - quanto resta alle famiglie pesa sulla felicità, con il fattore «Conti di casa».
- **Mercato** (scheda Trasporti, uno per città):
  - compra legname, cemento, rame e cibo **senza il sovrapprezzo** dell'importazione, e compra anche **carbone e
    pietra**;
  - **vende** quello che avanza al 70 % del prezzo d'acquisto;
  - pannello **Mercato** (tasto **K**): per ogni materiale scorta e prezzi, soglie «vendi sopra» e «compra sotto» per
    gli scambi automatici, e i pulsanti «Compra 10» e «Vendi 10», che valgono subito, anche fuori orario;
  - è aperto dalle 8 alle 17 nei giorni feriali e ha bisogno di personale e di una strada; vendite e acquisti
    compaiono nel registro e nel grafico Denaro.
- **Previsione degli obiettivi**: il pannello Obiettivi dice come andrà la partita «alle condizioni attuali, senza
  nuove costruzioni»: verso quale giorno arriverai a 400 abitanti, se l'inquinamento resterà sotto la soglia, oppure
  se finirai in debito. L'andamento è **in linea**, **a rischio** o **fuori strada**. La previsione si aggiorna ogni
  giorno e dopo ogni costruzione. Il grafico in basso ha una sesta scheda, **Obiettivi**, con abitanti e
  inquinamento dall'inizio della partita e la previsione tratteggiata.
- **Interfaccia per telefono**, in orizzontale: mappa a tutto schermo, barra in alto corta, categorie in basso con la
  griglia delle costruzioni e una scheda con la descrizione, pannelli che salgono dal basso, foglio «Città» con
  felicità, salute e tasse, valori del grafico al tocco. Sul telefono si sceglie da sola; nelle Impostazioni si può
  cambiare.
- **Una mappa più viva**:
  - puntini del traffico sulle strade, più fitti dove passano più auto e camion, con i fari di sera;
  - ombre delle nuvole che corrono col vento;
  - valori della barra in alto che si colorano, con una freccia, quando salgono o scendono;
  - riva lungo la costa e bordi morbidi fra bosco, collina e pianura;
  - ombre delle costruzioni che seguono il sole e spariscono di notte;
  - quartieri e fattorie in più varianti;
  - acqua che luccica di giorno e onde che seguono il vento; pale eoliche che girano più forte col vento forte;
  - fumo a sbuffi, portato dal vento, dalle centrali a carbone, dai cementifici e dalle segherie, solo quando
    lavorano;
  - foschia vicino alle costruzioni che inquinano, riflessi sugli impianti solari a mezzogiorno, neve quando fa
    freddo.

  Su un computer lento si spegne tutto con «Animazioni: no».
- **Direzione del vento**: il pannello Meteo dice da dove soffia, per esempio «9,3 m/s da NO».
- **Scia delle pale**: un parco eolico sottovento a un altro, a poche caselle, rende meno, fino al 40 % in meno. La
  Casella mostra quanto perde: conviene distanziare le pale lungo la direzione del vento.
- **Sposta la mappa trascinando**: clic e trascina con il tasto sinistro.
- Il pulsante **Demolisci** è un'icona nella Casella, accanto a Rinomina.

### Modifiche
- Le **tasse** non sono più una quota fissa per abitante: sono l'imposta sul reddito di chi lavora, sempre su tre
  livelli (tasto **T**).
- La **lingua** si sceglie nelle Impostazioni.
- Nel menu iniziale le voci non ancora pronte sono in grigio, senza la scritta «in arrivo».
- L'equilibrio del gioco è stato rivisto per stipendi, bollette e scia delle pale: si vince ancora in poco più di un
  anno di gioco, giocando bene.

### Correzioni
- Molte costruzioni della lista, fra cui deposito, autoparco e trasformatore, non mostravano la descrizione al
  passaggio del mouse: ora ce l'hanno tutte.
- Un clic su una riga del pannello Trasporti arrivava anche alla mappa sotto il pannello.
- Nel pannello Trasporti la stessa strada poteva comparire più volte: ora c'è una riga per strada, con il suo nome.

### Da sapere
- I salvataggi della 0.10.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: il registro degli eventi parte vuoto, la tariffa è normale,
  il personale riparte senza esperienza e il grafico Obiettivi comincia dal giorno in cui riprendi la partita.

## [0.9.0-alpha.1] - 2026-11-19

Grafici a schede, orari e turni. *Chart tabs, working hours and shifts.*

### Novità
- **Grafici a schede**: il pannello in basso ha cinque schede, sempre con le ultime 24 ore e una colonna per ora.
  Passando il mouse su una colonna si leggono i valori esatti di quell'ora; il gioco ricorda la scheda scelta.
  - **Energia**: produzione, domanda, batterie e perdite di linea (il grafico di prima).
  - **Denaro**: entrate sopra lo zero, uscite sotto, e il saldo.
  - **Materiali**: quanto si produce e si consuma di carbone, legname, pietra, cemento e rame, e la scorta; il
    materiale si sceglie con i pulsanti accanto al grafico.
  - **Città**: cibo prodotto e mangiato, scorta di cibo, felicità e salute.
  - **Trasporti**: persone che vanno al lavoro e che tornano a casa, camion in viaggio e carico delle strade.
- **Orari e turni**: ogni costruzione con personale ha il suo orario.
  - **Sempre aperta, su 3 turni** (alle 6, alle 14 e alle 22): centrali a carbone, miniere, ospedali, magazzini
    frigoriferi, autoparchi e pompaggio.
  - **Aperta 8–17, dal lunedì al venerdì**: segherie, cave, cementifici e depositi.
  - **Aperta 8–17, tutti i giorni**: fattorie, pescherecci, serre, parchi e i servizi dei quartieri.
  - Fuori orario la costruzione è **chiusa**: non produce e non consuma energia né materiali. Il fine settimana le
    industrie riposano.
- **Il lavoro si conta in persone**: un posto sempre aperto vuole circa 4 persone a rotazione, uno di tutti i
  giorni circa 1,4. Una centrale a carbone con tutti i posti coperti impiega circa 17 persone.
- **Pendolari dagli orari**: il traffico si muove ai cambi turno e all'apertura e alla chiusura delle costruzioni;
  la domenica nessuno va in fabbrica.
- La **Casella** mostra l'orario della costruzione, le persone impiegate (turni compresi) e, quando è chiusa,
  quando riapre, per esempio «Chiusa: riapre lunedì alle 08:00».
- La **barra in alto** mostra il giorno della settimana: «Giorno 1 · dom 18/10/2020 · 08:00».
- **Trailer e pagina del gioco in cinque lingue**: italiano, inglese, tedesco, francese e spagnolo.

### Modifiche
- **Impianti solari e parchi eolici** vanno da soli: non hanno più bisogno di personale.
- Industrie e costruzioni del cibo producono di più nelle loro ore di apertura, così la resa di una settimana resta
  simile a prima. Segheria, cava e cementificio fanno 7,5 all'ora, dalle 8 alle 17 nei giorni feriali.
- L'equilibrio del gioco è stato rivisto per gli orari: si vince ancora in poco più di un anno di gioco, giocando
  bene.

### Da sapere
- I salvataggi della 0.9.0 hanno **lo stesso formato** della 0.8.0: le partite della 0.8.0 si caricano e continuano
  con i nuovi orari. I grafici partono vuoti e si riempiono ora dopo ora.
- Con i nuovi orari un'industria produce molto in poche ore: se i camion non bastano, il suo piazzale può
  riempirsi prima di sera. Un autoparco presto aiuta.

## [0.8.0-alpha.1] - 2026-11-18

Strade, merci, traffico, perdite di linea, miniere che si esauriscono e nomi. *Roads, freight, traffic, line
losses, mines that run out and names.*

### Novità
- **Strade**: ogni costruzione deve toccare con un lato una **strada collegata al municipio**; senza strada è ferma
  e mostra il segnale «senza strada». All'inizio ci sono già quattro sterrate attorno al municipio.
  - Strumento **Strada** (tasto **R**): clic o trascina per posare le sterrate. Una strada può passare sotto una
    linea elettrica.
  - Strumento **Migliora strada** (tasto **M**): sterrata → strada asfaltata → viale. Ogni livello porta più
    traffico ed è più veloce, ma costa cemento; dopo il miglioramento la casella resta in **cantiere** per qualche
    ora, con meno spazio per il traffico.
  - Demolire una strada rimborsa metà della spesa.
- **Merci sui camion**: carbone, legname, pietra, cemento e cibo non arrivano più da soli in città.
  - Chi produce mette la merce nel suo **piazzale**; i camion la portano al municipio o al **deposito** più vicino,
    e da lì ai **silo** di chi la consuma (le centrali a carbone, il cementificio). Il magazzino frigorifero fa da
    deposito per il cibo.
  - Il municipio ha due camion; ogni **autoparco** ne aggiunge tre. Se i camion non bastano arriva l'avviso
    «Camion insufficienti», i piazzali si riempiono e le costruzioni si fermano («fermo: piazzale pieno»).
  - Il **cibo si rovina** un po' a ogni viaggio: più è lontano, più se ne perde.
- **Traffico**: la mattina i lavoratori vanno al lavoro e il pomeriggio tornano a casa, insieme ai camion.
  - Le strade piene rallentano tutti. I lavoratori in ritardo rendono meno, e il ritardo del giorno prima toglie
    **felicità** (fattore «Traffico dei pendolari»).
  - I **viali** portano molto traffico ma sono rumorosi: tolgono un po' di felicità ai quartieri accanto.
  - **Mappa del traffico** (tasto **G**): colora le strade secondo il carico.
  - Pannello **Trasporti** (tasto **J** o il pulsante in alto): persone e merci in viaggio, tempo medio, camion
    usati, le strade più cariche (un clic le mostra nella Casella) e l'andamento delle ultime 24 ore.
  - La Casella di una strada dice livello, traffico e persone e merci per senso di marcia.
- **Perdite di linea**: l'energia delle centrali si perde lungo le linee fino al **nodo** più vicino, che è il
  municipio o un **trasformatore** (costruzione nuova). Più la centrale è lontana, più perde.
  - Strumento **Migliora linea** (tasto **L**): le linee passano dal livello I al II e al III e perdono meno, ma
    costano **rame**, un materiale nuovo che si compra da fuori.
  - La Casella mostra la perdita di ogni centrale, e il grafico in basso ha una riga per le perdite.
- **Miniere che si esauriscono**: ogni giacimento ha la sua riserva di carbone. Quando sta per finire la miniera
  rende meno, e arrivano gli avvisi «miniera quasi esaurita» e «miniera esaurita». La Casella mostra la riserva e i
  giorni che restano.
- **Laghi**: tre giorni dopo l'esaurimento la miniera sparisce e al suo posto nasce un **lago**. Il lago rinfresca le
  centrali a carbone vicine, che producono un po' di più; fa piacere ai quartieri accanto, come un parco; e ci si
  può pescare.
- **Pompaggio**: una batteria grande, da costruire accanto a un lago.
- **Nomi**: vie, quartieri, ospedali e parchi hanno un nome, e la Casella lo mostra in cima. Col pulsante
  **Rinomina** si cambia; lasciandolo vuoto torna quello automatico. Le strade più cariche nel pannello Trasporti
  hanno il loro nome.
- **Aspetto nuovo**: cornice a cruscotto, pulsanti in rilievo, barra in alto divisa in gruppi, schede della lista
  con il costo in evidenza e il carattere **Barlow Semi Condensed** per titoli e numeri.
- **Trailer nuovo**, con strade e traffico.

### Modifiche
- Si parte con **16 000** di denaro, per pagare le prime strade.
- L'equilibrio del gioco è stato rivisto per le strade, i camion e le perdite di linea: si vince ancora in poco più
  di un anno di gioco, giocando bene.

### Da sapere
- I salvataggi della 0.8.0 hanno un formato nuovo e **non si aprono nelle versioni precedenti**.
- I salvataggi delle versioni precedenti si caricano: il gioco traccia da solo le sterrate attorno al municipio e
  una sterrata verso ogni costruzione; le centrali a carbone ripartono col silo pieno, le miniere con la riserva
  piena, e strade, quartieri, ospedali e parchi ricevono un nome.

## [0.7.0-alpha.1] - 2026-11-16

Salvataggi multipli. *Multiple saves.*

### Novità
- **Salva come…** nel menu di pausa: scegli il nome del salvataggio, oppure sovrascrivi uno di quelli che hai già
  fatto (con una conferma). Fino a 50 salvataggi con nome per partita.
- **Salvataggio rapido**: **F5** salva, **F9** riprende da lì; sul tablet è nel menu di pausa.
- **Salvataggi automatici a rotazione**: uno all'inizio di ogni giorno di gioco, restano gli ultimi tre.
- **Carica partita**, nel menu iniziale e in quello di pausa: i salvataggi raggruppati per partita, con giorno,
  denaro, abitanti e data; si possono caricare, rinominare ed eliminare.
- Nei README: le sezioni **«Prossimamente»** e **«Problemi noti»**.

### Modifiche
- Il pulsante **Salva** in alto crea ogni volta un salvataggio nuovo, col nome «Giorno N»; **Carica** e
  **Continua** riprendono il salvataggio più recente, di qualunque tipo.

### Da sapere
- I salvataggi ora stanno in una cartella per partita. Al primo avvio il gioco trasforma i salvataggi della versione
  precedente in una partita; i file originali restano nella sottocartella `vecchi`. Le versioni precedenti non
  vedono i salvataggi della 0.7.0.

## [0.6.0-alpha.1] - 2026-11-16

Materiali, versione per Android e trailer. *Materials, an Android version and a trailer.*

### Novità
- **Materiali da costruzione**: legname e cemento. Quasi tutte le costruzioni costano, oltre ai soldi, un po' di
  materiali; il costo è scritto sotto il prezzo nella lista e per esteso nel suggerimento.
- **Tre industrie nuove**:
  - **segheria**, solo nel **bosco**: 2 legname all'ora;
  - **cava**, sulle colline: 2 pietra all'ora;
  - **cementificio**, in pianura: trasforma 2 pietra in 2 cemento all'ora.
  Hanno bisogno di personale e di corrente; il cementificio senza pietra si ferma e non consuma energia.
- **Bosco**: un terreno nuovo sulla mappa. Ci si possono posare solo segherie e linee elettriche.
- **Se i materiali mancano** si comprano da fuori al momento della posa (legname 10, cemento 20 l'unità): si può
  giocare anche senza industrie, ma costa di più.
- **Pannello «Scorte»**: il pulsante accanto al carbone, in alto, mostra carbone, legname, pietra, cemento e cibo,
  con quanto entra ed esce all'ora. Si chiude con un clic fuori o con Esc.
- Nel pannello **Casella**: quanto produce e consuma un'industria, e «fermo: manca pietra» quando serve.
- **Versione per Android** (tablet e telefoni con schermo grande, Android 8 o più recente): un file `.apk` da
  installare a mano, fuori dal Play Store. Tocco = clic, tocco lungo = clic destro, due dita per spostare e
  ingrandire la mappa.
- **Trailer** di un minuto, in italiano e in inglese.

### Modifiche
- Si parte con **15 000** crediti invece di 10 000, più 200 di legname e 200 di cemento.

### Da sapere
- **Salvataggi in formato nuovo.** Quelli delle versioni precedenti si caricano con le scorte iniziali di
  materiali; la mappa si ridisegna con i boschi, e le costruzioni finite su un bosco restano al loro posto. I
  salvataggi della 0.6.0 non si aprono con le versioni precedenti.

### In English
- **Building materials**: timber and cement. Most buildings now cost some materials as well as money; the list
  shows them under the price, the tooltip spells them out.
- **Three new industries**: **sawmill** (woods only, 2 timber/h), **quarry** (hills, 2 stone/h) and **cement
  works** (plains, turns 2 stone into 2 cement per hour). They need staff and power; the cement works stops and
  uses no power when it runs out of stone.
- **Woods**: a new terrain; only sawmills and power lines can go there.
- **Missing materials** are bought from outside when you build (timber 10, cement 20 each).
- **Stocks panel**: the button next to coal shows coal, timber, stone, cement and food, with hourly in and out.
- The **Tile** panel shows what an industry produces and uses, and «stopped: no stone».
- **Android version** (tablets and large phones, Android 8 or later): an `.apk` to install by hand, outside the
  Play Store. Tap = click, long press = right-click, two fingers to pan and zoom.
- A one-minute **trailer**, in Italian and English.
- You start with **15,000** credits instead of 10,000, plus 200 timber and 200 cement.
- **New save format**: older saves load with the starting materials and the map gains its woods; buildings that
  end up in the woods stay where they are. 0.6.0 saves don't open in older versions.

## [0.5.0-alpha.1] - 2026-11-15

Felicità, salute e tasse. *Happiness, health and taxes.*

### Novità
- **Felicità leggibile**: va piano verso la somma di alcuni fattori, cioè blackout delle ultime 24 ore, cibo,
  fame, disoccupazione, inquinamento, salute, parchi e tasse. Passando il mouse sul numero si vede quanto pesa
  ognuno. Sotto 35 la gente comincia ad andarsene.
- **Salute**: cala con l'inquinamento e la fame. I malati restano a casa e mancano al lavoro.
- **Ospedale**: cura fino a 250 abitanti; ha bisogno di personale e di corrente.
- **Parco**: alza la felicità, soprattutto in una città piccola.
- **Tasse a tre livelli** (basse, normali, alte): pulsante con la moneta nella barra in alto o tasto **T**.
- Nel pannello **Casella**: la copertura dell'ospedale e la felicità di un parco.
- Luci di notte anche sull'ospedale.

### Modifiche
- I lavoratori vanno all'energia, al cibo, **agli ospedali**, alle miniere e infine ai servizi.
- La città cresce un po' più in fretta, per compensare una felicità che ora sta di solito fra 70 e 85.
- **Barre di scorrimento** della lista delle costruzioni e delle informazioni della Casella: scure e sottili, nello
  stile del gioco.
- Barra in alto più compatta: la data non viene più tagliata nelle lingue con parole lunghe.

### Correzioni
- Il riquadro «Apri il sito dell'autore» non resta più sulla mappa dopo aver lasciato il menu.

### Da sapere
- **Salvataggi in formato nuovo.** Quelli delle versioni precedenti si caricano con tasse normali e salute
  iniziale. I salvataggi della 0.5.0 non si aprono con le versioni precedenti.

### In English
- **Readable happiness**: it moves slowly towards the sum of a few factors (blackouts in the last 24 hours, food,
  hunger, unemployment, pollution, health, parks, taxes); hover over it to see each one. Below 35 people leave.
- **Health**: drops with pollution and hunger; sick people stay home from work.
- **Hospital** (treats up to 250 residents, needs staff and power) and **park** (more happiness, especially in a
  small town).
- **Three tax levels** with the coin button or the **T** key.
- Jobs go to energy, food, **hospitals**, mines, then services. The town grows a little faster.
- Dark, slim **scroll bars**; a more compact top bar, so the date is no longer cut off.
- Fixed: the «Open the author's website» tooltip no longer stays on the map.
- **New save format**: older saves load with normal taxes and starting health; 0.5.0 saves don't open in older
  versions.

## [0.4.0-alpha.2] - 2026-11-15

Correzioni alla 0.4.0-alpha.1. *Fixes for 0.4.0-alpha.1.*

### Correzioni
- Fattoria, peschereccio, serra e magazzino frigorifero **si vedono di nuovo**, sulla mappa e nella lista: nella
  0.4.0-alpha.1 mancava il loro disegno.
- Nella lista delle costruzioni i nomi **non si spezzano più a metà parola**: nome e costo stanno uno sotto
  l'altro, e la barra di scorrimento è più sottile.

### Da sapere
- I salvataggi della 0.4.0-alpha.1 funzionano senza cambiamenti.

### In English
- Farm, fishing boat, greenhouse and cold store **are visible again**, on the map and in the list: their artwork
  was missing in 0.4.0-alpha.1.
- Building names in the list **no longer break mid-word**: name and cost are now stacked, with a thinner scroll bar.
- Saves from 0.4.0-alpha.1 work as they are.

## [0.4.0-alpha.1] - 2026-11-15

La città ha fame: arriva il cibo. *The town gets hungry: food arrives.*

### Novità
- **Il cibo**: gli abitanti mangiano ogni ora. La scorta è nella barra in alto e diventa rossa quando sta per finire.
- **Quattro costruzioni nuove**:
  - **fattoria** (pianura): produce secondo la stagione, niente d'inverno;
  - **peschereccio** (costa): pesca tutto l'anno, ma si ferma col vento troppo forte;
  - **serra** (pianura o collina): produce tutto l'anno, ma consuma molta energia;
  - **magazzino frigorifero** (pianura): la città può tenere più cibo.
- **Il cibo passa dalla rete**: le costruzioni del cibo consumano energia. In un blackout non producono e i
  frigoriferi perdono una parte del cibo in più.
- **Importazione automatica**: se la scorta finisce il cibo arriva da fuori, a caro prezzo. Evita la fame ma non fa
  crescere la città, che per crescere ha bisogno di almeno un giorno di scorta propria. Senza soldi arriva la fame e
  gli abitanti se ne vanno.
- Nel pannello **Casella**: quanto cibo produce una costruzione, quanto spazio aggiunge un frigorifero e quanta
  energia consuma.
- **Luci di notte** anche su serre e frigoriferi.

### Modifiche
- I lavoratori vanno prima all'energia, **poi al cibo**, poi alle miniere, poi ai servizi dei quartieri.
- La disoccupazione pesa un po' di più sulla soddisfazione.
- Tasti da **1 a 9 e 0** per scegliere le costruzioni; il magazzino frigorifero si sceglie dalla lista.
- Lo stato del salvataggio è ora sopra il grafico dell'energia.

### Correzioni
- Con molte costruzioni nella lista la barra in alto e il grafico non vengono più schiacciati.

### Da sapere
- **Salvataggi in formato nuovo.** Quelli delle versioni precedenti si caricano: la città riparte con la scorta di
  cibo iniziale. I salvataggi della 0.4.0 non si aprono con le versioni precedenti.

### In English
- **Food**: residents eat every hour; the stock is in the top bar and turns red when it's low.
- **Four new buildings**: farm (nothing in winter), fishing boat (stops in strong wind), greenhouse (all year, uses
  a lot of power) and cold store (more storage).
- **Food runs on the grid**: food buildings use power, stop in a blackout, and cold stores lose some extra food.
- **Automatic imports** when the stock runs out: expensive, they prevent famine but the town only grows with at
  least a day of its own stock. With no money, famine hits and residents leave.
- Jobs now go to energy, then food, then mines, then services. Unemployment weighs a little more on happiness.
- Keys **1–9 and 0** pick buildings; the cold store is in the list.
- **New save format**: older saves still load with the starting food stock; 0.4.0 saves don't open in older
  versions.

## [0.3.0-alpha.1] - 2026-11-14

**Il gioco ha un nome nuovo: «Voltvale: Energy Grid Tycoon».** *The game has a new name: «Voltvale: Energy Grid Tycoon».*

### Novità
- **Nome e logo nuovi**: Voltvale. «Energy Grid Tycoon» resta come sottotitolo.
- **Tre lingue in più**: tedesco, francese e spagnolo, oltre a italiano e inglese. Al primo avvio il gioco usa la
  lingua del sistema, se è una delle cinque.
- **Il lavoro**: circa il 56 % degli abitanti lavora. Centrali, impianti solari ed eolici e miniere hanno bisogno di
  personale: con poco personale producono meno, senza si fermano (segnale del casco barrato). I lavoratori vanno
  prima all'energia, poi alle miniere, poi ai servizi dei quartieri. La disoccupazione abbassa le tasse e un po' la
  soddisfazione. Nella barra in alto: occupati / forza lavoro; nella casella di ogni edificio: «Personale».
- **Luci di notte**: le finestre di quartieri e municipio si accendono al tramonto e si spengono se manca corrente.

### Modifiche
- La scritta «(in pausa)» compare solo quando il gioco è davvero in pausa.
- A partita iniziata l'avviso di pausa dice «per riprendere».
- Nelle lingue con parole lunghe la barra in alto e il pulsante «Demolisci» non escono più dallo spazio.
- File da scaricare e programmi si chiamano ora `Voltvale` (`Voltvale.exe`, `Voltvale.app`).

### Da sapere
- **Salvataggi**: la cartella ora si chiama «Voltvale». Al primo avvio i salvataggi delle versioni precedenti
  vengono **copiati** dalla cartella «Energy Grid Tycoon», che resta com'era.
- **Lingua**: la scelta fatta nel menu non passa alla versione nuova; al primo avvio vale di nuovo la lingua del
  sistema.
- L'indirizzo della versione web non cambia.
- Le traduzioni tedesca, francese e spagnola sono nuove: segnala pure le frasi strane.

### In English
- **New name and logo**: Voltvale, with «Energy Grid Tycoon» as the subtitle.
- **Three more languages**: German, French and Spanish, alongside Italian and English. On first launch the game
  uses your system language if it's one of the five.
- **Work**: about 56% of residents work. Power plants, solar and wind farms and mines need staff: with too few they
  produce less, with none they stop. Jobs go to energy first, then mines, then district services. Unemployment
  lowers taxes and a little happiness.
- **Night lights** on districts and the town hall, off when there's no power.
- Saves are **copied** from the old «Energy Grid Tycoon» folder on first launch; please pick your language again.

## [0.2.0-alpha.1] - 2026-11-14

Il gioco parla anche inglese. *The game now speaks English too.*

### Novità
- **Inglese**, oltre all'italiano. Nel menu iniziale e in quello di pausa la voce **«Lingua»** cambia lingua al
  volo, senza riavviare la partita.
- Al primo avvio il gioco usa la **lingua del sistema** (italiano su un computer in italiano, inglese altrimenti).
  La scelta fatta nel menu resta salvata.
- Nella versione web si può aprire direttamente una lingua aggiungendo `?lingua=en` o `?lingua=it` all'indirizzo.
- **Date e numeri** seguono la lingua: in inglese «18 Oct 2020», «1,500», «8.0 m/s».

### Modifiche
- Il pannello **«Casella»** è più alto: mostra fino a cinque righe di dettagli senza tagliarle.
- Nel menu iniziale la voce «Esci» è sempre l'ultima.
- Il suggerimento del pulsante ▶/❚❚ ora dice solo «tasto Spazio» (F cambia la velocità).

### Da sapere
- I salvataggi delle versioni precedenti si caricano.
- La traduzione inglese è nuova: se trovi una frase strana o sbagliata, segnalala.

### In English
- **English** is now available alongside Italian. Use **«Language»** in the start menu or the pause menu to switch
  at any time, without restarting.
- On first launch the game picks your **system language**; your choice in the menu is remembered.
- In the web version, add `?lingua=en` to the address to open it straight in English.
- Saves from earlier versions still load. The translation is new: please report anything that reads oddly.

## [0.1.0-alpha.2] - 2026-11-14

Menu, calendario e luce del giorno sulla mappa: il gioco ora ha un inizio, una pausa e un tempo che si legge.

### Novità
- **Menu iniziale** con il logo: Nuova partita, Continua (riprende l'ultimo salvataggio), Esci. Tutorial, livelli,
  sfide e mondo aperto sono segnati «in arrivo». In fondo la versione e il credito, con il link al sito
  dell'autore.
- **Menu di pausa** con **Esc**: Riprendi, Salva ed esci al menu, Nuova partita (con conferma). Il tempo si ferma
  finché il menu è aperto.
- **Calendario**: la partita comincia il **18 ottobre 2020**. In alto si leggono il giorno di gioco, la data e
  l'ora. Le stagioni seguono il calendario: si parte in autunno, l'inverno arriva il 21 dicembre.
- **Stagione nel pannello Meteo**, con la sua icona.
- **Giorno e notte sulla mappa**: la luce cambia con l'ora, e le nuvole scuriscono il cielo.
- **Schermo intero**: il gioco parte a schermo intero; **F11** passa alla finestra e viceversa.
- **Tablet e schermi touch** (versione web): un tocco è un clic, un **tocco lungo** è un clic destro.

### Modifiche
- Le linee elettriche fanno parte dei gruppi di costruzioni attaccate: un gruppo che tocca una linea collegata è
  collegato.
- Testi dell'interfaccia tutti in italiano (per esempio «Produzione dell'ultima ora»).
- L'equilibrio del gioco resta lo stesso: con le stagioni nuove una partita ben giocata si vince più o meno nello
  stesso tempo di prima.

### Da sapere
- I salvataggi della `0.1.0-alpha.1` si caricano: la data si ricava dalle ore già giocate.
- **Esc** annulla prima la costruzione scelta; se non c'è niente da annullare, apre il menu di pausa.
- Le versioni per Windows e macOS non sono ancora state provate su quei sistemi: se qualcosa non va, segnalalo.

## [0.1.0-alpha.1] - 2026-11-13

La prima versione da provare. Si gioca dall'inizio alla fine, ma è un'alpha: ogni segnalazione aiuta.

### Novità
- Mappa con colline, giacimenti di carbone e costa. Si costruiscono linee elettriche, miniere, centrali a carbone,
  pannelli solari, pale eoliche, batterie e quartieri.
- Giorno e notte, stagioni (giornate più corte e più nuvole d'inverno), meteo che cambia, con la previsione delle
  3 ore successive.
- Le costruzioni attaccate fra loro si collegano alla rete insieme: basta che una tocchi una linea o il municipio.
- Segnali sulle costruzioni: «non collegata» e «senza corrente».
- Riquadri informativi al passaggio del mouse su pulsanti, icone e costruzioni.
- Conferma prima di demolire, con lo stato della costruzione e il rimborso.
- Pulsanti per pausa e velocità (1×, 2×, 4×) con icone animate. Il grafico in basso mostra produzione, domanda ed
  energia nelle batterie.
- Obiettivi sempre visibili, schermata di vittoria o sconfitta, salvataggio manuale e automatico ogni giorno.
- Versioni per Windows, macOS e Linux, e una da giocare direttamente nel browser.

### Da sapere
- La partita parte in pausa: premi Spazio o ▶ per iniziare.
- Le versioni per Windows e macOS non sono ancora state provate su quei sistemi: se qualcosa non va, segnalalo.
- Il gioco non è firmato: al primo avvio Windows e macOS chiedono una conferma (vedi «Al primo avvio» nel README).
- In arrivo nelle prossime versioni: la luce del giorno e delle nuvole sulla mappa, lo schermo intero, il menu
  iniziale (arrivati nella `0.1.0-alpha.2`).
