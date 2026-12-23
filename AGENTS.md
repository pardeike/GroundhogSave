# Project workflow

- Run `env -u RIMWORLD_MOD_DIR ./scripts/build-quiet.sh` for the local Release build and all checks. It never deploys.
- Set `RIMWORLD_MOD_DIR` to the RimWorld 1.7 `Mods` directory to also deploy and create the ZIP. A running game stops the deployment.
- The command prints `ok`, or the failed step and the log path.
- `.steam-mods.json` repeats the mod version, the package versions and the image sizes for `modctl validate` in steam-mods. Update it when they change.
- The local build writes the public package to `.builds/package/` and tests the installer in disposable folders.
- Keep `scripts/rimworld_deploy_guard.py` as rendered from the steam-mods template. Put mod-specific deploy logic in `scripts/package.py`.
- The workflow never starts or stops the game.
- Read `scripts/README.md` before packaging or changing the version layout.
- Keep the original root `Assemblies/` and `Languages/` unchanged.
- Build current code into `1.7/`. Put current resources under `1.7/`.
- The root DLL differs from the published 1.6 DLL. Never package the checkout by copying its root payload.
- Package 1.6 from the checksum-pinned v1.0.0.0 release archive, only in ignored staging output.
- Before updating an existing installation, require its frozen DLLs, languages, and artwork to match the published payload exactly.
- Never rewrite existing frozen files. Refuse mismatches, missing frozen files, extra payload files, and symlinked destinations.
