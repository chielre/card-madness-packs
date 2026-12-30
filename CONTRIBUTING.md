# Contributing

Thanks for contributing to the Card Madness Community Packs repository!   
This repo is **community-driven** and focuses on **packs of cards for the game** (not the [game engine](https://github.com/chielre/card-madness)).

## Quick rules

- All packs **must** be licensed under **CC BY-NC-SA 4.0**.
- Only submit content you **own** or have **permission** to redistribute under CC BY-NC-SA 4.0.
- **No commercial use**: packs may not be sold or used to generate profit.
- Keep it respectful and original. No hate speech, harassment, or illegal content.

---

## Pack guidelines

* Cards should be at least **80%** compatible with other packs.
* Use the NSFW tag responsibly. When in doubt, it is better to be careful.
* Do not use the `cm_` prefix in packs, as this is reserved for official Card Madness packs.
* Packs should never negatively target groups of people.
* Visual content, such as logos, backgrounds, and music, should be in English.
* Translations should stay on the same line and preserve the original context.

These guidelines are meant to point you in the right direction. They are not black and white rules. Every pack is reviewed before publishing. Please follow the guidelines to make the review process as quick and easy as possible.


## How to contribute

### 1) Report an issue
Found a bug, typo, broken metadata, or missing content?
- Open an Issue with:
  - Pack name
  - What’s wrong
  - Suggested fix (if you have one)

### 2) Add or update a pack (Pull Request)
1. Fork the repository
2. Create a new branch: `feature/pack-<pack-id>` or `fix/<pack-id>-<short-desc>`
3. Add or update files (see **Pack format** below)
4. Open a Pull Request

---

## Pack format (required)

_Documentation coming soon, refer to cm\_ packs_

### Czar questions (optional)

A host can let the players vote on who becomes the czar. The question comes from the selected packs, for example "Who went on holiday most recently?". Add them as `czar_questions` to every file in `cards/`:

```json
{
    "black": [],
    "white": [],
    "czar_questions": [
        "Who went on holiday most recently?"
    ]
}
```

* We recommend **3 to 6 questions** per pack, but the number is up to you.
* The answer must always be the name of a player, so start with "Who".
* Players can also vote for themselves.
* Keep the questions on the same line in every language, just like the cards.
* `:name` and `:answer` do not work in these questions.
