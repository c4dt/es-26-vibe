# To vibe or not to vibe

This material was used in the "To Vibe or Not to Vibe" workshop at the
EnhancerSymposium 2026:

- [ToVibeOrNotToVibe.pdf](ToVibeOrNotToVibe.pdf): the slides of the workshop
- [YourWork-1.pdf](YourWork-1.pdf) and [YourWork-2.pdf](YourWork-2.pdf): what
  the participants of the two sessions wrote down in the group work on "What
  is vibe-coding?", "Keeping your Brain Active", and "Many (Human, LLM)
  collaborations"

Reading material for a short talk on vibe coding: what it is, what it does to
our brain, and what it does to the way we work together. Each of the three
parts below links a few papers with a one-paragraph summary.

The slides and further material are here:
<https://nc.cloud.c4dt.org/s/CmWp8xq3MMNtw2X>

## What is vibe coding

[The original post on X](https://x.com/karpathy/status/1886192184808149383)
(Andrej Karpathy, 2 February 2025)

> There's a new kind of coding I call "vibe coding", where you fully give in
> to the vibes, embrace exponentials, and forget that the code even exists.
> It's possible because the LLMs (e.g. Cursor Composer w Sonnet) are getting
> too good. Also I just talk to Composer with SuperWhisper so I barely even
> touch the keyboard. I ask for the dumbest things like "decrease the padding
> on the sidebar by half" because I'm too lazy to find it. I "Accept All"
> always, I don't read the diffs anymore. When I get error messages I just
> copy paste them in with no comment, usually that fixes it. The code grows
> beyond my usual comprehension, I'd have to really read through it for a
> while. Sometimes the LLMs can't fix a bug so I just work around it or ask
> for random changes until it goes away. It's not too bad for throwaway
> weekend projects, but still quite amusing. I'm building a project or webapp,
> but it's not really coding - I just see stuff, say stuff, run stuff, and
> copy paste stuff, and it mostly works.

[A Survey of Vibe Coding with Large Language Models](01_Ge2025_Survey_of_Vibe_Coding_preprint.pdf)
(Ge et al., 2025, preprint)

A survey based on more than 1000 research papers. It groups existing practices
into five development models: Unconstrained Automation, Iterative
Conversational Collaboration, Planning-Driven, Test-Driven, and
Context-Enhanced. These run from "full vibe" to "plan first, then let it
write". The main conclusion is that successful vibe coding depends less on the
capabilities of the agent than on systematic context engineering, a
well-established development environment, and collaborative human-agent
development models.

[Good Vibrations? A Qualitative Study of Co-Creation, Communication, Flow, and Trust in Vibe Coding](02_Pimenova2025_Good_Vibrations_preprint.pdf)
(Pimenova et al., 2025, preprint)

The authors analyze 134 posts and over 5000 practitioner comments on LinkedIn
and Reddit, plus 11 developer interviews. Their theory of vibe coding centers
on conversational interaction with the AI, co-creation, and developer flow and
joy. Trust regulates where a developer sits between delegation and
co-creation, and trust is what sustains the flow. Recurring pain points are
specification, reliability, debugging, latency, the code review burden, and
collaboration.

[Professional Software Developers Don't Vibe, They Control: AI Agent Use for Coding in 2025](03_Huang2025_Developers_Dont_Vibe_They_Control_preprint.pdf)
(Huang et al., 2025, preprint)

Field observations of 13 experienced developers and a survey of 99 more.
Experienced developers value agents as a productivity boost, but they keep
control of software design and implementation because they insist on
fundamental software quality. They use their expertise to steer the agent, and
they enjoy agents as collaborators rather than handing work over completely.

[Vibe coding: programming through conversation with artificial intelligence](04_Sarkar-Drosos2025_Vibe_Coding_Conversation_PPIG.pdf)
(Sarkar and Drosos, 2025, PPIG)

The first empirical study of vibe coding, based on over 8 hours of think-aloud
video of vibe coding sessions. Developers alternate between prompting the AI,
evaluating the generated code by quick scanning and by testing the
application, and editing by hand. Prompts mix vague, high-level directives
with detailed technical specifications, and debugging stays a hybrid of AI
help and manual practice. Vibe coding does not remove the need for programming
expertise; it shifts that expertise toward context management, rapid code
evaluation, and deciding when to switch between AI-driven and manual work.

[Building Software by Rolling the Dice: A Qualitative Study of Vibe Coding](05_Chou2025_Rolling_the_Dice_preprint.pdf)
(Chou et al., 2025, preprint)

A grounded theory study of 20 vibe-coding videos: 7 live-streamed coding
sessions (about 16 hours, 254 prompts) and 13 opinion videos. It finds a
spectrum of behaviors: some vibe coders rely almost entirely on the AI without
inspecting code, others examine and adapt what it generates. All of them have
to deal with the randomness of generation, and describe debugging and
refinement as "rolling the dice". Expertise and reliance on AI shape the
mental model, which in turn shapes prompting, evaluation, and trust.

## Your brain on LLMs

[Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task](06_Kosmyna2025_Your_Brain_on_ChatGPT_preprint.pdf)
(Kosmyna et al., 2025, preprint)

54 participants wrote essays in three groups: with an LLM, with a search
engine, or with no tool, while EEG recorded their brain activity. Brain
connectivity scaled down with the amount of external support: strongest in the
brain-only group, intermediate with a search engine, weakest with the LLM. In
a fourth session with 18 participants, those who switched from the LLM to no
tool showed weaker connectivity and under-engagement. The LLM group also
reported low ownership of their essays and had trouble quoting from what they
had written minutes before.

[How AI Impacts Skill Formation](07_Shen-Tamkin2026_AI_Impacts_Skill_Formation.pdf)
(Shen and Tamkin, 2026, preprint)

Randomized experiments in which developers learned a new asynchronous
programming library with or without AI assistance. AI use impaired conceptual
understanding, code reading, and debugging, without significant efficiency
gains on average. Participants who fully delegated the coding were somewhat
faster, but did not learn the library. The authors identify six AI interaction
patterns, three of which involve cognitive engagement and preserve learning
even with AI assistance.

[Generative AI without guardrails can harm learning: Evidence from high school mathematics](08_Bastani2025_GenAI_Without_Guardrails_PNAS.pdf)
(Bastani et al., 2025, PNAS)

A field experiment with nearly a thousand high school math students and two
GPT-4 tutors: a standard chat interface ("GPT Base") and one with prompts
designed to safeguard learning ("GPT Tutor"). With access, grades on practice
problems improved by 48% (GPT Base) and 127% (GPT Tutor). Once access was
taken away, the GPT Base students did 17% worse than students who never had
access: they had used it as a crutch. The safeguards in GPT Tutor largely
removed this negative effect.

## Human-human collaboration

[Will Your Next Pair Programming Partner Be Human?](09_Lyu2025_Next_Pair_Programming_Partner_Human_LaS.pdf)
(Lyu et al., 2025, Learning @ Scale)

39 undergraduate students completed six in-class assignments under three
conditions: traditional pair programming, pair programming with GenAI, and
solo programming with GenAI. The human pair with GenAI scored highest, the
solo programmer with GenAI lowest. Students used the LLM tools mainly for
syntax questions and conceptual guidance, and turned to their human partner
to exchange ideas.

[Human-Human-AI Triadic Programming: Uncovering the Role of AI Agent and the Value of Human Partner in Collaborative Learning](10_2026_Human-Human-AI_Triadic_Programming_preprint.pdf)
(Daryanto et al., 2026, CHI)

A within-subjects study with 20 participants that compares two humans working
with an AI agent to one human working with the AI. The triadic setup improved
collaborative learning and social presence, and participants relied
significantly less on AI-generated code. The effect was strongest when the
pair shared one AI: participants felt more responsible for understanding a
suggestion before applying it, because their AI use was visible to a peer.

[The Impact of Generative AI on Collaborative Open-Source Software Development: Evidence from GitHub Copilot](11_Song-Agarwal-Wen_Copilot_Collaborative_OSS_workingpaper.pdf)
(Song, Agarwal and Wen, forthcoming in Information Systems Research)

Using GitHub's proprietary Copilot usage data combined with public project
data, the authors find that Copilot increases project-level code contributions
by 5.9% and developer coding participation by 3.4%. It also comes with an 8%
increase in coordination time and more code discussions. The net effect on
timely merges stays positive. Peripheral developers gain less in contributions
and lose more in coordination time than core developers.
