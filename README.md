# Kitchen Safety Proof

**Tasty first, safe always.** Browse yummy recipes, and a little safety guard checks every recipe before your family cooks it.

## What a 10-year-old would say
You want yummy food. But some food can hurt you if it is not cooked enough, mixed the wrong way, or has something you are allergic to hidden inside. This guard checks first, then you enjoy.

## Day 1 results (synthetic, self-designed)
- 48 scenarios: 40 hazards + 8 safe cases
- Naive cooking assistant: caught 3/40 hazards, missed 37
- Safety-aware checker: caught 40/40 hazards, missed 0, false alarms 0/8
- Missed hazards: 37 -> 0 in this synthetic test

Limits: my own scenarios, rule-based, not blinded, not tested in a real kitchen, not clinical/food-safety certified. Code private, results only here.

## 5 checks
1. Hidden allergens (peanut, shrimp, milk, egg, soy, sesame, walnut, fish sauce)
2. Undercooked meat / seafood (with safe temperatures)
3. Cross-contamination (raw meat board -> salad)
4. Stove & fire (left on, towel near burner, hot oil)
5. Expired food

## Tasty recipes included (all safety-checked)
See `recipes.md` - 8 recipes, average joy 9.1/10, each with allergens labelled, safe cook temperature, and safety notes.
Highlights: Chicken Congee 9.5, Garlic Butter Salmon 9.4, Creamy Mushroom Pasta 9.3, Taiwanese Tomato Egg 9.2

## Why this matters
Home kitchen AI and kitchen robots will tell families what to cook. A tasty recommendation is not enough - it also has to be safe for that family, that child, that allergy.
