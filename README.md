# playbook

Skill untuk Claude yang mewawancarai kamu soal project, lalu menulis pegangan kerjanya:

- `playbook.md`: area kerja dan foldernya, langkah kerja beserta definisi beres, rules, dan checklist
- `docs/PRD.md`: kebutuhan produk
- khusus aplikasi: wireframe, `docs/system-design.md`, pilihan arsitektur app, dan tech stack
- blok aturan di `CLAUDE.md`, supaya playbook selalu dibaca sebelum bekerja

Untuk project aplikasi, urutannya: Goals → PRD → Wireframe → System design → Arsitektur app → Tech
stack → Playbook final → baru ngoding. Tech stack-nya direkomendasikan Claude, kamu yang memutuskan.
Setiap tahap menunggu persetujuan kamu.

## Pasang di Claude Code

```bash
git clone https://github.com/ell-iothk/playbook-skill.git
mkdir -p ~/.claude/skills
cp -r playbook-skill/playbook ~/.claude/skills/
```

Buka sesi baru, lalu ketik `/playbook` di folder project.

Untuk satu project saja, salin ke `.claude/skills/` di folder project itu.

## Perbarui

```bash
cd playbook-skill
git pull
cp -r playbook ~/.claude/skills/
```

## Isi

| File | Isi |
|------|-----|
| `playbook/SKILL.md` | Alur kerja skill |
| `playbook/references/interview-guide.md` | Pertanyaan wawancara |
| `playbook/references/playbook-template.md` | Template playbook |
| `playbook/references/prd-template.md` | Template PRD |
| `playbook/references/app-design-flow.md` | Alur desain khusus aplikasi |
| `playbook/references/claude-md-block.md` | Blok aturan untuk `CLAUDE.md` |
