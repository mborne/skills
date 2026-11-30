# skills

Collection d'[Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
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
| [md-quality](skills/md-quality/README.md) | Qualité et revue d'une documentation Markdown (README, `docs/`, MkDocs...) : une page = un rôle, métadonnées, concision, maillage, sans duplication ; grille, script de mesures et rapport de revue. |

## Installation

### Vercel Skills CLI (recommandé)

```bash
# Installer toutes les skills
npx skills add mborne/skills

# Installer une skill spécifique
npx skills add mborne/skills --skill marp-geodata
```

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

Copier (ou lier) le dossier de la skill dans `~/.claude/skills/` (skills
personnelles) ou `.claude/skills/` d'un projet :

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
