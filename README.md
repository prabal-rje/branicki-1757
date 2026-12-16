# Readings of historical cipher letters

Diplomatic correspondence and telegrams from the 15th century to 1915.
The collection brings together cipher keys, transcriptions, plaintext readings and English translations.

[Branicki](#branicki-and-the-french-cipher-letters-in-warsaw) · [Browse by date](#browse-by-date) · [Letters and telegrams](#individual-letters-and-telegrams) · [Collections](#collections) · [Accuracy](#four-comparisons-with-known-keys) · [Methods](#methods-and-tools) · [Files](#files) · [Status](#status) · [Credits](#acknowledgments-and-archival-credits)

![Map of European correspondence and archives from Toledo to Białystok and Stockholm to Rome. An inset shows the telegrams from Mexico City in 1911 and Veracruz in 1915.](assets/cipher-archive-map.svg)

On 22 March 1757, Jan Klemens Branicki thanked Antoni Potocki for his letter. Then he switched to cipher.
He wanted Potocki's help to publish a manifesto accusing an envoy of abusing his mission.

[Read the French](reading_446.md) · [Read the English](translation_446.md) · [See the manuscript](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28224155) · [Try the key](key.tsv)

The [collection inventory](STATUS.md) lists readings and unresolved cases.
For the software, see the [Cipher Lab solver](https://github.com/prabal-rje/cipher-lab-solver) and [release page](https://prabal.ca/cipher-lab).

## Browse by date

| Period | Letters and collections |
| --- | --- |
| 15th century | [Sforza chancery](sforza-160-records/README.md) · [Lorenzo de' Medici](medici-1479/README.md) |
| 1500 to 1569 | [Pucci](pucci-1514/README.md) · [Duke of Sessa](sessa-1524/README.md) · [Cosimo I](cosimo-1537/README.md) · [Farnese](farnese-1542/README.md) · [Charles V](charles-v-1542/README.md) · [Biglia](biglia-1565/README.md) |
| 1570 to 1599 | [Bazin](bazin-1573/README.md) · [Morosini](morosini-1587/README.md) · [Cobham](cobham-1588/README.md) · [Sega, Francia 32](francia-32/README.md) · [Willem Lodewijk](willem-lodewijk-1594/README.md) |
| 17th century | [Pallotto](pallotto-1628/README.md) · [Barberini and Ceva, Francia 346](francia-346-full/README.md) · [Selected leaves](francia-346-leaves/README.md) · [Salvius](salvius-1633/README.md) |
| 18th century | [Botti](botti-1710/README.md) · [Guastalla](guastalla-1717/README.md) · [Polish exiles](agad-1401/README.md) · [Höpken and Carlson](hopken-1739/README.md) · [Lithuanian correspondence](letters/README.md) · [Wilno](agad-131/README.md) · [Branicki](reading_446.md) |
| 1817 to 1915 | [Castelcicala](castelcicala-1817/README.md) · [Zeschau](zeschau-1841/README.md) · [González Garza](mexico-1911/README.md) · [Carranza](carranza-1915/README.md) |
| Year unknown | [Nine Sforza letters](sforza-1597/README.md) in cartella 1597. The number identifies the box. |

<a name="the-french-letters-agad-warsaw-fonds-338"></a>

## Branicki and the French cipher letters in Warsaw

One [reciprocal alphabet](key.tsv) reads five letters in AGAD, Warsaw, fonds 338. Each reference starts with `1/338/0/1/`.
The writers used French in cipher and reserved numbers for names, titles, sums of money and dates.
Four letters are nearly complete. [Letter 131](agad-131/README.md) mixes clear Polish with French in cipher and remains partial.

<a name="key"></a>

### How the reciprocal alphabet works

The opening seven signs of [446, line p1.01](transcription_446.txt) spell the first word of the [cipher passage](reading_446.md#en-chiffre).

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cipher | b | p | n | m | b | p | l |
| Plaintext | q | u | o | i | q | u | e |

Each pair works both ways. For instance, `a` gives `h` and `h` gives `a`.
The 12 pairs are `a-h`, `b-q`, `c-r`, `d-s`, `e-l`, `f-t`, `g-z`, `i-m`, `k-x`, `n-o`, `p-u` and `w-y`.

![Branicki's reciprocal alphabet. The five highlighted pairs b-q, e-l, i-m, n-o and p-u turn bpnmbpl into quoique.](assets/branicki-alphabet.svg)

The [line-by-line decryption](decryption_446.txt) keeps the numbers in place.
The [number table](letters/numbers.md) explains each proposed value.
In [letter 1399](letters/1399/reading.md#letter), `[195]` marks an unresolved group.
Throughout these letters, `[?word]` marks a doubtful reading and `[word]` an editorial addition.

<a name="what-stands-out"></a>

### Boeven and the Iwie fund

| Manuscript | Place and date | What the writer reports | Text |
| --- | --- | --- | --- |
| [AGAD 1399](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225112) | Before August 1756 | At Iwie, five lords agree to put up 146,000 francs to buy the coming dietines, or local assemblies. The writer reports on Hetman Radziwiłł's party in Lithuania. | [French](letters/1399/reading.md) · [English](letters/1399/translation.md) |
| [AGAD 1400](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225113) | Nieśwież, 11 September 1756 | Boeven describes bloodshed at the Brest election assembly. A rival party is distributing 200,000 francs across Lithuania. | [French](letters/1400/reading.md) · [English](letters/1400/translation.md) |
| [AGAD 446](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28224155) | Białystok, 22 March 1757 | Hetman Branicki accuses an envoy of abusing his mission. The envoy's title, `[?Stolnik]` of Lithuania, probably refers to Stanisław Poniatowski, later King of Poland. Potocki, the recipient, was palatine of Bełz. | [French](reading_446.md) · [English](translation_446.md) |
| [AGAD 131](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28223838) | Wilno, 11 July 1757 | Probably Matuszewicz. He asks for French subsidies for the Tribunal and reports a killing at the Brasław dietine. Apraksin shields Strutyński. | [Notes](agad-131/README.md) · [Polish and French](agad-131/reading.md) · [English](agad-131/translation.md) |
| [AGAD 1398](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225111) | Jaswojnie, 24 July 1757 | Matusewic reports on Apraxin's Russian army at the Prussian frontier. He describes requisitions, Cossacks and town deputies who come to submit. | [French](letters/1398/reading.md) · [English](letters/1398/translation.md) |

In his 1909 history, Władysław Konopczyński identifies Boeven as Radziwiłł's secretary.
He places him in touch with the French minister in 1756 and on the embassy payroll.
Boeven signed 1400. The unsigned hand in 1399 looks similar, and the writer calls the hetman "mon maître".
I suspect Boeven reported on his own master for French money.

Marcin Matuszewicz's memoirs give two of the same contributions at Iwie and name the same depositary.
The hetman's share and the total differ. Letter 1399 gives a separate account.
The memoirs and Konopczyński also describe the Strutyński affair in 131.
Matuszewicz likely wrote both 131 and 1398. The latter bears the signature "Matusewic".

The [historical notes](letters/README.md) match names and titles to printed sources, with page references.

<a name="how-i-date-them"></a>

### Dating the letters

- **1400.** In the date line, `824 811 823 818 810` reads "mil sept cent cinquante six". Codes 805 to 824 stand for number words. A blot obscures part of the penultimate group.
- **1399.** The undated letter looks ahead to the Tribunal of 1757 and to payments due next August. Matuszewicz places the Iwie collection in 1756.
- **1398.** The writer gives 24 July without a year. The memoirs place Matuszewicz at Jaswojnie in July 1757 as Apraxin marched on Prussia.

[Back to top](#readings-of-historical-cipher-letters)

<a name="the-single-letters"></a>

## Individual letters and telegrams

When I first read these texts, the archives and [Daniel Bourdeau's CypherSolver catalogue](https://github.com/dbourdeau/cyphersolver) listed them as unread.
I recovered the keys from the ciphertext, except for the 1911 telegram. Its key card survives in the archive.
Jean Bazin's letter had appeared in print in 1867. I found that edition after recovering the key.

| Manuscript | Place and date | Subject | Reading |
| --- | --- | --- | --- |
| [To Lorenzo de' Medici](https://archiviodistatofirenze.cultura.gov.it/map/riproduzione/?id=79510) | Toledo, 1479, endorsed 31 August | An unnamed writer at the court of Castile describes a league "for the defence of the states", an agreement with the queen, a marriage or betrothal, a papal legate and a tithe on the clergy. | [Notes](medici-1479/README.md) · [Italian](medici-1479/reading.md) · [English](medici-1479/translation.md) |
| [Antonio Pucci to Lorenzo de' Medici](https://archiviodistatofirenze.cultura.gov.it/map/ricerca/ricerca-su-filza/?f=137&d=644&c=) | Valladolid, 31 August 1514 | After the Treaty of London, the nuncio meets Ferdinand the Catholic. He reports discontent with `[43]` over the excluded marriage pact of `[99]`, the Crusade bull, ancient privileges invoked to excuse spiritual injuries and a proposed Italian defence league. | [Notes](pucci-1514/README.md) · [Italian](pucci-1514/reading.md) · [English](pucci-1514/translation.md) |
| [Charles V to Ferrante Gonzaga](https://lodovico.medialibrary.it/media/schedadl.aspx?id=c710a32c-42a7-4159-8abc-472aed58f7c9) | Monzón, 11 August 1542 | The Emperor tells his viceroy of Sicily that he cannot send help for the infantry, the galleys or La Goleta. Spies place the main French advance at Perpignan. | [Notes](charles-v-1542/README.md) · [Spanish](charles-v-1542/reading.md) · [English](charles-v-1542/translation.md) |
| [Jean Bazin to Henri de Valois](https://gallica.bnf.fr/ark:/12148/btv1b10033937d) | Cracow, September 1573 | The French envoy reports to Poland's king-elect on a diet, money, Danzig, a truce with Muscovy, the Tartars and letters of Mahomet Bascha. | [Notes](bazin-1573/README.md) · [French](bazin-1573/reading.md) · [English](bazin-1573/translation.md) · [Check](bazin-1573/check.md) |
| Willem Lodewijk of Nassau to an unnamed officer | Leeuwarden, 5 April 1594 | The stadholder of Friesland says rain will keep the States' army out of the field until May. Reinforcements are scarce. Action must await a clearer reply. | [Notes](willem-lodewijk-1594/README.md) · [Dutch](willem-lodewijk-1594/reading.md) · [English](willem-lodewijk-1594/translation.md) |
| [Antonio Ferdinando Gonzaga, Duke of Guastalla](https://lodovico.medialibrary.it/media/schedadl.aspx?id=848189d6-1008-497b-bcde-0e3a3ad9757f) | Guastalla, 24 September 1717 | The duke refuses to sign a "lettera reversale" that would surrender old claims in exchange for imperial land. | [Notes](guastalla-1717/README.md) · [Italian](guastalla-1717/reading.md) · [English](guastalla-1717/translation.md) |
| [AGAD 1401](https://www.szukajwarchiwach.gov.pl/jednostka/-/jednostka/28225114) | 4 February [?1736] | Polish exiles in Prussia learn that France will no longer support Stanisław Leszczyński on the Polish throne. They set terms for his abdication. | [Notes](agad-1401/README.md) · [Polish](agad-1401/reading.md) · [English](agad-1401/translation.md) |
| [Telegram to González Garza](https://www.cehm.org.mx/) | Mexico City, 19 May 1911 | Two Maderistas relay General Huerta's warning of a possible military mutiny against the addressee in the capital. | [Notes](mexico-1911/README.md) · [Spanish](mexico-1911/reading.md) · [English](mexico-1911/translation.md) |
| [Carranza's ten telegrams](https://www.cehm.org.mx/Buscador/FichaBasica/38647?Tipo=A) | Veracruz, May and June 1915 | During the war against Villa, Carranza discusses ammunition for Obregón, a million pesos for Pablo González and rifles to buy in New York. | [Notes](carranza-1915/README.md) · [Spanish](carranza-1915/reading.md) · [English](carranza-1915/translation.md) |

**CypherSolver catalogue numbers.** Medici 2322, Pucci 2392, Charles V 1560, Bazin 1571, Willem Lodewijk `targets/casimir1618` (KHA A23-311, scan 027) and Guastalla under 1569.
AGAD 446 is 1578, 1398 to 1401 are 1579 and 131 is part of 1580.
The Mexican telegrams fall under 1462 (1911) and 1464 (1915).

[Back to top](#readings-of-historical-cipher-letters)

## Collections

**From ciphertext** means I recovered a key by analysing the cipher.
**From key** means a reading draws on a surviving key, a published reconstruction or a contemporary decipherment.
The same archive can hold several ciphers. The sections below separate them by the evidence used.

[Recovered keys](#keys-recovered-from-ciphertext) · [Existing keys](#readings-with-existing-keys) · [Independent comparisons](#four-comparisons-with-known-keys) · [Archive shelfmarks](#archival-credits)

![Bronzino's portrait of Cosimo I beside two cipher readings. In 1538, 29 0 14 19 16 0 reads sempre (always). In 1757, Branicki's bpnmbpl reads quoique (although).](assets/medici-branicki-plate.webp)

In [Cosimo's cipher](cosimo-1537/key-main.tsv), both zeros stand for `e`.
In [Branicki's opening word](reading_446.md#en-chiffre), `bp` gives `qu` twice.

<a name="the-groups-read-from-ciphertext"></a>

### Keys recovered from ciphertext

| Correspondence | Extent | A place to start |
| --- | --- | --- |
| [Sforza chancery, 160 records](sforza-160-records/README.md) | 58 of 201 pages, 44 from ciphertext and 14 from existing keys | [R5521](sforza-160-records/records/r5521.md) and [R5542](sforza-160-records/records/r5542.md). A royal marriage, the bishop of Nitra, the pope's illness and the Turk. |
| [Sforza chancery, nine records](sforza-1597/README.md) | Nine partial readings, no reference key | [R5463](sforza-1597/r5463/second-read/reading.md). How does one learn to write in cipher? |
| [Cosimo I de' Medici to Agnolo Niccolini](cosimo-1537/README.md), October 1538 to August 1539 | 14 letters without a reference key | [R4039](cosimo-1537/records/r4039.md) on a marriage alliance and "the matter of the wife", [R4047](cosimo-1537/records/r4047.md) on a papal *motu proprio* and [R4054](cosimo-1537/records/r4054.md) on an arrest. |
| [Francia 346](francia-346-full/README.md), 1633 to 1634 | 19 records in two ciphers | [R5634](francia-346-full/r5634.md), R5638 and R5639 share one key. [R5667](francia-346-full/r5667.md) and R5672 to R5686 link Madrid, Vienna and Brussels. |
| [Abbé C. C. Botti to Cardinal F. A. Gualterio](botti-1710/README.md), 1710 to 1713 | 147 of 189 cipher pages | Botti asks for leave to travel and accuses local officials of persecution. He reports clashes with constables, broken embankments, pardons for sale, foreign troops in a tower and rumours of peace. |

The clerks' decipherments supply 14 code values in Botti's letters. In the 29 letters with contemporary decipherments, 75% of the displayed characters agree with the clerk's text.
The other 22 letters lack a key check.

Cosimo's later cipher occurs in R4039, R4041 to R4050 and R4052 to R4054.
In R4054, the account of Biagio della Campana's arrest names Giulio, natural son of Duke Alessandro.
It fits the affair Luigi Alberto Ferrai described in 1882.

#### Dating the Milanese letters

The [160-record guide](sforza-160-records/README.md) lists the evidence for six proposed dates.
The deciphered lines give no year. Most pages still lack an English gloss.
The 44 pages read from ciphertext have no usable reference key.

- Ludovico Maria Sforza, duke of Bari, writes in R5521 and R5542, probably on 20 July 1492. Other letters concern Ludovico and the restitution of a citadel.
- [R5453](sforza-160-records/records/r5453.md) reports on the Breton marriage, probably on 30 November 1491.
- In R5520, R5523 and R5541, an earlier agent in Rome discusses putting Jacopo Piccinino in the pay of the Church. These letters predate Ludovico's correspondence. They belong to 1465 or earlier, most likely 1455 to 1458.
- [R5422](sforza-160-records/records/r5422.md) is a partial military dispatch to the Duke of Milan about horsemen, the Venetians and paid troops.

#### Nine letters in cartella 1597

Daniel Bourdeau first read part of R5464 and fragments of R5463.
The first readings of R5463 to R5465 use his transcriptions.
The second readings and R5425 to R5430 use my transcriptions of the DECODE images.
Some days are legible, but no year. The catalogue numbers appear beside each record.

| DECODE and CypherSolver | Subject | Readings and tests |
| --- | --- | --- |
| R5425 to R5430 (2399) | A league and its proposals, investiture of the lordship of Milan, his Majesty and his Holiness, the Swiss and Bern. The model's training text mentions the Swiss and Bern often, so such a name alone proves little. | [Italian and English](sforza-1597/r5425-r5430/reading.md) · [Check](sforza-1597/r5425-r5430/check.md) |
| R5463 (2410) | A request for a letter in a very light cipher. The writer knows no [?rule] beyond long practice and experience. Zohane Antonio da Pavia sets down [?rules] in writing. A competing key fits the earlier transcription nearly as well. | [First reading](sforza-1597/r5463/reading.md) · [Check](sforza-1597/r5463/check.md) · [Second reading](sforza-1597/r5463/second-read/reading.md) · [Check](sforza-1597/r5463/second-read/check.md) |
| R5464 (2409) | The Pope takes part in a defensive league. Troops must serve and the writings must stay secret. The letter names Milan and Naples. | [First reading](sforza-1597/r5464/reading.md) · [Check](sforza-1597/r5464/check.md) |
| R5465 (2411) | A letter from Naples names Antonio da Trezo, the lord's ambassador, and asks for pardon. | [First check](sforza-1597/r5465/check.md) · [Joint reading of R5464 and R5465](sforza-1597/r5464-r5465/reading.md) · [Joint check](sforza-1597/r5464-r5465/check.md) |

[Back to top](#readings-of-historical-cipher-letters)

<a name="the-groups-read-from-key"></a>

### Readings with existing keys

| Correspondence | What the letters say | Key and extent |
| --- | --- | --- |
| [Sforza chancery](sforza-160-records/README.md), year unknown | The release of "Galeazo Pagnano", a "fact of arms" postponed for a year, discontent over ten thousand ducats and doubled guards in every town. | R5347 covers five pages in R5488, R5528, R5579 and R5581. Four appear here. R5581 page 2 is short. CypherSolver keys cover nine further pages. |
| [Duke of Sessa to Charles V](sessa-1524/README.md), April 1524 to June 1525 | The Pope hesitates to join a league and leans towards France out of fear. Sessa discusses the archbishop of Capua, army funds, the French campaign and an ambassador sent by the French king's mother. | CypherSolver's key plus values from clear copies. The reading covers 68.1% of 20,998 cipher elements in 30 records. |
| [Cosimo I to Niccolini](cosimo-1537/README.md), December 1537 to March 1538 | Cosimo proposes half of the two papal tithes on Florence, one now and one a year later. Niccolini should accept the extension. | R4033 covers R4034 to R4038. A prior reconstruction from ciphertext agrees on 16 of 17 codes. Together the two systems yield readings for 19 of 21 letters. |
| [Lord Cobham to Walsingham](cobham-1588/README.md), May to June 1588 | [Four letters](cobham-1588/reading.md) from the peace negotiations, R8490, R8492, R8495 and R8496. | Glosses on R8493 give three corrections. [Checks](cobham-1588/check.md) support readings of 142 of 166 words. |
| [Filippo Sega to Rome, Francia 32](francia-32/README.md), 1590 to 1591 | During the war of the League, the nuncio in Paris reports on an imprisoned bishop, Mayenne and Lignerac, Nemours, the agreement at Tours and the Duchess of Guise. | A. Meister's key no. 65 (1906) covers 27 of 30 cipher pages. |
| [Pallotto to Cardinal Francesco Barberini](pallotto-1628/README.md), May to August 1628 | The Mantuan succession, the Emperor's decree on Mantua and Monferrato, Spain's attack on Casale, Guastalla's claim and the imperial ban against Nevers. Also the English Ladies and Propaganda Fide. | Norbert Biermann and Thomas Bosbach's 1628 key, filed under R215, covers 69 of 70 records. |
| [Rome to the nuncio Ceva, Francia 346](francia-346-full/README.md#the-early-leaves-r79-to-r84), 1632 | The union of the crowns, plenipotentiaries in a third place, Ceva's talks with Richelieu, Montmorency's execution and Monsieur's flight after Lützen. | R79 to R82 and R84 use George Lasry's published key. Contemporary decipherments and context supply 30 further values for the early leaves. |
| [Johan Adler Salvius to Axel Oxenstierna](salvius-1633/README.md), 27 June 1633 | [Swedish and Latin passages](salvius-1633/reading.md) in the unglossed R4339. | A homophonic alphabet from R4338 and R4340 reads all 15 two-digit runs in the [held-out letter](salvius-1633/check.md). R4341 dates to 1635. |
| [Höpken and Carlson](hopken-1739/README.md), Constantinople, December 1739 | [Swedish envoys await an answer from the Grand Vizier](hopken-1739/reading.md). | Glosses and `hopken1739` cover 94.2% of 1,610 groups on 11 unglossed pages (p114R to p120R). With 50 values inferred from those pages, coverage rises to 99.6%. |
| [Prince Fabrizio Ruffo di Castelcicala to the Neapolitan ambassador in Madrid](castelcicala-1817/README.md), February and June to July 1817 | [R9586](castelcicala-1817/r9586.md) discusses the Anglo-Neapolitan commercial convention signed with Castlereagh in September 1816, a parallel treaty with France, Charles III's unconditional cession in 1759 and a 10% tariff cut for Spain. In [R9588](castelcicala-1817/r9588.md) the Spanish Chargé d'Affaires in London asks Romano about the treaty of 1667. | British Library key R3586, "Cifra Circolare. 1814. 1820.", gives exact values for 944 of 969 tokens. All 34 pencil glosses agree. |

[Back to top](#readings-of-historical-cipher-letters)

<a name="four-ciphers-with-a-known-key-read-as-a-check"></a>

## Four comparisons with known keys

I read these four ciphers without the published keys. I then compared the results with the keys or other scholars' readings.
The distinction between precision and recovery matters most when the writer left no spaces between codes.

### Morosini, 1587 to 1589

The [35 Vatican records](morosini-1587/README.md) mention the Council of Trent, the nuncio, Guise, Navarre, Paris, Angers and Brissac.
One passage describes a castle and a bridge over a river.
The cipher mixes one-, two- and three-digit codes for letters, syllables, words and nulls.
A. Meister printed the key in 1906. George Lasry reconstructed part of it on DECODE in 2020.

The [first reading](morosini-1587/reading.md) treats all 35 records as one text.
Of 84,667 matched single-letter codes, 80,553 agree with the key (**95.1% precision**).
The reference has 110,821 single-letter codes. Those same 80,553 letters give **72.7% recovery**.

The method misses three-digit letter codes and assigns `i` to `2` where the key gives `a`.
Three of 18 smaller samples converged on the wrong key without warning.
Mean recovery by sample size ranged from 49.7% to 72.7% on the manuscripts and 81.1% to 96.6% on simulated letters.

**Correction, 12 November 2026.** The files reflect the second-best of 20 initial random starts. The stated rule selects the best.
The cause of that discrepancy is unknown. With the rule applied, precision is 95.2% (80,251 of 84,284) and recovery is 72.4% (80,251 of 110,821).

The two keys differ on 25 of 135 shared code types.
The 12 samples of 10,000 tokens or fewer follow the rule. Six larger samples remain unchecked.
A further search for missing code forms failed on simulated letters, so it never ran on the manuscripts.
See the [comparison with the published key](morosini-1587/check.md).

### Francia 346, 1632 to 1634

The [Barberini-Ceva correspondence](francia-346-full/README.md) concerns peace talks, Benavides and his paper, Lorraine, the Swedes, the Imperial court, Nuremberg and Regensburg.
The aim was a universal peace. Other passages mention pensions, a priory and the bull *de non infeudandis*.

George Lasry published the key on DECODE in 2020. A single `6` separates words, `2x` pairs are nulls, and other pairs encode letters or syllables.
Three-digit codes represent words and names. The [first reconstruction](francia-346-leaves/README.md) gets 39 of 40 letter codes right.
It also assigns letters to syllables, nulls and spurious pairs, and misses three-digit codes.

| Sample | Among displayed tokens that encode letters | What the denominator leaves out |
| --- | --- | --- |
| [Selected leaves](francia-346-leaves/reading.md) | 6,953 of 7,012 correct (99.2%) | 3,579 of 10,591 graded tokens do not encode single letters. Counting all 10,591 gives 65.7% correct. [Check](francia-346-leaves/check.md) |
| [22 later records](francia-346-full/check.md) between R5626 and R5659, Rome, 1633 | 6,930 of 7,017 correct (98.8%) before consulting the key | The subsequent reading with the published key assigns values to 10,081 of 10,919 tokens (92.3%) on its first pass. |

The first sample covers R74 to R78, R5626, R5635, R5636, R5637, R5640, R5643, R5647 and R5648.
The appendix adds R5642, R5645, R5646, R5649, R5650 and R5651.
The [full series](francia-346-full/README.md) includes 31 later records and ten early records (R74 to R82 and R84) under the published key.

### Biglia, 1565

In December, Melchiorre Biglia wrote from Vienna to Rome about devotion, foot soldiers, horsemen and the king.
Brice Dudout recovered the key and published his reading in *L'Europe chiffrée* on 29 October 2026.

Single digits usually represent letters. Some can represent a vowel or a consonant. Digit pairs usually encode syllables, and `00` separates words.
My [reconstruction](biglia-1565/README.md) treats each digit inside a word separately and misses the syllable codes.
Within words, 957 of 1,164 aligned letters agree with Dudout's text (82.2%, excluding gaps).
Randomly paired words average 29.0%. [Italian and English](biglia-1565/reading.md) · [Comparison](biglia-1565/check.md)

### Farnese, 1542

[Cardinal Alessandro Farnese writes to Giovanni Poggio](farnese-1542/README.md) about preparations against the Turk, a fleet of galleys and the defence of the Papal States and Lombardy.
He reports that Ridolfo Gonzaga seized and began to fortify a castle in the Mantuan territory.

The partial reading uses DECODE's public 2016 transcription of R92, ff. 70r to 73v.
It predates my comparison with Simon Klee's solution.
[Italian](farnese-1542/reading.md) · [English](farnese-1542/translation.md)

[Back to top](#readings-of-historical-cipher-letters)

<a name="what-opened-them"></a>

## Methods and tools

A **cipher element** can be a single sign or a group of digits. A **token** is one occurrence of an element.
With supplied boundaries, the solver knows where each element ends.
In an uninterrupted stream of digits, it must also decide how to group them.

For example, the [Francia 346 test](francia-346-full/key-and-key-free-read/README.md) uses Viterbi decoding to find the highest-scoring sequence of groups under a fixed model.
Other experiments compare keys from several random starts. A held-out letter tests a key on text that did not supply its values.

[Cipher Lab solver](https://github.com/prabal-rje/cipher-lab-solver) · [Software release](https://prabal.ca/cipher-lab)

### Counting pairs of cipher elements

I compared the frequency of adjacent cipher elements with the frequency of letter pairs in the language.
Each test used just the indicated text, without a supplied key, known phrase or second letter.
A single run with French letter counts gave the results for 1399, 446 and 1400.
The percentages measure agreement with the reconstructed reading at individual tokens.

| Text | Token agreement |
| --- | ---: |
| AGAD 1399 | 99.4% |
| AGAD 446 | 98.9% |
| AGAD 1400 | 98.9% |
| AGAD 1401 | 98.2% |
| AGAD 131 | 97.7% |
| AGAD 1398 | 93.1% |
| Carranza, largest set (758 tokens, six runs) | 65% to 77% |

### A letter to Lorenzo de' Medici, 1479

Each letter of the alphabet has one sign. Numbers and symbols stand for people.
Clear words between cipher passages provided clues to the key. The [small manuscript images](medici-1479/README.md) limit the reading.

### Charles V, 1542

A base sign gives a consonant. A small digit above it adds a vowel.
Count matching alone failed on this system. Sign frequencies revealed the structure, and a Spanish letter model supplied the [key](charles-v-1542/key.tsv).

Charles repeats an order to pay the Count of Anguillara. A 1906 history of Gonzaga's rule in Sicily records that the count took his galleys to the French that month.

### Jean Bazin, 1573

I used a French letter model to recover the key from this letter alone.
Of the 53 sign labels, several can represent the same frequent French letter.
The [comparison with the 1867 edition](bazin-1573/check.md) gives 84.1% agreement on aligned letters, against 47% for a different passage.
The [seven omissions](bazin-1573/check.md#5-passages-missing-from-the-edition) include three substantial passages with strong readings.
Read the pages in the order 191, 192, 195, 196, 193, 194, 197, 198.

### Guastalla, 1717

An Italian letter model recovered the key. Two digits usually encode a letter.
A single digit can supply a word's final vowel, and a few numbers stand for entire words, such as `18` for *non*.

### AGAD 1401, 1736

Each number encodes one letter, apart from about 14 groups for names.
Polish letter counts yield 98.2% agreement. Comparison with the Polish text confirms the rare signs.
Two undotted groups spell *ham* and *han*, both referring to the Khan.

### A telegram of 19 May 1911

The archive's key card counts `ch`, `ll` and `ñ` as letters in a shifted alphabet.
The same card reads the next day's telegram. A contemporary pencil gloss agrees on all ten coded words.

### Carranza's telegrams, 1915

Four runs of numbers follow the Spanish alphabet from different starting points.
Fragments recovered by count matching revealed this pattern. The alphabetic telegrams use 13 reciprocal pairs.

The key family may already be in print. Narváez's 2025 article omits these tables and gives no decipherment of the ten telegrams.
I could not consult his 2019 book.

[Back to top](#readings-of-historical-cipher-letters)

## Files

For Branicki's letter, compare [the original signs](transcription_446.txt) with [the decryption](decryption_446.txt) using the same line numbers.
The [clear text](clear_446.txt) preserves the unciphered passages as written.
The [alphabet](key.tsv) and [number codes](letters/numbers.md) explain the [French reading](reading_446.md) and [English translation](translation_446.md).

| Material | Where to find it |
| --- | --- |
| Letters with transcriptions, keys, line-by-line decryptions and translations | [Medici](medici-1479/) and its [open codes](medici-1479/codes.md), [Charles V](charles-v-1542/), [Bazin](bazin-1573/), [Willem Lodewijk](willem-lodewijk-1594/), [Guastalla](guastalla-1717/), [AGAD 1401](agad-1401/), [AGAD 131](agad-131/), [Carranza](carranza-1915/) |
| The other French letters under Branicki's key | [1398](letters/1398/), [1399](letters/1399/), [1400](letters/1400/), [historical checks and corrections](letters/README.md) |
| Alphabet and word-by-word decryption | [1911 telegram](mexico-1911/) |
| Keys and bilingual readings | [Pucci](pucci-1514/), [Farnese](farnese-1542/) with [folio and line numbers](farnese-1542/decryption.txt), [Castelcicala](castelcicala-1817/) with [R3586](castelcicala-1817/key-cifra-circolare-r3586.tsv) and verbatim decryptions |
| Sign tables and independent checks | [Cobham](cobham-1588/) with Dudout's 13 November comparison and scan checks, [Salvius](salvius-1633/) with [15 transcribed runs](salvius-1633/transcription_r4339.txt) and a Latin 4-gram check |
| Two Swedish readings of the same transcription | [Höpken and Carlson](hopken-1739/), [key and sources](hopken-1739/key.tsv), [glosses only](hopken-1739/decryption_frozen.txt), [expanded key](hopken-1739/decryption_expanded.txt) |
| Code-by-code comparisons | [Bazin](bazin-1573/key_check.tsv), [Biglia](biglia-1565/key_check.tsv), [Morosini](morosini-1587/key_check.tsv), [Francia 346 leaves](francia-346-leaves/key_check.tsv). The folders also contain the recovered keys and line-by-line results. |
| Record pages with readings or English summaries | [Botti](botti-1710/records/), [Cosimo I](cosimo-1537/records/), [Francia 32](francia-32/records/), [Pallotto](pallotto-1628/records/), [Sessa](sessa-1524/records/), [Sforza](sforza-160-records/records/) |

### Sforza files

The first readings of [R5463](sforza-1597/r5463/) and [R5464](sforza-1597/r5464/) include a text, key, line-by-line decryption and check.
[R5465](sforza-1597/r5465/) has fragments only, with a key, decryption and check.

The [second R5463 reading](sforza-1597/r5463/second-read/), [R5464 and R5465 together](sforza-1597/r5464-r5465/) and [R5425 to R5430](sforza-1597/r5425-r5430/) also include fitted tables and [transcriptions](sforza-1597/TRANSCRIPTION.md).
An earlier version of R5425 to R5430 remains sealed.

The [other 160 records](sforza-160-records/README.md#every-page-that-reads) have a page index and keys for [R5422 page 1](sforza-160-records/key-r5422-page1.tsv) and [R5521 page 1](sforza-160-records/key-r5521-page1.tsv).

### Francia 346 files

- The [first 22 record pages](francia-346-full/README.md) include readings, translations and line-by-line results. Nine further records with contemporary decipherments and the early leaves R74 to R82 and R84 have summaries and deciphered rows.
- The [key table and earlier reading](francia-346-full/key-and-key-free-read/) document the comparison. [Second transcriptions](francia-346-full/rereads.md) cover ten pages.
- Of [13 other records](francia-346-full/README.md#thirteen-records-in-another-cipher), R5634, R5638 and R5639 have a [separate key](francia-346-full/key-r5634-r5638-r5639.tsv). For the other ten, the summaries draw on a contemporary decipherment or clear copy. One has only a short line.
- [R5667](francia-346-full/r5667.md) and [R5672](francia-346-full/r5672.md) to [R5686](francia-346-full/r5686.md) share the [Madrid, Vienna and Brussels key](francia-346-full/key-madrid-1633.tsv). Short tests on the [transcriptions](francia-346-full/transcription/) link R5660 to R5666 and R5669 to R5671 to that cipher too.

[Back to top](#readings-of-historical-cipher-letters)

## Status

[STATUS.md](STATUS.md) counts the larger collections. The figures here describe individual readings.
A word count measures how much text can be read. A comparison with a printed edition measures agreement where the texts line up.

| Text | Result | Remaining questions |
| --- | --- | --- |
| Medici | 88 of 113 complete cipher words (77.9%), 663 of 730 letter positions (90.8%) | About 60 code groups and symbols |
| Pucci | Partial Italian reading | Bracketed codes include `[43]` and `[99]` |
| Charles V | 240 of 246 cipher words (97.6%) | [Six words](charles-v-1542/doubtful_places.md) with missing letters or unexpected signs |
| Bazin | 12,254 of 14,570 aligned letters agree with the 1867 print (84.1%) | The reading gives the clearest passages |
| Willem Lodewijk | All nine runs, 258 signs. The alphabet has 19 letter signs, six word dividers and two signs for whole words. | `abvr` on an overwritten spot in held-out run 6, noted in `recheck_027.md` |
| Guastalla | The cipher passage reads continuously in most places | About ten code groups and several passages |
| AGAD 446, 1399, 1400 | 376 of 389, 744 of 750 and 490 of 493 cipher words respectively | Reconciled transcriptions, some names and titles unresolved |
| AGAD 1398 | 590 of 613 cipher words | For pages 2 to 4, an enlarged scan settled differences between three blind transcriptions and a reading with the key in view |
| AGAD 1401 | 518 of 530 cipher words (97.7%) | Nine unresolved groups |
| AGAD 131 | Two transcriptions agree on 88% | About 300 differences await comparison with the scan. About 25 of roughly 460 cipher words remain doubtful. |
| Mexico, 1911 | The archive's key card covers the whole telegram | Three words remain uncertain |
| Carranza, 1915 | 96.5% of number tokens give the proposed letter as typed | Context supplies most corrections to apparent clerical errors |
| [Zeschau to Seebach, 18 January 1841](zeschau-1841/README.md) | About 28% read | The partial reading and key remain sealed |

### Sforza evidence

A displayed letter is a prediction. The nine records lack a reference key or a clear text.
Two language models assessed the readings in blind tests.
Where the table gives a percentage for readability, the denominator is **all signs**.

| Reading | Signs with a letter | Interpretable in context |
| --- | ---: | ---: |
| R5463, first | 1,070 of 1,372 (78.0%) | 51% to 59% |
| R5464, first | 2,808 of 3,249 (86.4%) | 56% to 61% |
| R5465, first | 3,961 of 5,828 (68.0%) | 37% |
| R5463, second | 1,110 of 1,137 (97.6%) | Both readers found sentences |
| R5464 and R5465, second | 8,186 of 8,691 (94.2%) | Both readers found sentences |
| R5425 to R5430 | 12,963 of 14,888 (87.1%) | Both found Italian sentences. Estimates with a stated denominator cover 40% to 60% of all signs. |

On simulated letters of the last three sizes, 87%, 94% and 95% of displayed letters were correct, respectively.
In R5463, R5464 and the first page of R5465, the two transcriptions agree at 93% to 97% of positions where both supply a letter.
Different pages agree at 49% to 69%. The two readings of R5465 page 2 do not align.

R5464 and R5465 share at least most of one key. One of two tests could not establish whether they share every value.
The same method failed on R5437, R5443 to R5445, R5447 and R5467.

### Independent catalogue checks

[CypherSolver](https://github.com/dbourdeau/cyphersolver) checked contributed readings against files and a word list, without consulting the scans.
It credits me with the keys for AGAD 446, 1398 to 1400, 1401 and Charles V, which it lists as complete.

- [Guastalla](https://dbourdeau.github.io/cyphersolver/guastalla1717.html). Partial reading, key recovered from ciphertext. The catalogue reproduces 95.2% of 1,668 letters. Its maintainer describes the word-list check as weak.
- [Carranza](https://dbourdeau.github.io/cyphersolver/carranza1915.html). Key recovered from ciphertext. The key family may already appear in print.
- [Mexico, 1911](https://dbourdeau.github.io/cyphersolver/mexico1911.html). The catalogue lists a partial reading with a known key.
- [AGAD 131](https://dbourdeau.github.io/cyphersolver/agad131.html). Partial reading with the key of 446.
- For R5463 to R5465, CypherSolver applied my three earlier keys to its own tokens and reproduced the coverage figures. It classifies the results as partial.

[Back to top](#readings-of-historical-cipher-letters)

<a name="sources-and-credit"></a>

## Acknowledgments and archival credits

I thank **[DECODE](https://de-crypt.org/decrypt-web/RecordsList)** for access to the historical ciphers, keys and catalogue records, and its contributors for their transcriptions.
My thanks to Prof. [Beáta Megyesi](https://www.su.se/english/profiles/b/beba5639) and the **DECRYPT / DESCRYPT** teams at Stockholm University and [Uppsala University](https://www.uu.se/en/research/research-projects/project?query=2014-00678_VR).
See the [DECRYPT](https://www.de-crypt.org/) and [DESCRYPT](https://descrypt.org/) projects for their work on historical cryptology.

Mihály Héder and Beáta Megyesi describe the database in [The DECODE Database of Historical Ciphers and Keys: Version 2](https://doi.org/10.3384/ecp188397), *HistoCrypt* 2022, pp. 111 to 114.
To find a [DECODE record](https://de-crypt.org/decrypt-web/RecordsView/), append its number without the R, as in [R4054](https://de-crypt.org/decrypt-web/RecordsView/4054).

### Archival credits

| Holding archive | Collection and shelfmark | Letters or DECODE records |
| --- | --- | --- |
| Archiwum Główne Akt Dawnych (AGAD), Warsaw | Fonds 338, `1/338/0/1/` | 131, 446, 1398, 1399, 1400 and 1401 |
| Archivio di Stato di Firenze | Mediceo avanti il Principato, filza LXXII, doc. 171 (old c. 203) and filza CXXXVII, doc. 644 (cc. 652r to 652 bis v) | Medici and Pucci |
| Archivio Niccolini di Camugliano, Florence | Fondo antico 214, inserto 1 | Cosimo I, R4034 to R4054 and key table R4033 |
| Archivio di Stato di Milano | Carteggio Sforzesco, cartella 1597 | R5425 to R5430, R5463, R5464 and R5465 |
| Archivio di Stato di Milano | Carteggio Sforzesco, cartelle 1597 and 1598 | 160 more records between R5297 and R5587, key sheet R5347 |
| Veneranda Biblioteca Ambrosiana, Milan | Trotti 22, letter 2, ff. 7r to 7v. Digital images from Università Cattolica | Biglia |
| Biblioteca Estense Universitaria, Modena | Autografoteca Campori, Lettera K, Karl V, sfasc. IV, cc. 109-110 and Lettera A, Antonio Ferdinando, cc. 15-16 | Charles V and Guastalla |
| Real Academia de la Historia, Madrid | Colección Salazar y Castro A-31 and A-34. Additional clear copies at the Biblioteca Nacional de España | Sessa, R9873 to R9881, R9883 to R9887, R9889 to R9901 and R9903 to R9905 |
| Bibliothèque nationale de France, Paris | Cinq cents de Colbert 338, pp. 191 to 198, Gallica | Bazin |
| Koninklijk Huisarchief, The Hague | A23-311, scan 027, via Koninklijke Verzamelingen | Willem Lodewijk |
| Archivio Apostolico Vaticano | Segreteria di Stato, [Spagna 1A, ff. 70r to 73v](https://simonklee.dk/farnese-letter/fig/SOURCES.md) | Farnese, [R92](https://de-crypt.org/decrypt-web/RecordsView/92) |
| Archivio Apostolico Vaticano | Segreteria di Stato, Francia 18/3 (R17) and Francia 22 | Morosini, R17, R18 to R22, R27 to R49, R51, R52 and R55 to R58 |
| Archivio Apostolico Vaticano | Segreteria di Stato, Francia 32 | Sega, R5612 to R5621 |
| Archivio Apostolico Vaticano | Segreteria di Stato, Francia 346 | R74 to R82, R84, R5626 to R5667 and R5669 to R5686. See [R83 and R5668](STATUS.md) separately. |
| Biblioteca Apostolica Vaticana | Barb. lat. 6956 | Pallotto, R215 to R235, R237 to R242, R244 to R285 and R318 |
| British Library, London | Harley MS 287 | Cobham, R8488, R8489, R8490, R8492, R8493, R8495 and R8496 |
| British Library, London | Add MS 20443 | Botti, R8468 to R8470, R8617, R8618 and R8659 to R8718 |
| Riksarkivet, Stockholm | Oxenstiernska samlingen E 708 and Diplomatica Turcica `SE/RA/2119/2119.1/I/9/21` | Salvius, R4338 to R4341. Höpken and Carlson, R0003582 |
| Archivio di Stato di Napoli and British Library | Ministero degli affari esteri, busta 2337. Add MS 32297, ff. 76-77 and 80-81 | Castelcicala, R9586 and R9588. Key R3586 and index R3588 |
| Saxon State Archive, Hauptstaatsarchiv Dresden | HStAD, 10731 Sächsische Gesandtschaft in Russland, Nr. 12 | Zeschau to Seebach, [R5005](https://de-crypt.org/decrypt-web/RecordsView/5005) |
| CEHM-Carso, Mexico City | Fondo CMXV, Archivo Federico González Garza, CMXV.18.1770.2-4 and key card CMXV.16.1557.1. Fondo CDLXXX | González Garza and Carranza |

The [inventory](STATUS.md#older-code-ciphers) also credits the Archivio di Stato di Modena, KB Stockholm, the Nationaal Archief in The Hague, Hessisches Staatsarchiv Marburg and NARA.
The Beinecke Library holds the Barras letter (GEN MSS 146).

### Image credits

All images in this repository are open access. They contain no restricted DECODE scans or crops.
The map, alphabet diagram and plate design are original illustrations under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

- **Map.** [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) supplies the public-domain coastlines, lakes and city coordinates. The dates refer to the letters and telegrams.
- **Portrait.** Agnolo Bronzino, [*Portrait of Cosimo I de' Medici in Armour*](https://commons.wikimedia.org/wiki/File:Agnolo_Bronzino_-_Cosimo_I_de%27_Medici_in_armour_-_Google_Art_Project.jpg), c. 1545. Art Gallery of New South Wales, Sydney, 78.1996. Public domain, via Google Art Project and Wikimedia Commons.
- **Cipher examples.** The plate shows one word from [Cosimo's letter to Niccolini (R4039)](cosimo-1537/records/r4039.md#plaintext-by-row) and one from [Branicki's letter to Potocki (AGAD 446)](reading_446.md#en-chiffre). The diagram shows [Branicki's twelve pairs](key.tsv).

### Keys, transcriptions and reuse

Daniel Bourdeau's [CypherSolver](https://github.com/dbourdeau/cyphersolver) supplies transcriptions, keys and independent readings identified in each collection.
George Lasry, Beáta Megyesi and Nils Kopal published the Francia 346 key.
The [key table](francia-346-full/key-and-key-free-read/key.tsv) credits the source of each value, including additions from CypherSolver.

Botti, Cosimo I, the larger Sforza set, Pallotto, Sessa and Francia 32 cite the external keys they use without reproducing those tables.
The `transcription/` folders for Botti, Cosimo I, both Sforza sets, Sessa, Francia 32 and both Francia 346 sets contain my transcriptions.
The decryption files identify the record, page and line, or the folio and line for Biglia.

DECODE images are for research use. Publication or redistribution requires the holding archive's permission.
The Biglia images carry no reuse licence. This repository contains no manuscript images or copies of DECODE transcription files.

AI tools were used to help verify the decipherments.

© 2026 Prabal Gupta. First published here on 7 November 2026.
You may reuse this work under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) with attribution.

[Back to top](#readings-of-historical-cipher-letters) · [Solver](https://github.com/prabal-rje/cipher-lab-solver) · [Release](https://prabal.ca/cipher-lab)
