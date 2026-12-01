# HANDOFF — AtlasMoney

Dernière mise à jour : 01/12/2026.

## Où on en est

- `stg` = la branche de production + `AGENTS.md` + le scan de sécurité commun (déploiement du kit du 01/12/2026, accord du
  propriétaire « Oui, déploie partout ») : `.github/workflows/security.yml` (kit `ApollonASM8977/security-kit`) et `.github/dependabot.yml` (actions `/` ; PR mensuelles vers `stg`).
  Rien ne se déploie depuis `stg`.
- Rapport de sécurité : `docs/agent/SECURITY_REPORT.md` (dépôt public : compteurs seulement).

## Suite

- Le passage du lundi, Dependabot et CodeQL ne travaillent que sur la branche par défaut : ils verront `stg` après une fusion
  vers la branche de production, à faire avec l'accord du propriétaire.
- **Archivé le 01/12/2026** (décision du propriétaire « Oui, bank seulement ») : la version gardée est `bank.atlas.bk`, où toutes les failles ont été corrigées. Ce dépôt garde ses failles connues (injections SQL, mots de passe en clair, compte administrateur en dur) : ne jamais le mettre en ligne. Son `atlasmoney.sql` et son historique publics contiennent des e-mails et téléphones réels : le rendre privé ou nettoyer l'historique demande l'accord du propriétaire.
