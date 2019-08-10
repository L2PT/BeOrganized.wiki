    - lasciare il pallino del profilo che consente di andare a modificare le voci della persona (nome, cognome ecc...)
    - creare backdrop menu sulla sinistra con le seguenti voci:
        OPERATORE:
            - impegni del giorno
            - incarichi non letti
            - calendario
            - impostazioni
            - lavori completati/statistiche ?
        
        RESPONSABILE:
            - incarichi attivi
            - operatori (che porta alla lista degli operatori, e selezionado un operatore si va al calendario di esso)
            - calendario generale (se lo faremo, seno la home punta alla lista degli operatori, e nel menu ci va il "crea evento generale")
            - impostazioni
            - statistiche generali ?

OPERATORE:

    - sezione dedicata al profilo (stessa del responsabile)
    - pagina profilo (uguale a quella del responsabile dove si possono visalizzare gli incarichi non letti con badge sulla voce)
        implementato con lista sotto alla voce che si espande.
    - notifiche persistenti all'apertura dell'app solo quando ci sono incarichi ancora da leggere, al click si viene portati sulla 
        sezione degli incarichi non letti (esandi già aperto)
    - possono essere associati più operatori a un evento (come lo mettiamo sul DB????) --> tabella associazioni

RESPONSABILE:

    - form di inserimento evento (se si entra avendo già selezionato l'operatore la select sarà bloccata,
        ma si potranno selezionare i cooperatori, selezione multipla).
    - possibilità di modificare o eliminare un evento.
        per il modifica a livello di codice è come se venisse cancellato l'evento dal DB e ogni sua associazione
        e il responsabile sarà indirizzato al form già precompilato dove selezionerà altri operatori.
    - alert nella modifica di un evento (perchè verra cancellato e ricreato)