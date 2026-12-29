# Small models for searching pictures and text in Polish and English

Two open models, made small enough to download and run on a Mac without a server.

| Files | Made from | What it does | Size |
| --- | --- | --- | --- |
| `look-*`, `look.*` | [SigLIP 2 base, 256 px](https://huggingface.co/google/siglip2-base-patch16-256) by Google | puts pictures and phrases into the same space, to find pictures by describing them | 191 MB |
| `sense*` | [multilingual MiniLM L12](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) by sentence-transformers | compares the meaning of short texts | 37 MB |

They only know the word pieces that Polish and English need. For other languages use the originals.

## Files

The files are in the [releases](../../releases). A `.mlmodelc` is a folder, so its files are there one
by one, with a dot in place of each slash: `sense.mlmodelc.weights.weight.bin` belongs at
`sense.mlmodelc/weights/weight.bin`. `SHA256SUMS` has the checksum of each file.

- `*.mlmodelc`: compiled Core ML models for macOS 15 or newer. They take vectors of word pieces, not
  text: `look-text` 1 × 64 × 768, `sense` 1 × 128 × 384 with a mask, `look-image` a picture of
  1 × 3 × 256 × 256 with values from -1 to 1.
- `*.table`: the vector of each word piece. Two 32-bit numbers (rows, columns), then one 32-bit
  float per row (its scale), then the rows as signed 8-bit numbers.
- `*.vocab.json`: the word pieces in the order of the table, with the merges or the scores that are
  needed to cut a text into pieces.

## Licence

Apache License 2.0, like the originals. See [LICENSE](LICENSE), and [NOTICE](NOTICE) for what was
changed.
