# Aditya’s Agent Recipes · Plugins

The [retail plugin](retail/) gives a coding assistant two skills for building
shopping applications. Choose a skill to build your own version or open its
companion recipe to run the existing application.

| Task | Plugin skill | Companion recipe |
| --- | --- | --- |
| Find products by describing them in everyday language | [Product search](retail/skills/product-search/) | [Search agent](../contrib/python/retail-product-search/) |
| Preview an outfit in an image or a short video | [Virtual try-on](retail/skills/virtual-tryon/) | [Try-on agent](../contrib/python/retail-virtual-tryon/) |

Both skills use Google Cloud services. Review the prerequisites and costs in
the skill guide before provisioning resources.

## Install a skill

From the project root, run the command for the skill you want.

```bash
npx skills add ./plugins/retail --skill retail-product-search
npx skills add ./plugins/retail --skill retail-virtual-tryon
```

The path points to the retail plugin. The separate `.agents/skills/`
directory contains tools for maintaining this repository.

To make both skills available locally, run these commands from the project root.

```bash
cd plugins/retail
make surface
```

## Contribute a plugin

See [Plugin Layout and Specification](../docs/recipe-handbook/plugins.md) and
the [recipe checklist](../docs/recipe-checklist.md) for structure, schema, and
validation rules.

[Project home](../README.md) · [Core patterns](../core/) · [Community recipes](../contrib/)
