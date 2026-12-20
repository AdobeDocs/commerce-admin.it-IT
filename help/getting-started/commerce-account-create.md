---
title: Crea e accedi al tuo account Commerce
description: Scopri come creare un account [!DNL Commerce], accedere con un Adobe ID, collegare l'ID MAGE, reimpostare la password e condividere l'accesso all'account con utenti attendibili.
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/it/docs/commerce/user-guides/product-solutions" tooltip="Applicabile solo ai progetti Adobe Commerce on Cloud (infrastruttura PaaS gestita da Adobe) e ai progetti on-premise."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# Crea e accedi al tuo account [!DNL Commerce]

per i progetti Adobe Commerce implementati nell&#39;infrastruttura cloud o on-premise, un account [!DNL Commerce] è il punto di accesso centrale per la gestione dei servizi Adobe Commerce. Dal dashboard account è possibile visualizzare gli abbonamenti, gestire le chiavi API dei servizi [!DNL Commerce], esaminare le informazioni di fatturazione cronologiche e collaborare con altri utenti dell&#39;organizzazione.

Quando si accede a un account [!DNL Commerce] sono coinvolti due identificatori:

- Adobe ID: l&#39;accesso utilizzato per accedere al tuo account [!DNL Commerce].
- ID IMMAGINE: L&#39;identificatore dell&#39;account [!DNL Commerce] e dei relativi diritti. Viene generato quando l’account viene creato e collegato al tuo Adobe ID.

Questo argomento consente di:

- Crea un account [!DNL Commerce], accedi e reimposta la password.
- Comprendere [gli scenari Adobe ID e MAGE ID](#adobe-id-and-mage-id-scenarios) in situazioni comuni.
- Scopri in che modo la proprietà dell&#39;account e le licenze[&#128279;](#account-ownership-and-licenses) influiscono sui diritti di accesso e supporto, incluso come trovare la tua organizzazione [!DNL Commerce].
- Condividi l’accesso al tuo account.

Per [inviare il primo caso di supporto](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) o gestire la relazione Adobe Commerce all&#39;esterno di una vetrina specifica, iniziare creando o accedendo al tuo account [!DNL Commerce].

Accedi al tuo account [!DNL Commerce] nella [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login). Le informazioni e i servizi disponibili dipendono dalla proprietà dell’account, dalle autorizzazioni e dalle autorizzazioni dell’organizzazione.

Ad esempio, solo il [Proprietario licenza](#account-ownership-and-licenses) può generare le chiavi API dei servizi [!DNL Commerce] necessarie per connettere i servizi [!DNL Commerce] agli spazi dati SaaS. Per impostazione predefinita, ogni progetto include uno spazio dati di produzione e due spazi dati di test. Gli utenti condivisi non possono generare chiavi per conto del proprietario della licenza. Il Proprietario della licenza può condividere le chiavi con il team di sviluppo, in base alle esigenze.

La schermata seguente mostra la dashboard dell’account.

![Il tuo account [!DNL Commerce]](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>L&#39;account [!DNL Commerce] non fornisce più l&#39;accesso ai record di fatturazione correnti. Nella sezione [!UICONTROL Billing History] vengono visualizzate solo le fatture precedenti create prima dello spostamento della fatturazione di Adobe in un sistema separato. Per le fatture emesse dopo dicembre 2024, contatta il tuo Customer Success Manager (CSM). Queste fatture non sono disponibili nella pagina dell&#39;account [!DNL Commerce].

L&#39;account di accesso [!DNL Commerce] è separato dall&#39;account di accesso amministratore dello store. In genere si utilizzano credenziali diverse per ogni sistema e l&#39;accesso a ogni sistema viene gestito in modo indipendente. Per utilizzare il tuo Adobe ID per accedere anche all&#39;amministratore dello store, vedi [Configurare l&#39;integrazione dell&#39;amministratore  [!DNL Commerce] con Adobe ID](/help/getting-started/adobe-ims-config.md) nella *Guida all&#39;integrazione IMS per[!DNL Commerce]*.

## Crea un account [!DNL Commerce] {#create-a-commerce-account}

Chiunque può creare un account [!DNL Commerce] gratuito. L&#39;indirizzo di posta elettronica utilizzato può essere associato a un solo account [!DNL Commerce].

>[!NOTE]
>
>Utilizzare un Adobe ID per creare e accedere a un account [!DNL Commerce].
>
>Se sei un nuovo Proprietario della licenza o un proprietario di account esistente che non ha effettuato l’accesso da agosto 2022, devi creare o accedere con un Adobe ID utilizzando lo stesso indirizzo e-mail del tuo ID MAGE. Prima di poter concedere [l&#39;accesso condiviso](#providing-shared-access-to-your-commerce-account) o generare le chiavi API di [!DNL Commerce] Services, devi collegare il tuo Adobe ID al tuo ID MAGE. Consulta [Accedi al tuo [!DNL Commerce] account](#sign-in-to-your-commerce-account).

1. Vai alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login/).

1. Fare clic su **[!UICONTROL Sign in with Adobe ID]**.

1. Se non si dispone di un Adobe ID, fare clic su **[!UICONTROL Create an account]**. In caso contrario, andare all&#39;ultimo passaggio.

   ![Crea un collegamento account](./assets/account-create-link.png){width="700"}

1. Completa il modulo di iscrizione.

   ![Informazioni account](./assets/account-create.png){width="700"}

1. Fare clic su **[!UICONTROL Create account]**.

1. Immetti il codice di verifica inviato al tuo indirizzo e-mail.

   ![Immettere il codice di verifica](./assets/verification-code.png){width="700"}

1. Dopo aver creato e verificato il tuo Adobe ID, torna alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login).

   Un ID immagine viene generato e collegato automaticamente al tuo Adobe ID.

>[!NOTE]
>
>Dopo aver creato l&#39;account, Adobe consiglia di impostare [la verifica in due passaggi per l&#39;Adobe ID](https://helpx.adobe.com/it/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html).

## Accedi al tuo account [!DNL Commerce] {#sign-in-to-your-commerce-account}

Per accedere all&#39;account [!DNL Commerce] è necessario un Adobe ID. Se appartieni a uno dei seguenti gruppi, devi collegare un’Adobe ID utilizzando lo stesso indirizzo e-mail del MAGEID:
- **Nuovi proprietari licenza**: la licenza Commerce è stata recentemente fornita con un MAGEID e non è ancora stata collegata a un Adobe ID.
- **Titolari di account legacy**: disponi di un account MAGEID precedente e non hai effettuato l&#39;accesso da agosto 2022.

1. Vai alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login/).

1. Fare clic su **[!UICONTROL Sign in with Adobe ID]**.

   ![Accedi con la schermata di accesso di Adobe](./assets/sign-in-with-adobe.png){width="700"}

1. Immetti il tuo indirizzo e-mail e fai clic su **[!UICONTROL Continue]**.

1. Per completare l&#39;accesso, seguire le istruzioni.

   Verrà aperto il dashboard dell&#39;account [!DNL Commerce].

## Reimposta la password

Reimposta la password per il tuo Adobe ID.

1. Vai alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login/).

1. Fare clic su **[!UICONTROL Sign in with Adobe ID]**.

1. Fare clic su **[!UICONTROL Get help signing in]**.

   ![Ottieni aiuto per l&#39;accesso](./assets/sign-in-get-help.png){width="700"}

1. Fare clic su **[!UICONTROL Reset your password]**.

   ![Cambia la password](./assets/change-password.png){width="700"}

1. Inserisci il tuo indirizzo e-mail.

1. Fare clic su **[!UICONTROL Continue]**.

   Per completare il ripristino, attenersi alle istruzioni.

## Scenari Adobe ID e MAGE ID {#adobe-id-and-mage-id-scenarios}

Un account [!DNL Commerce] classico, detto anche account Magento, è l&#39;account che contiene il tuo ID MAGE e i relativi diritti. Puoi gestirlo dalla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login) e accedere con un Adobe ID collegato all&#39;ID MAGE. È separato dall’accesso al progetto cloud.

La tabella seguente mostra cosa fare con l’Adobe ID e l’ID MAGE in ogni situazione e cosa aspettarsi in seguito.

| Scenario | Cosa sta succedendo | Cosa fare con Adobe ID | Cosa fare per ID MAGE / account [!DNL Commerce] | Risultato |
| --- | --- | --- | --- | --- |
| Novità di Adobe e [!DNL Commerce] | Nessun Adobe ID, nessun ID MAGE | Creare un Adobe ID quando richiesto durante l&#39;accesso alla pagina di accesso dell&#39;account [[!DNL Commerce] &#x200B;](https://account.magento.com/customer/account/login). | Dopo aver creato l’Adobe ID, accedi di nuovo. | Viene creato un account [!DNL Commerce], viene generato un ID MAGE e viene collegato ad Adobe ID |
| Dispone ancora di Adobe ID, ma non di un ID immagine | Utilizza solo altri prodotti Adobe o non ha mai effettuato l&#39;accesso dalla pagina di accesso dell&#39;account [!DNL Commerce]. | Accedi all&#39;[account Adobe Commerce](https://account.magento.com/customer/account/login) con un Adobe ID. | Il primo accesso riuscito crea l&#39;account [!DNL Commerce] e l&#39;ID MAGE | L’ID immagine viene creato e collegato automaticamente |
| Cliente [!DNL Commerce] legacy con ID MAGE precedente | Ha un ID immagine storico ma non Adobe ID | Crea un Adobe ID in <https://account.adobe.com> utilizzando la stessa e-mail dell&#39;ID immagine esistente | Accedi alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login) utilizzando **[!UICONTROL Sign in with Adobe ID]** | L&#39;ID immagine esistente è collegato al nuovo Adobe ID |
| Trasferimento dell’account a un nuovo proprietario o indirizzo e-mail | Il percorso corretto dipende dal fatto che il proprietario corrente e il nuovo proprietario abbiano già ID Adobe e ID MAGE | Identifica il tipo di trasferimento in [Trasferisci un account Adobe Commerce](commerce-account-transfer.md). Alcuni percorsi di trasferimento utilizzano un indirizzo e-mail temporaneo. | Una volta completate le modifiche dell’e-mail di Adobe ID, il nuovo proprietario invia una richiesta di supporto in modo che il Supporto possa aggiornare i record dell’account. | Il nuovo proprietario dispone dell&#39;account [!DNL Commerce]. La proprietà del progetto cloud non cambia. |
| Utilizza solo l’accesso al progetto cloud (accounts.magento.cloud) | Può accedere al progetto cloud ma non all&#39;account [!DNL Commerce] classico. | Continua a utilizzare Adobe ID per il progetto cloud | Se sono necessarie le licenze di Marketplace, accedi anche alla [[!DNL Commerce] pagina di accesso dell&#39;account](https://account.magento.com/customer/account/login) con lo stesso Adobe ID. | Vengono creati un account [!DNL Commerce] classico e un ID MAGE, collegati all&#39;Adobe ID. L’accesso al progetto cloud rimane separato. Per connettere gli accessi account.magento.cloud e Magento.com, consulta [Collegamento Magento.com e accessi account.magento.cloud](https://experienceleague.adobe.com/it/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins). |
| Nuovo proprietario della licenza con un MAGEID appena fornito | Sono state create una nuova licenza di [!DNL Commerce] e un nuovo MAGEID per il tuo indirizzo e-mail, ma non hai ancora effettuato l&#39;accesso o collegato un Adobe ID. | Accedi alla [pagina di accesso dell&#39;account Commerce](https://account.magento.com) utilizzando **[!UICONTROL Sign in with Adobe ID]**. | Immetti l’indirizzo e-mail corrispondente a quello della licenza, oppure crea un nuovo Adobe ID all’indirizzo account.adobe.com utilizzando lo stesso indirizzo e-mail. | Il tuo Adobe ID è collegato al nuovo MAGEID, che consente di sbloccare i diritti dell&#39;account [!DNL Commerce] e di concedere l&#39;accesso condiviso. |

Se si prevedono [!DNL Commerce] adesioni ma non viene visualizzato un ID MAGE, accedere all&#39;[[!DNL Commerce] account](https://account.magento.com/customer/account/login) con Adobe ID che utilizza l&#39;indirizzo e-mail associato a tali adesioni. Se l’ID immagine o i diritti non vengono ancora visualizzati, contatta il Supporto tecnico o il proprietario dell’account.

## Titolarità dell’account e licenze {#account-ownership-and-licenses}

La proprietà dell&#39;account e la licenza di [!DNL Commerce] determinano le operazioni che è possibile eseguire con l&#39;account e se sono disponibili i diritti per il supporto.

Il proprietario dell’account, indicato anche come proprietario della licenza, gestisce l’account Commerce classico e le responsabilità aziendali associate alla licenza. Il proprietario dell&#39;account può concedere l&#39;accesso condiviso.

Un&#39;organizzazione [!DNL Commerce] è l&#39;entità del supporto Adobe Experience League a cui sono associati l&#39;account [!DNL Commerce] e i diritti del supporto. Select l&#39;organizzazione quando invii o gestisci [!DNL Commerce] casi di supporto.

- Se non sei il proprietario dell&#39;account, [crea prima il tuo [!DNL Commerce] account](#create-a-commerce-account), quindi chiedi al proprietario dell&#39;account di concederti [Accesso condiviso](#providing-shared-access-to-your-commerce-account), che ti consente un accesso limitato all&#39;account.
- Se il proprietario dell’account non ha effettuato l’accesso da agosto 2022, deve creare un Adobe ID con lo stesso indirizzo e-mail del proprio ID MAGE. Prima di poter concedere l’accesso condiviso, devono collegare l’Adobe ID all’ID immagine. Consulta [Accedi al tuo [!DNL Commerce] account](#sign-in-to-your-commerce-account).
- Se il proprietario dell&#39;account ha lasciato la società, non ha più accesso all&#39;account o se devi trasferire l&#39;account a un indirizzo e-mail diverso, utilizza il [processo di trasferimento account](commerce-account-transfer.md) per spostare la proprietà a un nuovo contatto o indirizzo e-mail.
- Se non riesci a trovare l&#39;organizzazione [!DNL Commerce] quando invii un [caso di supporto](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case), verifica quanto segue:
  - Conferma di aver selezionato l’organizzazione corretta.
  - Verifica che il tuo account disponga dei diritti necessari per il supporto.
  - Se entrambi sono corretti, contatta il Supporto o il proprietario dell’account per indagare sull’associazione tra l’account e l’organizzazione.
- Se la licenza è scaduta, i diritti del supporto non sono disponibili fino al rinnovo della licenza.
- Se la licenza viene riregistrata in base a un nuovo contratto o trasferita a un’altra organizzazione, il nuovo Proprietario della licenza deve collegare il proprio Adobe ID all’ID MAGE associato alla nuova licenza e concedere nuovamente l’Accesso condiviso. L&#39;accesso condiviso dall&#39;ID immagine precedente non viene riportato automaticamente.

  Se la nuova registrazione ha anche creato una nuova organizzazione [!DNL Commerce], gli utenti devono inviare i casi di supporto nella nuova organizzazione perché l&#39;organizzazione precedente non accetta più nuovi casi.

## Condividi accesso al tuo account [!DNL Commerce] {#providing-shared-access-to-your-commerce-account}

I titolari degli account possono concedere l’accesso condiviso a dipendenti e fornitori di servizi affidabili per lavorare con il supporto e le funzioni relative all’account, tra cui l’apertura e il tracciamento dei casi di supporto. Accesso condiviso fornisce accesso limitato al tuo account [!DNL Commerce]. Non trasferisce la proprietà né concede l’accesso al progetto della Cloud Console.

- Se non sei il proprietario dell&#39;account, [crea il tuo [!DNL Commerce] account](#create-a-commerce-account) prima di chiedere al proprietario dell&#39;account di concedere l&#39;accesso condiviso.

- Se il proprietario dell&#39;account ha lasciato la società o non ha più accesso all&#39;account, utilizzare il [processo di trasferimento account](commerce-account-transfer.md) per spostare la proprietà in un nuovo contatto. Il proprietario dell&#39;account configura Accesso condiviso. Il supporto non la configura.

>[!NOTE]
>
>Gli utenti condivisi non possono concedere o trasferire l&#39;accesso condiviso ad altri utenti.

Per i passaggi dettagliati, vedi [Condividi un [!DNL Commerce] account](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [Condividi un [!DNL Commerce] account](commerce-account-share.md)—Concedi accesso limitato a utenti attendibili
>- [Trasferisci un account Adobe Commerce](commerce-account-transfer.md)—Sposta la proprietà in un nuovo contatto o indirizzo e-mail
>- [Proteggi il tuo [!DNL Commerce] account](commerce-account-secure.md). Abilita l&#39;autenticazione a due fattori
>- [Guida utente del supporto Experience League per Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide): invia e gestisci i casi di supporto
