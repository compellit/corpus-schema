# corpus-schema

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24586448.svg)](https://doi.org/10.5281/zenodo.24586448)

TEI schema for the corpora of the [COMPEL](https://compellit.github.io) project.

- `compel-schema.odd`: the TEI customization (ODD), with Schematron rules.
- `out/compel-schema.rng`: the RelaxNG schema generated from the ODD, with the Schematron rules embedded.

The corpus files point to the schema with this processing instruction:

```xml
<?xml-model href="https://raw.githubusercontent.com/compellit/corpus-schema/main/out/compel-schema.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
```
