# Contributing to Aditya’s Agent Recipes

I welcome fixes, clearer setup instructions, and recipes that teach a new
agent pattern. Please keep each change focused so others can try it easily.

## Report a problem

Open an issue in this repository using the [bug report template](.github/ISSUE_TEMPLATE/bug_report.md).
Include the recipe path, the command you ran, what you expected, and what
happened. Remove keys, tokens, personal data, and private project details
from logs and screenshots.

## Propose a recipe

Use the [recipe proposal template](.github/ISSUE_TEMPLATE/propose-a-new-recipe.md)
to explain what the agent does and how it differs from existing recipes.
Wait for approval before adding a new recipe under `contrib/<language>/<name>/`.
For fixes to an existing recipe, go straight to the change.

## Prepare a pull request

1. Follow the [recipe checklist](docs/recipe-checklist.md) and the
   [language guide](docs/recipe-handbook/README.md) for your recipe.
2. Document the required credentials, services, and run commands. Keep real
   credentials out of the repository and use placeholders in `.env.example`.
3. Run the relevant tests and validation checks. Include the commands and
   results in your pull request, along with any checks you could not run.
4. Keep changes to [repo skills](.agents/skills/) separate from recipe and
   plugin changes. Preserve existing license and attribution notices.

Please keep feedback specific and respectful. A short reproduction or a
before-and-after description helps me review the change.
