# Правила совместной работы (Antigravity и OpenCode)

- Перед началом любых правок или анализа по этому проекту выполни автосинхронизацию:
  - Antigravity (`/home/vova/Проекты/vladimir-thumbnails`, ветка `main`): `git fetch origin && git pull --ff-only origin main`.
  - OpenCode (`/home/vova/Проекты/vladimir-thumbnails-opencode`, ветка `opencode/work`): `git fetch origin && git rebase origin/main`.
- Прочитай `HANDOFF.md` в корне репозитория — там актуальная память о рассылке, GA4, Search Console и сторожах.
- **Рассылка:** в один момент отправляет только один агент; перед отправкой каждого письма перечитывай статус строки в Google Таблице.
- После завершённых правок в репозитории закоммить изменения, запушь в `origin/main` (OpenCode — через `opencode/work` -> `main`) и коротко зафиксируй итог в `HANDOFF.md`.
- Секреты (токены, ключи ботов, JSON-учётки) не коммить в git — они лежат в `~/.config/yt-thumbnails/secrets/`.
