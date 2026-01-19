# Chat History: Blog Agent Setup

*January 14, 2026*

This is the conversation that led to creating this blog agent setup. Use it to restore context when continuing work on this project.

---

## User's Original Request

> I would like to create an app, or script or something that can take in a youtube transcript from a video I create and generate a blog post that is written in my voice. I have many blog posts I can use as an example. I need to be able to steer the output to a degree and make sure that it's not terribly cringy as my style tends to be very sarcastic and I find LLMs are only so-so with that. What would you recommend as solution here?

## Initial Recommendation: Multi-Stage Pipeline

The key insight was that LLMs tend to "average out" personality when given too much to do at once. Sarcasm especially gets lost or becomes forced/cringe.

### Proposed Architecture

```
YouTube Transcript → Structure Extraction → Draft Generation → Voice Polish → Human Review
```

**Stage 1: Structure Extraction**
- Extract key points, arguments, and flow from the transcript
- Purely factual - no personality yet
- Output: Outline with main points

**Stage 2: Draft Generation**  
- Generate a straightforward blog post from the outline
- Include example posts as few-shot examples
- Focus on substance, not style

**Stage 3: Voice Polish (the tricky part)**
- Separate pass specifically for injecting voice
- Key insight: **Don't ask the LLM to "be sarcastic"** - instead, show it examples of YOUR sarcasm and ask it to match that pattern

**Stage 4: Human Review**
- Review and tweak before publishing
- Goal isn't 100% automation - it's 80% of the work done well

### Tactics for the Sarcasm Problem

1. **Explicit Voice Guide**: Create a document describing voice with specific examples
2. **Negative Examples**: Show what you DON'T sound like (the cringe stuff)
3. **Sarcasm Injection Points**: Mark where sarcasm *could* go, then inject actual lines

## User Follow-up

> Could we do it with a custom agent in VS Code or an agent skill?

## Research: VS Code AI Extensibility

Looked up VS Code documentation and found multiple options:

1. **Chat Participants** (now legacy concept)
2. **Language Model Tools** - for agent mode
3. **MCP Servers** - for portable tools
4. **Custom Agents** - markdown-based configuration ← **Winner**

## Final Solution: Custom Agents

Custom agents are `.agent.md` files that define:
- Instructions for the AI
- Available tools
- Handoffs to other agents (for workflows)

### Benefits Over Extension Approach

| Aspect | Custom Agent | Extension |
|--------|-------------|-----------|
| Setup time | 5 minutes | Hours |
| Iteration | Edit markdown, instant | Rebuild, reload |
| Shareable | Copy file to repo | Publish to marketplace |
| Tools | Use existing MCP/tools | Build your own |

## What Was Created

### Agents (in `.github/agents/`)

1. **blogger.agent.md** - Main transcript→blog agent
2. **voice-polisher.agent.md** - Voice refinement with handoff
3. **reviewer.agent.md** - Final cringe check

### Supporting Files

- **voice-profile.md** - Voice guide (customize this!)
- **voice-examples/** - Add your example posts here
- **transcripts/** - Drop input transcripts here
- **drafts/** - Generated posts saved here

## Next Steps

1. Add 3-5 of your best blog posts to `voice-examples/`
2. Customize `voice-profile.md` to match YOUR voice
3. Test with a short transcript
4. Iterate on the agents based on results

## Key Documentation References

- [Custom Agents in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
- [MCP Developer Guide](https://code.visualstudio.com/api/extension-guides/ai/mcp)
- [AI Extensibility Overview](https://code.visualstudio.com/api/extension-guides/ai/ai-extensibility-overview)

---

## Tips for Future Sessions

When continuing this work, you might want to:

- "I added example posts, refine the voice profile based on them"
- "The blogger agent is being too formal, update it"
- "Create a new agent for LinkedIn posts"
- "The handoff workflow isn't working well, can we adjust it?"

The agents are just markdown - feel free to edit them directly or ask for help refining them.
