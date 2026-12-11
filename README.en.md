# Reporters Without Borders (RSF): Press Freedom, Journalist Protection and the World Press Freedom Index

- Date: 2026-12-11 11:07 (Asia/Shanghai)
- Field: Peace (Peace Prize track)
- Status: Open — formal statement, NOT proved

> Honesty boundary: This repository records a topic dossier on a "promising
> Nobel candidate" for the current year. "Promising candidate" reflects public
> visibility and influence only; it is **not a prize prediction and does not claim
> original research**. The cloud runtime has no Lean toolchain or Mathlib cache,
> so `lake build` is not guaranteed; the `sorry` in `Topic.lean` does not mean
> a proof has been completed.

## Background

Reporters Without Borders (French: Reporters sans frontières, RSF; English:
Reporters Without Borders) is an independent, non-profit international NGO
founded in France in 1985, with its international secretariat in Paris. Its
mission is to defend journalists, defend press and speech freedom, and
safeguard the public's right to reliable, plural information; the organization
explicitly grounds its work in Article 19 of the Universal Declaration of Human
Rights (UDHR, 1948) — everyone's right to hold and express opinions and to seek
and receive information.

RSF's core activities include: documenting, investigating and publicly
reporting violations of press and information freedom worldwide; speaking and
lobbying for threatened, imprisoned or killed journalists at government level
and in international fora; providing security support to at-risk journalists
(including digital and physical safety training and assistance); and publishing
the annual World Press Freedom Index (since 2002), which comparatively ranks
about 180 countries and territories on media independence, pluralism,
transparency, legal environment and infrastructure.

Centered on the Paris international secretariat, RSF operates through a global
network of correspondents, several national sections and offices in multiple
cities, and holds consultative status with the United Nations, UNESCO, the
Council of Europe and the International Organization of Francophonie (OIF).
Press freedom is treated as a foundational condition of peace and stability: an
independent, plural press lets the public stay informed, hold power to account,
and protection of journalists and press freedom has long been discussed within
the Nobel Peace Prize's "promoting peace and human rights" lineage. Note that
RSF has **not yet been awarded the Nobel Peace Prize**.

## Proposition

This is an institutional–historical (peace / human-rights) topic with no
mathematizable theorem. The open question can be stated as:

> Whether civil-society-led press-freedom monitoring and journalist-protection
> mechanisms exemplified by RSF systematically reduce the risk of journalist
> persecution over time, improve global information transparency, and exert an
> observable reputational and institutional constraint on governments through
> the annual index and public advocacy.

This proposition belongs to empirical and institutional assessment; this
repository offers no proof, and only marks the open goal with a placeholder
`sorry` in `Topic.lean`.

## Expected Contribution

- Document RSF's founding lineage, structure, consultative status and flagship
  tool (the World Press Freedom Index) as an institutional sample of press-
  freedom protection.
- Provide a traceable factual baseline for studying the causal chain among
  journalist protection, free expression, the public's right to know, and peace
  and stability.
- Offer a public-source reference list for policy, safety-training and
  journalism-ethics discussions.

## Limits and Risks

- Press freedom is a highly politicized issue; governments dispute the index
  rankings and the organization's positions, and RSF has clashed with some
  states over matters such as its UNESCO consultative status; assessment should
  remain neutral.
- The World Press Freedom Index is a composite of subjective indicators; its
  rankings depend on methodology, weights and data sources and should not be
  reduced to a single "good/bad" verdict.
- Whether RSF will be nominated for or awarded the Nobel Peace Prize cannot be
  verified (nominations are sealed for 50 years); this repository makes no
  prize prediction.
- This direction is institutional advocacy and lacks a mathematical statement
  that Lean 4 could formalize; `candidateStatement` is a placeholder stub.

## References

1. RSF German section, official "Unsere Arbeit" (founded 1985, Paris
   headquarters, global correspondent/section/office network, consultative
   status with UN/UNESCO/Council of Europe/OIF, grounded in UDHR Article 19):
   https://www.reporter-ohne-grenzen.de/ueber-uns/unsere-arbeit
2. People's Daily Japan channel: RSF profile and the World Press Freedom Index
   (NGO founded in Paris in 1985; index begun in 2002; covers about 180 countries
   and territories): http://japan.people.com.cn/n/2015/0306/c35467-26646763.html
3. United Nations, Universal Declaration of Human Rights (UDHR), Article 19,
   official text: https://www.un.org/en/about-us/universal-declaration-of-human-rights
4. RSF official World Press Freedom Index page: https://rsf.org/en/index
5. RSF official About page: https://rsf.org/en/about-us

## Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # Line-aligned English abstract (this file)
├── Topic.lean       # Lean 4 open-problem stub (sorry = open goal, no proof)
├── lakefile.toml    # Lake config; lean_lib name NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # Ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## License

This repository is released under the Apache-2.0 license; contents are a
compilation of public sources and do not represent any institution's position.
