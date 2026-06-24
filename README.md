# 🧠 Skywork Skills Hub

> Hub central de todos os repositórios de skills do agente **Hermes** (Victor-F-M-A-R).
> Cada skill é um submodule Git apontando para seu repositório individual.

## 📦 Skills disponíveis (18)

| # | Skill | Categoria | Repo |
|---|-------|-----------|------|
| 1 | `animations` | Frontend | [→](https://github.com/Victor-F-M-A-R/skywork-skill-animations) |
| 2 | `architecture-designer` | Backend/Arch | [→](https://github.com/Victor-F-M-A-R/skywork-skill-architecture-designer) |
| 3 | `artifacts-builder` | Frontend | [→](https://github.com/Victor-F-M-A-R/skywork-skill-artifacts-builder) |
| 4 | `content_marketing` | Marketing | [→](https://github.com/Victor-F-M-A-R/skywork-skill-content_marketing) |
| 5 | `create-prd` | Produto | [→](https://github.com/Victor-F-M-A-R/skywork-skill-create-prd) |
| 6 | `ds` | Data Science | [→](https://github.com/Victor-F-M-A-R/skywork-skill-ds) |
| 7 | `extract-design` | Design | [→](https://github.com/Victor-F-M-A-R/skywork-skill-extract-design) |
| 8 | `frontend-design` | Frontend | [→](https://github.com/Victor-F-M-A-R/skywork-skill-frontend-design) |
| 9 | `marketing-psychology` | Marketing | [→](https://github.com/Victor-F-M-A-R/skywork-skill-marketing-psychology) |
| 10 | `short-drama-writer` | Escrita | [→](https://github.com/Victor-F-M-A-R/skywork-skill-short-drama-writer) |
| 11 | `stock-market-industry-analyst-and-predictor` | Finanças | [→](https://github.com/Victor-F-M-A-R/skywork-skill-stock-market-industry-analyst-and-predictor) |
| 12 | `template-based-apa-professional-paper` | Documentos | [→](https://github.com/Victor-F-M-A-R/skywork-skill-template-based-apa-professional-paper) |
| 13 | `template-based-business-analysis-report` | Documentos | [→](https://github.com/Victor-F-M-A-R/skywork-skill-template-based-business-analysis-report) |
| 14 | `template-based-competitive-analysis` | Documentos | [→](https://github.com/Victor-F-M-A-R/skywork-skill-template-based-competitive-analysis) |
| 15 | `template-based-general-service-agreement` | Documentos | [→](https://github.com/Victor-F-M-A-R/skywork-skill-template-based-general-service-agreement) |
| 16 | `web-design-engineer` | Frontend | [→](https://github.com/Victor-F-M-A-R/skywork-skill-web-design-engineer) |
| 17 | `youtube-watcher` | Utilidades | [→](https://github.com/Victor-F-M-A-R/skywork-skill-youtube-watcher) |
| 18 | `skill-repo-manager` | Gestão | [→](https://github.com/Victor-F-M-A-R/skywork-skill-skill-repo-manager) |

## 🚀 Setup local (clonar tudo)

```bash
git clone --recurse-submodules https://github.com/Victor-F-M-A-R/skywork-skills-hub.git
cd skywork-skills-hub
```

Ou se já clonou sem submodules:
```bash
git submodule update --init --recursive
```

## 🔄 Atualizar todos os submodules

```bash
git submodule update --remote --merge
git add .
git commit -m "chore: sync submodules $(date +%Y-%m-%d)"
git push
```

## 🔍 Verificar status

```bash
# Ver status de cada submodule
git submodule status

# Ver quais estão atrás do remote
git submodule foreach 'git fetch -q && \
  BEHIND=$(git rev-list HEAD..origin/main --count 2>/dev/null || echo 0); \
  [ "$BEHIND" -gt 0 ] && echo "⚠️  $name: $BEHIND commit(s) atrás" || echo "✅ $name"'
```

## ⚙️ GitHub Actions

Sincronização automática toda **segunda-feira às 6h** via `.github/workflows/sync-skills.yml`.

Para disparar manualmente: **Actions → Sync All Skills → Run workflow**

## 📋 Manutenção

Gerenciado pela skill `skill-repo-manager`. Para auditar compatibilidade Hermes:
```bash
cd skills/skill-repo-manager
python3 scripts/audit_hermes.py --all
```

---
*Hub gerado automaticamente em 2026-06-24. Mantido pelo agente Hermes.*
