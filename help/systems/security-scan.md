---
title: Scansione di sicurezza
description: Scopri come eseguire un’analisi della sicurezza avanzata e monitorare ciascuno dei siti Adobe Commerce e Magento Open Source.
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 99c63c81b0c8211bb765e4da970f71fc31df7713
workflow-type: tm+mt
source-wordcount: '1263'
ht-degree: 0%
---
# Scansione di sicurezza

Monitora i siti Adobe Commerce e Magento Open Source per individuare rischi per la sicurezza e malware e ricevi aggiornamenti e notifiche per la sicurezza.

- Ottieni da insight lo stato di sicurezza in tempo reale del tuo negozio.
- Ricevi suggerimenti in base alle best practice per aiutare a risolvere i problemi.
- Pianifica un&#39;analisi della sicurezza da eseguire settimanalmente, quotidianamente o su richiesta.
- Esegui oltre 21.000 test di sicurezza per identificare potenziali malware.
- Accedi ai report cronologici di sicurezza che tengono traccia e monitorano l’avanzamento dei siti.
- Accedere al rapporto di scansione che mostra i controlli riusciti e non riusciti, con le azioni consigliate.

Lo strumento di analisi della sicurezza è disponibile gratuitamente nel dashboard dell&#39;[account Commerce/Magento](../getting-started/commerce-account-create.md). Per informazioni tecniche, vedere [Configurare lo strumento di analisi della sicurezza](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool) nella _Guida di Commerce sull&#39;infrastruttura cloud_.

![Strumento Analisi protezione](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## Flusso di lavoro

Per impostare e configurare lo strumento Security Scan per il tuo sito Adobe Commerce o Magento Open Source, completa due passaggi:

1. [Configurare il sito per l&#39;analisi della sicurezza](#step-1-set-up-your-site-for-security-scanning)
2. [Configurare le scansioni di sicurezza automatiche](#step-2-configure-automatic-security-scans)

### Passaggio 1: configurare il sito per l&#39;analisi della sicurezza

1. Dalla home page di Commerce, accedi al tuo account [Commerce/Magento](../getting-started/commerce-account-create.md).

2. Rivedi e accetta i termini per l’utilizzo dello strumento Security Scan.

   1. Nel pannello a sinistra, scegli **[!UICONTROL Security Scan]**.
   1. Fare clic su **[!UICONTROL Go to Security Scan]**.
   1. Leggi **[!UICONTROL Terms and Conditions]**.
   1. Fare clic su **[!UICONTROL Agree]** per continuare.

3. Nella pagina _[!UICONTROL Monitored Websites]_, fare clic su **[!UICONTROL +Add Site]**.

   Se disponi di più siti con domini diversi, configura una scansione separata per ciascun dominio.

   ![Siti monitorati](./assets/monitored-website.png){width="600" zoomable="yes"}

4. Verifica la proprietà del dominio del sito generando e aggiungendo un codice di conferma allo strumento di analisi della sicurezza.

   Il processo per aggiungere il codice di conferma varia a seconda del tipo di vetrina in uso. Segui i passaggi per il tipo di vetrina.

>[!BEGINTABS]

>[!TAB vetrina Commerce]

1. Immettere **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.
1. Fare clic su **[!UICONTROL Generate Confirmation Code]**.
1. Fai clic su **Copia** per copiare il codice di conferma negli Appunti.

   ![Genera codice di conferma](./assets/scan-site1.png){width="400" zoomable="yes"}

1. Accedi all’amministratore del tuo archivio come utente con privilegi di amministratore completo ed effettua le seguenti operazioni:

   1. Nella barra laterale _Admin_, passa a **[!UICONTROL Content]** > _[!UICONTROL Design]_>**[!UICONTROL Configuration]**.
   1. Trovare il sito nell&#39;elenco e fare clic su **[!UICONTROL Edit]**.
   1. Espandere ![Il selettore di espansione](../assets/icon-display-expand.png) nella sezione **[!UICONTROL HTML Head]**.
   1. Scorri verso il basso fino a **[!UICONTROL Scripts and Style Sheets]** e fai clic nella casella di testo alla fine di qualsiasi codice esistente. Incolla il codice di conferma nella casella di testo.

      ![Script e fogli di stile](./assets/scan-paste-code.png){width="600" zoomable="yes"}

   1. Al termine, fare clic su **[!UICONTROL Save Configuration]**.

1. Torna alla pagina _[!UICONTROL Security Scan]_&#x200B;nel tuo account Commerce e fai clic su **[!UICONTROL Verify Confirmation Code]**&#x200B;per stabilire la proprietà del dominio.

>[!TAB vetrina PWA]

1. Immettere **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.

1. Per **[!UICONTROL Confirmation Code]**, scegliere l&#39;opzione `META Tag` e quindi fare clic su **[!UICONTROL Generate Code]**.

1. Fare clic su **[!UICONTROL Copy]** per copiare negli Appunti il codice di conferma META Tag generato.

   ![Genera codice di conferma](./assets/scan-site2.png){width="400" zoomable="yes"}

1. Vai alla directory del progetto PWA Studio storefront ed effettua le seguenti operazioni:

   1. Nella directory del progetto PWA Studio, vai a `packages > venia-concept > template.html`.
   1. Aggiungi il codice di conferma copiato (il tag META generato) all’intestazione del HTML e salva le modifiche.

      ![Copia Codice Di Conferma](./assets/code-pwa.png){width="600" zoomable="yes"}

   1. Torna a PWA Studio CLI e utilizza il filato per installare le dipendenze del progetto ed eseguire il comando project build.

      ```sh
      yarn install &&
      yarn build
      ```

   1. *Nel progetto Cloud*, crea una cartella `pwa` e copia il contenuto nella cartella `dist` del progetto storefront.

      ```sh
      mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
      ```

   1. Utilizza lo strumento Git CLI per posizionare nell’area intermedia, eseguire il commit e inviare queste modifiche al progetto Cloud.

      ```sh
      git add . &&
      git commit -m "Added storefront file bundles" &&
      git push origin
      ```

      Al termine del processo di generazione, le modifiche verranno distribuite nella vetrina PWA.

1. Torna alla pagina _[!UICONTROL Security Scan]_&#x200B;nel tuo account Commerce e fai clic su **[!UICONTROL Verify Confirmation Code]**&#x200B;per stabilire la proprietà del dominio.

>[!TAB AEM Storefront]

1. Immettere **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.

1. Per **[!UICONTROL Confirmation Code]**, scegliere l&#39;opzione `HTML Content` o `META Tag`, quindi fare clic su **[!UICONTROL Generate Code]**.

1. Fare clic su **[!UICONTROL Copy]** per copiare negli Appunti il codice di conferma generato.

   ![Genera codice di conferma](./assets/scan-site3.png){width="400" zoomable="yes"}

1. Vai alla directory del progetto AEM storefront ed effettua le seguenti operazioni:

   1. Nella directory del progetto AEM storefront, vai a `head.html`.
   1. Aggiungere il codice di conferma copiato (il contenuto HTML o il tag META generato) al file `head.html` e salvare le modifiche.

   >[!NOTE]
   >
   >La verifica della proprietà del sito funziona solo se la conferma viene aggiunta direttamente al file `head.html` nella directory di progetto di AEM storefront. Non può essere aggiunto tramite strumenti di modifica delle pagine Web come l’authoring dei documenti o l’editor universale.

   ![Copia Codice Di Conferma](./assets/code-aem.png){width="600" zoomable="yes"}

1. Utilizza lo strumento Git CLI per posizionare nell’area intermedia, eseguire il commit e inviare queste modifiche all’archivio del progetto.

   ```sh
   git add . &&
   git commit -m "Added security scan confirmation code" &&
   git push origin
   ```

   Al termine del processo di generazione, le modifiche verranno distribuite nella parte anteriore dello store di AEM.

1. Torna alla pagina _[!UICONTROL Security Scan]_&#x200B;nel tuo account Commerce e fai clic su **[!UICONTROL Verify Confirmation Code]**&#x200B;per stabilire la proprietà del dominio.

>[!ENDTABS]

### Passaggio 2: configurare le scansioni di sicurezza automatiche

1. Dopo aver verificato correttamente la proprietà del sito, configurare le opzioni **[!UICONTROL Set Automatic Security Scan]** per uno dei tipi seguenti:

   **Scansione settimanale (consigliata)**:

   Scegliere **[!UICONTROL Week Day]**, **[!UICONTROL Time]** e **[!UICONTROL Time Zone]** per eseguire l&#39;analisi ogni settimana.

   Per impostazione predefinita, la scansione inizia ogni settimana a mezzanotte del sabato (UTC) e continua fino alla prima domenica.

   ![Analisi settimanale](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **Scansione giornaliera**:

   Scegliere **[!UICONTROL Time]** e **[!UICONTROL Time Zone]** che l&#39;analisi deve essere eseguita ogni giorno.

   Per impostazione predefinita, la scansione inizia ogni giorno a mezzanotte (UTC).

   ![Scansione giornaliera](./assets/scan-daily.png){width="500" zoomable="yes"}

1. Immettere **[!UICONTROL Email Address]** dove si desidera ricevere le notifiche delle scansioni completate e degli aggiornamenti di sicurezza.

>
>
>Solo l&#39;account che ha configurato l&#39;analisi di un sito può visualizzare i report nel [dashboard Analisi sicurezza](https://account.magento.com/scanner/websites/grid/). Altri utenti possono impostare le proprie scansioni per visualizzare i rapporti online. Per condividere i report di analisi per e-mail, specificare i destinatari nel campo **[!UICONTROL Receive report notifications and security updates at]** durante la configurazione dell&#39;analisi automatica.

    ![Indirizzo e-mail](./assets/scan-notification-email.png){width=&quot;400&quot; zoomable=&quot;yes&quot;}

1. Al termine, fare clic su **[!UICONTROL Submit]**.

   Dopo aver verificato la proprietà del dominio, il sito viene visualizzato nell&#39;elenco Siti Web monitorati dell&#39;account Commerce.

1. Se disponi di più siti web con domini diversi, ripeti questo processo per impostare un’analisi di sicurezza per ciascuno di essi.

## Gestisci errori di scansione

Lo strumento Security Scan consente di gestire gli errori di scansione direttamente dalla vista report. È possibile contrassegnare specifici errori di scansione come falsi positivi e escluderli dal punteggio di rischio.

### Vantaggi della gestione degli errori di scansione

La gestione degli errori di scansione consente di ottenere una panoramica più accurata della sicurezza dello store grazie a:

- Riduzione dei falsi positivi nei rapporti sulla sicurezza.
- Concentrarsi su questioni di sicurezza rilevanti che richiedono attenzione.
- Mantenere una visione più chiara dello stato di sicurezza reale del tuo negozio.
- Eliminazione della necessità di contattare il supporto per falsi positivi noti.
- Risparmio di tempo grazie alla gestione automatica degli errori di scansione già analizzati.

Di seguito sono riportati alcuni scenari comuni in cui è possibile contrassegnare un errore di scansione come falso positivo:

- Quando è già stata applicata una patch di sicurezza che lo strumento di scansione non ha rilevato.
- Quando un problema rilevato non è applicabile alla configurazione di archivio specifica.
- Quando hai implementato una misura di sicurezza alternativa che risolve il problema.
- Quando l&#39;errore di scansione si basa su una configurazione impostata intenzionalmente per le esigenze aziendali.

### Ignora errori di scansione

Per gestire gli errori di scansione identificati come falsi positivi, effettua le seguenti operazioni:

1. Dalla pagina _[!UICONTROL Monitored Websites]_, fare clic su **[!UICONTROL View Report]**&#x200B;per il sito che si desidera gestire.

1. Nella visualizzazione report, individuare la scansione non riuscita che si desidera contrassegnare come falso positivo.

1. Fare clic su **[!UICONTROL Ignore]** per l&#39;errore di scansione specifico.

   ![Ignora errori di analisi](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. Fai clic su **[!UICONTROL Apply Changes]** per salvare la selezione.

L&#39;errore di scansione ignorato viene spostato nella sezione _[!UICONTROL Ignored Results]_&#x200B;ed è escluso dal punteggio di rischio.

### Interrompi ignoramento errori di scansione

Se è necessario ripristinare un errore di scansione precedentemente ignorato nel monitoraggio attivo, eseguire la procedura seguente:

1. Nella visualizzazione report, scorrere fino alla sezione _[!UICONTROL Ignored Results]_.

1. Fare clic su **[!UICONTROL Stop Ignoring]** per l&#39;errore di scansione che si desidera ripristinare.

   ![Annulla ignora errori di analisi](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. Fai clic su **[!UICONTROL Apply Changes]** per salvare la selezione.

L&#39;errore di scansione torna alla sezione _[!UICONTROL Failed Scans]_&#x200B;ed è incluso nel punteggio di rischio.

### Visualizza errori di scansione ignorati

I risultati ignorati vengono visualizzati in una sezione separata del rapporto e il punteggio di rischio viene aggiornato automaticamente in modo da riflettere solo gli errori di scansione attivi. È possibile gestire più errori di scansione contemporaneamente selezionando più elementi prima di applicare le modifiche.

![Errori di analisi ignorati](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
