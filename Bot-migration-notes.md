I created a new local git repo

1. Copied all the files from Pylon the repo. There's no way to download all the code at once, so sadly, it's a big copy/paste operation.
2. One of the major compiler issues is the `discord` component, using the IDE I shift-clicked the `discord` entry and found `lib.pylon.discord.d.ts`. Copied that into a dedicated `pylon` directory. That module isn't imported in Pylon code, probably as a convenience, so I imported it everywhere.
3. Same for `pylon` and `lib.pylon.d.ts`.