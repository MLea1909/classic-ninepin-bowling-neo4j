# Classic Ninepin Bowling – Central Region

A graph database on classic ninepin bowling (9-pin) for clubs in Croatia's Central Region (Zagreb and Zagreb County), built with Neo4j Aura.

## About

This project was built as part of the *Advanced Databases* course at the Faculty of Science, University of Zagreb (2025).

It models the structure of competitive ninepin bowling in Croatia's Central Region using a graph database. The data was sourced from the Croatian Bowling Association (HKS).

The database captures the relationships between players, the clubs they are members of, the teams they compete for, the leagues those teams play in, and the bowling alleys where home matches are held. It covers 5 leagues across different competition tiers, from the top-level HEP Croatian Bowling Superleague (tier IV) down to regional leagues, with a total of 455 players across 22 clubs and 26 teams.

## Data Model

### Nodes (516 total)

| Type | Count | Properties |
|------|-------|------------|
| `Igrac` (Player) | 455 | ime, prezime, spol, HKS_ID, NBC_ID, kategorija, pravoNastupa, nacionalnost, datumIzdavanjaIskaznice, valjanostIskaznice |
| `Klub` (Club) | 22 | naziv |
| `Ekipa` (Team) | 26 | naziv |
| `Liga` (League) | 5 | naziv, stupanj |
| `Kuglana` (Bowling alley) | 8 | naziv, ulica, grad, brStaza |

### Relationships (993 total)

| Type | From → To |
|------|-----------|
| `JE_CLAN` | Player → Club |
| `NATJECE_SE_ZA` | Player → Team |
| `PRIPADA` | Team → Club |
| `NATJECE_SE_U` | Team → League |
| `DOMACINSTVO_NA` | Team → Bowling alley |

## Sources

- [Neo4j Aura documentation](https://neo4j.com/docs/aura/classic/)
- [Croatian Bowling Association](https://www.kuglanje.hr/)
