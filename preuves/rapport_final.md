# Rapport d'audit de sécurité - Application Android

## Informations générales
- **Application** : Sieve
- **Package** : com.withsecure.example.sieve
- **Version** : 1.0
- **Date d'audit** : 07/05/2026
- **Auditeur** : ALAOUI SOSSI SARA
- **Outil utilisé** : Drozer 3.1.0
- **Émulateur** : Android x86_64 API 11

---

## Résumé exécutif

L'application Sieve présente **5 vulnérabilités** dont 2 critiques liées à des composants Android exportés sans protection adéquate. L'analyse avec Drozer a confirmé qu'un attaquant peut lire directement les mots de passe et les clés de chiffrement stockés dans la base de données, sans aucune permission requise. Ces vulnérabilités représentent un risque élevé de fuite de données sensibles et de contournement d'authentification.

---

## Méthodologie

- Cartographie des composants exposés avec Drozer 3.1.0
- Analyse des intent-filters et permissions déclarées
- Vérification des URIs accessibles sur les Content Providers
- Requêtes directes sur les URIs exposées
- Analyse des risques potentiels par composant

---

## Découvertes principales

1. **[Critique] DBContentProvider /Passwords accessible sans permission** — Les mots de passe (service, username, password, email) sont lisibles par n'importe quelle application
2. **[Critique] DBContentProvider /Keys/ accessible sans permission** — Les clés de chiffrement (Password, pin) sont lisibles sans restriction
3. **[Élevé] PWList Activity exportée sans protection** — Accès direct à la liste des mots de passe en bypassant le login
4. **[Élevé] AuthService exporté sans validation d'intent** — Le service d'authentification peut être appelé directement
5. **[Moyen] CryptoService exporté sans permission** — Le service de chiffrement est accessible sans restriction

---

## Composants identifiés

### Activities
| Composant | Exporté | Permission | Intent-Filter |
|---|---|---|---|
| MainLoginActivity | Oui | Aucune | MAIN / LAUNCHER |
| FileSelectActivity | Oui | Aucune | Aucun |
| PWList | Oui | Aucune | Aucun |

### Services
| Composant | Exporté | Permission |
|---|---|---|
| AuthService | Oui | Aucune |
| CryptoService | Oui | Aucune |

### Broadcast Receivers
| Composant | Exporté | Permission |
|---|---|---|
| ProfileInstallReceiver | Oui | android.permission.DUMP |

### Content Providers
| Composant | URI | Permission Lecture | Permission Écriture |
|---|---|---|---|
| DBContentProvider | /Passwords | Aucune 🔴 | Aucune 🔴 |
| DBContentProvider | /Keys/ | Aucune 🔴 | Aucune 🔴 |
| DBContentProvider | /Keys | READ_KEYS ✅ | WRITE_KEYS ✅ |
| FileBackupProvider | / | Aucune 🔴 | Aucune 🔴 |

---

## URIs accessibles confirmées (Drozer scanner)

```
content://com.withsecure.example.sieve.provider.DBContentProvider/Passwords
content://com.withsecure.example.sieve.provider.DBContentProvider/Passwords/
content://com.withsecure.example.sieve.provider.DBContentProvider/Keys/
```

### Données exposées confirmées

**Requête sur /Passwords :**
```
| _id | service | username | password | email |
```

**Requête sur /Keys/ :**
```
| Password | pin |
```

---

## Recommandations prioritaires

1. **Définir `exported=false`** sur PWList et FileSelectActivity
2. **Ajouter une permission** `READ_KEYS` sur le chemin `/Keys/` du DBContentProvider
3. **Ajouter une permission** sur le chemin `/Passwords` du DBContentProvider
4. **Définir `exported=false`** sur FileBackupProvider
5. **Implémenter une validation d'intent** dans AuthService et CryptoService

---

## Annexes

- Annexe A : Tableau de triage complet (voir triage.csv)
- Annexe B : Captures d'écran des preuves Drozer
- Annexe C : Mapping OWASP MASVS (voir ci-dessous)

### Annexe C — Mapping OWASP MASVS

| ID | Vulnérabilité | Référence MASVS | Description |
|---|---|---|---|
| V1 | PWList exportée sans protection | MSTG-PLATFORM-1 | N'exposer que les composants nécessaires |
| V2 | DBContentProvider /Passwords ouvert | MSTG-STORAGE-2 | Données sensibles sans protection adéquate |
| V3 | DBContentProvider /Keys/ ouvert | MSTG-STORAGE-2 | Clés de chiffrement sans protection |
| V4 | AuthService sans validation | MSTG-PLATFORM-2 | Entrées externes non validées |
| V5 | CryptoService sans permission | MSTG-AUTH-1 | Mécanisme d'authentification insuffisant |
