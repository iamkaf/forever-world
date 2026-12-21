# Forever World

![Two players in diamond armor sitting on a wooden deck at night while a firework bursts overhead.](images/banner.png)

This world does not get thrown away.

Not when the next Minecraft version ships. Not because a shader looks dated. Same chunks, same mistakes, same house. The pack exists so that save still loads.

That is a fucking promise. I can only make it for mods I will still be here to port. So the only content allowed to live in the server's chunks is mine: [Liteminer](https://modrinth.com/mod/liteminer), [Bonded](https://modrinth.com/mod/bonded), [Mochila](https://modrinth.com/mod/mochila), [Torch Toss](https://modrinth.com/mod/torch-toss), [SnapShears](https://modrinth.com/mod/snapshears), [Valentine](https://modrinth.com/mod/kafs-valentine-special), [Kaf HUD](https://modrinth.com/mod/kaf-hud), [Happy Ghast Improvements](https://modrinth.com/mod/happyghastimprovements), [Gentle Hurt Cam](https://modrinth.com/mod/gentlehurtcam). Amber and Konfig because those need them. A backpack in a chest, a repair bench, Aristea in the dirt. The world remembers those, so I have to remember them too. As long as forever is.

![Liteminer selecting a small tunnel through deepslate.](images/liteminer.webp)

![Bonded's tool bench overlay on a pickaxe.](images/bonded.webp)

![A row of Mochila backpacks.](images/mochila.webp)

![A potted Aristea on a shelf.](images/valentine.webp)

![A mushroom house in a valley with wheat fields, roses, and a campfire.](images/house.webp)

Sodium, Iris, Lithium, the sound mods, the shader folder, C2ME, JEI, all of that can come and go. The save does not know they were there. If they vanish we change the pack and keep playing. I will not put anyone else's blocks in this world. I cannot promise those still exist.

![Two players sitting on a garden bench by a campfire.](images/together.webp)

Forever World 1.4.0 is for Minecraft 26.4.1 with Fabric Loader 0.20.1. Use Java 25 in the launcher.

## Play

Forever World 1.4.0 is available from GitHub Releases, [CurseForge](https://www.curseforge.com/minecraft/modpacks/forever-world), and the [Maven repository](https://maven.kaf.sh/com/iamkaf/modpacks/forever-world/1.4.0/forever-world-1.4.0-client.mrpack). Import the client `.mrpack` in Prism or whatever else eats Modrinth packs. Complementary Unbound is already in the instance. The CurseForge edition omits Borderless Fullscreen and Sounds because they have no Minecraft 26.4.1 files there.

## Host

For a persistent dedicated server, use [Pastel](https://kaf.sh/pastel). It verifies the server files, installs Fabric and Java, and keeps Minecraft running. `just run-server` is for working on this repository. Pastel is for running the published pack.

From an empty server directory:

```bash
curl -fsSL https://kaf.sh/pastel/install.sh | sh
./pastel install com.iamkaf.modpacks:forever-world:1.4.0:client -repo https://maven.kaf.sh
./pastel run
```

Pastel installs from the client pack and leaves client-only files off the dedicated server. Running the server means you agree to [Minecraft's EULA](https://aka.ms/MinecraftEULA).

## Building it

This repo is the source for `com.iamkaf.modpacks:forever-world`. [Swatch](https://github.com/iamkaf/palette) reads `pack.toml` and prepares the pack. The lockfile records the exact files that were installed, including their hashes and download URLs.

Most entries are one line:

```toml
[client_mods]
sodium = "mc26.4-0.9.4-fabric"
```

When a project tagged a file only for a neighbouring Minecraft version, the entry names it: `yacl = { version = "3.9.12+26.4-fabric", minecraft = "26.4" }`.

`[mods]` loads on both sides. `[client_mods]` stays off the server. `[server_mods]` stays off the client. `[shaders]` contains client shader packs.

```bash
swatch install
swatch stage all
just run-client
just run-server
just run-pair
```

`swatch install` resolves and downloads the locked files. `swatch stage all` writes complete client and server trees under `build/stage/`. The `just` recipes stage those trees before launching the static Modstage client, server, or TeaKit pair. `just run-pair-xvfb` runs the pair in a background X server.

Maintainers need Swatch on `PATH`, or can set `SWATCH_BIN` to its executable.

To check the project without launching Minecraft:

```bash
just check
```

### Versioning

Forever World stays on the 1.x line. Minecraft version bumps and changes to mods, resource packs, or shaders increment the minor version. Fixes to the glue that do not change those inputs increment the patch version.

CurseForge files are resolved with Packwiz and pinned in `pack.lock.toml`. Content exceptions under `[publish.curseforge]` refer to stable content IDs, not filenames. Run `swatch install --curseforge` when a changed pack needs new CurseForge mappings. Swatch runs `packwiz` from `PATH`; `PACKWIZ_BIN` can override the command.

`just publish-dry` prepares a publication preview without uploading. Swatch checks the manifest, lockfile, authored files, configured destinations, and prepared artifact hashes.

Releases go out from the release host, which dispatches both workflows from `main`. The Release workflow builds the commit the host names and refuses a `v<version>` tag that points anywhere else. It stages the pack and reruns the TeaKit client and dedicated server pair under Xvfb before it prepares any release bytes. It then signs `release.json` through Sigstore, creates GitHub provenance attestations, verifies both kinds of proof, and hands the client `.mrpack` and the CurseForge zip to the host, which uploads them to Modrinth and CurseForge. The Publish workflow then downloads that run's verified files, checks the signature and attestations again, and runs `swatch publish --only github,maven`. Pull requests and ordinary pushes never publish.

The Maven upload uses a one-hour token that the run gets from Kaf Maven with its GitHub OIDC identity, which is why releases run from `main`. The workflows use their GitHub token for GitHub Releases and need no other secrets. Swatch prepares once, and every destination gets those same verified bytes.

The release host records every platform upload before it sends it, so it never uploads the same file twice. When a CurseForge upload does not answer, the host asks whether the file arrived instead of sending it again.

TeaKit is only for the pair check. It never goes in the pack, and it does not change Fabric Loader 0.20.1.

## License

Forever World's original source is licensed under the [PolyForm Shield License 1.0.0](LICENSE). Read the license before redistributing the repository or using it in another product.

The mods and shaderpacks keep their own licenses. I'm not relicensing Sodium.
