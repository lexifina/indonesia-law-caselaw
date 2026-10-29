# Indonesia law: Constitutional Court and Supreme Court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Indonesia's case law, which global-law reads at `indonesia/national/caselaw/`.

Decisions (putusan and ketetapan) of the Mahkamah Konstitusi Republik Indonesia, 2003 onwards: judicial review of statutes (PUU), election and regional-election disputes (PHPU, PHP Kada), disputes between state institutions (SKLN). The text is the text layer of the PDF the Court publishes for each decision on mkri.id (an Internet Archive copy where the Court's file is no longer online). Decisions of the Mahkamah Agung Republik Indonesia (Supreme Court) itself - kasasi (K), peninjauan kembali (PK) and hak uji materiil (P/HUM) - from Internet Archive copies of the PDFs in its Direktori Putusan (putusan3.mahkamahagung.go.id, which does not answer scripts directly); lower-court decisions are not included.

One file per decision and one commit per decision, in date order, dated the day the decision was pronounced (for the Mahkamah Agung, the day of the judges' deliberation, on which it is pronounced). Protected matters (minors, family, sexual offences, health, asylum) are left out. Layout: `mahkamah-konstitusi/<tahun>/<nomor-perkara>.md` and `mahkamah-agung/<tahun>/<nomor-perkara>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 2,223 Mahkamah Konstitusi decisions (42.6% of the 5,220 the Court lists on mkri.id) and 422 Mahkamah Agung decisions (of 259,229 it lists in the Direktori Putusan), 2003-10-27 to 2026-10-29; 33 held back as protected; 82 scans without a text layer not yet included.
