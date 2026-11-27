# Structure of uae-dubai-law

Each change to a text is one commit, dated 12:00 Dubai time on the day the change took effect. Arabic, the language
Dubai legislation is made and searched in, is used for the Arabic texts; the English translations and the DIFC
Courts' English judgments keep English names.

| Folder | What it holds | Path pattern |
| --- | --- | --- |
| `law/`, `decree/` | Dubai laws and decrees in the Supreme Legislation Committee's English translation, one file per article (first build, 2026-11) | `law/<year>/<number>/art-NNN.md` |
| `التشريعات/` | Dubai legislation in Arabic, as the Dubai Legislation Portal publishes it, one file per instrument | see below |
| `المحاكم/difc-courts/` | judgments and orders of the DIFC Courts (English) | `المحاكم/difc-courts/<court>/<year>/<case no>.md` |
| `المحاكم/محاكم-دبي/` | judgments of the Dubai Courts (Court of Cassation, Court of Appeal, Courts of First Instance, special judicial committees), as the courts publish them, one file per judgment | `المحاكم/محاكم-دبي/<المحكمة>/<نوع القضية>/<السنة>/<الشهر>/<اليوم>/<الرقم>-<سنة القضية>.md` |
| `data/`, `tools/` | tables and scripts about the record | |

`التشريعات/`:

| Folder | What it holds | Path pattern |
| --- | --- | --- |
| `القوانين/` | laws (قانون) | `التشريعات/القوانين/<السنة>/<الرقم>.md` |
| `المراسيم/` | decrees (مرسوم) | `التشريعات/المراسيم/<السنة>/<الرقم>.md` |
| `قرارات-المجلس-التنفيذي/` | Executive Council resolutions | `التشريعات/قرارات-المجلس-التنفيذي/<السنة>/<الرقم>.md` |
| `القرارات-الإدارية/`, `القرارات/`, `التعاميم/`, `اللوائح/`, `الأوامر/`, `الإعلانات/` | administrative and other decisions, circulars, regulations, orders and declarations; their numbers repeat between issuing bodies | `<النوع>/<السنة>/<الرقم>-<الموضوع>.md` |

Every commit carries `Kind:`, `In-force:` and `In-force-basis:` (the instrument's own commencement clause, counted from
its issue day in the signature line or from its publication day in the Official Gazette of Dubai). A text whose day
cannot be read is not committed. Instruments about named people (appointments, the composition of boards, honours)
are not included.

## Dubai Courts judgments

- `المحاكم/محاكم-دبي/` holds the judgments the Dubai Courts publish in their "نشر الأحكام" service, one
  file per judgment, committed at 12:00 Dubai time on the session day in the judgment header (the day
  folders are that day). The file is named by the case number and case year (`116-2018.md` is الطعن رقم
  116 لسنة 2018); a second published judgment in the same case on the same day adds its decision number.
- The courts publish civil, commercial, labour and real-estate cases from 2010 on, with the parties as
  initials; they leave out personal-status, inheritance and criminal cases. Judgments that still mention
  minors, custody, divorce, parentage or sexual offences are not published here.

Sources: the Supreme Legislation Committee's Dubai Legislation Portal (dlp.dubai.gov.ae) and its Official Gazette
issues (publication days only); the DIFC Courts (difccourts.ae); the Dubai Courts (dc.gov.ae, judgment publication service). The portal's terms reserve republication; official
documents and court rulings are excluded from protection by UAE Federal Decree-Law 38/2021 art. 3(2) (decision D9).
