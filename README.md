> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/domain-modeler)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/domain-modeler/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 📖 domain-modeler

**Glossary, aggregates, bounded contexts and events grounded in your code's real names; flags synonym drift. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/domain-modeler)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/domain-modeler?style=social)](https://github.com/milad-ahmd/domain-modeler)
![Category](https://img.shields.io/badge/category-Backend%20%26%20Data-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/domain-modeler/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- domain-modeler
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/domain-modeler /tmp/domain-modeler
mkdir -p ~/.claude/skills && cp -r /tmp/domain-modeler/skills/domain-modeler ~/.claude/skills/
```

**Per project:** copy `skills/domain-modeler` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/domain-modeler/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Help me get the domain model right before we build subscriptions
We call the same person customer, client and user, pick one name
```

The full workflow, rules and output format are in [`SKILL.md`](skills/domain-modeler/SKILL.md).

## 🔎 Sample output

`domain_terms.py` is plain Python 3 with no dependencies and only reads code. Real output on the small multi-language shop that ships with it:

```text
$ python3 domain_terms.py shop/

domain_terms: 28 terms from 40 declarations in 9 files under fixtures/shop
Candidates from names only; the code cannot say what a name means. Confirm with the user.

Terms (declarations, files mentioning, kinds, where)
  order                      4    4  class×2 struct×1 table×1     checkout/models.py:20, checkout/models.py:26, db/001_init.sql:2
  pending                    3    4  enum-member×3                checkout/cart.ts:13, checkout/models.py:11, db/001_init.sql:3
  customer                   3    2  class×1 table×2              checkout/models.py:4, checkout/models.py:7, db/001_init.sql:1
  paid                       2    2  enum-member×2                checkout/models.py:12, db/001_init.sql:3
  invoice                    2    1  class×1 table×1              billing/Invoice.cs:4, billing/Invoice.cs:3
  member                     2    1  enum-member×1 model×1        prisma/schema.prisma:1, prisma/schema.prisma:8
  order status               2    1  enum×2                       checkout/models.py:10, db/001_init.sql:3
  voided                     2    1  enum-member×2                billing/ClientAccount.java:10, checkout/cart.ts:14
  client account             1    2  class×1                      billing/ClientAccount.java:3
  address                    1    1  class×1                      checkout/models.py:35
  adress                     1    1  class×1                      accounts/user.rb:5
  canceled                   1    1  enum-member×1                db/001_init.sql:3
  cancelled                  1    1  enum-member×1                checkout/models.py:13
  cart                       1    1  class×1                      checkout/cart.ts:8
  cart item                  1    1  interface×1                  checkout/cart.ts:3
  draft                      1    1  enum-member×1                billing/ClientAccount.java:8
  invoice status             1    1  enum×1                       billing/ClientAccount.java:7
  issued                     1    1  enum-member×1                billing/ClientAccount.java:9
…
```

The agent turns this into a GLOSSARY.md and a domain doc with you; `domain_terms.py --glossary GLOSSARY.md` then fails CI (exit 1) when new code uses a name the glossary says to avoid.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
