# Rules & Languages

> 🌐 **English** · [Deutsch](Regeln-und-Sprachen-DE)

The **Rules & Languages** tab (Settings → Rules & Languages, admin only) holds the two features that answer the same question from different angles: *how should this particular title be handled?*

---

## Download rules

Every decision about a download — target quality, whether to encode it afterwards, which folder it lands in — used to be a single global switch. That works until the first exception, and there is always a first exception: this one anime should stay 1080p, that collection belongs in a different folder, downloads from one provider should never be upscaled because the source is already clean.

A rule is **conditions → actions**.

### Evaluation

Rules run in **priority order, lowest number first**. Every rule whose conditions all match contributes its actions, and later matches override earlier ones. A rule marked **stop** ends evaluation there.

A rule with **no conditions matches everything** — useful as a low-priority default that later, more specific rules override.

### Conditions

| Field | Type |
|---|---|
| `title`, `provider`, `language`, `media_type`, `genre`, `url`, `requested_by` | text |
| `season`, `episode`, `year` | number |

| Operator | Meaning |
|---|---|
| `is`, `is_not` | Exact match |
| `contains`, `not_contains` | Substring |
| `starts_with` | Prefix |
| `matches` | Regular expression (case-insensitive) |
| `gt`, `lt` | Numeric comparison |

Conditions are a flat **AND** list. No nesting, no OR — "two different cases" is two rules, which is also how a person describes it.

Two things fail **closed** rather than open, on purpose:

* A condition on a field this build does not know never matches. A rule nobody can evaluate must not silently become "always true" and start applying its actions.
* An invalid regular expression never matches. That is a configuration mistake, not a match.

### Actions

`quality`, `language`, `language_profile`, `target_folder`, `priority`, `encode_after`, `upscale_after`, `download_subtitles`, `skip`, `notify`.

Actions are a fixed, validated set. An action key this build does not know is **dropped when you save**, not stored — a setting that displays as configured and does nothing is worse than one that was refused.

### Test rules

**Test rules** evaluates the saved rules against a hypothetical download you describe. The result shows which rules matched, **in order**, and the merged actions that would apply. An engine that only reports its verdict is one nobody trusts.

---

## Language profiles

The global "preferred language" setting answers the question once for an entire library — the wrong granularity for the libraries this app is actually used on: an anime collection that should be German-subbed, a series collection that should be German-dubbed, and a handful of shows where only the original audio is acceptable, all in the same installation.

A **profile** is an ordered fallback chain plus one flag:

| Setting | Meaning |
|---|---|
| Language chain | e.g. `de, en, ja` — in order of preference |
| First match (default) | Take the first language in the chain that exists |
| All | Download every language in the chain that exists |

The chain is de-duplicated but **order is preserved** — order is the entire meaning of the field.

### Binding titles

Titles are bound to a profile by **series URL**, not by TMDB id. A good part of the catalogue has no TMDB match and would silently fall back to the global setting, which is exactly the surprise this feature exists to remove.

### Resolution order

1. A rule's `language_profile` action
2. The explicit per-title binding
3. The global language setting

A rule beating the per-title binding is what makes bulk rules useful ("everything from provider X uses profile Y") without taking away per-title control. The result reports which of the three levels decided — it is the first thing anyone asks when the answer surprises them.

---

## See also

* [Download System](Download-System) — the queue these rules feed into
* [Operations](Operations) — quiet hours, which restrict *when* downloads run
* [Configuration](Configuration) — the global settings a rule overrides
