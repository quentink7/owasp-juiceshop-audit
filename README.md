# Audit de Sécurité - OWASP Juice Shop

# Audit de Sécurité - OWASP Juice Shop

Rapport audit de sécurité web réalisé sur OWASP Juice Shop, application intentionnellement vulnérable.

## Informations
- Auditeur: Quentin Kabore
- Date: 8 mai 2026
- Méthodologie: OWASP Testing Guide
- Outils: Burp Suite Community Edition

## Vulnérabilités Découvertes

| Vulnérabilité | Gravité | Localisation |
|--------------|---------|--------------|
| SQL Injection (SQLi) | CRITIQUE | /login |
| Cross-Site Scripting (XSS) | CRITIQUE | /search |

## Vulnérabilité 1 : SQL Injection

### Description
Le formulaire de connexion accepte l entrée utilisateur sans validation ni requêtes paramétrées.

### Payload testé
' OR '1'='1

### Impact
- Contournement d authentification
- Extraction de données sensibles
- Modification ou suppression de la base de données
- Compromission du serveur

### Remédiation
- Utiliser des requêtes paramétrées
- Valider et désinfecter toutes les entrées
- Principe du moindre privilège pour les comptes DB
- Tests automatisés SQLi dans le pipeline CI/CD

## Vulnérabilité 2 : Cross-Site Scripting (XSS)

### Description
La fonction de recherche ne désinfecte pas l entrée utilisateur avant de la refléter dans la réponse HTML.

### Payload testé
script alert XSS /script

### Impact
- Détournement de session (vol de cookies)
- Usurpation de compte
- Distribution de malwares
- Phishing via redirection

### Remédiation
- Encodage de sortie contextuel (HTML, URL, JS, CSS)
- Implémenter Content Security Policy (CSP)
- Désinfecter les entrées avec DOMPurify
- En-têtes X-XSS-Protection et X-Content-Type-Options

## Méthodologie
1. Reconnaissance - Collecte d informations
2. Numérisation - Outils automatisés et manuels
3. Analyse manuelle - Test des champs de saisie
4. Exploitation - Vérification des vulnérabilités
5. Rapport - Documentation et recommandations

## Outils Utilisés
- Burp Suite Community Edition
- Outils développeur navigateur
- Tests manuels OWASP

## Conclusion
Deux vulnérabilités critiques identifiées (SQLi + XSS). Recommandations : requêtes paramétrées, encodage de sortie, CSP, et audits réguliers.

---
Auditeur: Quentin Kabore | Date: 8 mai 2026
Réalisé dans le cadre d un exercice d apprentissage en cybersécurité.
