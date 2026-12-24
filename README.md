# LiveContainer + SideStore (reloj) — fuente

Fuente de [SideStore](https://sidestore.io) / AltStore con **una sola app**: un derivado personal de
LiveContainer + SideStore que añade soporte de Apple Watch. Las IPA son **sin firmar**: SideStore las firma en tu
iPhone con tu Apple ID. No es una versión oficial de SideStore ni de LiveContainer.

## Añadir la fuente

SideStore → **Fuentes** → **+** → pega:

```
https://raw.githubusercontent.com/Matias-AlM/sidestore-reloj-source/main/apps.json
```

## Cómo se actualiza

Lo mantiene el CI del fork privado (`Matias-AlM/sidestore-reloj`): cada tag `reloj-v*` sube la IPA, su `.sha256`
y el zip de fuentes a un Release de aquí y antepone la versión a `apps.json`. No edites `apps.json` a mano.
Las versiones nuevas salen como pre-release hasta que se den por buenas.

## Licencia y código fuente

**AGPL-3.0** (texto en [LICENSE](LICENSE)). Cada Release incluye, junto a la IPA, el **código fuente
correspondiente** (`sidestore-reloj-fuente-<versión>.zip`: el fork de SideStore y las versiones fijadas de
LiveContainer y dylibify usadas en el build).

Aviso: SideSign, una dependencia de SideStore, no declara licencia.

---

# LiveContainer + SideStore (watch) — source

SideStore / AltStore source with a **single app**: a personal derivative of LiveContainer + SideStore with
Apple Watch support. IPAs are **unsigned**: SideStore signs them on your iPhone with your Apple ID. This is not an
official SideStore or LiveContainer release.

## Add the source

SideStore → **Sources** → **+** → paste:

```
https://raw.githubusercontent.com/Matias-AlM/sidestore-reloj-source/main/apps.json
```

## How it is updated

Maintained by the CI of the private fork (`Matias-AlM/sidestore-reloj`): every `reloj-v*` tag uploads the IPA, its
`.sha256` and the source zip to a Release here and prepends the version to `apps.json`. Do not edit `apps.json` by
hand. New versions ship as pre-releases until they are considered good.

## License and source code

**AGPL-3.0** (see [LICENSE](LICENSE)). Every Release ships the **corresponding source code**
(`sidestore-reloj-fuente-<version>.zip`: the SideStore fork plus the pinned LiveContainer and dylibify revisions
used in the build).

Notice: SideSign, a SideStore dependency, declares no license.
