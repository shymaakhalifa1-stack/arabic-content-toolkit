---
name: arabic-repurpose
description: Turns one existing piece of content into Arabic versions for other platforms, audiences or language levels, including localising from English. Use when the user says "حوّل المقال إلى منشورات", "لخصه لمنصة", "اكتبه باللهجة", "بسّط النص", "عرّب المحتوى" or asks to adapt content into Arabic.
---

# تحويل المحتوى

1. Read the source in full. Extract its main message, supporting points, facts and call to action. If only a link or title is available and it cannot be opened, ask for the text.
2. Confirm the target: platform, audience, dialect or level. When several platforms are requested, write one version for each.
3. Give each version its own angle and opening. Do not shorten the same text repeatedly. From one article, take a different useful point for each post.
4. Keep every number, name and claim exactly as the source has it. Add no facts. Drop detail before distorting it.
5. For format conventions, read `${CLAUDE_PLUGIN_ROOT}/skills/arabic-write/references/formats.md`.

## التعريب

- Carry the meaning and effect, not the word order. Rewrite idioms, jokes and wordplay with an Arabic equivalent.
- Replace examples, currencies, units and seasons only when they do not suit the audience, and tell the user which were replaced. Never convert a price as if it were an official local price.
- Keep brand and product names in their official form.
- Start sentences the Arabic way. Watch for repeated «هذا», «يمكنك أن» and «الخاص بك» carried over from English; use the attached pronoun («حسابك», not «الحساب الخاص بك»).

## التبسيط وتغيير المستوى

- Shorten sentences, define terms at first mention, add an example. Keep the information.
- Moving to dialect: change verbs, particles and expressions together, not a few words.

Deliver each version under its platform name, ready to copy. End with one line on anything dropped or replaced.
