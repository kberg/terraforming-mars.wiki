I created a new local git repo

1. Copied all the files from Pylon the repo. There's no way to download all the code at once, so sadly, it's a big copy/paste operation.
2. One of the major compiler issues is the `discord` component, using the IDE I shift-clicked the `discord` entry and found `lib.pylon.discord.d.ts`. Copied that into a dedicated `pylon` directory.
3. Same for `pylon` and `lib.pylon.d.ts`.
4. The typescript compiler in Pylon is pretty forgiving because once I copied it locally I got all manner of typing errors. So I fixed those.