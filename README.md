# Skills Claude Code : `/ceo` et `/bande-organisee`

Deux skills pour [Claude Code](https://claude.com/claude-code) qui permettent à une session d'orchestrer d'autres sous-agents au lieu de tout faire elle-même.

| Skill | À utiliser quand | Structure |
|---|---|---|
| **`/ceo`** | gros chantier à plusieurs dossiers indépendants | CEO → managers → exécutants (deux niveaux de délégation) |
| **`/bande-organisee`** | projet de code de taille moyenne (dashboard, site, scripts) | orchestrateur → codeurs → vérificateurs → auditeur sécurité → avis aveugle |

Les deux sont écrits en français. Chaque fichier contient aussi une section « Leçons » avec les pièges découverts à l'usage.

## Installer

Copie chaque dossier dans ton dossier de skills Claude Code :

```bash
git clone https://github.com/Charly-Clauder/skills-ceo-bande-organisee.git
mkdir -p ~/.claude/skills
cp -r skills-ceo-bande-organisee/ceo skills-ceo-bande-organisee/bande-organisee ~/.claude/skills/
```

Relance Claude Code, puis écris `/ceo` ou `/bande-organisee` suivi de ton objectif.

## À adapter

- Le tableau des modèles dans `ceo` (GLM, DeepSeek) est un exemple : remplace-le par les modèles auxquels tu as accès.
- `bande-organisee` peut s'appuyer sur un skill de type `subagent-driven-development` et un skill de sécurité si tu en as; sinon applique les mêmes principes à la main.
