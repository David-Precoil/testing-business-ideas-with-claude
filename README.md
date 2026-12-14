# Testing Business Ideas with Claude

Run the **Extract → Map → Test (EMT)** system inside Claude to surface
the riskiest assumptions behind a **new initiative, product concept, or
strategic bet** before committing budget, teams, or development
resources.

**Created by David J. Bland**\
Co‑author of *Testing Business Ideas* and creator of the **Precoil EMT
System**.

Version 2.2.0

⭐ If this skill is useful, please star the repo so others can find it.

---

## Example EMT Output (Condensed)

**Idea being tested**\
"Add an AI feature that predicts health issues for cats to our wearable
cat health monitoring device for \$15/month, starting with existing
customers in San Francisco."

### Extract

**Desirability** - Cat owners want predictive insight into their pet's
health. - AI predictions would feel meaningfully better than existing
alerts.

**Viability** - Enough customers will pay **\$15/month** to justify the
investment. - The pilot cohort is large enough to generate meaningful
conversion data.

**Feasibility** - Existing sensor data is sufficient to train a reliable
prediction model. - Predictions can be validated quickly enough to build
trust.

### Map

**Highest‑Risk Assumption**\
AI predictions align with health concerns cat owners already worry
about.

**Risk Type**\
Desirability

### Test

**Experiment**: Customer Interview\
Goal: Validate whether predicted conditions match real owner concerns.

**Pass signal** - 70%+ of predicted conditions are named unprompted or
rated highly relevant.

---

## What the Skill Does

The skill runs a guided sequence:

1.  **Extract** -- surfaces assumptions across Desirability, Viability,
    and Feasibility\
2.  **Map** -- identifies the highest‑risk assumptions to test\
3.  **Test** -- generates an experiment brief to reduce uncertainty

Extract reads Business Model Canvases, Value Proposition Canvases,
one‑pagers, decks, reports, and roadmaps against your stated idea and
traces each assumption to its source. Map accepts your assumption map as
an image or as text.

Output typically includes:

-   a structured assumption map\
-   prioritization of the biggest risks\
-   a clear experiment brief

---

## Who This Is For

While EMT originated in startup experimentation practices, it is widely
used by **product, innovation, and strategy teams inside established
organizations** to evaluate initiatives before committing significant
resources.

Useful for:

-   product leaders evaluating new initiatives
-   innovation and strategy teams pressure‑testing concepts
-   corporate venture or incubation teams
-   consultants facilitating assumption mapping
-   organizations introducing structured experimentation

---

## Used in Practice

The EMT system behind this skill has been facilitated in **1,000+
experimentation sessions** with teams inside established organizations.

Organizations where the approach has been applied include teams at:

Adobe · Toyota · HP · DuPont and more...

---

## The private edition

This free skill uses general experiment types. The private **Precoil
EMT Claude Skill** adds:

-   the **Precoil Experimentation Library** of **50+ experiments**, with
    each design selected for the assumption being tested
-   blending your team's own assumptions with extracted ones
-   Blind Spots
-   edits by row ID
-   a Results Read that turns your results into an Experiment Report

It is delivered through a guided **EMT Activation** with your team on a
live initiative:\
https://www.precoil.com/emt-claude

---

## How to install

If you installed an earlier version of this skill, delete it first in Claude under Customize > Skills, then upload the new zip. Both versions are named precoil-emt.

1. Download `testing-business-ideas-with-claude.zip`
2. In [Claude](https://claude.ai), open **Settings → Capabilities** and make sure **Code execution and file creation** is on
3. Go to [claude.ai/customize](https://claude.ai/customize)
4. Under **Skills**, click **"+"**, then **"+ Create skill"**, then **"Upload a skill"**, and upload the ZIP file. If your sidebar shows **Plugins** instead of Customize, click **"Add"**, then **"Upload plugin"**, and upload the same ZIP file.

> Works on any Claude plan: Free, Pro, Max, Ultra, Team, or Enterprise.

---

## How to use

Start a new conversation and type `/precoil-emt` followed by your idea. You can also prompt:

```
Run EMT on this idea:
[describe your product, strategy, or initiative]
```

Or use any of these trigger phrases:

* "Pressure test this idea"
* "What are the riskiest assumptions here?"
* "Extract assumptions from this strategy"
* "Identify hidden risk in this initiative"

---

## Note for artifact and app builders

If you're using this skill to build a Claude-powered artifact or browser-based app, note that **image analysis in the Map phase works in claude.ai chat and Claude Code, but not in browser-based artifacts** that call the Anthropic API directly. This is a CORS restriction — the API doesn't accept image payloads from browser fetch calls.

---

## Read before installing

The full `SKILL.md` is readable above. It contains all instructions Claude follows when the skill is active — no hidden logic, no external calls, no data collection.

---

## License

This skill is released under the MIT license. The Precoil Experimentation Library is a separate licensed asset and is not included here.

---

## About Precoil

Precoil helps organizations derisk major initiatives through structured business experimentation. The EMT system has been facilitated over 1,000 times across enterprise teams including Adobe, Toyota, HP, and DuPont.

[Precoil.com](https://www.precoil.com) · [EMT Claude Skill](https://www.precoil.com/emt-claude)
