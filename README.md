<p align="center">
  <a href="https://astrona.io/courses/sigstore">
    <img src="https://astrona.io/courses/sigstore/banner.svg" alt="Sigstore: course domains on Astrona" width="100%">
  </a>
</p>

# ATP023 — Sigstore

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. There is no official Sigstore
certification exam, so the domains and weights are Astrona's own and
`examPreparation` is off. Everything is written for cosign v3.1.4 and the
Sigstore services and charts pinned in each course.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Fundamentals, Supply Chain Risks & Architecture | 10 % | [ATS118](https://github.com/astrona-io/ATS118) | Draft, written, not yet run |
| STG002 | Cosign Container & Blob Artifact Signing | 20 % | [ATS119](https://github.com/astrona-io/ATS119) | Draft, written, not yet run |
| STG003 | Keyless Signing With Fulcio & OIDC | 25 % | [ATS120](https://github.com/astrona-io/ATS120) | Draft, written, not yet run |
| STG004 | Immutable Auditing With The Rekor Transparency Log | 15 % | [ATS121](https://github.com/astrona-io/ATS121) | Draft, written, not yet run |
| STG005 | Developer Tooling: Gitsign & Language Clients | 15 % | [ATS122](https://github.com/astrona-io/ATS122) | Draft, written, not yet run |
| STG006 | Kubernetes Enforcement With Policy Controller | 15 % | [ATS123](https://github.com/astrona-io/ATS123) | Draft, written, not yet run |

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, with the readings, playgrounds and
labs each stage repository lists in its `astrona.yaml`. That course file does
not exist yet; add it when the first stage is ready to show.
