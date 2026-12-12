# Readings of historical cipher letters

This repository holds my readings of historical cipher letters, from the 15th century to 1915. Each reading is marked in one of two ways. "From ciphertext" means that the key came from the cipher text alone. "From key" means that the reading uses a key that exists: a key of the time, a printed key or another person's key. Each folder names its sources, its key and the state of its reading.

| Group | Units | State |
| --- | --- | --- |
| [Botti to Cardinal Gualterio](botti-1710/README.md), 1710 to 1713 | 147 of 189 cipher pages | from ciphertext; 14 word codes take their value from the clerk's decipherment on the page. On the 29 letters that carry a clerk's decipherment, 75% of the shown letters agree with it. The other letters are not checked against a key |
| [Cosimo I to Agnolo Niccolini](cosimo-1537/README.md), 1537 to 1539 | 19 of 21 letters | 5 from key (the archive's key table); 14 from ciphertext, not checked against a key |
| [Sforza chancery letters, 160 more records](sforza-160-records/README.md) | 58 of 201 pages | 14 from key: 5 with the archive's key sheet R5347 (4 shown; R5581 page 2 has too few signs to be sure), 9 with the cipher ledger's keys (listed); 44 from ciphertext, with no usable check against a key |
| [Sforza chancery letters, nine records](sforza-1597/README.md) | 9 records | from ciphertext; partial reads; not checked against a key |
| [Morosini](morosini-1587/README.md), 1587 to 1589 | 35 records | from ciphertext; checked against the key that A. Meister printed and George Lasry rebuilt in part: 95.1% of the matched single-letter codes right, and 72.7% of all single-letter codes recovered |
| [Francia 346](francia-346-full/README.md), 1632 to 1634 | 31 later records and 10 early records (R74 to R82, R84), plus 19 records in two other ciphers (R5634, R5638, R5639; and Madrid, Vienna and Brussels 1633 to 1634: R5667, R5672 to R5686) | from key (the key that George Lasry published on DECODE; for the early records, with 30 code values from decipherments of the time and context). My earlier reading of the 22 later records from ciphertext agrees with the key on 98.8% of its shown true letters. R5634, R5638 and R5639 are read from ciphertext alone with their own key, and the 16 Madrid, Vienna and Brussels dispatches (R5667, R5672 to R5686) are read from ciphertext alone with one shared key |
| [Pallotto to Cardinal Barberini](pallotto-1628/README.md), 1628 | 69 of 70 records | from key (the 1628 key) |
| [The Duke of Sessa to Charles V](sessa-1524/README.md), 1524 to 1525 | 30 records | from key (the cipher ledger's key, with added values) |
| [Filippo Sega to Rome, Francia 32](francia-32/README.md), 1590 to 1591 | 27 of 30 cipher pages | from key (Meister's printed key no. 65) |
| [Lord Cobham to Walsingham](cobham-1588/README.md), May to June 1588 | 4 records (R8490, R8492, R8495, R8496) | from key (three alphabet corrections from native scans of glossed sibling R8493; 142 of 166 words resolved) |
| [Johan Adler Salvius to Axel Oxenstierna](salvius-1633/README.md), 27 June 1633 | 1 unglossed record (R4339) | from key (1633 homophonic alphabet from glossed siblings R4338 and R4340; 15 of 15 two-digit runs decoded; R4341 identified as 1635) |
| [Hopken and Carlson](hopken-1739/README.md), Constantinople, December 1739 | 11 bare pages (p114R to p120R, 1,610 groups) | from key (94.2% frozen gloss-only key from hopken1739 and Swedish glosses; 99.6% with 50 bare-inferred Swedish syllables) |
| [Prince Castelcicala, Cifra Circolare](castelcicala-1817/README.md), February and June to July 1817 | 2 records (R9586, R9588) | from key (surviving British Library key sheet Add MS 32297, ff. 76-77, DECODE R3586; 944 of 969 tokens decoded verbatim; 34 of 34 pencil glosses agree) |

`STATUS.md` gives the state of every collection that I worked on, with what is not read yet.

## The single letters

The table below lists each letter, with its date, its content and its files.

The archives and the historical cipher ledger at https://github.com/dbourdeau/cyphersolver listed these letters as unread when I read them. All but one were read from the ciphertext, with no key from outside. The 1911 telegram was read with the archive's own key card.

One letter is a special case. Jean Bazin's letter of 1573 has been in print in clear since 1867. I found that print after my read, and it now checks the read.

The Sforza letters are another special case. The ledger's maintainer read part of record 5464 before me. He also saw fragments of record 5463 before me. My earlier reads of records 5463 to 5465 use his transcription of the signs. My second reads of those records, and my read of records 5425 to 5430, use my own transcription of the DECODE images.

Four more ciphers have a known key. They are the Morosini despatches of 1587 to 1589, the Francia 346 letters of 1632 to 1634, Cardinal Farnese's letter of 1542 and a letter of Melchiorre Biglia of 1565. I read them without the key, as a check of my algorithm. They have their own section below.

| Letter | Date | What it says | Read it |
| --- | --- | --- | --- |
| [A letter to Lorenzo de' Medici](https://archiviodistatofirenze.cultura.gov.it/map/riproduzione/?id=79510) | Toledo, 1479; endorsed 31 August | An unnamed writer at the court of Castile reports on a league "for the defence of the states", an agreement with the queen, a marriage or betrothal, a papal legate and a tithe on the clergy. Read in part. | [Notes](medici-1479/README.md), [Italian](medici-1479/reading.md), [English](medici-1479/translation.md) |
| [Antonio Pucci to Lorenzo de' Medici](https://archiviodistatofirenze.cultura.gov.it/map/ricerca/ricerca-su-filza/?f=137&d=644&c=) | Valladolid, 31 August 1514 | Papal nuncio Antonio Pucci reports his audience with King Ferdinand the Catholic after the Treaty of London: discontent with `[43]` over the excluded marriage pact of `[99]`, the Crusade bull, spiritual injuries excused by ancient privileges, and a proposed Italian defence league. Read in part. | [Notes](pucci-1514/README.md), [Italian](pucci-1514/reading.md), [English](pucci-1514/translation.md) |
| [Charles V to Ferrante Gonzaga](https://lodovico.medialibrary.it/media/schedadl.aspx?id=c710a32c-42a7-4159-8abc-472aed58f7c9) | Monzón, 11 August 1542 | The Emperor tells his viceroy of Sicily that no help can come for the infantry, the galleys and La Goleta. Spies report that the main French effort is heading for Perpignan. | [Notes](charles-v-1542/README.md), [Spanish](charles-v-1542/reading.md), [English](charles-v-1542/translation.md) |
| [Jean Bazin to Henri de Valois](https://gallica.bnf.fr/ark:/12148/btv1b10033937d) | Cracow, September 1573 | A French envoy reports to the king elect of Poland: a diet, money and Danzig, a truce with Muscovy, the Tartars and letters of Mahomet Bascha. 84% of the aligned letters agree with a print of 1867. | [Notes](bazin-1573/README.md), [French](bazin-1573/reading.md), [English](bazin-1573/translation.md), [Check](bazin-1573/check.md) |
| Willem Lodewijk of Nassau to an unnamed officer (KHA A23-311, scan 027) | Leeuwarden, 5 April 1594 | The stadholder of Friesland writes that wet weather keeps the States' army from taking the field before May, that they can hardly send reinforcements, and that action is postponed until a clearer reply arrives. | [Notes](willem-lodewijk-1594/README.md), [Dutch](willem-lodewijk-1594/reading.md), [English](willem-lodewijk-1594/translation.md) |
| [Antonio Ferdinando Gonzaga, Duke of Guastalla](https://lodovico.medialibrary.it/media/schedadl.aspx?id=848189d6-1008-497b-bcde-0e3a3ad9757f) | Guastalla, 24 September 1717 | The duke will not sign a "lettera reversale" that gives up old claims in return for imperial land. | [Notes](guastalla-1717/README.md), [Italian](guastalla-1717/reading.md), [English](guastalla-1717/translation.md) |
| [AGAD 1401](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225114) | 4 February [?1736] | Polish exiles in Prussia learn that France will not keep Stanisław Leszczyński on the Polish throne. They set conditions for his abdication. | [Notes](agad-1401/README.md), [Polish](agad-1401/reading.md), [English](agad-1401/translation.md) |
| [AGAD 446](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28224155) | Białystok, 22 March 1757 | Hetman Jan Klemens Branicki to Antoni Potocki, palatine of Bełz. Branicki plans a manifesto against an envoy's abuse of his mission. The envoy is probably Stanisław Poniatowski, later King of Poland. | [French](reading_446.md), [English](translation_446.md) |
| [AGAD 1398](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225111) | Jaswojnie, 24 July 1757 | Signed Matusewic. A field report on the Russian army under Apraxin at the frontier of Prussia: requisitions, Cossacks, and town deputies who come to submit. | [French](letters/1398/reading.md), [English](letters/1398/translation.md) |
| [AGAD 1399](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225112) | 1756, before August | An insider's report on Hetman Radziwiłł's party in Lithuania. A congress at Iwie agrees a fund of 146,000 francs to buy the coming dietines, and lists five lords' shares. | [French](letters/1399/reading.md), [English](letters/1399/translation.md) |
| [AGAD 1400](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225113) | Nieśwież, 11 September 1756 | Signed Boeven. A bloody election assembly at Brest, and a rival party spreading two hundred thousand francs across Lithuania. | [French](letters/1400/reading.md), [English](letters/1400/translation.md) |
| [AGAD 131](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28223838) | Wilno, 11 July 1757 | Probably Matuszewicz. Requests for French subsidies for the Tribunal, and the Strutyński affair: a killing at the Brasław dietine, shielded by Apraksin. Read in part. | [Notes](agad-131/README.md), [Polish and French](agad-131/reading.md), [English](agad-131/translation.md) |
| [A telegram to González Garza](https://www.cehm.org.mx/) | Mexico City, 19 May 1911 | Two Maderistas pass on General Huerta's warning: a military mutiny against the addressee is feared in the capital. Read with the archive's key card. | [Notes](mexico-1911/README.md), [Spanish](mexico-1911/reading.md), [English](mexico-1911/translation.md) |
| [Carranza's telegrams](https://www.cehm.org.mx/Buscador/FichaBasica/38647?Tipo=A) | Veracruz, May and June 1915 | Ten telegrams in the war against Villa: ammunition for Obregón, a million pesos for Pablo González, rifles to buy in New York. | [Notes](carranza-1915/README.md), [Spanish](carranza-1915/reading.md), [English](carranza-1915/translation.md) |
| Sforza chancery letters, DECODE records 5425 to 5430, 5463, 5464 and 5465 (Milan, Carteggio Sforzesco, cartella 1597) | No year read; some days are read in part | 5464: a league for the defence of the states, in which the Pope takes part; troops bound to serve; the writings must stay secret; Milan and Naples. The ledger's maintainer read part of it first. 5463: writing in cipher: a request for a letter in a very light cipher, no rule but long practice and experience, and Zohane Antonio da Pavia, who sets down [?rules] in writing. Its earlier read has a rival key as a stated limit. 5465: written at Naples; Antonio da Trezo, ambassador of the lord; a plea for pardon. 5425 to 5430, read together: a league and its proposals, the investiture of the lordship of Milan, his Majesty and his Holiness, the Swiss and Bern. The letter model's text names the Swiss and Bern often, so such a name alone proves little. All are partial reads; the reading pages mark the doubts. An earlier read of 5425 to 5430 is sealed. | [Notes](sforza-1597/README.md), [5463 in Italian and English](sforza-1597/r5463/reading.md), [5463 check](sforza-1597/r5463/check.md), [5463, second read](sforza-1597/r5463/second-read/reading.md), [5463, second check](sforza-1597/r5463/second-read/check.md), [5464 in Italian and English](sforza-1597/r5464/reading.md), [5464 check](sforza-1597/r5464/check.md), [5465 check](sforza-1597/r5465/check.md), [5464 and 5465, second read](sforza-1597/r5464-r5465/reading.md), [5464 and 5465, second check](sforza-1597/r5464-r5465/check.md), [5425 to 5430 in Italian and English](sforza-1597/r5425-r5430/reading.md), [5425 to 5430 check](sforza-1597/r5425-r5430/check.md) |

The ledger's catalogue numbers:

- The Medici letter: 2322
- Antonio Pucci (1514): 2392
- Charles V: 1560
- Bazin: 1571
- Willem Lodewijk (1594): `targets/casimir1618` (KHA A23-311, scan 027)
- Guastalla: part of 1569
- 446: 1578
- 1398 to 1401: 1579
- AGAD 131: part of 1580
- The 1911 telegram: part of 1462
- Carranza's telegrams: 1464
- The Sforza letters: 2410 (record 5463), 2409 (record 5464), 2411 (record 5465) and 2399 (records 5425 to 5430)

## The groups read from ciphertext

Each key below came from the cipher text alone. Each row gives its state.

| Group | Date | What the letters say | State | Read it |
| --- | --- | --- | --- | --- |
| Abbé C. C. Botti to Cardinal F. A. Gualterio, DECODE records R8468 to R8718 (British Library, Add MS 20443) | 1710 to 1713 | Botti asks again and again for leave to travel. He complains of persecution by the local government. A clash with the constables; a water dispute over broken embankments; pardons sold for money; foreign troops hold a tower; peace rumours. | 147 of 189 cipher pages: from ciphertext; 14 word codes take their value from the clerk's decipherment on the page. On the 29 letters that carry a clerk's decipherment, 75% of the shown letters agree with it. The other letters are not checked against a key. | [Notes](botti-1710/README.md) |
| Cosimo I de' Medici to Agnolo Niccolini, the main system, DECODE records R4039, R4041 to R4050 and R4052 to R4054 (Florence, Archivio Niccolini di Camugliano, Fondo antico 214, inserto 1) | October 1538 to August 1539 | A marriage alliance and "the matter of the wife"; a papal motu proprio; the arrest of Biagio della Campana, in a passage that names Giulio, natural son of Duke Alessandro. The passage fits the affair that Luigi Alberto Ferrai printed in 1882. | 14 letters: from ciphertext; not checked against a key | [Notes](cosimo-1537/README.md) |
| Sforza chancery letters, DECODE records R5297 to R5587 (Archivio di Stato di Milano, Carteggio Sforzesco) | R5521 and R5542: most likely 20 July 1492. R5453: most likely 30 November 1491. R5520, R5523 and R5541: 1465 or before, most likely between 1455 and 1458. No year for the other pages | Letters of Ludovico Maria Sforza, duke of Bari, on a royal marriage, the bishop of Nitra, the pope's illness and the Turk (R5521, R5542). Ludovico and the restitution of a citadel. Earlier letters, not Ludovico's: an agent in Rome on a plan to put Jacopo Piccinino in the pay of the Church (R5520, R5523, R5541). A report on the Breton marriage (R5453). A military dispatch to the Duke of Milan on horsemen, the Venetians and pay-soldiers (R5422, partial read). Most pages have no gloss yet. | 44 pages: from ciphertext; no usable check against a key. | [Notes](sforza-160-records/README.md) |

## The groups read from key

Each row names the key. The folders of Pallotto, Sessa, Francia 32 and Francia 346 say who read these letters, or their cipher, before me.

| Group | Date | What the letters say | State and key | Read it |
| --- | --- | --- | --- | --- |
| The nuncio Pallotto to Cardinal Francesco Barberini, DECODE records R215 to R285 and R318 (Biblioteca Apostolica Vaticana, Barb. lat. 6956) | May to August 1628 | The war of the Mantuan succession: the Emperor's decree on Mantua and Monferrato, the Spanish attack on Casale, the claim of Guastalla, the imperial ban against Nevers. Church business: the English Ladies, Propaganda Fide. | 69 of 70 records: from key (the 1628 key of Norbert Biermann and Thomas Bosbach, filed on DECODE record R215) | [Notes](pallotto-1628/README.md) |
| The Duke of Sessa to Charles V, DECODE records R9873 to R9905 (Real Academia de la Historia, Salazar A-31 and A-34) | April 1524 to June 1525 | The Pope will not declare himself in a league and leans to the French out of fear; the archbishop of Capua; money for the army; the enterprise of France; the mother of the King of France sends an ambassador. | 30 records: from key (the cipher ledger's key, with added values from clear texts of the same letters); 68.1% of 20,998 cipher units read | [Notes](sessa-1524/README.md) |
| Filippo Sega, nuncio in Paris, to Rome, DECODE records R5612 to R5621 (Archivio Apostolico Vaticano, Segreteria di Stato, Francia 32) | 1590 to 1591 | The war of the League: the imprisoned bishop, Mayenne and Lignerac, Nemours, the agreement at Tours, the Duchess of Guise. | 27 of 30 cipher pages: from key (A. Meister's printed key no. 65, 1906) | [Notes](francia-32/README.md) |
| Cosimo I de' Medici to Agnolo Niccolini, the earlier system, DECODE records R4034 to R4038 (Florence, Archivio Niccolini di Camugliano, Fondo antico 214, inserto 1) | December 1537 to March 1538 | The papal tithes on Florence: half of the two tithes, one now and one a year later; the extension to accept. | 5 letters: from key (the archive's key table, DECODE record R4033). A read from ciphertext, made before, agrees with the archive's key table on 16 of 17 codes | [Notes](cosimo-1537/README.md) |
| Sforza chancery letters, DECODE records R5488, R5528, R5579 and R5581 (Archivio di Stato di Milano, Carteggio Sforzesco) | no year read | The liberation of "Galeazo Pagnano"; a "fact of arms" put off for one year; discontent over ten thousand ducats and guards doubled in all the towns. | 5 pages: from key (the archive's key sheet, DECODE record R5347). 9 more pages are from key, with the cipher ledger's keys; the README lists them | [Notes](sforza-160-records/README.md) |
| Rome to the nuncio Ceva, Francia 346, the early leaves R79 to R82 and R84 (Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346) | 1632 | The union of the crowns and plenipotentiaries in a third place; Ceva's talk with Richelieu; Montmorency beheaded; after Lützen, Monsieur's flight. | 5 records: from key (the key that George Lasry published on DECODE, as DECODE gives it, with 30 code values from decipherments of the time and context) | [Notes](francia-346-full/README.md#the-early-leaves-r79-to-r84) |
| Prince Fabrizio Ruffo di Castelcicala to the Neapolitan ambassador in Madrid, DECODE records R9586 and R9588 (Archivio di Stato di Napoli, Ministero degli affari esteri, busta 2337) | February and June to July 1817 | The Anglo-Neapolitan commercial convention signed with Castlereagh in September 1816, a parallel convention with France, a 10% tariff reduction offered to Spain, King Charles III's 1759 cession without reservation, and an inquiry from the Spanish Chargé d'Affaires in London to Romano over the 1667 treaty. | 2 records: from key (surviving British Library key sheet, Add MS 32297, ff. 76-77, DECODE R3586, "Cifra Circolare. 1814. 1820."; 944 of 969 tokens decoded verbatim) | [Notes](castelcicala-1817/README.md) |

## Four ciphers with a known key, read as a check

I read these four ciphers from the ciphertext alone, without the key. Their keys are in print or online. Each folder explains the reference and its limits.

Francia 346 has two rows. The second row adds a full decode of the later letters with the published key.

| Cipher | Date | What it says | Read it |
| --- | --- | --- | --- |
| Morosini, 35 DECODE records between R17 and R58 (Vatican, Francia 22 and 18/3) | 1587 to 1589 | My read shows the Council of Trent, the nuncio, Guise, Navarre, Paris, Angers and Brissac, a castle and a river bridge. Where my cut matches a single-letter code, 95.1% of my letters are right (80,553 of 84,667). But my read recovers only 72.7% of all single-letter codes (80,553 of 110,821). Read in part. | [Notes](morosini-1587/README.md), [Italian and English](morosini-1587/reading.md), [Check](morosini-1587/check.md) |
| Francia 346, DECODE records R74 to R78, R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648, with R5642, R5645, R5646, R5649, R5650 and R5651 in an appendix (Vatican) | 1632 to 1634 | My read shows Benavides, the Imperial court, Nuremberg and Regensburg, the Swedes, a universal peace, and pensions. Of the true letters that my read shows, 99.2% are right (6,953 of 7,012). But about a third of the graded shown tokens are not letter codes (3,579 of 10,591). | [Notes](francia-346-leaves/README.md), [Italian and English](francia-346-leaves/reading.md), [Check](francia-346-leaves/check.md) |
| Francia 346, the later letters: 22 DECODE records between R5626 and R5659 (Vatican) | Rome, 1633 | Rome to the nuncio Ceva: the peace talks, Benavides and his writing, Lorraine, the Swedes, a priory and the bull "de non infeudandis". My read without the key, frozen first: 98.8% of its shown true letters are right (6,930 of 7,017). Then a full decode with the published key: 92.3% of 10,919 code tokens have a value. Read in part. | [Notes](francia-346-full/README.md), [Check](francia-346-full/check.md) |
| Cardinal Alessandro Farnese to Giovanni Poggio, DECODE record R92 (ff. 70r to 73v) | 1542 | Read from ciphertext alone on DECODE's public 2016 transcription: preparations against the Turk and a fleet of galleys, defense of the Papal States and Lombardy, and Signor Ridolfo Gonzaga seizing and fortifying a castle in the Mantuan territory. Read in part. | [Notes](farnese-1542/README.md), [Italian](farnese-1542/reading.md), [English](farnese-1542/translation.md) |
| Melchiorre Biglia to Rome (Milan, Ambrosiana, Trotti 22) | Vienna, December 1565 | My read shows words of devotion, foot soldiers and horse, and the king. Within words, 82.2% of the aligned letter pairs agree with Brice Dudout's reading, with gaps left out (957 of 1,164). | [Notes](biglia-1565/README.md), [Italian and English](biglia-1565/reading.md), [Check](biglia-1565/check.md) |

### Morosini, 1587 to 1589

Codes of one, two or three digits stand for letters, syllables and words, and some codes are nulls. A. Meister printed the key in 1906. George Lasry rebuilt it in part on DECODE in 2020.

My algorithm read all 35 records as one text, without the key. The read is partial. Where my cut matches a single-letter code of the key, 95.1% of my letters are right (80,553 of 84,667). In all, it recovers 72.7% of the single-letter codes (80,553 of 110,821).

My cut misses the three-digit letter codes, and my key reads the digit 2 as i, not a. Three of my 18 smaller test windows ended on a wrong key, and nothing flagged them. Over the window sizes, the mean recovery on the real text is 49.7% to 72.7%. On artificial test letters of the same sizes, it is 81.1% to 96.6%. `morosini-1587/check.md` gives the details.

**Correction, 12 November 2026.** A later check found a fault in this read. My rule cuts the digits under the best of 20 first starts. This read cut them under the second-best start. The cause is not known.

- The read under the rule gets 95.2% of the matched single-letter codes right (80,251 of 84,284). It recovers 72.4% of all single-letter codes (80,251 of 110,821).
- The two reads show a different value on 25 of their 135 shared code types.
- The 12 test windows of 10,000 tokens or fewer follow the rule. The 6 larger windows are not checked yet.
- The files of this page are still those of the first read. I will rebuild them from the read under the rule.

### Francia 346, 1632 to 1634

A lone 6 is a word space, pairs 2x are nulls, and the other pairs stand for letters and syllables. Three-digit codes stand for words and names. George Lasry published the key on DECODE in 2020.

My key reads 39 of the 40 letter codes right. But it also gives letters to codes that are syllables, nulls or no code at all. It does not read the three-digit codes. `francia-346-leaves/check.md` gives the details.

### Biglia, 1565

A single digit mostly stands for a letter, and some digits have both a vowel and a consonant value. Two digits together mostly make a syllable. `00` is a word space. Brice Dudout read the letter and rebuilt its key from the ciphertext (L'Europe chiffrée, 29 October 2026).

My algorithm took each digit as a code by itself, so it misses the syllables. Even so, within words, 82.2% of the aligned letter pairs agree with Dudout's reading, with gaps left out (957 of 1,164). Words in a random order give 29.0% on average. `biglia-1565/check.md` gives the details.

DECODE's images are for research only. Biglia's images carry no reuse licence. This repository copies no image. Its cipher rows are my own transcription, and none of them is from these four ciphers. Each decryption gives the place of each line: the DECODE record, page and row or line, or for Biglia the folio and line.

## Sources and credit

Some of the ciphers on this page come from DECODE. DECODE is the database of historical ciphers of the DECRYPT project: https://de-crypt.org/decrypt-web/RecordsList. I thank the DECODE team for access to the records.

The reference for DECODE:

- Mihály Héder and Beáta Megyesi, "The DECODE Database of Historical Ciphers and Keys: Version 2". HistoCrypt 2022, pp. 111 to 114. https://doi.org/10.3384/ecp188397

DECODE's images are for research use only. They may not be redistributed or published without permission from the archive that holds the document. No DECODE image is in this repository, and I copy no transcription file of DECODE. The cipher rows in the `transcription/` folders of Botti, Cosimo I, the nine and the 160 Sforza records, Sessa, Francia 32 and the two Francia 346 folders are my own transcription. Each folder names the DECODE record and the archive of its cipher.

| Group | DECODE records | Archive |
| --- | --- | --- |
| Botti | R8468 to R8470, R8617, R8618 and R8659 to R8718 | British Library, Add MS 20443 |
| Cosimo I to Niccolini | R4034 to R4054, and R4033 (the key table) | Florence, Archivio Niccolini di Camugliano, Fondo antico 214, inserto 1 |
| The Sforza letters, nine records | R5425 to R5430, R5463, R5464 and R5465 | Archivio di Stato di Milano, Carteggio Sforzesco, cartella 1597 |
| The Sforza letters, 160 more records | R5297 to R5587, and R5347 (a key sheet) | Archivio di Stato di Milano, Carteggio Sforzesco, cartelle 1597 and 1598 |
| Pallotto | R215 to R235, R237 to R242, R244 to R285 and R318 | Biblioteca Apostolica Vaticana, Barb. lat. 6956 |
| Sessa | R9873 to R9881, R9883 to R9887, R9889 to R9901 and R9903 to R9905 | Real Academia de la Historia, Madrid, Colección Salazar y Castro A-31 and A-34 |
| Francia 32 | R5612 to R5621 | Archivio Apostolico Vaticano, Segreteria di Stato, Francia 32 |
| Francia 346 | R74 to R82, R84, R5626 to R5667 and R5669 to R5686; the appendix of my reading from ciphertext: R5642, R5645, R5646, R5649, R5650 and R5651 | Archivio Apostolico Vaticano, Segreteria di Stato, Francia 346 |
| Morosini | R17, R18 to R22, R27 to R49, R51, R52 and R55 to R58 | Archivio Apostolico Vaticano, Segreteria di Stato, Francia 22 (R18 to R58) and Francia 18/3 (R17) |
| Farnese to Poggio | R92 | DECODE record R92 (ff. 70r to 73v) |
| Lord Cobham | R8488, R8490, R8492, R8493, R8495, R8496 | British Library, Harley MS 287 |
| Salvius to Oxenstierna | R4338 to R4341 | Riksarkivet (Stockholm), Oxenstiernska samlingen E 708 |
| Castelcicala (Cifra Circolare) | R9586, R9588; and R3586 (key sheet), R3588 (index) | Archivio di Stato di Napoli, Ministero degli affari esteri, busta 2337 (letters); British Library, Add MS 32297, ff. 76-77 and 80-81 (key and index) |

- Zeschau to Seebach, 1841: DECODE record R5005 (HStAD, 10731 Sächsische Gesandtschaft in Russland, Nr. 12), https://de-crypt.org/decrypt-web/RecordsView/5005.
- DECODE's record pages: https://de-crypt.org/decrypt-web/RecordsView/ followed by the record number.
- The published key of Francia 346: George Lasry, Beáta Megyesi and Nils Kopal.
- The folders of Botti, Cosimo I, the 160 Sforza records, Pallotto, Sessa and Francia 32 cite the keys of others and copy none of them: the key table and the key sheet of the archives, the 1628 key, Meister's printed key and the cipher ledger's keys. `francia-346-full/` carries the published key table and the ledger's values of some codes.
- The cipher ledger at https://github.com/dbourdeau/cyphersolver holds keys and readings of some of these letters. Each folder says where.

## What opened them

My bespoke count matching algorithm did the work on most of these. Each number is the share of tokens that it gets right on that text alone, with no key, crib or other letter.

| Text | Tokens right |
| --- | ---: |
| AGAD 1399 | 99.4% |
| AGAD 446 | 98.9% |
| AGAD 1400 | 98.9% |
| AGAD 1401 | 98.2% |
| AGAD 131 | 97.7% |
| AGAD 1398 | 93.1% |
| Carranza, largest set (758 tokens) | 65% to 77%, over six runs |

Charles V's letter and the Guastalla letter are the exceptions. Count matching does not read Charles V's sign-and-digit plan, so that letter needed a different bespoke fit. The Guastalla letter also came from a bespoke fit, on an Italian letter model. The 1911 telegram needed no fit, because the archive keeps its key card.

Bazin's letter came from a bespoke fit on a French letter model, for a cipher with several signs for each frequent letter. It is the one text here with an outside check: 84.1% of its decoded letters that line up with the print of 1867 are equal.

## A letter to Lorenzo de' Medici, 1479

One sign stands for each letter, and code numbers and symbols stand for persons. The key came from the cipher alone, with the clear words between the cipher runs as cribs.

It is read in part, because the archive's images are small. `medici-1479/README.md` gives the checks and what stays open.

## Charles V, 1542

Each base sign is a consonant, and a small digit above it adds the vowel. `charles-v-1542/README.md` gives the table, the checks and what stays open.

A bespoke fit took the plan from the letter's own sign statistics, then solved it on a Spanish letter model.

A 1906 history of Gonzaga's rule in Sicily supports the content. The letter repeats the order to pay the Count of Anguillara, and that same month the Count went over to the French with his galleys.

## Jean Bazin, 1573

The transcription has 53 sign labels, with several for each frequent letter. The key came from this letter alone, from a fit on a French letter model.

A clear text of the letter was printed in 1867. I found it after the key was fixed. `bazin-1573/check.md` compares the two:

- of my decoded letters that line up with a printed letter, 84.1% are equal, against 47% for a wrong passage;
- my decode has three passages that the print leaves out;
- the letter reads in the page order 191, 192, 195, 196, 193, 194, 197, 198.

## Guastalla, 1717

Most letters are two-digit numbers, and a single digit can end a word with its vowel. A few numbers stand for whole words, such as 18 for "non".

A bespoke fit took the key from this letter alone, on an Italian letter model. `guastalla-1717/README.md` gives the checks and what stays open.

## AGAD 1401, 1736

One number stands for one letter, and about 14 code groups stand for names. Two groups written without dots are not code: they spell "ham" and "han", the Khan.

Bespoke count matching based on Polish next-letter counts deciphered 98.2% of letter tokens, on this letter alone. Reading the numbers against the Polish gives the same values, and settles the rare signs. `agad-1401/README.md` gives the checks and what stays open.

## The French letters, AGAD Warsaw, fonds 338

Each reference code is AGAD 1/338/0/1/ plus the letter number. One key reads all five.

446, 1398, 1399 and 1400 are almost entirely read, and 131 is read in part. Every cipher letter reads as French. A few number codes stay open, mostly names and titles.

Bespoke count matching algorithm based on the French next-letter counts (deciphered 98.9% of tokens on 446 and 1400, and 99.4% on 1399, in one shot).

### What stands out

- **An informer.** Boeven signs 1400. A 1909 history makes him Hetman Radziwiłł's secretary, in touch with the French minister in 1756 and on the French payment list. 1399 looks like his hand, and it reports on "mon maître". This is my reading.
- **The same congress in a memoir.** Matuszewicz's memoirs describe the Iwie congress of 1399, with two of the same shares and the same depositary. Their hetman's share and total differ, so the letter is a separate source.
- **Names in print.** The memoirs and the 1909 history name most people in these letters with the same titles. `letters/README.md` gives each match and its page.
- **A killing and its protector.** 131 tells the Strutyński affair, which the memoirs and the 1909 history also tell. It probably comes from Matuszewicz, like 1398. `agad-131/README.md` gives the limits of its reading.

### How I date them

**1400.** The date line ends with the code groups 824 811 823 818 810. Numbers 805 to 824 are number words, so this reads "mil sept cent cinquante six". The second-last group is less sure, because of a blot.

**1399.** It has no date line. It plans for the Tribunal of 1757, and for shares due next August. Matuszewicz's memoirs place the collection at Iwie in 1756.

**1398.** It gives 24 July with no year. The memoirs put Matuszewicz at Jaswojnie in July 1757, as Apraxin marched on Prussia.

### Key

A reciprocal alphabet of 12 pairs. Each pair swaps: a stands for h, and h stands for a.

a-h, b-q, c-r, d-s, e-l, f-t, g-z, i-m, k-x, n-o, p-u, w-y

## A telegram of 19 May 1911

The archive's own key card reads it: a shifted alphabet that counts ch, ll and ñ as letters. The same card reads a telegram of the next day. A hand of the time glossed that telegram in pencil, and all ten coded words agree. `mexico-1911/README.md` gives the checks and what stays open.

## Carranza's telegrams, 1915

In the number telegrams, four runs of numbers each go through the alphabet from their own start. The letter telegrams swap thirteen pairs of letters.

Bespoke count matching based on Spanish next-letter counts opened the number telegrams. It gets 65% to 77% of tokens right on the largest set, and those readable fragments gave the plan of the key.

The key family may already be in print. Narváez's 2025 article does not print these tables, and it deciphers none of these ten telegrams. I have not reached his 2019 book. `carranza-1915/README.md` gives the checks and what stays open.

## Files

**The Medici letter:** `medici-1479/` has the notes, the reading, the translation, the transcription, the line-by-line decryption, the key and the open code groups.

**Charles V:** `charles-v-1542/` has the notes, the reading, the translation, the transcription and the line-by-line decryption.

**Bazin:** `bazin-1573/` has the notes, the check against the print, the reading, the translation, the transcription, the line-by-line decryption, the key and the key check.

**Guastalla:** `guastalla-1717/` has the notes, the reading, the translation, the transcription, the line-by-line decryption and the key.

**AGAD 1401:** `agad-1401/` has the notes, the reading, the translation, the transcription, the line-by-line decryption and the key.

**AGAD 131:** `agad-131/` has the notes, the reading, the translation, the transcription, the line-by-line decryption and the key.

**The 1911 telegram:** `mexico-1911/` has the notes, the reading, the translation, the transcription, the reading of each coded word and the key card's alphabet.

**Carranza's telegrams:** `carranza-1915/` has the notes, the reading, the translation, the transcription, the line-by-line decryption and the key.

**The Sforza letters:** `sforza-1597/` has the notes. For the earlier reads of records 5463 and 5464, it has the reading, the line-by-line decryption, the key and the check. For the earlier read of record 5465, it has the line-by-line decryption, the key and the check. The second reads are in `r5463/second-read/` and `r5464-r5465/`, and records 5425 to 5430 are in `r5425-r5430/`. Each of these folders has the reading, the row-by-row decryption, the key, the fitted table and the check. The cipher rows of these reads are my own transcription of the DECODE images, in `transcription/`. An earlier read of records 5425 to 5430 is in one sealed file.

**Morosini:** `morosini-1587/` has the notes, the check against the published key, the reading, the line-by-line decryption, the key and the key check.

**Farnese:** `farnese-1542/` has the notes, the key, the line-by-line decryption, the reading and the translation.

**Francia 346:** `francia-346-leaves/` has the notes, the check against the published key, the reading, the line-by-line decryption, the key and the key check.

**Francia 346, the later letters:** `francia-346-full/` has the notes, the check of my frozen read against the published key, and one page for each record. Each record page of the first 22 has the reading, the translation and the decode row by row.

- Nine more records, which carry a decipherment of the time, and the early leaves R74 to R82 and R84 have pages with a summary and the decode.
- Thirteen records use another cipher. Three of them (R5634, R5638 and R5639) are read from ciphertext alone, with their key in `key-r5634-r5638-r5639.tsv` and their cipher rows in `transcription/`. The pages of the other ten report what a decipherment of the time or a clear copy says, with no decode. One of the ten holds only one short line.
- Sixteen Madrid, Vienna and Brussels dispatches of 1633 to 1634 (`r5667.md` and `r5672.md` to `r5686.md`) use a separate mixed cipher and are read from ciphertext alone, with their shared key in `key-madrid-1633.tsv` and their cipher rows in `transcription/`. Short ciphertext checks show that the ten earlier records (`R5660` to `R5666`, `R5669` to `R5671`) also share this same cipher.
- `key-and-key-free-read/` holds the key table and the frozen key-free read. `rereads.md` decodes ten pages that were read again.

**Francia 32:** `francia-32/` has the notes and a page for each of the seven records with a reading from key.

**Botti:** `botti-1710/` has the notes, the key, and one page for each letter with the rows as read and an English gloss.

**Cosimo I:** `cosimo-1537/` has the notes, my two keys, and one page for each letter with a reading.

**The Sforza letters, 160 more records:** `sforza-160-records/` has the notes, a table of every page that reads, my keys of R5422 page 1 and R5521 page 1, and one page for each record or set of pages read together.

**Pallotto:** `pallotto-1628/` has the notes and one page for each record that reads.

**Sessa:** `sessa-1524/` has the notes and one page for each record.

**Biglia:** `biglia-1565/` has the notes, the check against Dudout's reading, the reading, the line-by-line decryption, the key and the key check.

**Cobham (1588):** `cobham-1588/` has the notes, the corrected sign table (`key.tsv`), the readings of R8490, R8492, R8495 and R8496, and the blind checks against Dudout's 13 November TSVs and native-scan rows.

**Salvius (1633):** `salvius-1633/` has the notes, the 1633 key table (`key.tsv`), the transcription of the 15 two-digit cipher runs in unglossed R4339, the reading and the blind Latin 4-gram check.

**Antonio Pucci (1514):** `pucci-1514/` has the notes, the key table (`key.tsv`), the Italian reading and the English translation.

**Hopken and Carlson (1739):** `hopken-1739/` has the notes, the provenance-tagged Code-1 key (`key.tsv`), the transcription of 11 bare pages (`p114R` to `p120R`), the frozen and expanded mechanical decodes, and the Swedish/English reading.

**Willem Lodewijk (1594):** `willem-lodewijk-1594/` has the notes, the key table (`key.tsv`), the corrected transcription of all 9 runs, the mechanical decryption, the Dutch reading and the English translation.

**Castelcicala (1817):** `castelcicala-1817/` has the notes, the British Library key table transcribed from Add MS 32297 ff. 76-77 (`key-cifra-circolare-r3586.tsv`), and the verbatim decodes, Italian readings and English translations of R9586 and R9588.

**The French letters:**

- `letters/numbers.md`: the number code, with the evidence for each value
- `letters/README.md`: short summaries, the outside checks and the corrections
- `letters/1398/`, `letters/1399/`, `letters/1400/`: the reading, the translation, the transcription and the line-by-line decryption of each letter
- `reading_446.md`: letter 446 in French
- `translation_446.md`: letter 446 in English
- `transcription_446.txt`: the cipher text of 446, line by line
- `decryption_446.txt`: the decryption of 446, line by line
- `clear_446.txt`: the clear parts of 446, as written
- `key.tsv`: the key

## Status

`STATUS.md` gives the state of every group. This section gives the letters and the checks above.

- The Medici letter: read in part. 88 of 113 cipher words are read in full, 77.9%, and 663 of 730 letter positions, 90.8%. About 60 code groups and symbols stay unread.
- Charles V: 240 of 246 cipher words read, 97.6%. Six stay marked, where the writer left out a letter or wrote a wrong sign.
- Bazin: 84.1% of the decoded letters that line up with the print of 1867 are equal (12,254 of 14,570). The reading gives the firm stretches only.
- Willem Lodewijk (1594): all 9 cipher runs read from the ciphertext alone (258 signs: 19 letter signs, 6 homophonic word-boundary dividers, 2 nomenclator word signs). One four-sign sequence (`abvr`) on unseen Run 6 sits on an overwritten spot noted in `recheck_027.md` and stays marked.
- Guastalla: the cipher part reads as sense, apart from about ten code groups and a few doubtful passages.
- 446, 1399 and 1400 come from reconciled transcriptions. Cipher words read: 446 376 of 389, 1399 744 of 750, 1400 490 of 493.
- Pages 2 to 4 of 1398 come from a reread made with the key in view, checked against three blind passes and settled on the enlarged scan. Cipher words read: 590 of 613.
- AGAD 1401: 518 of 530 cipher words read, 97.7%. Nine code groups stay open.
- AGAD 131: read in part. Two transcription passes agree on 88%, and about 300 differences are not yet settled on the scan. About 25 of some 460 cipher words stay doubtful.
- The 1911 telegram: read in full with the archive's key card. Three words keep a doubt.
- Carranza's telegrams: 96.5% of the number tokens give the reading's letter as typed. The others are mostly the clerk's slips, repaired by sense.
- The Sforza letters: read in part, with no key. No key sheet and no clear text checks them. By the ledger's read bar, they are partial reads, not readings.
  - Record 5463: a letter shows on 78.0% of the signs (1,070 of 1,372, real). Two blind readers find sense in 51% to 59% of all signs (real). A rival key scores almost as well.
  - Record 5464: a letter shows on 86.4% of the signs (2,808 of 3,249, real). Two blind readers find sense in 56% to 61% of all signs (real).
  - Record 5465: a letter shows on 68.0% of the signs (3,961 of 5,828, real). The blind readers find sense in 37% of all signs (real).
  - Second reads, on my own transcription of the DECODE images. Record 5463 shows a letter on 97.6% of the signs (1,110 of 1,137, real). Records 5464 and 5465, read as one text under one key, show a letter on 94.2% (8,186 of 8,691, real). Twins of these sizes get 87% and 94% of the shown letters right (twin). Two blind readers say that each record reads as sentences. Records 5464 and 5465 share most of one key at least. One test statistic of two cannot judge whether they share all of it.
  - Where the earlier and the second decode of a page both show a letter, they agree on 93% to 97% of the places (real). Different pages give 49% to 69% by the same count (real).
  - Records 5425 to 5430: a partial read from the ciphertext alone, not checked against a key, on our own transcription of the DECODE images. A letter shows on 87.1% of the signs (12,963 of 14,888, real). Twins of this size read .95 of the shown letters right (twin). Two blind readers read each record as Italian sentences; where a reader stated its base, 40% to 60% of all signs make sense to it (real). An earlier read of these records is sealed.
  - Records 5437, 5443 to 5445, 5447 and 5467: the same method did not read them.
- Morosini: read in part, with no key; 95.1% of the matched single-letter codes right (80,553 of 84,667). 72.7% of all single-letter codes recovered (80,553 of 110,821). The cut is wrong for the three-digit letter codes. A second search for the missing code forms failed its test on artificial letters, so it did not run on the real text. The read is the first one. A correction of 12 November is in the Morosini section: the read under my start rule gives 95.2% and 72.4%.
- Francia 346: read with no key; 99.2% of the shown true letters right (6,953 of 7,012). 65.7% of the graded shown tokens show the true letter (6,953 of 10,591).
- Francia 346, the later letters: my read with no key, frozen first, gets 98.8% of the shown true letters right (6,930 of 7,017). Then the published key gives a value to 92.3% of the 10,919 code tokens.
- Biglia: read with no key; within words, 82.2% of the aligned letter pairs equal to Dudout's reading, with gaps left out (957 of 1,164). The cut misses the syllable codes.

In the readings, `[195]` is a number group that stays unread, and `[?word]` is a doubtful reading.

The cipher ledger at https://github.com/dbourdeau/cyphersolver checks contributed readings against the contributor's files and a word list, not against the scans.

- It marks the Branicki letters (446, 1398 to 1400), Charles V and AGAD 1401 as complete, and credits their keys to me.
- It ran four more reads again from my files, without the scans, and it holds a page for each.
  - Guastalla: filed as "key recovered from ciphertext-only", read in part. Its decryption with my key matches mine on 95.2% of 1,668 letters. Its maintainer calls his word-list control weak. https://dbourdeau.github.io/cyphersolver/guastalla1717.html
  - Carranza's telegrams: filed as "key recovered from ciphertext-only". The page notes that the key family may be in print. https://dbourdeau.github.io/cyphersolver/carranza1915.html
  - The 1911 telegram: filed as "read with known key", read in part. https://dbourdeau.github.io/cyphersolver/mexico1911.html
  - AGAD 131: filed as read in part, with the key of letter 446. https://dbourdeau.github.io/cyphersolver/agad131.html
- It applied my three earlier Sforza keys to its own tokens, and the shown shares of records 5463, 5464 and 5465 came out the same. By its read bar, these are partial reads, not readings.

AI tools were used to help verify the decipherments.

© 2026 Prabal Gupta. First published here, 7 November 2026. Released under CC BY 4.0: reuse it, and credit me.
