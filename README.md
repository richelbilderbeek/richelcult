# RichelCult

<!-- markdownlint-disable MD013 --><!-- Badges cannot be split up over lines, hence will break 80 characters per line -->

[![Check links](https://github.com/richelbilderbeek/richelcult/actions/workflows/check_links.yaml/badge.svg?branch=main)](https://github.com/richelbilderbeek/richelcult/actions/workflows/check_links.yaml)
[![Check Markdown](https://github.com/richelbilderbeek/richelcult/actions/workflows/check_markdown.yaml/badge.svg?branch=main)](https://github.com/richelbilderbeek/richelcult/actions/workflows/check_markdown.yaml)
[![Create the Zensical website](https://github.com/richelbilderbeek/richelcult/actions/workflows/create_zensical_website.yaml/badge.svg?branch=main)](https://github.com/richelbilderbeek/richelcult/actions/workflows/create_zensical_website.yaml)

<!-- markdownlint-enable MD013 -->

Cult made by Richèl Bilderbeek.

- [Go to the nicely rendered site](https://richelbilderbeek.github.io/richelcult/)
- [Go to the website's source](docs/README.md)

The RichelCult pages were originally part of
[richelbilderbeek.nl](https://github.com/richelbilderbeek/richelbilderbeeknl).

## Files used by continuous integration scripts

<!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

Filename                                    |Description
--------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------
[`mlc_config.json`](mlc_config.json)        |Configuration of the link checker, use `markdown-link-check --config mlc_config.json --quiet docs/**/*.md` to do link checking locally
[`.markdownlint.jsonc`](.markdownlint.jsonc)|Configuration of the Markdown linter, use [`./scripts/fix_markdown_style_errors.sh`](scripts/fix_markdown_style_errors.sh) to do markdown linting locally
[`zensical.toml`](zensical.toml)            |Configuration of the website, use [`./scripts/deploy_zensical_website_locally.sh`](scripts/deploy_zensical_website_locally.sh) to view the website locally

<!-- markdownlint-enable MD013 -->
