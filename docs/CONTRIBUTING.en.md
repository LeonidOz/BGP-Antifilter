# Contributing to BGP Antifilter

[Русский](../CONTRIBUTING.md) | [Code of conduct](CODE_OF_CONDUCT.en.md)

## Questions, bugs, and ideas

[Search existing issues](https://github.com/LeonidOz/BGP-Antifilter/issues) first.
If you find no match, [choose a form](https://github.com/LeonidOz/BGP-Antifilter/issues/new/choose).
English and Russian are both welcome.

- If an address is missing from the panel's route list, choose **List issue**.
  Include an example address and the result of the IP or domain check.
- If the panel lists the route but the BGP peer rejects it, choose **BGP and routing**.
  Include the session state and router model.
- Other forms cover bug reports, feature requests, and setup questions.

Remove secrets and personal information from logs and screenshots.
Keep `.env` files and full backups out of public posts.
[Report vulnerabilities privately](SECURITY.en.md).

## Submitting changes

1. For a large change, open an issue first to describe the problem and expected behavior.
2. Fork the repository and create a branch from the latest `main`.
   The [development guide](development.en.md) covers local setup and the project layout.
3. Keep each pull request focused on one task. Include a regression test for bug fixes.
   Update both languages when changing the interface or documentation.
4. Check your changes and open a pull request against `main`. Link any related issue,
   share test results, and explain any impact on existing installations.

## Checks

- Python — `python -m unittest discover -s tests`.
- Web panel — `node --test tests/js/admin-modules.test.mjs` and the affected workflow on desktop and mobile.
- Docker Compose — `docker compose --env-file .env.example config --quiet`.
- Documentation — check links, commands, and consistency across languages.

Choose checks that cover the affected components. See the [development guide](development.en.md)
for dependencies and additional tests. Mention any checks you could not run, for example
because you did not have a BGP peer or other hardware available.
