# 🛡️ tlv-lab : sécurité mémoire en C

![Langage](https://img.shields.io/badge/langage-C11-0F4C81)
![Plateforme](https://img.shields.io/badge/plateforme-Kali%20Linux%20x86--64-557C94)
![Build](https://img.shields.io/badge/build-GNU%20Make-6D4C41)
![Contexte](https://img.shields.io/badge/projet-fin%20de%20module-1B7F4B)

> Analyse d’un parseur de protocole TLV sous Linux : du débordement de pile à la version sécurisée.

**Auteur :** SAHIB Moad, élève ingénieur en génie informatique
**Établissement :** École Supérieure Mohammed VI d’Ingénieurs en Sciences de la Santé (UM6SS, Dakhla)
**Module :** Systèmes d’exploitation et architecture des ordinateurs, 2026–2027

[![LinkedIn](https://img.shields.io/badge/LinkedIn-SAHIB%20Moad-0A66C2)](https://www.linkedin.com/in/VOTRE-IDENTIFIANT)

---

## 📌 Sommaire

- [Présentation](#-présentation)
- [Format du protocole](#-format-du-protocole)
- [Organisation du projet](#-organisation-du-projet)
- [Installation et utilisation](#-installation-et-utilisation)
- [Résultats](#-résultats)
- [Performances](#-performances)
- [Compétences mobilisées](#-compétences-mobilisées)
- [Rapport](#-rapport)
- [Avertissement](#️-avertissement)

## 🎯 Présentation

`tlv-lab` est un laboratoire pédagogique consacré à la sécurité mémoire. Un protocole binaire **Type–Longueur–Valeur** est analysé par deux implémentations :

| Analyseur | Rôle |
|---|---|
| `vuln_parse` | volontairement vulnérable, pour observer et comprendre le défaut |
| `safe_parse` | sécurisé, valide les données avant de les utiliser |

```mermaid
flowchart LR
    A[Trame TLV] --> B[vuln_parse]
    B --> C[Analyse : GDB, objdump, sanitizers]
    C --> D[safe_parse]
    D --> E[Tests et mesures]
```

## 📦 Format du protocole

Un en-tête de 6 octets, suivi des champs TLV. Les entiers sont en **gros-boutiste**.

| Élément | Taille | Valeur |
|---|---|---|
| Signature | 2 octets | `TL` (`0x54 0x4C`) |
| Version | 1 octet | `0x01` |
| Réservé | 1 octet | `0x00` |
| Longueur de la charge utile | 2 octets | variable |
| Champ : type | 1 octet | `0x01` texte, `0x02` nombre |
| Champ : longueur | 2 octets | variable |
| Champ : valeur | variable | données |

Exemple de trame valide (18 octets), contenant le texte `Hi` et le nombre `42` :

```text
54 4C 01 00 00 0C | 01 00 02 48 69 | 02 00 04 00 00 00 2A
     en-tête      |   TEXT "Hi"    |      NUMBER 42
```

## 🗂 Organisation du projet

```text
tlv-lab/
├── include/        # proto.h, parsers.h
├── src/            # programme principal et analyseurs
├── tests/          # test_proto.c
├── scripts/        # check_env.sh, run_step5.sh, ...
├── data/           # trames synthétiques générées
├── benchmarks/     # mesures de performance
├── docs/preuves/   # sorties enregistrées à chaque étape
├── rapport/        # rapport LaTeX
└── Makefile
```

## ⚙️ Installation et utilisation

### Prérequis

Une **machine virtuelle** Linux x86-64. Environnement utilisé : Kali Rolling, GCC 16.2.0, GNU Make 4.4.1, GDB 18.1, Valgrind 3.27.1.

```bash
sudo apt update
sudo apt install build-essential gdb valgrind binutils
```

### Construction et exécution

```bash
# Vérifier l'environnement, compiler et inspecter
make check-env
make clean && make all
make run
make inspect

# Tester la spécification du protocole
mkdir -p build
gcc -std=c11 -Wall -Wextra -Wpedantic -Werror -Iinclude \
    tests/test_proto.c -o build/test_proto && ./build/test_proto

# Générer et analyser les trames
make step3
./build/vuln_weak gen data
./build/vuln_weak parse data/valid.tlv

# Ajouter la variante avec canary seul
make step4

# Valider la version sécurisée
bash scripts/run_step5.sh
```

### Profils de compilation

| Profil | Options principales | Usage |
|---|---|---|
| `weak` | `-O0 -fno-stack-protector -no-pie` | observation en VM |
| `canary` | `-O0 -fstack-protector-strong -no-pie` | isoler l’effet du canary |
| `hard` | `-O2`, canary, `FORTIFY_SOURCE=2`, PIE, RELRO complet | version durcie |

## 📊 Résultats

### Réaction aux trames hostiles (`vuln_parse`)

| Variante | `long_text.tlv` | `wrap.tlv` |
|---|---|---|
| `vuln_weak` | `SIGSEGV` (139) | `SIGSEGV` (139) |
| `vuln_canary` | *stack smashing detected* (134) | `SIGSEGV` (139) |
| `vuln_hard` | *buffer overflow detected* (134) | *buffer overflow detected* (134) |

**Analyse GDB :** le tampon local fait 64 octets et l’adresse de retour se trouve **88 octets** après son début. La trame `long_text.tlv` fournit 100 octets, ce qui l’écrase.

![Session GDB](rapport/images/17_gdb.png)

### Version sécurisée (`safe_parse`)

| Trame | Statut | Résultat |
|---|---|---|
| `valid.tlv` | 0 | acceptée |
| `bad_magic.tlv` | 3 | signature rejetée |
| `long_text.tlv` | 5 | longueur rejetée |
| `wrap.tlv` | 2 | trame tronquée rejetée |

## ⚡ Performances

Moyenne sur 20 exécutions, avec un lot d’environ 900 000 octets.

| Variante | Temps moyen (ms) | Taille (octets) |
|---|---:|---:|
| `vuln_weak` | 3,648 | 23 416 |
| `safe_weak` | 3,865 | 23 432 |
| `vuln_hard` | 4,423 | 16 888 |
| `safe_hard` | 3,883 | 16 800 |
| `vuln_asan` | 12,486 | 71 408 |
| `safe_asan` | 12,799 | 71 008 |

> Ces mesures sont réalisées dans une VM, sans écart-type : les écarts de quelques dixièmes de milliseconde ne sont pas significatifs.

## 🧠 Compétences mobilisées

- **Systèmes :** processus, mémoire virtuelle, signaux, scripts shell
- **Architecture :** pile, registres, convention d’appel x86-64, boutisme
- **Développement :** C11, Makefile, tests unitaires
- **Sécurité :** programmation défensive, PIE/ASLR, canary, RELRO, FORTIFY, sanitizers

## 📄 Rapport

Le rapport détaillé est disponible en PDF : [`rapport/rapport_SAHIB_Moad.pdf`](rapport/rapport_SAHIB_Moad.pdf). Les sources LaTeX se trouvent dans le même dossier (`main.tex`).

## ⚠️ Avertissement

Ce dépôt contient du **code volontairement vulnérable**, à but strictement pédagogique et défensif. Exécutez-le uniquement dans une machine virtuelle isolée. Ne réutilisez pas `vuln_parser.c` dans un autre logiciel.

---

⭐ Si ce projet vous a été utile, n’hésitez pas à laisser une étoile ou à me contacter sur [LinkedIn](https://www.linkedin.com/in/VOTRE-IDENTIFIANT).
