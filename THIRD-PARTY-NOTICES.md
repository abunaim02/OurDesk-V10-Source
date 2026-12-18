# OurDesk V10.0 — supplemental third-party licence notices

Release: Heart Edition, Windows x64, build 2026-12-18 11:20.

OurDesk is a modified version of [RustDesk](https://github.com/rustdesk/rustdesk). The covered modified work is licensed under GNU AGPL version 3. See [LICENSE](LICENSE). Individual components retain their applicable original terms. Original upstream copyrights and contributions are acknowledged; OurDesk does not claim ownership of them.

## Release-specific notice materials

The release asset `OurDesk-V10.0-Corresponding-Source.zip` contains the collected original notices, licence texts, package metadata and recipient notice inventory, including `licences/Third-Party-Notices-REVIEW.zip`. Refer to those materials together with this supplement. The inventory and candidate-file checks verified 679 attribution rows, 455 distinct associated files, and no missing or hash-mismatched referenced files. That is an inventory integrity check, not a determination that every notice obligation has been satisfied.

The archive retains historical preparation, review and hold labels. They describe earlier preparation and unresolved review issues; they do not add restrictions to recipients' applicable open-source licence rights. The current published archive identity is in [SHA256SUMS.txt](SHA256SUMS.txt). Historical private-baseline hashes are not the current release asset hash.

## Specific upstream attribution and unresolved notices

- **repng 0.2.2:** Ram Kaniyur (quadrupleslap), MIT declared in the original package metadata. [Published package](https://crates.io/crates/repng/0.2.2). Original published registry checksum: `0dd57cd2cb5cc699b3eb4824d654e5a32f3bc013766da4966f71fe94805abbda`.
- **scrap 0.5.0 (modified upstream implementation):** Ram (quadrupleslap), MIT declared in upstream metadata. [Published source](https://docs.rs/crate/scrap/0.5.0/source/).

The original standalone copyright/permission notices for these two packages were not located. The author attribution and available original metadata are retained, and MIT licence text is included in the collected materials. These attributions are not invented copyright notices, and the inclusion of MIT text alone is not proof of complete notice compliance. Original notices should be added if recovered.

For shared_memory 0.12.4, stunclient 0.4.1, target_build_utils 0.3.1 and win-sys 0.3.1, the review identifies Apache-2.0 as a declared alternative; applicable original attribution, modification and NOTICE requirements remain in effect. Original individual notices were not located for these cases. No exclusive relicensing claim is made. The zune-inflate 0.2.54 review index retains a historical unmapped label, but the collected materials include both a Zlib text candidate and a source header with Apache/MIT attribution; the label is not a finding of absent licence text.

## Native libraries and mixed licensing

- FFmpeg: pinned source revision `bfc1195a2bc9b3d88cd4d1fddfb23193a6ef08ee`; recorded configurations enabled GPL, disabled nonfree and disabled version3-only options. The review identifies a conditional GPLv3/AGPLv3 combination route under their respective terms, subject to the incorporated components' actual licences and build inputs. Independent binary-to-configuration verification and patent clearance have not been established. See [FFmpeg legal information](https://ffmpeg.org/legal.html).
- rust-webm: revision `d2c4d3ac133c7b0e4c0f656da710b48391981e64`; historical manifests declare MPL-2.0. No applicable Exhibit B incompatibility notice was identified in the reviewed materials. Any secondary-licence treatment remains subject to [MPL-2.0 section 3.3](https://www.mozilla.org/MPL/2.0/). The original native libwebm notices remain in the collected materials.
- Other native libraries and dependencies retain their respective notices, including IJG/libjpeg attribution where applicable.

## Scope of review

The project owner has elected to proceed with a source-only release based on the documented evidence and the remaining uncertainties. This is not a legal opinion, a compliance certificate, or full licence clearance. The source offer does not restrict recipients' rights under the applicable licences. See also [build-input verification](BUILD-INPUT-VERIFICATION.md).

Primary licence texts: [AGPLv3](https://www.gnu.org/licenses/agpl-3.0.html), [MIT](https://opensource.org/license/mit), [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0), [MPL-2.0](https://www.mozilla.org/MPL/2.0/).
