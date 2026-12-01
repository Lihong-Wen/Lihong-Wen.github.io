# Lihong Wen's Academic Homepage

Personal academic homepage of Lihong Wen (温丽红), Ph.D. candidate at the Muroran Institute of Technology.

Built with the [academic-homepage](https://github.com/luost26/academic-homepage) Jekyll template by Shitong Luo.
The favicon is the brain emoji from [Twemoji](https://github.com/twitter/twemoji) (CC-BY 4.0).

## Updating content

| What | Where |
| --- | --- |
| Name, bio, education, awards, links, photo | `_data/profile.yml` |
| Publications (one file per paper) | `_publications/<year>/*.md` |
| News | `_news/*.md` |
| Bold / linked author names | `_data/authors.yml` |
| Navigation bar | `_data/navigation.yml` |

When a paper is accepted, change its `pub_last` badge from `badge-secondary">Under Review` to
`badge-success">To Appear` (or remove it once published), and set `pub` / `pub_date` to the venue and year.
