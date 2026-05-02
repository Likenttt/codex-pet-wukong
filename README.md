# Wukong, a Codex Pet

A tiny Sun Wukong made to guard your codebase and scare away bugs.

What does your Codex pet look like?

<img src="./pets/wukong/spritesheet.webp" alt="Wukong Codex pet spritesheet" width="360">

## Files

```text
pets/wukong/
  pet.json
  spritesheet.webp
```

- `pet.json` defines the pet metadata used by Codex.
- `spritesheet.webp` contains the animated pet sprite atlas.

## Install

Clone this repository, then copy the pet folder into your local Codex pets directory:

```bash
git clone git@github.com:Likenttt/codex-pet-wukong.git
mkdir -p ~/.codex/pets
cp -R codex-pet-wukong/pets/wukong ~/.codex/pets/wukong
```

If Codex is already running, restart Codex Desktop after copying the files so it can load the new pet.

## Update

To update an existing install:

```bash
cd codex-pet-wukong
git pull
rm -rf ~/.codex/pets/wukong
cp -R pets/wukong ~/.codex/pets/wukong
```

## Uninstall

Remove the local pet folder:

```bash
rm -rf ~/.codex/pets/wukong
```

Restart Codex Desktop if the pet is still shown in the app.

## Package Metadata

```json
{
  "id": "wukong",
  "displayName": "Wukong",
  "spritesheetPath": "spritesheet.webp"
}
```

## Notes

This pet was generated and assembled for the Codex custom pet format. It is inspired by the public-domain mythological figure Sun Wukong and is not affiliated with any specific game, film, anime, or franchise.
