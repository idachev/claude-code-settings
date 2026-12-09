# Слетите branch-ове и worktree-та се чистят навреме (Иван, 2026-12-05)

Важи за всеки, който работи тук с Claude Code, и без личните настройки на Иван. Worktree-тата на агентите пълнят
диска.

## Base и дълготрайни branch-ове

<!-- Попълни за repo-то: base branch-а и branch-овете, които никога не се трият. -->
- Base е `<base>` (на `origin`). Слято значи слято в `origin/<base>`.
- Никога не се трият: `<base>`, `<дълготрайни branch-ове, напр. master, main, cloudflare>`, текущият checkout,
  `captain-run-*`, `captain-base-*`.

## Кога

- Worktree за тест или проверка: веднага щом проверката свърши.
- Твоят branch и неговото worktree: веднага след merge в `<base>` и push.
- В края на captain run (неговият `cleanup-run.py`) и преди handoff.
- Чуждите остатъци: в началото на сесия, или когато `.claude/worktrees` има повече от ~10 worktree-та.

## Какво

- Локални branch-ове от `git branch --merged origin/<base>`: `git branch -d` от base checkout-а, никога `-D`.
- Чисти worktree-та под `.claude/worktrees/`, чийто HEAD е в `origin/<base>` (или detached с HEAD в remote branch):
  `git worktree remove`, никога `--force`, първо worktree-то, после branch-ът му, накрая `git worktree prune`.
  <!-- Ако repo-то има submodule-и, `git worktree remove` отказва: опиши тук кога е позволено `--force`. -->

## Никога

- Неслята или непушната работа; worktree с промени.
- Worktree с untracked или ignored файлове, различни от възстановими папки (`node_modules`, `.wrangler`, `dist`):
  `git worktree remove` трие ignored файловете тихо. Провери с
  `git --no-optional-locks status --porcelain --ignored --untracked-files=all` (no-optional-locks не пипа индекса на
  друга сесия) и изброй останалото за Иван.
- Worktree, в което работи процес (`command lsof -d cwd`).
- **Чисто и слято не значи неизползвано:** нов writer worktree стои на върха на base и изглежда слят, затова чужди
  неща, променени през последните 24 h, само се изброяват.
- Заключени worktree-та (Supacode заключва своите) и тези извън `.claude/worktrees` само се изброяват, с размера им.
- В captain run важи неговото R10: чуждите остатъци отиват в `queue.md`.

## Отчет

Един ред: `branches −N, worktrees −M, X GB freed` (`command du -sh .claude/worktrees` преди и след), после всяко
оставено нещо с причината.
