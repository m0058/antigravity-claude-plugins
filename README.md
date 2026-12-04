# Antigravity Claude Plugins

Curated & converted Antigravity Plugins based on the open-source Claude skills from [Claude 42 個外掛安裝清單](https://jasonxtsai.github.io/pages/jason/claude-42-plugins.html).

> 📖 **繁體中文完整外掛清單、功用說明與實戰舉例**：請直接閱讀 [**GUIDE.zh-TW.md**](./GUIDE.zh-TW.md)（包含 12 大模組教學、4 套跨外掛組合技，以及全部 **161 個 Skills ＋ 9 個 Agents** 速查清冊）。

Organized into 3 thematic Antigravity plugins so each category can be enabled or disabled independently:

## Plugins Included

| Plugin | Skills | Agents | Upstream Repositories |
| --- | ---: | ---: | --- |
| [`plugins/claude-dev-workflows`](./plugins/claude-dev-workflows) | 100 | 3 | [obra/superpowers](https://github.com/obra/superpowers), [garrytan/gstack](https://github.com/garrytan/gstack), [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman), [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| [`plugins/claude-design-animation`](./plugins/claude-design-animation) | 59 | 6 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [pbakaus/impeccable](https://github.com/pbakaus/impeccable), [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), [emilkowalski/skills](https://github.com/emilkowalski/skills), [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| [`plugins/claude-research-writing`](./plugins/claude-research-writing) | 2 | 0 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill), [blader/humanizer](https://github.com/blader/humanizer) |

## Installation in Antigravity

Copy any or all folders under `plugins/` into your Antigravity plugins directory (`~/.gemini/config/plugins/`):

```powershell
# Windows PowerShell
Copy-Item -Recurse -Force .\plugins\* "$env:USERPROFILE\.gemini\config\plugins\"
```

```bash
# macOS / Linux
cp -r ./plugins/* ~/.gemini/config/plugins/
```

Antigravity automatically discovers plugins in `~/.gemini/config/plugins/` and loads their skills and agents on the next turn.

## Attribution & Licenses

All skills and agents remain the property and license of their respective upstream open-source authors listed above.
