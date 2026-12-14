# Unified Mindfulness for AI assistants

Two [Agent Skills](https://agentskills.io/specification) for practicing mindfulness while you work. Try one during a code review, a difficult decision, or a conversation you want to revisit.

Here's what a recurring lesson looks like:

> The two scripts are identical. Only the test environment calls this one.
>
> *UM · Appreciate · See In: A mental picture can outlast a correction. As you read "identical," notice whether you still picture two different scripts.*

The assistant keeps working. You don't need to report what you noticed.

## Install

Each skill works independently. Download or clone this repository, then copy either or both **whole folders** from `skills/` into your assistant's skills directory. Keep `SKILL.md` and `references/` together. No scripts, hooks, accounts or API integrations are required by the skills.

For a client that reads `~/.agents/skills/`, run these commands from the repository root on macOS or Linux:

```sh
mkdir -p "$HOME/.agents/skills"
cp -Rn skills/um-pause skills/um-rehearse "$HOME/.agents/skills/"
```

This skips existing files. If your assistant uses another directory, use its documented location instead. Start a fresh private chat and check that your assistant lists the skills. Discovery and automatic invocation depend on the client.

## Try it

| Skill | Ask your assistant | What happens |
| --- | --- | --- |
| [um-pause](skills/um-pause/SKILL.md) | "Use um-pause to guide Auto Think before answering: should I split this change?" | It gives you a question and a short exercise, then waits. Say "pass" for the answer. |
| [um-rehearse](skills/um-rehearse/SKILL.md) | "Use um-rehearse to replay this review comment gently: 'This change broke the build.'" | It guides one optional round using the supplied text. It sends nothing. |

## Get a lesson on each work turn

Installation alone doesn't enable recurring lessons. Paste this into a private chat, or add it to your **personal** assistant instructions for future chats:

> In private interactive chats, use um-pause on every substantive work turn. Teach one short sensory Unified Mindfulness lesson in the first useful update or answer. Cycle through the four quadrants and keep working. Respect opt-outs and skip practice in shared chats and automation.

The first lesson starts where it fits. Subsequent lessons cycle through **Appreciate** (notice experience), **Transcend** (explore change or endings), **Express** (notice spontaneous expression) and **Nurture Positive** (cultivate a welcome quality). The assistant uses the lessons visible in the current chat, not a stored practice history.

Say "not now" to skip one opportunity, "no suggestions for this task" to skip a task, or "off" to stop recurring lessons in the chat. Say "resume lessons" to restart. Remove the personal instruction to disable them in future chats.

## Scope and sources

Practice stays out of shared messages, generated work products, incident response, safety-critical decisions and approval requests. If the assistant can't establish that a chat is private and interactive, it should skip practice. These are instructions for a model, not enforced privacy controls. Use fictional or sanitized examples.

These independent adaptations draw on Shinzen Young's [Happiness Grid](https://www.shinzen.org/wp-content/uploads/2020/09/Happiness.pdf) and [Unified Mindfulness](https://unifiedmindfulness.com/). See the [practice maps](skills/um-pause/references/practice.md) and [rehearsal examples](skills/um-rehearse/references/examples.md) for sources and limits. No affiliation or endorsement is implied.

## License

The [MIT License](LICENSE) covers only this project's original instructions, examples and documentation. It grants no rights to third-party material or trademarks.

Check each source's terms before reusing its text. The [Unified Mindfulness Wiki](https://wiki.unifiedmindfulness.com/index.php/Main_Page) lists [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) unless otherwise noted.
