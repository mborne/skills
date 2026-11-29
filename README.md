# skills

Collection d'[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
pour Claude Code / Claude.

> [!WARNING]
> **Dépôt expérimental.** Ces skills sont en cours d'élaboration : leur
> contenu, leur structure et leur nom peuvent changer sans préavis. Elles ne
> constituent pas des outils officiels de Géodata Paris, de l'IGN ou de tout
> autre organisme cité.

> [!CAUTION]
> **Contenu généré par IA.** Le contenu de ce dépôt (skills, thèmes, scripts,
> documentation) a été produit en grande partie avec l'assistance d'une IA
> (Claude Code) puis relu. Il peut contenir des erreurs ou des
> interprétations approximatives des chartes et documents sources : vérifiez
> les résultats avant toute diffusion et référez-vous toujours aux documents
> officiels.

| Skill | Description |
| --- | --- |
| [marp-geodata](skills/marp-geodata/README.md) | Présentations [Marp](https://marp.app/) conformes à la [charte graphique de Géodata Paris](https://geodata-paris.fr/fr/charte-graphique-et-outils) (thème `geodata` + règles d'écriture de la marque). |
| [uv-pytorch-cuda](skills/uv-pytorch-cuda/README.md) | Projets [uv](https://docs.astral.sh/uv/) installant PyTorch sur GPU CUDA (index `download.pytorch.org` explicite, `tool.uv.sources`, variantes CPU/ROCm/XPU), d'après [Using uv with PyTorch](https://docs.astral.sh/uv/guides/integration/pytorch/). |
| [docs-quality](skills/docs-quality/README.md) | Référentiel qualité d'une documentation Markdown (MkDocs, Zensical) : une page = un rôle selon son type, concision, maillage, absence de duplication, métadonnées, avec grille de revue et script de mesures (`.docs-quality.yml`). |
| [docs-review](skills/docs-review/README.md) | Revue d'une rubrique ou d'un thème de documentation s'appuyant sur `docs-quality` : périmètre, mesures, contrôle page par page, doublons, rapport de constats et lots de corrections. |

## Installation

### Vercel Skills CLI (recommandé)

```bash
# Installer toutes les skills
npx skills add mborne/skills

# Installer une skill spécifique
npx skills add mborne/skills --skill marp-geodata
```

> Tant que le dépôt est privé, l'installation nécessite un accès Git
> authentifié à `github.com/mborne/skills`.

### Claude Code

```bash
npx skills add mborne/skills -a claude-code
```

Alternative via la marketplace de plugins Claude Code :

```text
/plugin marketplace add mborne/skills
/plugin install mborne-skills@mborne-skills
```

### OpenCode

```bash
npx skills add mborne/skills -a opencode
```

### Manuelle

Copier (ou lier) le dossier du skill dans `~/.claude/skills/` (skills
personnels) ou `.claude/skills/` d'un projet :

```bash
git clone git@github.com:mborne/skills.git
ln -s "$PWD/skills/skills/marp-geodata" ~/.claude/skills/marp-geodata
```

## Licence

Le code et la documentation de ce dépôt sont distribués sous licence
[MIT](LICENSE).

Cette licence **ne s'applique pas** aux logos et marques de tiers
(notamment `skills/marp-geodata/assets/geodata-paris-logo-*.png`, également
embarqués dans `skills/marp-geodata/theme/geodata.css`), qui restent la
propriété de leurs détenteurs et dont l'usage est soumis à leurs règles
(voir la [charte graphique de Géodata Paris](https://geodata-paris.fr/fr/charte-graphique-et-outils)).
