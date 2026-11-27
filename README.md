# CSV import with transform processing script

Transform CSV and import them automatically

The tranformation rules are defined in /lib/transforms folder and associated schema in /lib/schemas folder.

## What the processing sets on the dataset

The processing sends the `schema` of `lib/schemas/<processType>.ts` (titles, `x-group`, `x-refersTo` concepts, `x-labels`, `x-capabilities`) only when it creates the dataset (`datasetMode: 'create'`). In `update` mode it only pushes the CSV: the schema of an existing dataset lives on the dataset, not in this repository, and a schema change in the repository reaches it only by recreating the dataset.

It never sends extensions, description, license, topics or the `modified` date (the publication date of the source vintage): set them on the dataset through the API or the back office, and set the extensions again after each recreation. Data Fair refuses a patch of `schema` or `extensions` (409) until the dataset is `finalized`, which can take one or two hours for a dataset of a few million lines.

## Contributing

- Do not change the rule "schema sent only in `create` mode": the other process types (bpe, cnam, cog, icpe, merimee, rnic) rely on it. Guard any new behaviour with `datasetMode === 'create'` and the existence of the file of the `processType`, so that it only affects that type.
- Columns: add columns freely, remove one only when the information has really disappeared from the source, and keep the column keys stable. The datasets have consumers.
- The reference pattern is `rnic`, an explicit mapping `{ key: item.source }`. When the source already has clean column names (`bpe`), prefer a pass-through transform with an exhaustive schema.

## BPE (Base Permanente des Équipements, INSEE)

- The source URL keeps the same node id and only the file name changes with the vintage: `https://www.insee.fr/fr/statistiques/fichier/8217525/BPE<YY>.zip`. Layout and labels: `.../metadonnees/source/fichier/BPE<YY>_dessin_fichier.csv` and `..._varmod.csv`. When a new vintage is published, the previous file is removed and answers 500: this is not an outage, look up the new file name on `https://www.insee.fr/fr/statistiques/8217525`.
- Since 2025 the source provides `LATITUDE` / `LONGITUDE`, so the transform is an identity. It also rounds `LAMBERT_X` / `LAMBERT_Y` to the metre and latitude / longitude to 5 decimals: the precision loss comes from INSEE, not from the processing.
