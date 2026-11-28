# TP — Administration Unix

Énoncés, captures d'écran, guides et synthèses des travaux pratiques d'administration Unix, réalisés sur une machine Red Hat Enterprise Linux avec VMware.

## Travaux pratiques

| Dossier | Thème | Documents disponibles |
| --- | --- | --- |
| [TPN2](TPN2/) | Configuration de GRUB2 | Énoncé et captures des manipulations |
| [TPN3](TPN3/) | Cibles systemd, services et journalisation avec journalctl | Énoncé et synthèse dans `synthese/` |
| [TPN4](TPN4/) | Gestion des paquetages avec RPM/DNF et création d'un dépôt local | Énoncé, guide expliqué pour RHEL 9 et synthèse |
| [TPN5](TPN5/) | Intégration dans les réseaux | Énoncé et dossier prévu pour les captures |
| [synthese](synthese/) | Supports de révision | Documents PDF, dont les synthèses des TP3 et TP4 |

## Organisation

```text
TP_admin_unix/
├── README.md
├── synthese/
│   ├── DOC-20251027-WA0001_251027_070929.pdf
│   ├── Synthese_TP3_Systemd_Services_Journalctl.pdf
│   └── Synthese_TP4_Gestion_des_Paquetages.pdf
├── TPN2/
│   ├── TP2- Configuration Grub2-V3_261019_105344.pdf
│   └── screenshots/
├── TPN3/
│   ├── TP3- Configuration cibles-services-journalctl_251027_032527.pdf
│   ├── compte_rendu/
│   └── screenshots/
├── TPN4/
│   ├── TP4-Gestion des paquetages.pdf
│   ├── compte_rendu/
│   │   └── TP4_Guide_explique_RHEL9.docx
│   └── screenshots/
└── TPN5/
    ├── TP5-intégration dans les réseaux.pdf
    └── screenshots/
```

Les dossiers réservés aux captures et aux comptes rendus peuvent être encore vides. Git ne conserve pas les dossiers vides sans fichier de suivi, comme `.gitkeep`.

## Accès rapide

- [Énoncé du TP2 — GRUB2](<TPN2/TP2- Configuration Grub2-V3_261019_105344.pdf>)
- [Énoncé du TP3 — systemd](<TPN3/TP3- Configuration cibles-services-journalctl_251027_032527.pdf>)
- [Énoncé du TP4 — Gestion des paquetages](<TPN4/TP4-Gestion des paquetages.pdf>)
- [Guide expliqué du TP4 — RHEL 9 (Word)](TPN4/compte_rendu/TP4_Guide_explique_RHEL9.docx)
- [Énoncé du TP5 — Intégration dans les réseaux](<TPN5/TP5-intégration dans les réseaux.pdf>)
- [Synthèse du TP3 — Systemd, services et journalctl](synthese/Synthese_TP3_Systemd_Services_Journalctl.pdf)
- [Synthèse du TP4 — Gestion des paquetages](synthese/Synthese_TP4_Gestion_des_Paquetages.pdf)

## Ajouter des fichiers

- **Énoncé** : placer le PDF directement dans le dossier du TP concerné.
- **Captures** : utiliser `TPN*/screenshots/`, avec des noms descriptifs et numérotés.
- **Compte rendu** : utiliser ou créer `TPN*/compte_rendu/` pour les documents PDF, DOCX ou Markdown.
- **Scripts et corrections** : les placer dans le dossier du TP concerné.
- **Synthèses de révision** : les regrouper dans `synthese/`.

Les guides et synthèses servent de supports d'apprentissage ; les comptes rendus doivent présenter les résultats réellement obtenus sur la machine.

## Publier les modifications

Ouvrir PowerShell et exécuter :

```powershell
cd "$HOME\Desktop\TP_admin_unix"
git status
git add .
git diff --cached --stat
git commit -m "Mise à jour des documents et captures des TP Unix"
git push
```

Vérifier les fichiers sélectionnés et adapter le message du commit au contenu ajouté. Pour un nouveau TP, créer son dossier puis mettre à jour le tableau et l'arborescence de ce README.
