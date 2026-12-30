# Design agent team

Six AI agents that research, design, build and criticise a prototype. You direct: they stop, you say yes or no.

I use them to make the prototypes on [BuildMore](https://rossbreadmore.com/lab/), and [the story of how](https://rossbreadmore.com/lab/in-the-open/) includes the versions I turned down. These are the same briefs with my name, my site and my taste taken out, so you can put yours in.

| Agent | Its one job |
|---|---|
| [Critic](agents/critic.md) | Finds what's wrong with a prototype that's already live |
| [Researcher](agents/researcher.md) | Looks for a problem worth designing for, and reasons to drop it |
| [Designer](agents/designer.md) | Offers three different ideas for what people do, then argues for one |
| [Product designer](agents/product-designer.md) | Gives the prototype a look of its own, and keeps a log of why |
| [Builder](agents/builder.md) | Turns the design into one working page |
| [Sceptic](agents/sceptic.md) | Tries to break it before you see it |

## Use them in Claude Code

In your terminal:

```
claude plugin marketplace add rossbreadmore/design-agent-team
claude plugin install design-agent-team@rossbreadmore
```

Then open Claude Code in your project and type:

```
/design-agent-team:start
```

It asks who you are, who the work is for and what you can't stand, and saves the answers in `design-team.md`. Every agent reads that file first. You can also [fill it in yourself](design-team.example.md).

After that, ask in plain words: "Use the researcher to look into how people split bills after a break-up."

**Something new:** researcher, designer, product designer, builder, sceptic.
**Something already live:** critic first.

## Use them anywhere else

Open an agent above, copy everything under the second `---` and paste it into any AI chat with your version of [`design-team.md`](design-team.example.md). The critic, builder and sceptic need a tool that can open a browser. Without one, they can only read what you paste.

## What to expect

- They're good at catching faults, and at arguing with each other.
- They aren't users. Nothing they say counts as research with real people.
- They can use up a plan quickly, so run one at a time.

## Make it yours

Change anything. The most useful edits are the things you've said no to: each one saves you saying it again. It's under the [MIT licence](LICENSE), so use it at work, sell what you make and credit me if you feel like it.

Made something? [Tell me on LinkedIn](https://www.linkedin.com/in/rossbreadmore/). I'm also at [rossbreadmore.com](https://rossbreadmore.com).
