# CardCast GLC · Idiomas / Language packs

Paquetes de idioma para **CardCast GLC** (overlay de Pokémon TCG GLC para OBS). La app los descarga desde el botón **🌐** del Match Control; no hace falta bajar nada a mano.

Language packs for **CardCast GLC** (a Pokémon TCG GLC overlay for OBS). The app downloads them from the **🌐** button in the Match Control; nothing to fetch by hand.

## Contenido / Contents

La carpeta `packs/` trae / The `packs/` folder has:

- `pokemon-<idioma>.json`: nombres de cartas, ataques, Habilidades y textos, más las etiquetas del overlay en ese idioma (`_labels`) · card names, attacks, Abilities and texts, plus the overlay labels in that language.
- `lang-packs.json`: el índice (idioma, peso, cantidad de cartas y huella `sha256`). La app verifica cada archivo con esa huella antes de guardarlo · the index (language, size, card count and `sha256`); the app checks every file against it before saving it.

Idiomas / Languages: Español (España), Español Latino (`es-419`, con respaldo en el de España / falling back to Spain's), Français, Deutsch, Italiano, Português.

Solo son datos (JSON), nunca código · Data only (JSON), never code.

## Créditos / Credits

- Textos de las cartas / Card texts: [TCGdex cards-database](https://github.com/tcgdex/cards-database) (MIT License).
- Identificadores de cartas / Card ids: [pokemontcg.io data](https://github.com/PokemonTCG/pokemon-tcg-data).
- Pokémon y los nombres de sus cartas son marcas de / Pokémon and its card names are trademarks of Nintendo, Creatures Inc. y/and GAME FREAK inc. Proyecto de fans sin afiliación / Unofficial fan project, not affiliated.
