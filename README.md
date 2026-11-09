# Router Engineering Repository
*Made By Daniel McBride*

---

## Introduction
Welcome to my router engineering repository. This space serves as a way of sharing my work and documenting my journey through low level system design. This is a place to share my learning, and show how I adapted to mistakes.
I will not only be taking the role as a systems engineer but also both a security engineer and a hacker. After completing a running design of the version I just created, I will run multiple vulnerability tests attempting to break the system in any way I can. This will be through the use of custom made tools and scripts. After that I will prepare the next version to defend these vulnerabilties.

### File Structure
```text
main/
└── SecurityMain.md
└── AttacksMain.md
└── ReviewMain.md
├── v1/
│   ├── Description.md
│   ├── Review.md
│   ├── Design/            <-- Contains the planning phase of this version, will include mistakes that I anticipated and prepared for.
│   ├── Code/              <-- Just the code to make a running copy of this version.
│   ├── Security/          <-- Defence changes made from the previous version's vulnerabilities. Can also include anticipated defences
│   │   └── Security.md
│   ├── Attacks/           <-- Attacks that I made which hurt this version. Ranges from a full RCE to a slight outcome change
│   │   └── Attacks.md
└── v2/
```
---

## Markdowns

### Overview Markdowns 
Placed in the main folder, gives a general description of all versions

#### [SecurityMain](./SecurityMain.md)
This is an overview of all the security throughout the versions. To be used as a timeline to see how I've adapted to my attacks

#### [AttacksMain](./AttacksMain.md)
This is an overview of all the bypasses and attacks throughout the versions. As with all the main markdowns, this will be a timeline portraying my adaptations overtime

#### [ReviewMain](./ReviewMain.md)
This is an overview of how I've changed and adapted my logical thinking towards coding and software design throughout the versions.

### Individual Markdowns
Placed in individual versions folders, includes a detail overview of each design aspect.

#### Description
Describes my logical thinking and different coding ideas that i've used.

#### Review
An overview of the entire version. This is me looking back and seeing where I could improve and what went well

#### Security
Specific security concepts I included to defend against the previous version's vulnerabilities.

#### Attacks
Attacks that I made. Will include attacks that got through as well as attacks that were successfully defended.
