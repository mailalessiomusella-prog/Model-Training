# Model Training

App per agenzie e booker per gestire le modelle: misure, generi fotografici consigliati, indicazioni alimentari, percorso moda, galleria scatti, composit e proposte ai clienti.

È una **Progressive Web App**: si pubblica gratis su GitHub Pages e si installa come app vera su **Android, iPad/tablet e macOS**. Funziona anche offline. I dati (schede e foto) restano salvati sul dispositivo.

## Identità visiva

Grafica ispirata al logo **SparkUp Management**: nero `#1e1e1e`, bianco e rosso `#d64238`, font geometrico Jost. Il logo SparkUp è in home page (`icons/sparkup-logo.png`). Nella cartella `brand/` trovi il logo Model Training in SVG (nero e bianco), in PNG ad alta risoluzione e l'icona.

## Funzioni

| Sezione | Cosa fa |
|---|---|
| **Modelle** | Elenco con filtri (percorso, corporatura, altezza, età, taglia, testo) e selezione "Proponi" |
| **Profilo e portfolio** | Caricamento diretto della foto profilo e delle foto del book (anche dal modulo della scheda), scelta dalla galleria, ordine con frecce, stampa/PDF del portfolio in A4. Il portfolio alimenta composit e proposte |
| **Scheda** | Seno, vita, fianchi, taglia pantalone, taglia seno, età, altezza, peso, corporatura (esile/normotipo/robusta), occhi, capelli, scarpe, contatti. Storico delle misure |
| **Foto consigliate** | Generi fotografici ordinati per compatibilità (editoriale, beauty, catalogo, lifestyle, glamour/curvy, beachwear, intimo, petite, street, fine art) con consigli di scatto e link di riferimento a Pinterest, Unsplash, Google Immagini e all'album Google Foto |
| **Alimentazione** | BMI, classe OMS, peso nella norma per l'altezza, indicazioni sulla scelta degli alimenti, accorgimenti pre-shooting e per il percorso. Avvisi per sottopeso e minorenni |
| **Percorso moda** | Punteggio per beauty, mannequin, indossatrice, passerella, showroom, sdifettamento, curvy, beachwear, intimo. Se nessuna categoria raggiunge la soglia: **Da valutare** |
| **Galleria** | Tutti gli scatti nel tempo, raggruppati per mese, con genere, data, preferite e foto profilo |
| **Composit** | Fronte e retro in formato 5,5×8,5" a 300 dpi: scarica in JPG o salva in PDF |
| **Proposta** | Scheda per cliente/lavoro con le modelle selezionate: stampa/PDF, condivisione testo, composit di tutte in un PDF, archivio proposte |
| **Impostazioni** | Nome e contatti agenzia (sui composit), link album, tema, backup/ripristino |

## Pubblicazione su GitHub Pages

1. Su github.com crea un nuovo repository chiamato `model-training` (pubblico).
2. Carica tutti i file di questa cartella (*Add file → Upload files*), mantenendo la cartella `icons`.
3. Vai su **Settings → Pages**, in *Source* scegli **Deploy from a branch**, branch `main`, cartella `/ (root)` e salva.
4. Dopo un paio di minuti l'app è online su `https://TUO-UTENTE.github.io/model-training/`.

Il codice è pubblico ma **i dati delle modelle no**: restano nel dispositivo di chi usa l'app.

## Installazione sui dispositivi

- **Android** (Chrome): apri il link → menu ⋮ → *Installa app*.
- **iPad / iPhone** (Safari): apri il link → *Condividi* → *Aggiungi alla schermata Home*.
- **Mac**: Safari 17+ → *File → Aggiungi al Dock*, oppure Chrome/Edge → icona di installazione nella barra degli indirizzi.

## Dati e backup

I dati sono salvati nel browser del dispositivo (IndexedDB). Per passarli da un dispositivo all'altro, o per sicurezza: *Impostazioni → Esporta backup* (file .json con foto incluse) e poi *Importa backup* sull'altro dispositivo.

## Note sui criteri

Le soglie dei percorsi derivano da requisiti pubblicati da agenzie e da fonti di settore: altezza minima 175 cm per la passerella, curvy dalla 46 alla 52, Manifesto della moda italiana contro l'anoressia, linee guida AED con BMI minimo 18,5 e certificato medico. Sono indicative: ogni cliente ha requisiti propri e la decisione finale resta al booker.

Beachwear e intimo sono abilitati solo per modelle maggiorenni. Sotto i 16 anni nessun percorso da sfilata. Le indicazioni alimentari sono generali e non sostituiscono il parere di un medico o nutrizionista.

L'album Google Foto si apre dal pulsante dedicato: Google non permette alle app esterne di leggere un album condiviso senza login. Per usare quelle foto nell'app, scaricale e caricale in Galleria.
