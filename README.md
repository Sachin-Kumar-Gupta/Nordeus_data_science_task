# 🏆 Clan Tournament Predictor & Smart Assistant

This repository contains an end-to-end machine learning pipeline designed to predict tournament outcomes and provide tactical consulting for associations.1. Technical MethodologyThe prediction engine is built on CatBoost, optimized for the noisy and competitive nature of gaming simulations.

# Key Engineering Features :
**Symmetry Augmentation :** To remove "Home/Away" bias, the training data was doubled by flipping matchups. This ensures the model treats a $+5$ star advantage for Clan A identically to a $-5$ star disadvantage for Clan B.

**Difference-Based Learning :** Raw metrics were transformed into Matchup Gaps ($Clan_1 - Clan_2$), forcing the model to focus on the relative competitive edge.

**Feature Selection :**  The model prioritizes "Elite Talent" (Top 3 Players) and "Preparation" (Training Bonus) over raw averages.

# Task 2 - The Smart Assistant (Showcase) :
The assistant acts as a Strategic Consultant for Clan 1. It doesn't just predict; it prescribes.

**Example Case Study :**

**Scenario :**  Clan 1 has a 48% win probability against Clan 2.

**AI Insight :** You are trailing in preparation by 0.85 units.

**Actionable Advice :** "Target managers with 0% training bonuses. Increasing your Association average by just 1.0 will flip your win chance to 62%.

**""Few vs. All" Strategy :**

The assistant identifies that improvements are often most efficient when targeted at a few specific managers (the "weak links" with low activity) rather than demanding extra resources from the entire association.4. 

# Final Results Summary :
1. **Model Accuracy:** 58.6%
2. **Primary Drivers:** Training Bonus Mean Diff, Top 3 Stars Max Diff.
3. **Efficiency Gain:** High-confidence predictions allow associations to save resources on "sure wins" and "guaranteed losses," focusing items only on "toss-up" matches.
