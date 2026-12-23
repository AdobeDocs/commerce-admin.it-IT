---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Rivedi le impostazioni di configurazione nella pagina [!UICONTROL Customers] > [!UICONTROL Wish List] dell'amministratore di Commerce.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>Una lista dei desideri consente ai clienti registrati di creare le proprie raccolte di prodotti che desiderano acquistare in futuro. Gli elenchi di desideri possono essere condivisi tra i clienti.

## [!UICONTROL General Options]

![Opzioni generali](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ambito](../../getting-started/websites-stores-views.md#scope-settings) | Descrizione |
|--- |--- |--- |
| [!UICONTROL Enabled] | Visualizzazione store | Attiva il modulo lista dei desideri per il tuo negozio. Opzioni: `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | Visualizzazione store | Specifica la visibilità degli elenchi di desideri nella barra laterale. <br/>Opzioni: `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | Sito Web | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce as a Cloud Service) determina se gli acquirenti possono aggiungere prodotti esauriti agli elenchi dei desideri. Questa impostazione influisce solo sul comportamento della lista dei desideri. Non modifica la visibilità del catalogo o la vendita dei prodotti. Opzioni: `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | Visualizzazione store | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce) Se impostato su `Yes`, consente ai clienti di creare e gestire più elenchi di desideri. Opzioni: `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | Visualizzazione store | ![Adobe Commerce](../../assets/adobe-logo.svg) (solo Adobe Commerce) Se sono abilitati più elenchi di desideri, determina il numero massimo di elenchi di desideri che i clienti possono avere associati al proprio account. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Opzioni di condivisione](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ambito](../../getting-started/websites-stores-views.md#scope-settings) | Descrizione |
|--- |--- |--- |
| [!UICONTROL Email Sender] | Visualizzazione store | Determina il contatto del punto vendita che viene visualizzato come mittente del messaggio inviato quando viene condivisa una lista dei desideri. Contatto predefinito: `General Contact` |
| [!UICONTROL Email Template] | Visualizzazione store | Determina il modello di e-mail utilizzato per il messaggio inviato quando viene condivisa una lista dei desideri. Modello predefinito: `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | Visualizzazione store | Determina il numero massimo di e-mail che possono essere inviate in un batch. L&#39;impostazione di un limite massimo può contribuire a ridurre il carico sul server. Il numero massimo consentito è 10.000. Valore predefinito: `10` |
| [!UICONTROL Email Text Length Limit] | Visualizzazione store | Determina il numero massimo di caratteri che possono essere inclusi nel messaggio. Il numero massimo consentito è 10.000. Valore predefinito: `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![Collegamento elenco desideri](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/it/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Ambito](../../getting-started/websites-stores-views.md#scope-settings) | Descrizione |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | Sito Web | Configura la visualizzazione del Riepilogo elenchi desideri nel dashboard dell&#39;account cliente. Opzioni: `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
