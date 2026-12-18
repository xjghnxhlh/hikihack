# CVE-2017-7921 — Étude de cas & sensibilisation

![Licence](https://img.shields.io/badge/licence-MIT-blue.svg)
![Cadre](https://img.shields.io/badge/cadre-recherche%20%26%20sensibilisation-brightgreen.svg)

Ce dépôt documente, à des fins pédagogiques et de sensibilisation à la cybersécurité, les conséquences possibles d'un équipement vulnérable à CVE-2017-7921, une vulnérabilité publique divulguée en 2017 et affectant certains firmwares de caméras et enregistreurs Hikvision non mis à jour.

## Avertissement légal

> Toutes les démonstrations présentées ici ont été réalisées dans un environnement de test autorisé, à des fins exclusivement éducatives, de recherche et de sensibilisation.
>
> Avant publication, toutes les informations sensibles (identifiants, mots de passe, adresses IP, numéros de série, noms d'hôtes…) ont été anonymisées ou floutées.
>
> Ce dépôt n'est ni un guide d'exploitation ni une incitation à agir contre des systèmes appartenant à des tiers. Toute utilisation doit s'inscrire dans un cadre légal et éthique, avec l'autorisation explicite du propriétaire des équipements concernés.

## Sommaire

- [Contexte](#contexte)
- [Rapport de prévention](#rapport-de-prévention)
- [Illustrations](#illustrations)
- [Objectif pédagogique](#objectif-pédagogique)
- [Licence](#licence)

## Contexte

CVE-2017-7921 est une vulnérabilité publique affectant certains firmwares d'équipements Hikvision, référencée sur la [base nationale des vulnérabilités (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2017-7921). Un équipement exposé sur Internet et non mis à jour peut potentiellement divulguer des informations sensibles ou permettre un accès non autorisé à son interface d'administration.

Ce dépôt ne détaille pas la mécanique d'exploitation. Il illustre pourquoi ce type de vulnérabilité est critique et comment s'en protéger : mise à jour du firmware, segmentation réseau, non-exposition directe des interfaces d'administration sur Internet.

## Rapport de prévention

Un rapport technique accompagne ce dépôt. Il présente :

- une description de la vulnérabilité CVE-2017-7921 ;
- les produits et versions concernés ;
- les risques liés à l'exposition d'un équipement vulnérable ;
- les impacts potentiels sur la confidentialité, l'intégrité et la disponibilité des systèmes ;
- les recommandations de mitigation et les bonnes pratiques de sécurisation.

**[Rapport de prévention – CVE-2017-7921](Rapport_Prevention_CVE-2017-7921.pdf)**

## Illustrations

Les captures ci-dessous ont été réalisées dans un environnement de démonstration autorisé. Tous les éléments permettant d'identifier un système réel (identifiants, IP, propriétaire…) ont été anonymisés ou floutés avant publication. Elles ne constituent pas un mode d'emploi, mais une représentation visuelle de l'impact potentiel d'un équipement non mis à jour.

**Exemple de récupération d'informations**

Type d'informations pouvant être exposées lorsqu'un équipement affecté par CVE-2017-7921 n'a pas été correctement mis à jour ou sécurisé.

<p align="center">
  <img src="credentials.png" alt="Informations récupérées — données anonymisées" width="900">
</p>

**Interface d'administration**

Interface d'administration d'un équipement, dans un environnement de démonstration autorisé, illustrant les conséquences d'une vulnérabilité non corrigée sur un équipement exposé sans mesures de sécurité appropriées.

<p align="center">
  <img src="screenshot.png" alt="Interface d'administration — environnement de test" width="900">
</p>

## Objectif pédagogique

Ces ressources visent à sensibiliser administrateurs, chercheurs en sécurité et étudiants aux conséquences d'une vulnérabilité comme CVE-2017-7921 lorsqu'elle n'est pas corrigée :

- informations susceptibles d'être exposées sur un équipement vulnérable ;
- conséquences d'une configuration insuffisamment sécurisée ;
- importance d'appliquer les correctifs publiés par les fabricants ;
- nécessité de maintenir les firmwares à jour et de limiter l'exposition des interfaces d'administration sur Internet ;
- intérêt d'audits réguliers pour identifier les équipements vulnérables avant qu'ils ne soient compromis.

## Licence

Distribué sous licence [MIT](LICENSE).
