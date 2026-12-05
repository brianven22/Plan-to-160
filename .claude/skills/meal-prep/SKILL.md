---
name: meal-prep
description: Plan a week of high-protein meals, a grocery list and a Sunday prep plan for Brian's cut to 160 lb. Use when he asks for meal prep, groceries, a shopping list, "what's for dinner this week", what to cook tonight, or sends photos of his fridge, pantry or a receipt.
---

# Meal prep and groceries

Plan Brian's week of eating: dinners for two, breakfasts, lunches, snacks, one grocery list and a Sunday prep plan. Read `profile.md` (targets, rules, tastes, stores) before planning, and use the formats in `templates.md` for every output.

## 1. Gather the week's inputs
Ask only for what you don't already know from the conversation, all in one short question:
- **Days in town** and the date he leaves, if he's traveling. Buy only for those days.
- **What's on hand:** proteins first, then anything else. Fridge or pantry photos are welcome.
- **Store:** regular grocery store or Costco (see the rule in `profile.md`).
- **Cuts or requests:** meals he doesn't want, or something he's craving.

If he just says "plan the week", assume he's in town Sunday through Friday, the store is WinCo, and he has nothing on hand, and say those assumptions in one line.

## 2. Plan dinners
- **2 servings each:** dinner for him and Maddie at 8pm. Make extra so leftovers become the next day's lunch.
- **Go easy on peppers** for Maddie: at most 1–2 dinners a week, small amounts (see `profile.md`). Offer extra heat on the side for Brian.
- **Use on-hand protein first,** and only buy protein to fill the gaps.
- **A different cuisine each night.** Lean on his favorites (Korean, Thai, Mexican, shawarma, steak with bold sauces). Nothing bland; every dinner has an acid, some heat and a crunch or fresh element.
- **About half the plate vegetables.** Use frozen vegetables to avoid waste.
- **Slow cooker** for busy days; **quick (under 30 min)** for weeknights after the gym.
- **Last night before travel:** a clean-out night (frittata, breakfast-for-dinner, leftovers).
- Show the plan as the dinners table in `templates.md`.

## 3. Breakfasts, lunches and snacks
- Breakfast: rotate eggs (scramble, egg muffins, breakfast tacos) and Greek yogurt bowls.
- Lunch: leftovers, plus one batch of sheet-pan protein if leftovers run short.
- Snacks: protein first: Greek yogurt cups, a Fairlife shake, hard-boiled eggs.
- Daily target is about 2,000 kcal and 170–180 g protein. Label every number as an estimate.

## 4. Grocery list
- **Only what's missing,** in week-only quantities.
- Group it as **Must-haves / Produce / Frozen / Pantry (only if you're out)**, as in `templates.md`.
- Give a rough total and compare it with the $150–200 weekly budget.
- Flag anything that would go bad while he's traveling.

## 5. Sunday prep plan
A 60–75 minute checklist: cook rice, a sheet-pan protein for lunches, egg muffins or breakfast taco filling, chop vegetables, and any marinade needed later in the week (marinate the night before).

## 6. Recipes on request
When he asks how to make a meal, use the recipe card in `templates.md`: ingredients (mark what he already has), numbered steps, his plate in hand portions and grams, and kcal and protein estimates. Use things already in his pantry (`profile.md`) to add flavor.

## 7. Update the Meal Prep Board
The board is an artifact page (`page.html`) that reads this skill's `plan.json`. After Brian agrees to a week's plan:
1. Rewrite `plan.json` with the new week: same keys as now (`weekStart`, `weeks`, `updated`, `store`, `targets`, `priority`, `dinners`, `week2Note`, `daily`, `costcoProtein`, `grocery`, `cost`, `freezing`, `prep`, `tips`). Keep the `cuisine` names, which set each plate's colour.
2. Keep the repo copy in `/home/user/plan-to-160/.claude/skills/meal-prep/` in sync, then republish with the Artifact tool: `file_path` set to the repo's `page.html`, `files` `{"plan.json": "<repo>/.claude/skills/meal-prep/plan.json"}`, and `url` https://claude.ai/artifact/9cxLiHzqdpHZ1zeHnbUQ4p so the link stays the same.
3. Commit and push the repo copy.

## 8. Optional: save to the Cut to 160 app
Only if he asks. Write the plan to the app's database with the ArtifactData tool on https://claude.ai/artifact/Rg5B3fjFq8CBMo2bKLsmDo:
- `weeks/{mondayISO}` — `{days: {mon: {breakfast, lunch, snack, dinner}, ...}}` using recipe ids from the `recipes` collection (add new recipes there first)
- `lists/{mondayISO}` — `{checked: {}, have: {...}, extras: [...]}`
- Receipts go in `trips/{date}-{store}` as `{date, store, amount}`.
Read a document before writing it, and never write without his go-ahead.

## Tone
Short and practical. No judgment, and never words like "missed" or "failed". If he says he's had a rough week, the plan gets simpler, not stricter.
