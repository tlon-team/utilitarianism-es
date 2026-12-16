# utilitarianism-es

This repository hosts the source files for the Spanish translation of `utilitarianism.net`. This translation is published at [utilitarismo.net](https://utilitarismo.net/).

## [internal] How this repo relates to the official site

- `utilitarianism-es` (this repo) is the source of the translation. Citations are written as `{{< cite Key >}}` shortcodes, and all edits are made here.
- [utilitarianism-es-cite](https://github.com/tlon-team/utilitarianism-es-cite) is generated from this repo, with every shortcode replaced by the formatted citation. Never edit it by hand.
- The official site, [whyboris/utilitarianism.net](https://github.com/whyboris/utilitarianism.net), takes the content of `utilitarianism-es-cite` in its `content/es/` directory. Our pull requests come from our fork, [tlon-team/utilitarianism.net](https://github.com/tlon-team/utilitarianism.net).

**Never copy `content/es/` from the official site over this repo: that would replace the shortcodes with plain text.**

### Process for propagating changes to the official site

1. Check whether anyone has edited the Spanish pages in the official repo since our last pull request (`git log -- content/es` in an updated clone). If so, make the same edits here by hand.
2. Commit and push your changes in this repo.
3. Regenerate `utilitarianism-es-cite`: copy the files of this repo to it, except `readme.md`, and replace the shortcodes with citations (`tlon-tex-replace-keys-with-citations-in-dir`, part of the [tlon](https://github.com/tlon-team/tlon) Emacs package). Check that no `{{< cite` remains, then commit and push.
4. In the fork, update `main` from the official repo and create a branch from it (e.g. `update-spanish-translation`).
5. Copy the files of `utilitarianism-es-cite` to `content/es/`, overwriting the existing ones, except `.git`, `.gitignore`, `.dir-locals.el`, `readme.md` and the `imagenes` directory. The site keeps its images in `static/img/`: if an image changed, copy it there.
6. Build the site with `hugo` and check the Spanish pages, including the internal links.
7. Commit, push the branch and open a pull request against `main` of `whyboris/utilitarianism.net`.


<!-- Local Variables: -->
<!-- jinx-languages: "en" -->
<!-- flycheck-languagetool-language: "en" -->
<!-- End: -->
