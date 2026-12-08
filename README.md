# Dubai: law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Dubai, United Arab Emirates, which global-law reads at `united-arab-emirates/dubai/acts/`.

The law of the Emirate of Dubai (United Arab Emirates) as a git history: one file per article where its numbering permits, one commit per law, decree or judgment, dated the day it took effect and credited to the law or court itself. `git blame` names the law behind every paragraph; checking out a date gives the acts in force that day.

It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

The Arabic texts in `التشريعات/` are those of the Dubai Legislation Portal. The texts in `law/` and `decree/` are the English version the Supreme Legislation Committee publishes; the Committee notes that the Arabic text prevails: "Every effort has been made to produce an accurate and complete English version of this legislation. However, for the purpose of its interpretation and application, reference must be made to the original Arabic text. In case of conflict, the Arabic text will prevail."

## What this repository holds

Dubai legislation in Arabic as the Dubai Legislation Portal publishes it (317 instruments in `التشريعات/`, 1995-2026: 159 laws, 54 decrees, 24 Executive Council resolutions and 80 other decisions, circulars and regulations); the Supreme Legislation Committee's English text of 212 laws and decrees, one file per article (`law/`, `decree/`, 1992-2026); and court decisions in `المحاكم/`: judgments of the Dubai Court of Cassation (Dubai Courts, Arabic) and judgments and orders of the DIFC Courts (English, 2007 onwards). [`STRUCTURE.md`](STRUCTURE.md) sets out the folders. The table below lists the first 110 English acts, under the folder names they had before `law/<year>/<number>/` and `decree/<year>/<number>/`.

| Folder | Act | In force from |
| --- | --- | --- |
| `decree-1992-002/` | Decree No. (2) of 1992 Establishing the Dubai Supply Authority | 28 January 1992 |
| `decree-2001-023/` | Decree No. (23) of 2001 Concerning Fees for Using the Services and Facilities of Public Parks in the Emirate of Dubai | 21 November 2001 |
| `decree-2002-010/` | Decree No. (10) of 2002 Amending Decree No. (10) of 1994 Concerning the Fees of the Dubai Chamber of Commerce and Industry | 26 May 2002 |
| `law-2005-006/` | Law no. (6) of 2005 Regulating the Dubai Courts | 24 April 2005 |
| `law-2005-019/` | Law No. (19) of 2005 Concerning the Financing of the Projects of the Ports, Customs, and Free Zone Corporation | 28 December 2005 |
| `decree-2006-002/` | Decree No. (2) of 2006 Amending Decree No. (1) of 1985 Establishing the Jebel Ali Free Zone Authority | 2 March 2006 |
| `decree-2006-012/` | Decree No. (12) of 2006 Transferring Certain Duties and Responsibilities from the Dubai Municipality to the Roads and Transport Authority | 30 April 2006 |
| `law-2007-012/` | Law No. (12) of 2007 Amending Law No. (1) of 2001 Establishing the Ports, Customs, and Free Zone Corporation | 3 June 2007 |
| `decree-2009-020/` | Decree No. (20) of 2009 Appointing the Director General of the Department of Finance | 18 May 2009 |
| `law-2010-006/` | Law No. (6) of 2010 Repealing Law No. (19) of 2006 Concerning the Signing and Issuance of Dubai International Financial Centre Laws | 4 February 2010 |
| `decree-2010-012/` | Decree No. (12) of 2010 Transferring the Ownership of Land to the Awqaf and Minors Affairs Foundation | 7 June 2010 |
| `decree-2010-017/` | Decree No. (17) of 2010 Conferring the Title “His Excellency” on the Director General of His Highness the Ruler of Dubai’s Court | 5 October 2010 |
| `decree-2015-017/` | Decree No. (17) of 2015 Forming the Board of Executive Directors of the Roads and Transport Authority | 11 May 2015 |
| `decree-2015-018/` | Decree No. (18) of 2015 Amending Decree No. (13) of 1997 Establishing the Mohammed bin Rashid Al Maktoum Charity and Humanitarian Establishment | 11 May 2015 |
| `decree-2015-022/` | Decree No. (22) of 2015 Appointing the Chairman of the Free Zone Council in the Emirate of Dubai | 11 May 2015 |
| `decree-2015-025/` | Decree No. (25) of 2015 Appointing the Director General of the Dubai World Trade Centre Authority | 11 May 2015 |
| `law-2015-015/` | Law No. (15) of 2015 Amending Law No. (17) of 2005 Establishing the Roads and Transport Authority | 11 May 2015 |
| `law-2020-013/` | Law No. (13) of 2020 Regulating the Practice of the Expert Witness Profession before Judicial Authorities in the Emirate of Dubai | 10 December 2020 |
| `law-2021-008/` | Law No. (8) of 2021 Concerning Human Resources Management of Executive Directors/ Chief Executive Officers in the Government of Dubai | 27 April 2021 |
| `law-2022-001/` | Law No. (1) of 2022 Establishing the Dubai Chambers | 10 January 2022 |
| `law-2022-004/` | Law No. (4) of 2022 Regulating Virtual Assets in the Emirate of Dubai | 11 March 2022 |
| `decree-2022-016/` | Decree No. (16) of 2022 Concerning the Dubai Expo 2020 Office | 31 March 2022 |
| `law-2022-013/` | Law No. (13) of 2022 Concerning the Dubai Airports Departure Fee | 22 July 2022 |
| `decree-2022-037/` | Decree No. (37) of 2022 Abolishing the Hamdan bin Mohammed Award for Innovation in Project Management | 2 November 2022 |
| `decree-2022-042/` | Decree No. (42) of 2022 Terminating the Mandate of a Special Tribunal | 13 October 2022 |
| `law-2022-021/` | Law No. (21) of 2022 Repealing Law No. (2) of 2002 Concerning Electronic Transactions and e-Commerce | 13 October 2022 |
| `law-2023-009/` | Law No. (9) of 2023 Regulating the Operation of Autonomous Vehicles in the Emirate of Dubai | 13 July 2023 |
| `decree-2023-024/` | Decree No. (24) of 2023 Establishing the Sheikh Rashid bin Saeed Islamic Institute | 26 June 2023 |
| `decree-2023-029/` | Decree No. (29) of 2023 Determining the Competent Authority in the Emirate of Dubai for Purposes of Implementing Federal Law by Decree No. (6) of 2022 Concerning Cooperat | 14 June 2023 |
| `decree-2023-038/` | Decree No. (38) of 2023 Transferring the Antiquities Section of the Architectural Heritage and Antiquities Department from the Dubai Municipality to the Dubai Culture and | 19 June 2023 |
| `decree-2023-059/` | Decree No. (59) of 2023 Concerning the Supreme Fiscal Committee in the Emirate of Dubai | 21 November 2023 |
| `law-2023-022/` | Law No. (22) of 2023 Concerning the Dubai Digital Authority | 21 November 2023 |
| `law-2023-023/` | Law No. (23) of 2023 Concerning the Digital Dubai Government Establishment | 21 November 2023 |
| `law-2023-024/` | Law No. (24) of 2023 Establishing the Dubai Data and Statistics Establishment | 21 November 2023 |
| `decree-2023-061/` | Decree No. (61) of 2023 Regulating Smallholdings in the Emirate of Dubai | 22 December 2023 |
| `law-2023-030/` | Law No. (30) of 2023 Establishing Parkin Company | 29 December 2023 |
| `decree-2024-013/` | Decree No. (13) of 2024 Establishing the Unified Digital Window for Establishing Companies in the Emirate of Dubai | 15 March 2024 |
| `decree-2024-018/` | Decree No. (18) of 2024 Amalgamating Land Plots into the Dubai World Trade Centre Free Zone | 15 March 2024 |
| `law-2024-001/` | Law No. (1) of 2024 Concerning Tax on Foreign Banks Operating in the Emirate of Dubai | 8 March 2024 |
| `law-2024-002/` | Law No. (2) of 2024 Concerning the Office of His Highness the Crown Prince of Dubai | 1 March 2024 |
| `law-2024-003/` | Law No. (3) of 2024 Establishing the Dubai Community Contributions Establishment | 8 March 2024 |
| `law-2024-005/` | Law No. (5) of 2024 Repealing Law No. (4) of 1994 Concerning the Local Penal Code of 1970 | 8 March 2024 |
| `law-2024-006/` | Law No. (6) of 2024 Repealing Law No. (10) of 2009 Concerning Salaries and Benefits of Members of the Judicial Authorities in the Emirate of Dubai | 1 March 2024 |
| `decree-2024-029/` | Decree No. (29) of 2024 Concerning the Judicial Tribunal for Resolving Jurisdictional Conflicts between the Dubai International Financial Centre Courts and Judicial Bodie | 17 April 2024 |
| `decree-2024-030/` | Decree No. (30) of 2024 Determining the Competent Authority in the Emirate of Dubai for Purposes of Implementing Federal Law by Decree No. (31) of 2023 Concerning Trusts | 3 April 2024 |
| `decree-2024-031/` | Decree No. (31) of 2024 Forming the Board of Trustees of the UAE Water Aid Foundation (Suqia) | 3 April 2024 |
| `law-2024-008/` | Law No. (8) of 2024 Amending Law No. (13) of 2016 Concerning the Judicial Authorities in the Emirate of Dubai | 3 April 2024 |
| `law-2024-010/` | Law No. (10) of 2024 Concerning the Executive Director of the Security Industry Regulatory Agency | 3 April 2024 |
| `law-2024-011/` | Law No. (11) of 2024 Establishing the Dubai Environment and Climate Change Authority | 1 May 2024 |
| `decree-2024-038/` | Decree No. (38) of 2024 Concerning the Dubai Camel Racing Club | 12 June 2024 |
| `law-2024-012/` | Law No. (12) of 2024 Concerning the Sashes, Decorations, Medals, and Badges of Mohammed bin Rashid Al Maktoum | 6 July 2024 |
| `decree-2024-048/` | Decree No. (48) of 2024 Establishing the Dubai Resilience Centre | 4 September 2024 |
| `decree-2024-049/` | Decree No. (49) of 2024 Regulating the Appointment of Employees of Government Entities in the Emirate of Dubai as Members of Judicial Authorities | 4 September 2024 |
| `decree-2024-050/` | Decree No. (50) of 2024 Appointing the Chairman of the Supreme Legislation Committee in the Emirate of Dubai | 15 October 2024 |
| `decree-2024-056/` | Decree No. (56) of 2024 Concerning the Change of a Name and Title at the Private Office of His Highness the Ruler of Dubai | 4 September 2024 |
| `decree-2024-058/` | Decree No. (58) of 2024 Appointing the Chief Justice of the Dubai International Financial Centre Courts | 12 September 2024 |
| `law-2024-014/` | Law No. (14) of 2024 Concerning the Supreme Legislation Committee in the Emirate of Dubai | 15 October 2024 |
| `law-2024-015/` | Law No. (15) of 2024 Concerning the Dubai Electronic Security Centre | 10 October 2024 |
| `law-2024-016/` | Law No. (16) of 2024 Concerning the Dubai Healthcare City | 4 October 2024 |
| `law-2024-017/` | Law No. (17) of 2024 Establishing the Dubai National University | 1 October 2024 |
| `law-2024-018/` | Law No. (18) of 2024 Regulating Waste Management in the Emirate of Dubai | 9 November 2024 |
| `law-2024-019/` | Law No. (19) of 2024 Regulating Law Enforcement Capacity in the Emirate of Dubai | 10 October 2024 |
| `law-2024-020/` | Law No. (20) of 2024 Establishing Mada Media Company PrJSC | 4 September 2024 |
| `law-2024-022/` | Law No. (22) of 2024 Renaming the Pensions and Social Security Fund of Local Paramilitary Personnel in the Emirate of Dubai | 4 September 2024 |
| `decree-2024-061/` | Decree No. (61) of 2024 Dissolving the Jebel Ali Primary School | 22 October 2024 |
| `decree-2024-065/` | Decree No. (65) of 2024 Transferring the Ownership of a Land Plot to the Dubai Academic Health Institution | 22 October 2024 |
| `law-2024-023/` | Law No. (23) of 2024 Approving the General Budget Cycle of the Government of Dubai for the Financial Years 2025 to 2027 and the General Budget of the Government of Dubai | 1 January 2025 |
| `law-2024-024/` | Law No. (24) of 2024 Amending Law No. (4) of 2018 Establishing the Financial Audit Authority | 22 October 2024 |
| `law-2024-025/` | Law No. (25) of 2024 Transferring the Dubai International Holy Quran Award to the Islamic Affairs and Charitable Activities Department | 13 November 2024 |
| `law-2024-026/` | Law No. (26) of 2024 Concerning the Executive Director of the Dubai Economic Security Centre | 22 October 2024 |
| `law-2024-027/` | Law No. (27) of 2024 Dissolving Watani Al Emarat Foundation | 13 November 2024 |
| `decree-2024-066/` | Decree No. (66) of 2024 Designating the Competent Authority in the Emirate of Dubai for Purposes of Implementing Federal Law by Decree No. (55) of 2023 Regulating Media | 10 December 2024 |
| `decree-2024-067/` | Decree No. (67) of 2024 Transferring the Dubai Film and Television Commission to the Dubai Media Council | 24 December 2024 |
| `decree-2024-068/` | Decree No. (68) of 2024 Repealing Certain Legislation Regulating Credit Information Services in the Emirate of Dubai | 10 December 2024 |
| `law-2025-001/` | Law No. (1) of 2025 Regulating the Use of the Emblems of the Emirate of Dubai and the Government of Dubai | 11 February 2025 |
| `decree-2025-009/` | Decree No. (9) of 2025 Designating the Competent Government Entity in the Emirate of Dubai for Purposes of Implementing Federal Law by Decree No. (50) of 2023 Regulating | 3 March 2025 |
| `law-2025-002/` | Law No. (2) of 2025 Concerning Dubai International Financial Centre Courts | 14 March 2025 |
| `decree-2025-021/` | Decree No. (21) of 2025 Forming the Dubai Council for the Security of Ports of Entry and Borders | 7 April 2025 |
| `law-2025-004/` | Law No. (4) of 2025 Establishing the Dubai Civil Defence General Command | 30 April 2025 |
| `law-2025-005/` | Law No. (5) of 2025 Concerning Public Health in the Emirate of Dubai | 28 July 2025 |
| `decree-2025-033/` | Decree No. (33) of 2025 Appointing and Replacing a Member of the Board of Directors of the Emirates International Accreditation Centre | 8 July 2025 |
| `law-2025-008/` | Law No. (8) of 2025 Concerning the Settlement of Disputes Arising from the Performance of Housing Construction Contracts for UAE Nationals in the Emirate of Dubai | 1 January 2026 |
| `law-2025-010/` | Law No. (10) of 2025 Amending Law No. (8) of 2021 Concerning the Human Resources Management of Executive Directors/ Chief Executive Officers in the Government of Dubai | 8 July 2025 |
| `decree-2025-037/` | Decree No. (37) of 2025 Dissolving the Cultural Foundation | 16 August 2025 |
| `decree-2025-038/` | Decree No. (38) of 2025 Amalgamating Land Plots into the Ports, Customs, and Free Zone Corporation | 2 September 2025 |
| `law-2025-011/` | Law No. (11) of 2025 Establishing the Dubai Judicial Expertise Centre | 28 August 2025 |
| `law-2025-013/` | Law No. (13) of 2025 Amending Law No. (13) of 2009 Establishing the Hamdan bin Mohammed Smart University | 11 September 2025 |
| `decree-2025-050/` | Decree No. (50) of 2025 Dissolving the Supreme Committee for Overseeing the Dubai Expo 2020 District | 17 November 2025 |
| `decree-2025-051/` | Decree No. (51) of 2025 Amalgamating a Land Plot into the Dubai World Trade Centre Free Zone | 20 November 2025 |
| `decree-2025-052/` | Decree No. (52) of 2025 Establishing a Free Zone in the Emirate of Dubai | 20 November 2025 |
| `law-2025-015/` | Law No. (15) of 2025 Approving the General Budget Cycle of the Government of Dubai for the Financial Years 2026 to 2028 and the General Budget of the Government of Dubai | 1 January 2026 |
| `law-2025-016/` | Law No. (16) of 2025 Concerning Government Claims in the Emirate of Dubai | 26 November 2025 |
| `law-2025-017/` | Law No. (17) of 2025 Concerning Disposition of Lost and Abandoned Property in the Emirate of Dubai | 26 November 2025 |
| `law-2025-018/` | Law No. (18) of 2025 Amending Law No. (17) of 2022 Concerning the Endowment and Minors’ Trust Foundation in Dubai | 26 November 2025 |
| `decree-2026-005/` | Decree No. (5) of 2026 Concerning the Central Grievance Committee of Employees of the Government of Dubai | 17 March 2026 |
| `law-2026-002/` | Law No. (2) of 2026 Concerning Public Safety in the Emirate of Dubai | 1 June 2026 |
| `law-2026-003/` | Law No. (3) of 2026 Concerning the Quality and Safety of Buildings in the Emirate of Dubai | 11 May 2026 |
| `law-2026-006/` | Law No. (6) of 2026 Concerning Administrative Violations, Penalties, and Measures in the Emirate of Dubai | 16 March 2026 |
| `law-2026-010/` | Law No. (10) of 2026 Amending Law No. (12) of 2020 Concerning Contracts and Warehouse Management in the Government of Dubai | 27 February 2026 |
| `law-2026-011/` | Law No. (11) of 2026 Concerning Antiquities and Archaeological Sites in the Emirate of Dubai | 24 May 2026 |

| `law-2005-010/` | Law No. (10) of 2005 Amending Law No. (3) of 1996 Concerning Government Claims | 10 May 2005 |
| `law-2010-017/` | Law No. (17) of 2010 Dissolving the Dubai Corporation for Event Management and Organisation | 4 July 2010 |
| `law-2024-007/` | Law No. (7) of 2024 Amending Law No. (5) of 2009 Establishing the Meydan City Corporation | 24 March 2024 |
| `law-2024-009/` | Law No. (9) of 2024 Amending Law No. (27) of 2015 Establishing the Emirates International Accreditation Centre | 3 April 2024 |
| `law-2024-013/` | Law No. (13) of 2024 Amending Law No. (11) of 2009 Concerning the Dubai Sports Council | 10 July 2024 |
| `law-2024-021/` | Law No. (21) of 2024 Amending Law No. (9) of 2020 Regulating Family Property in the Emirate of Dubai | 4 September 2024 |
| `law-2024-029/` | Law No. (29) of 2024 Amending Law No. (5) of 2022 Establishing the Dubai Media Council | 10 December 2024 |
| `law-2025-009/` | Law No. (9) of 2025 Amending Law No. (18) of 2021 Regulating Conciliation in the Emirate of Dubai | 17 July 2025 |
| `decree-2025-032/` | Decree No. (32) of 2025 Amending Decree No. (3) of 2022 Forming the Financial Markets Law Enforcement Committee in the Emirate of Dubai | 8 July 2025 |
| `decree-2026-007/` | Decree No. (7) of 2026 Amending Decree No. (35) of 2021 Designating the Head of the Local Judiciary in the Emirate of Dubai for the Purposes of Implementing Federal Legislation | 27 February 2026 |

## Source

The Dubai Legislation Portal of the General Secretariat of the Supreme Legislation Committee in the Emirate of Dubai, <https://dlp.dubai.gov.ae/>. For each act it publishes the English version as a web page and as a PDF; the web page is the text used here, and the PDF is read by a second, independent reader to check it. Only each act's own text is taken: the portal's summaries, classification and notes are not copied.

## Dates

- Each act's commit is dated at **noon, Asia/Dubai, on the day the act took effect**, as its own commencement article says: a day it names, its day of issue, or the day of its publication in the Official Gazette, read from the cover of the gazette issue the portal gives for the act. The day of issue is the `Enacted:` trailer.
- Acts whose commencement article could not be read with certainty are left out for now.
- Acts that take effect after the retrieval day (2 November 2026) are on the `future` branch, never merged into `main`.

## Files

`<act>/text.md` holds the complete text of an amending act when its quoted replacement articles repeat article numbers. `<act>/art-005.md` is Article (5), with the heading printed above it; `preamble.md` holds the title, the recitals ("After perusal of ...") and the enacting words; `closing.md` the signature and the place and date of issue; `annex.md` anything printed after the signature. Acts are named `law-<year>-<number>` and `decree-<year>-<number>`. One paragraph per line; a definition is one line.

## How it is checked

- Every act is read back from git on the day it took effect and on the day before (`tools/check_repo.py`); both must match `corpus.json`.
- The letters and digits of every act equal those of the portal's PDF of the same act (read by a second reader, without its page headers, page numbers, copyright line and footnote), and every unit's text appears in it in order.
- Health checks: no merge commits, commit dates never go backwards, nothing dated in the future, and every commit's trailers parse.

## What "author" means

The author of each commit is the act itself, with an e-mail address that cannot exist (`<act key>@dlp.dubai.gov.ae.invalid`). The committer is always Lexifina.

## Limits

This is not an official publication, and the English version is not the authoritative text: the Arabic text published in the Official Gazette prevails. Only the acts listed above are included, each as enacted.
