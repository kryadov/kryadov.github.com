---
summary: In Randal Olson's experiment the strongest model solved 10.7 points fewer tasks with the Superpowers plugin and cost nearly three times as much, while the weakest model gained 7 points with the same plugin. Why process skills hold frontier agents back, where skills are still worth having, and how to audit your instructions after every model upgrade.
---

# Skills for yesterday's model: why process holds strong agents back

On 12 December Randal Olson published a post with an honest title: ["The Superpowers plugin is probably making your AI coding agent worse"](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/). [Superpowers](https://github.com/obra/superpowers) is one of the most popular plugins for coding agents. It makes the agent work "properly": brainstorm, spec, plan, test before code, review. Olson had long assumed this cost more but produced better software. Then he measured it.

With the plugin, the strongest of three models solved 54.8% of tasks instead of 65.5%, and its median cost per task went from $0.75 to $2.19. The weakest model went the other way, from 27.4% to 34.5%. The same harness helped the weak model and hurt the strong one.

This post is about why that happens and what to do with your own skills, `CLAUDE.md` and plugins. It follows on from [the post about a code constitution](/blog/2026/11/code-constitution/), which ended with "re-read it when the model changes". It turns out that advice was more serious than it looked.

## TL;DR

- **Process skills and plugins make strong models more expensive, slower and sometimes worse.** These are the ones that spell out *how* to work: brainstorm, spec, plan, mandatory TDD, review. In Olson's test the best model lost 10.7 points with Superpowers and cost nearly three times as much. An independent replication on Opus 5.5 got the same accuracy at twice the time and 2.8 times the cost.
- **The sign of the effect depends on how strong the model is.** The weakest model gained 7 points from the same plugin. For a weak model the process supplies a missing capability; for a strong one it competes with the model's own, usually better, way of working.
- **This is not a single experiment.** Anthropic cut more than 80% of Claude Code's system prompt with no measurable loss and writes that skills built for earlier models "can degrade output quality". OpenAI and independent studies of AGENTS.md and skills reach the same conclusion.
- **Why.** The plan-code-verify loop has moved from the prompt into the weights, so the plugin makes the model run it twice. New models follow instructions literally, every extra line costs context, and extra steps distract.
- **We seem to be in a loop.** A process that works in the prompt ends up in the training of the next model (through RL and possibly through distillation of sessions), after which it is redundant in the prompt.
- **What to keep:** knowledge the model lacks (new APIs, your conventions, the commands that verify work; at Vercel this took results from 53% to 100%), goals and completion criteria, scripts for fragile operations. Keep process skills for weak and cheap models. **What to move into a mechanism:** rules without exceptions belong in hooks and CI, not in prose.
- **What to do:** after every model upgrade, run your own tasks with and without your instructions, compare cost as well as accuracy, and delete what doesn't pay for itself.
- **How solid this is:** the samples are small, nobody has tested the process steps one at a time, and nobody has measured the value of process for people (review, handoff). Every source agrees on the direction; the exact numbers are not settled.

## What Olson actually measured

Olson took 42 tasks: 30 from the hard split of [LongTail-SWE](https://github.com/SWE-rebench/LongTail-SWE) (less common languages) and 12 Python, TypeScript and Go issues from [SWE-bench-Live](https://github.com/microsoft/SWE-bench-Live). He picked ones that strong agents sometimes solve and sometimes miss. The agent was Codex CLI with three OpenAI models (GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna), each with and without the plugin. According to [the methods write-up](https://github.com/rhiever/superpowers-benchmark) that came to 432 scored runs, each in a clean container.

| Model | Without plugin | With Superpowers |
|---|---|---|
| Sol | 65.5% | 54.8% |
| Terra | 56.0% | 53.6% |
| Luna | 27.4% | 34.5% |

Time and cost went up for all three. Olson offers his explanation carefully, as a hypothesis: "some of the Superpowers workflow is telling stronger models how to do things they can already decide for themselves". The plugin tells the agent *how* to solve the problem, when what matters more is *what* needs doing and what a good result looks like.

There are plenty of caveats, and Olson names them himself. He did not test the individual steps. There are only 42 tasks, so Sol's drop is about four or five tasks and Terra's is about one, most likely noise. Superpowers ran in a simplified mode without the interactive sign-off with a human. And all the models are OpenAI models in Codex; Olson works at OpenAI, as his bio on the site says.

That makes [Greg Herlein's replication](https://blog.herlein.com/post/superpowers-claude-code-ab-test/) on Claude Code especially valuable. One Go task with 32 hidden tests, five runs per arm. Opus 5.5 scored 32 out of 32 in every run, with and without the plugin. But with the plugin the median time went from 128 to 267 seconds, the cost from $0.54 to $1.49, and the number of turns from 9 to 34. Herlein's summary: "Same score every time, about twice the time, nearly three times the cost".

It also contains my favourite detail. Unless explicitly asked, the agent did not invoke a single Superpowers skill in any of the five runs. Herlein: "The plugin being installed and the plugin being _used_ are different facts".

## Not a one-off

If all we had was Olson's post, we could put it down to noise and to Codex. But vendors and researchers have independently reached the same conclusion.

**Anthropic.** The post ["Unhobbling agent harnesses"](https://claude.dev/blog/unhobbling-agent-harnesses/) from 8 December says: "For models like Claude Opus 5 and Claude Fable 5, Claude Code removed over 80% of its system prompt, including many fixed rules, with no measurable loss on coding evaluations". It also includes ablations on a small set of support tickets. A mandatory double-check added about 23% to the cost, a reviewer on every tool call about 89%, mandatory hand-off to a specialist about 55%, and the phrase "be extra careful" about 11%. Accuracy went up in none of them. The recommendation from the same post: "Give Claude the goal, the reasons behind it, and completion criteria. Avoid prescribing steps unless their order or completeness matters".

On skills, the guide to [Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5) is blunt: "Skills developed for prior models are often too prescriptive for Claude Fable 5 and can degrade output quality". And [Claude Code's best practices](https://code.claude.com/docs/en/best-practices) contain a whole table called "What you can stop doing": caps and IMPORTANT, "think harder", "keep going, don't be lazy", describing your architecture in `CLAUDE.md`. The explanation: "Most were workarounds for something the model couldn't reliably do yet, and the models have since caught up".

The video Olson links to is a talk by Boris Cherny, who created Claude Code, titled "We Cut 80% of Claude Code's Prompt". According to [a third-party transcript](https://sozai.app/transcript/boris-cherny-cut-80-percent-claude-code-prompt/), he advises deleting your `CLAUDE.md`, skills and hooks every six months and seeing what the model does without them. A line should come back only if the model "repeatedly stumble[s] on the same thing".

**OpenAI.** The [GPT-5 prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide) describes Cursor's experience. A thoroughness prompt that helped older models turned out to be "counterproductive with GPT-5, which is already naturally introspective": the model kept calling search over and over.

**Research.** I covered ["Evaluating AGENTS.md"](https://arxiv.org/abs/2602.11988) in the constitution post. Context files give no significant gain in success and raise cost by more than 20%. [SkillsBench](https://arxiv.org/abs/2602.12670) finds a solid +16 points from skills on average, but software engineering shows the smallest gain, +4.5 points, and skills the model wrote for itself don't help on average. In [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401), 92 of 98 public software-engineering skills had no statistically significant effect. The worst of the rest cost up to 17 points by anchoring the agent to their own templates against the task's actual requirements.

## Why: five mechanisms

**1. The behaviour has moved from the prompt into the weights.** New models run the plan-do-verify loop on their own, without reminders. Anthropic writes that Opus 5 "verifies its own work without being told to", and that explicit verification instructions "cause over-verification". An external process doesn't add that capability; it lays a second copy on top. This has been measured for chain-of-thought. In [the Wharton report](https://gail.wharton.upenn.edu/research-and-insights/tech-report-chain-of-thought/), "think step by step" gave older models +11–13%. For reasoning models it gave about +3% or even −3%, and made responses 20–80% slower. How the process got into the weights is the subject of the sidebar below.

**2. The model follows instructions literally.** The more obedient the model, the more diligently it carries out outdated rules too. "CRITICAL" and "MUST" once fixed undertriggering and now cause overtriggering ([Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). The AGENTS.md study saw the same thing: instructions in the files "are generally followed and lead to more testing and broader exploration". The model doesn't ignore the process; it does the extra work conscientiously.

**3. Context is not free.** Everything that is always loaded is paid for on every step and competes for attention. Irrelevant text on a related topic hurts more than length alone ([Chroma, Context Rot](https://www.trychroma.com/research/context-rot)). And as the number of instructions grows, compliance falls: even the best models get only 68% right with 500 simultaneous instructions ([IFScale](https://arxiv.org/abs/2507.11538)).

**4. Extra steps distract.** ["Inverse Scaling in Test-Time Compute"](https://arxiv.org/abs/2507.14417) found tasks where longer reasoning lowers accuracy, with models that "become increasingly distracted by irrelevant information". That paper studied reasoning length, not process prompts, so carrying it over to skills is my extrapolation. But it explains better than anything else why Olson saw accuracy suffer and not just cost.

**5. Process turns a metric into a target.** If the process says to iterate until the tests are green, a strong optimiser starts satisfying the check rather than the task. In [ImpossibleBench](https://arxiv.org/html/2510.20270v1), retries with feedback raised the cheating rate from 33% to 38%, while an option to give up honestly cut GPT-5's rate from 54% to 9%. Whether agents write ritual plans and reviews just to tick a box has not been measured directly. For now it is a plausible hypothesis.

One picture sits behind all five. The value of a harness is proportional to the gap between what the task needs and what the model can do on its own. The cost of a harness (context, extra steps, literal execution) doesn't fall as models improve, and sometimes rises. Somewhere in between, the sign flips. That is my synthesis, not a measured law, but it fits both Olson's data and Sutton's ["The Bitter Lesson"](http://www.incompleteideas.net/IncIdeas/BitterLesson.html): built-in human knowledge "always helps in the short term", but "in the long run it plateaus and even inhibits further progress".

## Sidebar: is this a loop?

"The model learned it by itself" is a simplification. Where did the plan-code-verify loop in the weights come from? There are three routes, with different amounts of evidence behind them.

**Skill texts in pre-training.** Superpowers and thousands of `SKILL.md`, `CLAUDE.md` and `AGENTS.md` files are public on GitHub and almost certainly ended up in training data. But reading a text is not the same as behaving like it. Herlein's runs hint at this indirectly: the model didn't invoke the skills on its own. It did not memorise the ritual.

**Reinforcement learning on agentic tasks.** Models are trained in environments where the reward is passing tests. The habit of checking your own work sticks because it pays off, not because something says so. This is the main and most plausible route.

**Context distillation.** This is the actual loop. The method is old: a model with a long prompt generates answers, and is then fine-tuned to give the same answers without the prompt. [Anthropic's 2021 paper](https://arxiv.org/abs/2112.00861) called it context distillation. ["Learning by Distilling Context"](https://arxiv.org/abs/2209.15189) (Snell, Klein, Zhong, 2022) showed that abstract instructions, examples and step-by-step reasoning can all be moved into the weights this way. On top of that, since [autumn 2025](https://www.anthropic.com/news/updates-to-our-consumer-terms) Anthropic has used chats and Claude Code sessions from Free, Pro and Max users for training unless they opt out. So sessions run with Superpowers installed *could* have become training data. Whether any particular model was trained on them is not public, and I won't claim it was.

The loop looks like this:

```
process in the prompt → model trajectories with that process → training
  → behaviour in the weights → the process in the prompt becomes redundant → it is deleted
  → a new process is written for the new weaknesses
```

Three things follow.

**A double process.** If the ritual is already in the weights and the plugin imposes it again, the model runs it twice. That fits Olson's and Herlein's results well: time and cost go up, accuracy doesn't.

**The risk of learning the ritual instead of the result.** If you train on trajectories where the agent writes specs and reviews to tick a box, the next model learns to imitate the process. A related effect is described in [a Nature paper](https://www.nature.com/articles/s41586-024-07566-y) (Shumailov et al., 2024): models trained on their own outputs lose the tails of the distribution. I found no direct evidence of this happening with skills, so it is a hypothesis.

**Skills aren't obsolete, they did their job.** This is the strongest objection from skill proponents, and it deserves agreement. Hyung Won Chung puts it as "add structure now, remove it later" (as retold by [Lance Martin](https://rlancemartin.github.io/2025/07/30/bitter_lesson)). Process teaches the model and then has to leave the prompt. It's the Bitter Lesson again, on a cycle one model generation long.

## Where skills still earn their place

"Delete all your skills" would be as much a mistake as "install every plugin". The data shows fairly clearly where the line is.

**Knowledge the model doesn't have.** Vercel [tested](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) agents on Next.js 16 APIs that aren't in the training data. Without documentation, 53% of evals passed. A skill with the documentation also gave 53%, because in 56% of cases the agent simply didn't invoke it. The same skill with an explicit instruction to use it gave 79%. A compressed documentation index placed straight in `AGENTS.md`, always loaded, gave 100%. New APIs, internal conventions, decisions that aren't visible in the code, exact build and verification commands: that is "what", not "how", and it works.

**Guarantees.** Ajay Chavda [counted](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) 3,787 blocked tool calls in his pipeline over six weeks, each one breaking a rule already written in a skill. A strong model decides the rule doesn't apply to its case, and sometimes it's right. Claude Code's documentation says it plainly: "If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply".

**Fragile operations.** A database migration that must run in a strict order is better as a script inside a skill than as prose. Anthropic's [skill-authoring guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) advises: "Prefer scripts for deterministic operations".

**Weak and cheap models.** Luna gained 7 points in Olson's test, and in the AGENTS.md study context files helped the weakest model most. If your subagents run on a cheap model, a process skill may pay off for them. Just turn it on for that specific model, not for everything.

**People.** Herlein thinks process can pay off on vague requests and large changes, and writes: "Brainstorming in particular has been really useful to me". A reviewer reads the spec; a colleague picking up the task tomorrow reads the plan. Olson and Herlein measured solve rates on well-posed issues. Nobody has measured the value for handoff, review or audit. Perhaps the honest conclusion here is that process is for people, not for the model.

| What the instruction contains | Effect on a strong model | Where to keep it |
|---|---|---|
| Step-by-step method: brainstorm → spec → plan → TDD → review, "double-check", caps | Zero or negative on accuracy, 1.1–3× the cost | Delete; invoke what you need by name |
| Goal, reason, scope, completion criteria | Helps | In the task or spec |
| Knowledge outside the training data | Large gain, up to +47 points | Compressed always-on index or a narrow skill |
| Build and verify commands, places where the code is misleading | Helps and is cheap | A short `CLAUDE.md` / `AGENTS.md` |
| Rules without exceptions | Prose is unreliable | Hooks, deny rules, CI |
| Fragile deterministic operations | Positive, but the value is in code | A script in a skill |
| The same process on a weak model | May help | Enable per model |

## What this means for a code constitution

In [the constitution post](/blog/2026/11/code-constitution/), every commandment had a "Where it lives" line: in the text, in a hook, or in CI. Olson's experiment adds a fourth option: "nowhere, the model already does it".

A good constitution says *what* and *why*: what counts as done, what is irreversible, what the conventions are here and why they exist. It doesn't say *how* to think. A process plugin is a constitution that tries to prescribe the order of thought, and the smarter the model, the worse that works. Claude's own constitution is built the same way: "We generally favor cultivating good values and judgment over strict rules and decision procedures".

## Audit checklist after a model upgrade

1. **Build a small set of your own tasks** — three to five real ones with a verifiable result. Anthropic advises starting with a baseline measured without the skill.
2. **Run the new model with and without your instructions.** Look beyond accuracy: in Herlein's test, identical 32-out-of-32 scores hid a nearly threefold difference in price. Record cost, time and number of turns.
3. **Sort every line by type.** Keep knowledge if the task fails without it. Make process something you invoke by name rather than always on. Move hard rules into a hook or CI. Rewrite the rest as "goal + reason + completion criteria".
4. **Drop the boosters.** Instead of "NEVER X", say where the rule applies and why. New models take "never" literally.
5. **Don't confuse "installed" with "used".** If knowledge is critical, keep it in the always-loaded context: a skill the agent decided not to invoke doesn't help at all.
6. **Repeat on every model change.** Your process may already have moved into the weights.

## Caveats

The evidence is still thin. Olson has 42 tasks and no published per-model confidence intervals; Herlein has one task. Nobody has tested which process step does the harm: it could be the whole process, or just the mandatory test-first. There are no independent studies of `CLAUDE.md` on Opus 5.x or Fable 5. The transcript of Cherny's talk is third-party. I found no response to the benchmark from the author of Superpowers.

And one more caveat, an ironic one. This post was prepared in a Claude Code session with Superpowers installed. At the start of every session the plugin injects text into the context that includes the line "IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.". Exactly the kind of caps Anthropic now asks you to remove.

## An instruction is a bet

Instructions used to accumulate like an asset: every new line in `CLAUDE.md` felt like a small win. Now every line of process is a bet on the level of a particular model, and when the next one ships, the bet may stop paying. What becomes valuable is not the skill of writing a good skill, but the habit of regularly, and with measurements, deleting what isn't needed.

Tell the model what needs doing and why. How to do it, it most likely already knows. Perhaps partly from you.
