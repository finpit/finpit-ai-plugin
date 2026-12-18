# Sources for the rules in this skill

Checked 18.12.2026 against the official texts below. Law changes; check again
before relying on a rule, and let the Steuerberater confirm a case.

| Rule in the skill | Source |
| --- | --- |
| For services and Werklieferungen by a business with no seat or permanent establishment in Austria, the recipient business owes the VAT. | § 19 Abs. 1 second sentence UStG 1994, RIS: https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10004873&Paragraf=19 |
| Under reverse charge the recipient may deduct that VAT as input VAT if it is entitled to; the invoice is net, notes that the recipient owes the tax, and shows the supplier's and the recipient's UID. Exceptions for event-related services, letting of land and road use. | Unternehmensserviceportal, "Reverse Charge System": https://www.usp.gv.at/themen/steuern-finanzen/umsatzsteuer-ueberblick/weitere-informationen-zur-umsatzsteuer/umsaetze-mit-auslandsbezug/reverse-charge.html ; § 11 Abs. 1a UStG 1994, RIS: https://www.ris.bka.gv.at/NormDokument.wxe?Abfrage=Bundesnormen&Gesetzesnummer=10004873&Paragraf=11 |
| An intra-community acquisition arises when goods from another EU member state reach Austria for business purposes; the Austrian buyer taxes it and, if entitled, deducts it in the same UVA. Some businesses without input VAT deduction are subject to an acquisition threshold (Erwerbsschwelle, Art. 1 Abs. 4). Import VAT on goods from outside the EU is collected by customs. | Unternehmensserviceportal, "Einfuhr/Innergemeinschaftlicher Erwerb": https://www.usp.gv.at/themen/steuern-finanzen/umsatzsteuer-ueberblick/weitere-informationen-zur-umsatzsteuer/umsaetze-mit-auslandsbezug/innergemeinschaftlicher-erwerb.html |
| The ZM covers the business's own intra-community supplies, transfers and cross-border services where the recipient in another member state owes the tax (Art. 21 Abs. 3 UStG 1994); purchases are not among what it lists. | Unternehmensserviceportal, "Zusammenfassende Meldung (ZM)": https://www.usp.gv.at/themen/steuern-finanzen/umsatzsteuer-ueberblick/weitere-informationen-zur-umsatzsteuer/umsaetze-mit-auslandsbezug/zusammenfassende-meldung-zm.html |
| `reverse_charge` is Steuercode 19, `ig_erwerb` Steuercode 9, and which UVA Kennzahlen each feeds. | finpit's own catalogue: the `list_tax_codes` tool |
