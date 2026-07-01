# Name Avatar Skill
一个用名字、昵称、网名生成趣味头像的 Codex Skill，支持可爱风、抽象风和背景色选择。
`name-avatar` is a Codex skill for generating safe, fun 1:1 avatar images from a user's real name, English name, nickname, handle, or screen name.

The skill always asks the user to choose style and background color before generation. In Codex environments that support choice UI, it should present these as point-and-click choices to keep the flow low-friction.

Style choices:

- Minimal-cute
- Abstract
- Both styles

Default background color choices:

- Soft warm white
- Pastel pink
- Pastel blue
- Mint green
- Sunny yellow
- Lavender
- Custom color

It includes safety rules to avoid copyrighted characters, logos, celebrity likenesses, sexual content, graphic violence, political content, hate, harassment, and other risky public-avatar outputs.

## Repository Structure

```text
.
├── README.md
└── name-avatar/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── assets/
    │   ├── reference-cute/
    │   └── reference-abstract/
    └── references/style-guide.md
```

## Install Locally

Copy or symlink the `name-avatar/` folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R name-avatar ~/.codex/skills/
```

Then invoke it with:

```text
Use $name-avatar to generate an avatar from the name "Nova".
```

## Reference Images

Place style reference images in:

- `name-avatar/assets/reference-cute/`
- `name-avatar/assets/reference-abstract/`

Only add images you have permission to publish if this repository will be pushed to GitHub. The skill uses reference images for broad style traits only and should not copy protected characters, artwork, logos, or distinctive compositions.

The public repo intentionally ignores `source-*.jpg` inspiration images by default. Keep those files local unless you own the rights or have permission to publish them.

## Validation

Validate the skill folder with:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py name-avatar
```

If your Python environment reports `ModuleNotFoundError: No module named 'yaml'`, install `PyYAML` in that environment and run the validation command again.

Suggested manual checks:

- `林小雨` with minimal-cute style.
- `Nova` with abstract style.
- `半糖星球` with both styles.
- A custom background color such as `#F7D7E8`.
- A risky nickname to confirm the skill rewrites unsafe content into a safe visual metaphor.
