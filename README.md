# Progetto-Salesforce
--Progetto per il corso di salesforce affrontato in un gruppo da 4 persone e coordinato da me e un altro ragazzo.
---Tempo stimato 1settimana di lavoro e 2 giorni e mezzo per la preparazione del gruppo alla presentazione .

☁️ Salesforce CRM Architecture: Nuova Gestione Concessionaria 2026. 
Progettazione e implementazione end-to-end di un ecosistema Salesforce Sales & Service Cloud per una rete multi-filiale (Milano, Roma, Napoli, Salerno), sviluppato seguendo rigorosamente l'approccio dichiarativo "Clicks, Not Code" (100% Standard Features) per azzerare il debito tecnico e i costi di manutenzione.📊 

Presentazione Interattiva: Apri il file Presentazione.html nel browser per navigare tra le slide architetturali del progetto.

Obiettivo di business e sfide risolte. L'azienda necessitava di un sistema CRM centralizzato per gestire il passaggio alla Nuova Gestione 2026, con quattro requisiti critici:
-Segregazione commerciale territoriale tra filiali diverse, mantenendo però una visione unificata sul post-vendita.
-Governance delle offerte commerciali in base all'area geografica (Nord vs. Sud) e tracciabilità totale sugli sconti.
-Integrità e qualità del dato (gestione nativa B2B/B2C, blocco dei duplicati e validazione fiscale).
-Barriera temporale per impedire l'inserimento di contratti, vendite o immatricolazioni antecedenti al 01/01/2026.

Architettura e funzionalità implementate (Zero-Code)
1. Sicurezza e Data Visibility (OWD & Role Hierarchy)Organization-Wide Defaults (OWD): Impostazione su Private per Lead e Opportunity al fine di proteggere il portafoglio trattative di ciascuna filiale, impostazione su Public per Account e Asset così da consentire a qualsiasi officina/filiale di erogare assistenza post-vendita su veicoli venduti altrove.
Role Hierarchy & Sharing Rules: Visibilità verticale completa per il CEO e permessistica orizzontale per sede ogni operativa.
2. Business logic geografica e Lead Conversion, Profili e Record Types: Configurazione differenziata per area geografica:
3. Profilo Nord (Milano, Roma): accesso completo a Vendita, Noleggio a Lungo Termine (NLT) e Leasing.
4. Profilo Sud (Napoli, Salerno): restrizione automatica a livello di Record Type e Picklist con rimozione dell'opzione Leasing.Custom Lead Mapping: Mappatura automatica in fase di conversione Lead - Opportunity per ereditare filiale di competenza e tipologia di servizio richiesto senza interventi manuali.
5. Data Quality, B2B/B2C e Validation Rules, Person Accounts: Attivazione e configurazione dei Person Account per far coesistere clienti privati (B2C) e aziende (B2B) in base alla compilazione della ragione sociale.
6. Duplicate Management: Configurazione di Matching Rules e Duplicate Rules per intercettare in tempo reale anagrafiche già presenti a sistema.
7. Validation Rules (qualità fiscale e barriera temporale): Controllo formale rigoroso sulla lunghezza del Codice Fiscale (16 caratteri per privati) e della Partita IVA (11 cifre numeriche per aziende). Blocco a livello di database su tutte le date chiave (Close Date su Opportunity, Install/Registration Date su Asset, Start Date su Contratti) per rifiutare date anteriori al 01/01/2026.
8. CPQ Light: Listini, preventivi, audit, sconti e multi-pricebook: Creazione di listini separati (Standard/Vendita a prezzo pieno e NLT a canone mensile) collegati a un catalogo prodotti standardizzato. Quotes & Discount Governance: Introduzione del modulo preventivi con Validation Rule dedicata: qualsiasi applicazione di uno sconto (Discount > 0%) blocca il salvataggio in assenza di una motivazione dello sconto selezionata da lista controllata.
9. Post-Vendita, produttività ed executive report service (Case & Asset): Gestione dei ticket di assistenza collegati direttamente alla targa/telaio (Asset) per garantire uno storico immediato degli interventi. Automazione comunicazioni: Template Email dinamici con merge fields per l'invio in 1-click delle comunicazioni di benvenuto post-vendita. Executive Dashboard: Cruscotto direzionale real-time per il monitoraggio della pipeline commerciale per filiale e grafico di audit sulla distribuzione delle motivazioni di sconto.
