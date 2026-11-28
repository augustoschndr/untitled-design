# untitled-design

Shared design taste for every untitledfolderr.co folder: the method, the quality bar and the review. Each folder keeps its own brand.

| Path | What it holds |
| --- | --- |
| `plugins/untitled-taste/` | Our skill: shared principles and the review order |
| `taste/principles.md` | The bar in plain words |
| `taste/voice.md` | Copy rules |
| `taste/references/` | General references (product, sites, mobile, brand) and `screens/` |
| `skills.md` | Vetted third-party design skills, with source and version |
| `tooling/` | General agent tools and their status |
| `tooling/reference-board/` | The default references board for every project |
| `packages/` | Later: tokens and ui, once a second folder needs them |

## Use it in a folder's repo
Add to that repo's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "untitled-design": { "source": { "source": "github", "repo": "augustoschndr/untitled-design" } }
  },
  "enabledPlugins": { "untitled-taste@untitled-design": true }
}
```

## Rule
Nothing here names a folder's colors, fonts or logo. Brand lives in each folder.
