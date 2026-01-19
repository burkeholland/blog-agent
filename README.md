# Blog Agent

Custom VS Code agents for generating blog posts from YouTube transcripts in your authentic voice.

## Quick Start

1. Open this folder in VS Code
2. Add 3-5 example blog posts to `voice-examples/`
3. Edit `voice-profile.md` to match your actual voice
4. Drop a transcript in `transcripts/`
5. Open Chat (⌃⌘I) and select the **Blogger** agent
6. Ask it to generate a post from your transcript

## Agents

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **Blogger** | Generate initial draft from transcript | Start here |
| **Voice Polisher** | Refine draft to match your voice | After draft looks structurally good |
| **Reviewer** | Final cringe-check | Before publishing |

## Workflow

```
Transcript → Blogger → Voice Polisher → Reviewer → Publish
            (draft)    (polish)         (review)
```

Each agent has **handoff buttons** that appear after it responds, letting you seamlessly move to the next step.

## Folder Structure

```
blog-agent/
├── .github/
│   └── agents/
│       ├── blogger.agent.md      # Main generation agent
│       ├── voice-polisher.agent.md
│       └── reviewer.agent.md
├── voice-profile.md              # YOUR voice definition
├── voice-examples/               # YOUR example posts (add these!)
├── transcripts/                  # Input transcripts
├── drafts/                       # Generated drafts
└── README.md
```

## Setup Checklist

- [ ] Add 3-5 example blog posts to `voice-examples/`
- [ ] Customize `voice-profile.md` with your actual voice patterns
- [ ] Update the "Banned Phrases" in voice-profile.md with your pet peeves
- [ ] Test with a short transcript first

## Tips

### For best results:
- Clean up auto-generated transcripts before processing
- Include timestamps in long transcripts to help with structure
- Use the handoff workflow rather than starting fresh each time

### If output is too generic:
- Add more/better voice examples
- Be more specific in voice-profile.md about what you DON'T want
- Use Voice Polisher to iterate rather than regenerating

### If output is cringe:
- Your examples might have cringe in them (we all do)
- Add explicit "DO NOT" examples to voice-profile.md
- Use Reviewer agent to catch issues before you see them in prod

## Customization

Feel free to modify the agents! They're just markdown files. Some ideas:
- Add a "Social Post" agent for Twitter/LinkedIn versions
- Create a "Technical Docs" agent with different voice rules
- Add a "Outline Only" agent that stops before drafting

## Original Chat Context

See `chat-history.md` for the original conversation that created this setup.
