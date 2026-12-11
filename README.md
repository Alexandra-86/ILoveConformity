# ILoveConformity

Application de suivi pour le service conformité et contrôle permanent d'une société de gestion de portefeuille, pensée pour répondre aux exigences de l'AMF.

**Démonstration en ligne : [alexandra-86.github.io/ILoveConformity](https://alexandra-86.github.io/ILoveConformity/)**
Les personnes et les sociétés sont fictives. Rien n'est enregistré : vos essais disparaissent quand vous fermez ou rechargez la page.

![Tableau de bord de démonstration](docs/capture.png)

## Ce que fait l'outil

| Domaine | Écrans |
|---|---|
| Suivi | Tableau de bord des échéances, relances à faire, pilotage (indicateurs mensuels interactifs), rapports et exports |
| Conformité | Demandes d'avis (vue conformité et vue demandeur, délais), déclarations déontologiques, campagnes d'attestation, plan de formation |
| Contrôle permanent | Plan de contrôle, recommandations, couverture des risques, comités (ordre du jour, décisions suivies, compte rendu en Word) |
| Registres | Investisseurs LCB-FT, prestataires TIC et incidents TIC (DORA), transferts entre fonds et co-investissements |
| Référentiel | Exigences AMF avec les preuves tirées des enregistrements, procédures, veille réglementaire |
| Administration | Journal horodaté et chaîné (toute modification est détectable), paramétrage (société, équipe, rôles, thèmes, délais) |

Exports : rapport annuel du RCCI en Word, dossier zip pour un contrôle AMF (registres en CSV, journal, rapport, pièces jointes), exports CSV.

Chaque collaborateur a son propre espace : il dépose ses demandes et ses déclarations, répond aux campagnes et suit ses recommandations, sans voir celles des autres.

## Deux façons de l'utiliser

- **Démonstration (ce dépôt).** Une page autonome, publiée par GitHub Pages. Les données d'exemple sont gardées en mémoire, et le menu « Profil » permet de passer de la conformité au demandeur.
- **Usage réel en équipe.** La même page, publiée comme artefact dans Claude, avec une base de données partagée, un accès par personne et des pièces jointes. Sans elle, la page reste en démonstration.

## Sécurité

- Pas de serveur, pas de compte, aucun appel à un site extérieur : les polices et la bibliothèque zip sont hébergées avec l'application.
- Une politique de sécurité (Content Security Policy) n'autorise que le script de la page.
- Ne saisissez pas de données réelles dans la démonstration.

## Limites

- C'est un outil d'aide au suivi, pas un avis juridique : le référentiel d'exigences doit être relu et validé par le RCCI.
- La classification des incidents TIC est une proposition à confirmer. Les délais de notification ne tiennent pas compte des week-ends et jours fériés.
- L'outil n'envoie pas d'e-mails : il prépare les messages de relance, à copier ou à ouvrir dans la messagerie.
- Le filtrage des listes de gel des avoirs se fait hors de l'outil, qui en garde la date.

## Fichiers

- `index.html` : l'application entière (HTML, CSS et JavaScript, sans dépendance à installer).
- `vendor/jszip.min.js` : JSZip 3.10.1, pour produire les fichiers Word et zip (licence MIT ou GPLv3, voir `vendor/JSZIP-LICENSE.md`).
- `fonts/` : police Hanken Grotesk (licence SIL Open Font License, voir `fonts/OFL.txt`).
- Pictogrammes : Lucide (licence ISC, voir `vendor/LUCIDE-LICENSE.txt`).

Pour l'ouvrir sur un ordinateur, téléchargez le dépôt et servez le dossier avec un petit serveur local (par exemple `python3 -m http.server`), puis ouvrez l'adresse affichée.
