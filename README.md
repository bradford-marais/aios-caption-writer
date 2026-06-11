# Caption Writer — AI Content OS

Writes one high-performing Instagram caption that pairs with your video or script, modeled on real viral captions in your niche and matched to your brand voice. Current version: **v4.2**.

## Update your workspace

**Easiest:** open Claude Code inside your AI Content OS workspace and paste:

> Update my caption-writer skill: replace the contents of `.claude/skills/caption-writer` with the latest files from https://github.com/bradford-marais/aios-caption-writer

**Or from the terminal**, inside your workspace folder:

```bash
rm -rf .claude/skills/caption-writer
git clone --depth 1 https://github.com/bradford-marais/aios-caption-writer.git .claude/skills/caption-writer
rm -rf .claude/skills/caption-writer/.git
```

Restart Claude Code after updating. Run `/caption-writer` to use it.
