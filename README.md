# CloudGovernance
Cloud Governance les 11

Gemaakt door Thomas Borst & Wessel van Bruggen

Youtube filmpje (John Savill): https://www.youtube.com/watch?v=VHQxbIynlN4

Voor deze opdracht hebben wij gekozen voor het Azure Cloud Adoption Framework. Na het doornemen van de slides van les 11 zijn we tot de conclusie gekomen dat het Cloud Adoption Framework het beste aansluit op waar wij dagelijks mee bezig zijn in ons werkgebied.

## Wat is het Cloud Adoption Framework?

Het Cloud Adoption Framework (CAF) is een verzameling van documentatie, best practices en tooling van Microsoft die organisaties helpt bij het adopteren van de cloud. Het is geen formele standaard zoals ISO 27001, je kunt je er dus niet op laten certificeren. Het is eerder een richtlijn, vooral bedoeld voor een migratie van On-premise resources richting Azure.

## 7 fases

Het CAF bestaat uit 7 fases met elk hun eigen betekenis.

- Strategy
- Plan
- Ready
- Adopt
- Govern
- Secure
- Manage

### Strategy

De strategy fase is gefocust op de zogeheten "Strategy methodology" bestaande uit 5 stappen

![Strategy methodology](Images/strategy-overview.svg)

De eerste stap is het bepalen van je strategie, hoe ga je die migratie uitvoeren? Welke tooling heb je hierbij nodig? Dit zijn allemaal vragen die in deze stap bepaald worden.  
De tweede stap is het bepalen van je motivaties, missies en doelen. In deze fase ga je KPI's opstellen zodat jouw doel ook meetbaar wordt. Verder schrijf je in deze fase een doel uit, waarom wil je de migratie uitvoeren? Tot slot bepaal je een verantwoordelijkheid voor iedere stap.  
Als derde stap ga je een team opstellen, houd hierbij rekening met verschillende stakeholders, zoals managers, finance en security.  
In de vierde stap ga je de organisatie voorbereiden op de migratie. In deze stap zal management worden overtuigd van de migratie, daar komt stap 5, het communiceren van je strategie, ook bij kijken.  

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/2-strategy)

### Plan

In de plan fase zet je de strategie om naar concrete stappen. Je brengt in kaart welke kennis er mist en inventariseert je huidige workloads, bijv. met Azure Migrate. Per workload kies je een migratiestrategie zoals rehost, replatform of retire, en tot slot maak je een inschatting van de total cost of ownership.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/3-plan)

### Ready

In de ready fase bereid je de Azure omgeving voor. Je bepaalt een cloud operating model en richt landing zones in, dit is een schaalbare basis voor security, governance en resource management die je kunt uitrollen met Bicep of Terraform.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/4-ready)

### Adopt

In de adopt fase vindt de daadwerkelijke migratie plaats, in de nieuwere versie is deze opgesplitst in migrate, modernize en cloud-native. Je stelt een migratieplan met rollback plan op, test de workloads, voert de cutover uit en faseert tot slot de oude omgeving uit.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/5-migrate)

### Govern

De govern fase bestaat uit 5 stappen: een governance team samenstellen, risico's in kaart brengen, policies vastleggen, policies afdwingen (bijv. met Azure Policy, tagging en naming conventions) en de governance monitoren. Het idee is om klein te beginnen en eerst te monitoren voordat je gaat blokkeren.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/8-govern)

### Secure

De secure fase staat niet los van de rest, security hoort in iedere fase terug te komen. De aanbevelingen zijn gebaseerd op Zero Trust en het CIA model (Confidentiality, Integrity en Availability). Daarnaast leg je in een shared responsibility model vast wie verantwoordelijk is voor welk stuk security.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/10-secure)

### Manage

De manage fase gaat over het beheer na de migratie. Hieronder vallen o.a. change management, monitoring met Azure Monitor, kostenbeheer, backups die passen bij de RTO/RPO van een workload en een incident response plan.

[bron](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/9-manage)

## Bijdrage aan governance

Het CAF draagt op meerdere vlakken bij aan governance. Voor processen worden o.a. change management, deployments en incident response vastgelegd. Componenten en services worden beheerst via landing zones, Azure Policy, RBAC en tagging, waardoor een omgeving niet ongecontroleerd uitgroeit. Voor de business zorgen de strategy en plan fase ervoor dat iedere migratie gekoppeld is aan een doel, KPI's en een kosteninschatting. Tot slot wordt er veel aandacht besteed aan de mensen, zo wordt er in bijna iedere fase gekeken naar rollen, verantwoordelijkheden en de benodigde kennis.

## Is het compleet?

Op zich dekt het CAF de meeste aspecten van governance af, maar niet alles. Het framework is sterk gericht op Azure, voor multi-cloud omgevingen is er wel wat guidance (bijv. Azure Arc) maar dit is vrij summier. Verder komen onderwerpen zoals contractmanagement, een exit strategie richting een andere provider en wet- en regelgeving maar beperkt aan bod. Hiervoor zul je dus aanvullende frameworks nodig hebben, zoals ISO 27001 of COBIT.

## Sterke en minder sterke punten

Sterke punten:

- Het framework is gratis en zeer uitgebreid gedocumenteerd op Microsoft Learn.
- Iedere fase sluit direct aan op tooling in Azure, zoals Azure Migrate, Azure Policy en Cost Management.
- Er zijn kant-en-klare landing zones in Bicep/Terraform beschikbaar.

Minder sterke punten:

- Het is gemaakt door Microsoft en dus gekleurd richting Azure, wat een vendor lock-in kan stimuleren.
- De hoeveelheid documentatie is groot, voor kleinere organisaties is het lastig om te bepalen wat wel en niet relevant is.
- De structuur verandert regelmatig, zo is de adopt fase inmiddels opgesplitst in migrate, modernize en cloud-native.

## Wat doen de grote public cloud providers ermee?

Het CAF is geen onafhankelijke standaard, maar het framework van Microsoft zelf. De andere grote providers conformeren zich er dan ook niet aan, maar hebben ieder hun eigen variant. AWS heeft het AWS Cloud Adoption Framework en Google heeft het Google Cloud Adoption Framework. De opzet lijkt vrij veel op elkaar, maar ieder framework verwijst naar de eigen diensten.

## Vergelijking met het AWS CAF

Het AWS CAF is opgebouwd uit 6 perspectieven: Business, People, Governance, Platform, Security en Operations. Daarnaast doorloop je 4 fases: Envision, Align, Launch en Scale. Waar het Azure CAF vooral een stappenplan per fase is, kijkt het AWS CAF meer vanuit de verschillende perspectieven binnen een organisatie naar de transformatie.

Inhoudelijk komen ze grotendeels overeen. Business en People sluiten aan op de strategy en plan fase, Platform op ready en adopt, en Governance, Security en Operations op de govern, secure en manage fases. Het grootste verschil is dat het Azure CAF meer technische details bevat, zoals landing zones, terwijl het AWS CAF op een wat hoger niveau blijft. Voor ons sluit het Azure CAF beter aan, mede doordat wij dagelijks met Azure werken.

## Bronnen

- [Introduction to the Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/training/modules/cloud-adoption-framework/)
- [AWS Cloud Adoption Framework](https://aws.amazon.com/cloud-adoption-framework/)
- [Google Cloud Adoption Framework](https://cloud.google.com/adoption-framework)
- Claude Opus 5.5 (voor spelling, grammatica en zinsopbouw)
