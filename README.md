# Instagram Content Generation Agent

A Claude Code agent for generating Instagram content ideas. Fill in your brand details once in `config.md` and start generating content ideas from topics, URLs, or source material.

## Setup

1. Make sure you have [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
2. Clone this repo
3. Fill in `config.md` with your brand details
4. Run `claude` to start the agent

```bash
git clone https://github.com/abelOntrakk/content-generation-agent.git
cd content-generation-agent
# Edit config.md with your brand details
claude
```

The agent will automatically read `CLAUDE.md` for its instructions and `config.md` for your brand context.

## Usage

### Generate ideas from a topic

```bash
claude "Topic: Handling last-minute cancellations"
```

```bash
claude "Something about the awkwardness of chasing clients for payment"
```

### Generate ideas from a URL

```bash
claude "Generate content ideas from this article: https://example.com/pricing-guide"
```

### Generate ideas from a file

Drop source material into the `sources/` folder, then:

```bash
claude "Generate content ideas based on sources/pricing-blog-post.md"
```

### Interactive session

Just run `claude` and have a conversation:

```bash
claude
> Topic: No-shows - give me something controversial that will get comments
> I like idea 2, can you make the hook punchier?
> Save this to outputs
```

### Request specific content types

```bash
claude "Topic: No-shows. Make it a hot take that gets comments."
```

```bash
claude "Topic: Tools every freelancer needs. Make it save-worthy - a checklist format."
```

### Save outputs

```bash
claude "Save these ideas to outputs/no-shows-content.md"
```

## Folder Structure

```
├── CLAUDE.md          # Agent instructions (no need to edit)
├── config.md          # Your brand configuration (edit this)
├── README.md          # This file
├── outputs/           # Generated content ideas
└── sources/           # Source material for reference
```

## Tips

- **Fill in `config.md` first** - the agent needs your brand context to generate relevant ideas
- **Be specific about the angle** if you have one in mind
- **Mention the format** if you want something specific (carousel, reel, etc.)
- **Iterate** - first outputs are starting points, ask for refinements
- **Save good ideas** to the outputs folder for future reference
