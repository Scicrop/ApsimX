# Run a playlist: `--playlist`

Runs the simulations listed in a `Playlist` node of the file.

```bash
Models trials.apsimx --playlist MyPlaylist
```

- The argument (short form `-p`) is the name of the `Playlist` node, which must exist and be enabled.
- The playlist text holds simulation or experiment names, separated by commas or new lines. `*` matches any text and `#` matches one character.
- A playlist can be created from a [command file](apply.md):

```text
add new Playlist to [Simulations] name MyPlaylist
[MyPlaylist].Text=Dryland*
save trials.apsimx
```

**GUI equivalent:** run a `Playlist` node, or *Add to Playlist*.

**Source:** `Models/Core/Run/Playlist.cs`

[Back to index](README.md)
