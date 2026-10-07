# Comparaison des hébergeurs

## Objectif

Le projet **DocuBlériot** doit pouvoir fonctionner sur un serveur distant afin de ne plus dépendre de **XAMPP** sur les postes locaux.

Le serveur doit permettre :

- d’héberger l’application **PHP** ;
- d’utiliser une base de données **MySQL/MariaDB** ;
- de rendre accessible l’**API Android** ;
- d’installer et d’utiliser **DocuSeal** ;
- de stocker les documents générés ;
- de mettre en place une connexion **HTTPS** ;
- d’être accessible depuis le lycée, le domicile, un smartphone ou un autre réseau.

---

## Solutions étudiées

Les hébergeurs retenus pour la comparaison sont :

- [OnetSolutions](https://onetsolutions.net/) ;
- [LWS](https://www.lws.fr/) ;
- [Scaleway](https://www.scaleway.com/fr/).

Les principaux critères étudiés sont :

- nombre de vCPU / vCores ;
- quantité de RAM ;
- stockage ;
- débit réseau ;
- trafic inclus ;
- accès administrateur ;
- localisation du serveur ;
- prix.

---

## Comparatif des hébergeurs

| Choix | Fournisseur | Offre | CPU | RAM | Stockage | Débit réseau | Trafic | Prix indicatif HT/mois | France |
|---|---|---|---:|---:|---:|---:|---|---:|---|
|  | [OnetSolutions](https://onetsolutions.net/serveur-vps) | **GP-8** | 4 vCPU Intel Xeon | 8 Go DDR4 | 80 Go NVMe ou 160 Go SSD | 250 Mbit/s | Illimité | **12,79 €** | 🇫🇷 ✅ |
|  | [LWS](https://www.lws.fr/serveur-dedie-infogere.php) | **VPS M** | 4 vCores Intel Xeon | 8 Go ECC | 150 Go | 200 Mbit/s | Illimité | **19,99 €** | 🇫🇷 ✅ |
|  | [LWS](https://www.lws.fr/serveur-dedie-infogere.php) | **VPS L** | 6 vCores Intel Xeon | 12 Go ECC | 200 Go | 300 Mbit/s | Illimité | **29,99 €** | 🇫🇷 ✅ |
|  | [Scaleway](https://www.scaleway.com/fr/tarifs/virtual-instances/) | **DEV1-L** | 4 vCPU | 8 Go | SSD / stockage bloc | 400 Mbit/s | Trafic sortant inclus | **~31,27 €** | 🇫🇷 ✅ |

> **Note :** tarifs et caractéristiques vérifiés le **06/10/2026**. Les prix peuvent évoluer après cette date.

**Légende :** 🇫🇷 ✅ = hébergement disponible en France.

---

## Comparaison générale

| Critère | [OnetSolutions](https://onetsolutions.net/) | [LWS](https://www.lws.fr/) | [Scaleway](https://www.scaleway.com/fr/) |
|---|---|---|---|
| Serveur en France | **Oui** | **Oui** | **Oui** |
| Offre 4 Go RAM | — | 9,99 € HT | ~14,74 € HT |
| Offre 8 Go RAM | 12,79 € HT* | 19,99 € HT | ~31,27 € HT |
| Stockage | 80 Go NVMe | 100 à 150 Go SSD/NVMe | Selon l'offre |
| Débit réseau | 250 Mbit/s à 1 Gbit/s | 100 à 300 Mbit/s | 200 à 400 Mbit/s |
| Trafic | Illimité | Illimité | Trafic sortant inclus |
| Accès administrateur | Root | Root / Infogéré selon l'offre | Root |

\* Tarif OnetSolutions selon l'offre retenue.

---

## Comparaison pour DocuBlériot

| Besoin du projet | [OnetSolutions](https://onetsolutions.net/) | [LWS](https://www.lws.fr/) | [Scaleway](https://www.scaleway.com/fr/) |
|---|---|---|---|
| Application PHP | Oui | Oui | Oui |
| Base de données MySQL/MariaDB | Oui | Oui | Oui |
| API Android | Oui | Oui | Oui |
| DocuSeal | Oui | Oui | Oui |
| HTTPS | Oui | Oui | Oui |
| Accès depuis Internet | Oui | Oui | Oui |
| Hébergement en France | Oui | Oui | Oui |
| Accès administrateur | Oui | Oui | Oui |
| Adapté à DocuBlériot | Très bien | Très bien | Très bien |

---

## Présentation des offres

### OnetSolutions — HP-8

L'offre **HP-8** dispose de :

- **4 vCPU AMD EPYC 9554** ;
- **8 Go de RAM DDR4** ;
- **80 Go NVMe ou 160 Go SSD** ;
- **1 Gbit/s** ;
- trafic **illimité** ;
- hébergement disponible en **France** ;
- accès **Root**.

Cette configuration respecte les besoins minimums définis pour DocuBlériot et constitue l'offre la moins chère du comparatif.

---

### LWS — VPS M et VPS L

#### VPS M

- **4 vCores Intel Xeon** ;
- **8 Go de RAM ECC** ;
- **150 Go de stockage** ;
- **200 Mbit/s** ;
- trafic **illimité** ;
- serveur disponible en **France** ;
- accès **Root / Infogéré** selon l'offre.

#### VPS L

- **6 vCores Intel Xeon** ;
- **12 Go de RAM ECC** ;
- **200 Go de stockage** ;
- **300 Mbit/s** ;
- trafic **illimité** ;
- serveur disponible en **France** ;
- accès **Root / Infogéré** selon l'offre.

Le VPS L offre davantage de ressources que le VPS M et permet donc de disposer d'une marge supplémentaire pour l'évolution du projet.

---

### Scaleway — DEV1-L

L'offre **DEV1-L** dispose de :

- **4 vCPU** ;
- **8 Go de RAM** ;
- stockage **SSD / stockage bloc** ;
- **400 Mbit/s** ;
- trafic sortant inclus ;
- hébergement disponible en **France** ;
- accès **Root**.

Cette configuration répond également aux besoins minimums du projet et offre un débit réseau supérieur aux autres offres comparées.

---

## Conclusion

Les trois solutions étudiées sont compatibles avec les besoins de **DocuBlériot**.

| Hébergeur | Point fort principal | Avis |
|---|---|---|
| **OnetSolutions** | Prix et ressources | Très intéressant |
| **LWS** | Choix entre plusieurs configurations | Très intéressant |
| **Scaleway** | Débit réseau et infrastructure | Très intéressant |

Pour un projet nécessitant au minimum **4 cœurs CPU et 8 Go de RAM**, les trois solutions peuvent être retenues.

**OnetSolutions GP-8** présente le prix le plus faible parmi les offres répondant aux critères retenus, tandis que **LWS** offre plusieurs niveaux de puissance et que **Scaleway** propose un débit réseau plus important.