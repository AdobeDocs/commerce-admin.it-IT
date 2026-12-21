---
title: Attributi categoria
description: Crea e gestisci gli attributi di categoria nel catalogo.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# Attributi categoria

>[!NOTE]
>
>Questa funzionalità è disponibile per **Adobe Commerce su cloud o locale** integrato con Adobe Commerce Optimizer tramite [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/it/docs/commerce/aco-optimizer-connector/overview).

Gli attributi di categoria sono campi aggiuntivi utilizzati per descrivere le categorie nel catalogo. Ad esempio, puoi aggiungere campi per un sottotitolo di categoria o un riepilogo. La configurazione dell’archivio definisce gli attributi disponibili quando configuri una categoria.

È possibile definire un attributo di categoria in uno dei seguenti tipi:

* `Text Field` - Campo a riga singola per l&#39;immissione di testo, ad esempio un sottotitolo.
* `Text Area` - Campo a più righe per l&#39;immissione di testo più lungo, ad esempio un riepilogo.
* `Yes/No`—Selezione con valori predefiniti `Yes` e `No`
* `Date` - Campo per la selezione o l&#39;immissione di una data, che indica quando si verifica un evento.

## Gestire gli attributi di categoria

Nella pagina _[!UICONTROL Category Attributes]_&#x200B;sono visualizzati gli attributi disponibili per le categorie.

![Griglia attributi categoria](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

La griglia contiene le seguenti informazioni:

| Colonna | Descrizione |
|--- |--- |
| [!UICONTROL ID] | L’identificatore univoco assegnato all’attributo. |
| [!UICONTROL Attribute Code] | Nome interno utilizzato per identificare l&#39;attributo. |
| [!UICONTROL Default Label] | Etichetta che identifica l&#39;attributo. |
| [!UICONTROL Data Type] | Tipo di informazioni contenute nell&#39;attributo. |

{style="table-layout:auto"}

Utilizzare i [controlli filtro](../getting-started/admin-grid-controls.md) per trovare un attributo di categoria nella griglia. Utilizzare il menu **[!UICONTROL Select]** nella colonna _[!UICONTROL Action]_&#x200B;per gestire un attributo.

## Creare un attributo di categoria

1. Nella barra laterale _Admin_, passa a **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. Nell&#39;angolo superiore destro fare clic su **[!UICONTROL Add New Attribute]**.

   ![Proprietà attributo categoria](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. Per **[!UICONTROL Default Label]**, immettere un&#39;etichetta che identifichi l&#39;attributo.

1. Immettere un **[!UICONTROL Attribute Code]** univoco.

   Il codice attributo deve utilizzare lettere minuscole e numeri, con i caratteri di sottolineatura consentiti. Il codice deve iniziare con una lettera e non può contenere spazi.

1. Impostare **[!UICONTROL Data Type]** sul tipo di informazioni contenute nell&#39;attributo.

   | Tipo di dati | Descrizione |
   |--- |--- |
   | [!UICONTROL Text Field] | Campo a riga singola per l&#39;immissione di testo. |
   | [!UICONTROL Text Area] | Campo a più righe per immettere testo più lungo. |
   | [!UICONTROL Yes/No] | Selezione con valori predefiniti `Yes` e `No`. |
   | [!UICONTROL Date] | Campo per selezionare o immettere una data. |

   {style="table-layout:auto"}

1. Fare clic su **[!UICONTROL Save]**.
