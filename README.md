# project-docs

Claude Code plugin: writes, updates and rewrites project documentation in any repository. It covers READMEs, architecture notes, runbooks and module descriptions. Reports are in Russian. Documents use the language of the project.

| Mode | What it does |
|---|---|
| `write <topic>` | Writes a new document from the code |
| `update [file \| folder \| branch \| MR number]` | Checks a document against the code and fixes what is out of date. For a branch or MR, it first finds the documents the diff affects |
| `rewrite <file \| folder>` | Makes the text clearer. The facts do not change |

The skill takes facts from the code, configs and scripts, not from the old text. It marks anything it cannot check as `[уточнить]` and asks the author.

The skill changes document text only. It does not change code, commit without a request, or send project content to outside services. It does not rewrite standards, contracts or one-off audit reports.

## Install

In Claude Code:

```
/plugin marketplace add hhaakkimm/project-docs
/plugin install project-docs@project-docs
```

Then run, for example:

```
/project-docs:project-docs write "architecture of the billing module"
/project-docs:project-docs update README.md
/project-docs:project-docs rewrite docs/
```

Or just say «напиши документацию» / «обнови README» / «перепиши доки».

Update: `/plugin marketplace update project-docs`.

## Optional

The skill passes the final text through the `ste80-humanizer` skill if you have it. Without it, the skill rewrites the text by hand with the same rules and says so in the report.

Per-project profiles: put `skills/project-docs/profiles/<part-of-git-remote-url>.md` in the plugin folder. Step 0 reads it when `origin` matches. The repository includes one profile, `kassa.md`.

## License

Not set yet. Add a `LICENSE` file and check the source licenses in `skills/project-docs/NOTICE.md` before you publish. `profiles/kassa.md` holds internal file names and a tracker task number, so remove it from a public copy.
