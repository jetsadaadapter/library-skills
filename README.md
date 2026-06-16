# library-skills

Claude Code skills for AdapterWorks projects.

## Install all skills

```bash
npx skills add https://github.com/adapterworks/library-skills
```

## Install a specific skill

```bash
npx skills add https://github.com/adapterworks/library-skills --skill build-check
npx skills add https://github.com/adapterworks/library-skills --skill cleanup
npx skills add https://github.com/adapterworks/library-skills --skill new-manage-page
npx skills add https://github.com/adapterworks/library-skills --skill security-review
```

## Available Skills

| Skill | Description |
|---|---|
| `build-check` | Run type check and build, report any errors with file+line |
| `cleanup` | Find and remove debug artifacts, temp files, and dead code |
| `new-manage-page` | Scaffold a new manage page (list + create + edit) |
| `security-review` | Run a security review on current branch changes |
