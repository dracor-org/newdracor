# newdracor

Starter repository for new DraCor corpora

This is a template repository you can use to start a new DraCor corpus. After
creating a new repository you need to:

- adjust [corpus.xml](corpus.xml)
  - replace all instances of "new" with the short name of the new corpus
  - edit the `<title>` element
  - edit the `<projectDesc>`
  - edit the `<revisionDesc>` to reflect the current date and status
- adjust [CITATION.cff](CITATION.cff)
  - replace all instances of "new" with the short name of the new corpus
  - add authors, abstract and keywords
  - uncomment optional fields as needed
  - remove all commented-out fields that are not used
- choose the licence of the corpus: it must match the licence of the plays
  and their sources. The template deliberately declares no licence; the
  first release sets it up (see [Releasing](#releasing))
- edit this README and replace this text with information about your corpus

## Releasing

Prepare releases with the [Release](.github/workflows/release.yml)
workflow, which uses the
[DraCor release action](https://github.com/dracor-org/dracor-release-action),
rather than creating them by hand on GitHub. Run it from the Actions tab
(**Actions → Release → Run workflow**). It validates the TEI files,
determines the version, checks
[corpus.xml](corpus.xml) and [CITATION.cff](CITATION.cff) for consistency,
sets `version` and `date-released` in CITATION.cff, commits to `main` and
creates a draft release. The job summary explains how to complete the
release. Run it with *dry-run* first to see what would happen. Validation is
skipped if the same TEI files have already been validated by an earlier
release run or a manual run of the Validate TEI documents workflow.

Versions follow [SemVer](https://semver.org) without a `v` prefix. By default
each release increments the minor version (1.1.0, 1.2.0, …). Choose a *bump*
or enter a *version* to override this. A manual version must directly follow
the latest release.

The workflow also sets up the licence. Choose it as *license* for the first
release, and the workflow adds a LICENSE file with the full licence text, the
`<licence>` in corpus.xml and the `license` in CITATION.cff. Later releases
leave *license* at "none"; the workflow never changes a licence that is
already declared.

If none of the licences offered as *license* fits the corpus, you are free
to set up the licence information yourself before the first release:

- add a `<licence>` with the URL of the licence as `target` to an
  `<availability>` in the `<publicationStmt>` of corpus.xml
- add the full licence text as LICENSE
- set `license` in CITATION.cff to its
  [SPDX identifier](https://spdx.org/licenses/)

Then run the workflow with *license* left at "none". You can also
[open an issue](https://github.com/dracor-org/dracor-release-action/issues)
to ask for the licence to be added to the release action.

The first release is done in two steps, so that the concept DOI from Zenodo
can be included in the first stable release:

1. Switch on the repository in the
   [Zenodo GitHub settings](https://zenodo.org/account/settings/github/).
2. Run the workflow with the corpus licence as *license*. It sets up the
   licence and prepares the release candidate `1.0.0-rc.1`. Publish the
   draft release.
3. Copy the concept DOI from the Zenodo record ("Cite all versions").
4. Run the workflow again with that DOI as *concept-doi*. It adds the DOI to
   corpus.xml and CITATION.cff and prepares `1.0.0`. Publish the draft
   release.

Zenodo takes the metadata of the archived release from CITATION.cff. Avoid a
`.zenodo.json` file unless you need fields that CITATION.cff cannot express,
as Zenodo then ignores CITATION.cff.

Releases are made by committing to `main` with the workflow token, so `main`
must not be protected against pushes from GitHub Actions.
