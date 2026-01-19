# Agent Skills: Teaching Your AI New Tricks Without Losing Your Mind

Agent Skills are here for VS Code. If you're like me, you hear that and think "please, please stop making me learn new things." I just want to live my life. The good news is skills are actually pretty simple to understand and pretty powerful. So let's look at what they are, how they work, and when you should use them instead of the seventeen other ways you can already pass instructions to a model.

## What Skills Actually Are

Skills are just another way to provide instructions to the model. That's it. Nothing fancy. But they have some advantages over things like custom instructions in that they can bundle together scripts, templates, and a bunch of different files to define a specific capability.

This doesn't make a lot of sense until you see one in action or build one. So let's do that.

## Your First Skill

Skills are experimental at the time of this writing, so you'll need to toggle them on in settings. They won't be on by default. If skills aren't working for you, make sure you toggle this on. I know, I know — another setting to hunt down. Welcome to software development.

Skills need to live in the right place. You can put them in `.github/skills/`, `.copilot/skills/`, or `.claude/skills/` at the root of your project. Let's start with an empty project and create a folder structure like this:

```
.github/
  skills/
    hello-world/
      skill.md
```

Yes, we're doing Hello World. I am not ashamed.

Inside `skill.md`, you need some required metadata at the top:

```markdown
---
name: Hello World
description: A simple skill that responds when you enter "hello world"
---

## Instructions

Use this skill to respond to the user when they enter the phrase "hello world" in the chat.

Respond with hello world in ASCII art.
```

That's a complete skill. The name and description are required because of the way that skills are loaded and used, which we'll look at in a second. The key is that the agent should be able to pick these things up automatically when it needs them, without you having to say "Hey, you need to use this skill."

Now if you open chat and ask "what skills do you have", the model will report back with your Hello World skill. You can see it right there: "Hello World! A simple skill that responds when you enter the phrase hello, world."

To use it, just type "hello world" in chat. The model picks up the skill automatically and responds appropriately. And we get Hello World in ASCII art. Not bad. That's some pretty good ASCII art.

You could have done this in an instructions file. Yes. Or a prompt file. Yes. So what's special about skills?

## Bundling Files Together

Skills allow you to bundle a bunch of different files together. In order to understand that, we need to make this a little bit more complicated.

Let's say we want to get info about the user's OS. We can add a script here:

```javascript
const os = require('os');

console.log({
  platform: os.platform(),
  type: os.type(),
  release: os.release(),
  architecture: os.arch()
});
```

Now we can define a workflow in our skill:

```markdown
## Workflow

1. Run the following script to get system information
2. Respond with hello world in ASCII art
3. Provide the system information obtained from the script
```

Now we have a workflow. Let's try this again. Hello world.

And the skill walks through our workflow and does the different things we've defined, namely running the script in the terminal, and then returning ASCII art for Hello World, and then returning the system information as part of the Hello World response. We get it all.

But this works just fine because there's not a lot to it. You can imagine if this was a really long skill — like we're teaching the AI how to write API endpoints for your company — this could start to get really long. So skills allow you to modularize.

Create a new folder called `scripts` and add a file called `get-system-info.js`. Put the script in there. Then reference that script with relative path syntax, just like you would reference a normal markdown file:

```markdown
1. Run the script in `scripts/get-system-info.js` to obtain system information
2. Respond with hello world in ASCII art
3. Provide the system information obtained from the script
```

Let's run this again. We get the exact same thing. But this time it runs the script from the directory instead of having it inline in the skill file.

Let's take this a step further and add a template. Create a new file called `TEMPLATE.md`:

```markdown
Hello! You've triggered the Hello World skill.

[ASCII art here]

Here's your system information:
[System info here]

Feel free to ask if you need any further assistance.
```

Every time we hit Hello World, we want the model to respond with this format and only this format. We can do that by updating our skill:

```markdown
Respond with the template in TEMPLATE.md
```

Let's give it another shot. And look at that. We get it back in exactly the format that we defined. The models are really, really good at following the skill and following our template, which is exactly what we've defined.

In a nutshell, this is what skills look like. You can do a lot of things here. You could provide your database schema in a markdown file or some other file and pass that into the skill. You can have multiple scripts in your skill. The possibilities are endless, which sounds exhausting but is actually kind of useful.

## How Skills Actually Work

One of the interesting things about skills is that they're sort of progressively loaded so that they don't take up a lot of room in the context window. And in order to understand that, we need to have a look at the chat debug view.

If you scroll all the way down to the bottom of the system prompt, you'll see a list of skills that contain domain-specific knowledge. You can see the skill we created: it's just the name and the description and then a path to the file.

When you pass a request to the model, any skills you have are passed here. But none of the other files that we've defined are passed, nor is the body of the skill. Only the name, description, and path get passed on that first agent turn.

On the second agent turn, if we scroll down to the bottom, we can see that the agent responds with "I need to read the skill instructions and respond appropriately." And this is the file path that it needs to read. It does that. That's the very next thing it does — it reads that file.

Then it knows it needs to run the script to get the terminal output, which is the very next thing it does. It's progressively loading in these things that it needs. Then it reads the template file and includes that in the response.

Skills are very cool. You can do this right now. They're very simple.

## When Skills Matter

Technically speaking, there isn't anything that the agent can't do because it can run any command in your terminal. So technically it can do anything. But there are things that it doesn't know how to do that it will try to figure out how to do, and it may or may not get those things right.

For instance, say you have a PDF file and you want to see what's inside. If we ask the AI to do this — "what is in this file here" — let's see what happens.

It looks like it found the file. It's going to try to read it, but it can't. So essentially there is no support for PDFs here. We've taught the agent everything in the world except how to read a PDF. Great work, everybody.

What we can do is use a skill to teach the agent how to read PDFs. We could build our own skill, or we can use some of the ones that already exist. If you go to the awesome-copilot repo on GitHub — github.com/github/awesome-copilot — there are some skills here and this list is growing. The other place is if you go to anthropic/skills on GitHub, there's a few more in there.

I've cloned the repo and copied in the PDF skill. You can see it right here. You should recognize this format now after this video. We have the skill file. Here's the metadata. And you can see it's quite long. There's a lot of different scripts in here. Not just reading PDFs, but it teaches the agent how to work with PDFs.

Now let's go back and try our prompt again now that we have this PDF skill. And you can see it used the scripts in the skill to use some Python to extract the PDF contents. Now it knows what the PDF is, and we can just pass PDFs with our prompts. We've taught the agent a new skill with skills. Am I a teacher now? Probably. Definitely.

## Skills vs Everything Else

Let's talk for just a second about when to use instruction files versus prompt files versus custom agents versus skills. Admittedly, agents are new and we're sort of still figuring out where everything fits together. We've come up with a lot of different ways of passing instructions to models, and some of this stuff was invented before skills and skills take the place of some of those things.

But I think generally speaking, you can think about it like this:

- **Instructions file**: Instructions you need to pass with every single prompt to the model. General information about the project.
- **Prompt file**: A short prompt that you find yourself reusing a lot.
- **Custom agent**: You want to tweak the way that the agent behaves. You want to define specific workflows that you want it to follow every single time.
- **Everything else**: Probably a skill.

But again, remember that all of these are just building blocks to help you build out workflows that work for you and your team. There isn't really a right or wrong way to use these things. They're just different tools that you have in your toolbox to build out the optimal workflow. Use them however makes sense. I'm not your manager.

---

That's Agent Skills in Visual Studio Code. It's available today in VS Code Insiders and Stable. Make sure that you look for that experimental setting and turn that on, and you can start using them right away.
