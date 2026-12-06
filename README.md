# REST basics: a Specbound catalog

A small catalog of rules for OpenAPI 3.1 specs, checked by the
[specbound CLI](https://github.com/arturmiller/specbound-cli). It is built step
by step in the Specbound tutorial video and is meant to be copied, adopted or
forked as a template for your own catalogs.

> Specbound is under active development and not yet released. The catalog
> format (`apiVersion: specbound.example/v1alpha2`) may still change.

## Controls

| Id | Title | Severity |
|---|---|---|
| DOC-001 | The API declares a license | warning |
| DOC-002 | The API uses OpenAPI 3.1 | error |
| OP-001 | Every operation has a camelCase operationId | error |
| OP-002 | Every parameter has a description | error |
| SEC-001 | Every operation requires authentication | error |
| RESP-001 | Every operation documents an error response | warning |

Each control lives in `controls/<id>.yaml`. `catalog.yaml` lists them.

## Adopt it

Add a `.specbound.yaml` to your repository and pin the catalog to a full commit
SHA, so every run checks against exactly the same rules:

```yaml
version: 1
profile:
  - catalog: github:arturmiller/specbound-catalog-rest-basics@<full commit sha>  # v1.0.0
```

To find the SHA of a tag, try it once with the tag. The CLI warns and prints the
SHA it resolved:

```
specbound check --catalog github:arturmiller/specbound-catalog-rest-basics@v1.0.0
```

## Try the example

`example/` holds the Bookshelf API from the tutorial. `specbound check` works
on a Git repository, so copy the folder and commit it first:

```
cp -r example ~/bookshelf && cd ~/bookshelf
git init && git add -A && git commit -m "Bookshelf API"
specbound check --catalog github:arturmiller/specbound-catalog-rest-basics@v1.0.0
```

## License

Apache-2.0
