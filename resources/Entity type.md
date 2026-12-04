---
aliases: [Entity Type]
tags: [resource/taxonomy]
---

# Entity Type

#### Individual Dragon
A specific named dragon.
- **YAML Relational Properties:** `member_of_species`, `same_species_as`, `related_to`, `adaptation_of`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Individual Dragon"]
> ```

#### Species
An entire species of dragons.
- **YAML Relational Properties:** `has_members`, `related_to`, `adaptation_of`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Species"]
> ```

#### Race or Population
A dragon race, subsect of a population, or an entire population.
- **YAML Relational Properties:** `member_of_species`, `has_members`, `related_to`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Race or Population"]
> ```

#### Mythological Archetype
A recurring symbolic or primordial dragon motif across traditions.
- **YAML Relational Properties:** `related_to`, `adaptation_of`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Mythological Archetype"]
> ```

#### Uncertain
Classification pending further research.
- **YAML Relational Properties:** `related_to`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Uncertain"]
> ```

#### Not A Dragon
Classification pending further research.
- **YAML Relational Properties:** `related_to`

> [!example]- Matching Entries
> ```query
> ["entity_type": "Entity type#Not A Dragon"]
> ```