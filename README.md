# LAB-17-Cracker-OWASP-Uncrackable-Android-Level-3
markdown_content = """# LAB-17 : Cracker OWASP Uncrackable Android Level 3 (Analyse Statique)

> **Avertissement de sécurité :** Ce lab est réalisé dans un environnement de test contrôlé à des fins strictement pédagogiques. L'application cible est le challenge OWASP UnCrackable App for Android Level 3.

## 📝 Contexte et Objectifs

Ce lab aborde le **niveau 3** du challenge OWASP UnCrackable. L'application demande un mot de passe secret, et notre mission est de le retrouver sans l'avoir jamais eu, **uniquement par analyse statique** du code Java et de la bibliothèque native (C/C++).

La difficulté majeure par rapport aux niveaux précédents réside dans l'architecture de la sécurité : la logique de vérification n'est plus écrite en Java. Elle est enfouie dans du code natif compilé, avec une couche d'obfuscation (brouillage) du flux de contrôle.

Nous allons méthodiquement :
1. Analyser la couche Java avec **JADX**.
2. Rétro-ingénierier (Reverse Engineering) la couche native avec **Ghidra**.
3. Reconstruire les données en corrigeant l'**Endianness** (boutisme).
4. Déchiffrer le flag final avec **CyberChef**.

---

## 🛠️ Outils et Environnement

| Élément | Spécification / Détail |
| :--- | :--- |
| **Cible** | OWASP UnCrackable Level 3 (`sg.vantagepoint.uncrackable3`) |
| **Architecture** | ARM (Little Endian) |
| **Analyse Java** | JADX (Décompilateur APK) |
| **Analyse Native** | Ghidra (Désassembleur et Décompilateur C/C++) |
| **Déchiffrement**| CyberChef (Outil de manipulation de données) |

---

## 🚀 Guide Opérationnel Étape par Étape

### Étape 1 — Analyser la couche Java avec JADX
On commence par ouvrir l'APK dans JADX pour lire le code Java décompilé. 
*Première observation :* l'application délègue la vérification du mot de passe à une bibliothèque native (`libfoo.so`). Elle ne fait pas le travail elle-même.

En explorant la classe `MainActivity`, nous découvrons une chaîne de caractères statique très intéressante :
