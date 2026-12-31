# Brecha — Modular Roleplaying System

**Independent rules and systems design | Work in progress**

## Design objective
Brecha is an original tabletop roleplaying system built around modular rules, customizable abilities, and consistency between interacting mechanics. The design separates mechanical behavior from aesthetic representation, so reusable components can be combined without requiring every thematic variation to introduce new rules.

## My contribution
I design the rules, define dependencies among abilities, costs and affinities, analyze edge cases, balance interactions, and maintain consistent documentation.

## Functional model
| Element | Responsibility |
|---|---|
| Character | Holds relevant attributes, resources and available abilities. |
| Ability | Defines prerequisites, a cost, effect and applicable restrictions. |
| Resource | Tracks availability and expenditure in a consistent way. |
| Affinity | Represents a relationship or compatibility that affects interactions. |
| Effect | Specifies mechanical consequences separately from narrative appearance. |
| Rule resolution | Establishes the order of evaluation when multiple conditions interact. |

## Illustrative design exercise
A reusable ability requires a declared cost, a valid target, applicable prerequisites and an effect. Aesthetic representation is a separate descriptive property.

~~~json
{"abilityId":"example-effect","requires":["validTarget"],"cost":{"resource":"example-resource","amount":2},"effect":{"type":"example-modifier","duration":"one-turn"},"presentation":"custom"}
~~~

## Validation matrix
| Scenario | Functional question |
|---|---|
| Insufficient resources | Is the ability prevented before an effect occurs? |
| Conflicting prerequisites | Is there an unambiguous rule for eligibility? |
| Multiple simultaneous effects | Does resolution order change the outcome unexpectedly? |
| Repeated application | Are stacking and duration rules explicitly defined? |
| Visual customization | Does a change in appearance leave the underlying behavior unchanged? |
| New modular component | Can it be introduced without creating contradictions in existing rules? |

## Design process
1. Establish the intended interaction and constraints.
2. Define the smallest reusable mechanical unit.
3. Model dependencies and potential exceptional cases.
4. Analyze combinations for unintended interactions and balancing risks.
5. Document the rule in an accessible format and revise when contradictions emerge.

