# Primary Source Scientific Provenance & Verbatim Traceability Log

**Audit date:** `2026-12-07`  
**Scope:** Public v1.0.0 release dataset (`foods_200.json`, `intolerance_ratings_200.csv`, `sources_200.json`, and `level_reviews_200.json`).  
**Machine-readable companion:** [`primary_source_trace.json`](./primary_source_trace.json)  

## Methodological Rules Applied

1. **Direct primary verification only:** Every number, mechanism, and food classification applied was extracted directly from official primary sources (full-text open-access PDFs, NCBI PubMed/PMC XML, official USDA FoodData Central SR Legacy/Foundation API JSON). Zero search-engine snippets, blogs, or third-party nutrition mirror transcriptions were used.
2. **Exact reading depth recorded:** Every source in `sources_200.json` carries its honest reading depth (`full-text` only when the full article and its tables were read; `dataset` for directly queried official composition JSON; `abstract` when only the NCBI PubMed XML abstract was accessible).
3. **Discrepancies changed & traced:** Where a directly opened primary source contradicted an existing database level, figure, citation, or prose claim, the database and registries were corrected and traced below.
4. **Conflicts preserved transparently:** Where primary analytics conflict with clinical compatibility lists (e.g., `olive oil / Salicylate` and `blackberry / Sorbitol & FODMAPs`), the cautious rating is retained under our cautious clinical-safety policy and the conflict is documented verbatim in all four note languages and `level_reviews_200.json`.
5. **Uncatalogued foods traced:** Foods directly measured in opened primary tables that do not exist in `intolerance_ratings_200.csv` are logged with verbatim table rows in Section 5 and for future dataset expansion.

## 1. Directly Downloaded Primary Source Manifest (with SHA-256)

| Source ID | Depth | Official Identifier | Bytes | SHA-256 (prefix / full) | Citation |
|---|---|---|---:|---|---|
| `Malakar2017` | `full-text` | DOI 10.1016/j.jfca.2016.12.008 | 785,885 | `785e7c2a9d6541b0…` (`785e7c2a9d6541b039c32c526917989f3b810b5bcd1236d0015bf7909bed11cc`) | Malakar S., Gibson P.R., Barrett J.S. & Muir J.G. (2017). Naturally occurring dietary salicylates: A closer look at common Australian foods. Journal of Food Composition and Analysis 57, 31-39. |
| `Nemeth2014` | `full-text` | DOI 10.4236/fns.2014.56068 | 963,601 | `897aaa48467af440…` (`897aaa48467af440b837dc76930d5bd96a3b161bb83f8ad66dc5b181dd8567f0`) | Nemeth C., Andersson A.A.M., Andersson R., Mangelsen E., Sun C. & Åman P. (2014). Relationship of Grain Fructan Content to Degree of Polymerisation in Different Barleys. Food and Nutrition Sciences 5(6), 581-589. |
| `FedewaRao2014` | `full-text` | PMCID PMC3934501 | 81,508 | `f6e24a894b2f3f71…` (`f6e24a894b2f3f71e71b9040be23545905fbdde7501ce22ccc20a64f49d91eff`) | Fedewa A. & Rao S.S.C. (2014). Dietary fructose intolerance, fructan intolerance and FODMAPs. Alimentary Pharmacology & Therapeutics 39(5), 489-502. |
| `Makinen2016` | `full-text` | PMCID PMC5093271 | 184,355 | `e9dad0d9cec630a0…` (`e9dad0d9cec630a0db27ceb2dd9f301a68cad401bf6725249addd4d4e9f8591c`) | Mäkinen K. (2016). Gastrointestinal Disturbances Associated with the Consumption of Sugar Alcohols with Special Consideration of Xylitol. International Journal of Dentistry 2016, 5967907. |
| `EFSA2020Nickel` | `full-text` | PMID 33193868 / PMCID PMC7643711 / DOI 10.2903/j.efsa.2020.6268 | 825,900 | `9f83fcefca7779db…` (`9f83fcefca7779dbb0c1c21f6a1834ac22b90d6cce8ac862323480bb3384515f`) | EFSA Panel on Contaminants in the Food Chain (CONTAM) (2020). Update of the risk assessment of nickel in food and drinking water. EFSA Journal 18(11), e06268. |
| `Esposito2019` | `full-text` | PMID 31597389 / PMCID PMC6804232 / DOI 10.3390/molecules24193629 | 114,217 | `fdffd9020cecb13e…` (`fdffd9020cecb13e157c285cd22adac0d05a5bb48d967a836f3ac4f09af38197`) | Esposito F., Montuori P., Schettino M., Velotto S. et al. (2019). Level of Biogenic Amines in Red and White Wines, Dietary Exposure, and Histamine-Mediated Symptoms upon Wine Ingestion. Molecules 24(19), 3629. |
| `SanchezPerez2018` | `full-text` | PMID 30558197 / PMCID PMC6306728 / DOI 10.3390/foods7120205 | 283,771 | `3ca495852a702856…` (`3ca495852a702856832f89d297aabc00e2847986ffd0a773726d7b56ae48f192`) | Sánchez-Pérez S., Comas-Basté O., Rabell-González J., Veciana-Nogués M.T. et al. (2018). Biogenic Amines in Plant-Origin Foods: Are They Frequently Underestimated in Low-Histamine Diets? Foods 7(12), 205. |
| `Tsiasioti2022` | `full-text` | PMID 37430983 / PMCID PMC9601828 / DOI 10.3390/foods11203234 | 60,648 | `2857cdfbb77eaf6e…` (`2857cdfbb77eaf6ec4034ea861ab0e64c92bdb4ebe974072aeb9aac2dd9ec6b5`) | Tsiasioti A. & Tzanavaras P.D. (2022). Simple and Reliable Determination of the Histamine Content of Selected Greek Vegetables and Related Products in the Frame of 'Low Histamine Diet'. Foods 11(20), 3234. |
| `Sun2025` | `full-text` | PMID 40509371 / PMCID PMC12154260 / DOI 10.3390/foods14111842 | 137,117 | `7bad9022f4af42ac…` (`7bad9022f4af42acf369d37a9779ed6e02647516e82509d9c7cac551ce2c68d2`) | Sun X., He X., Wang D., Zhang M. et al. (2025). Investigation of Biogenic Amines and Quality in Jerky, Bacon, and Sausage: Chinese Traditional Meat Product. Foods 14(11), 1842. |
| `Hassan2024` | `full-text` | PMID 39061912 / PMCID PMC11274339 / DOI 10.3390/antiox13070844 | 162,670 | `4b7a5e8e249ec4e6…` (`4b7a5e8e249ec4e67224214e5cbe17938673511538a929b761070f81e632fda8`) | Hassan A.A.A., Jin Y.H. & Mah J.H. (2024). Effects of Lactic Acid Bacteria on Reducing the Formation of Biogenic Amines and Improving the Formation of Antioxidant Compounds in Traditional African Sourdough Flatbread Fermentation. Antioxidants 13(7), 844. |
| `USDA_FDC_Batch` | `dataset` | USDA FDC API v1 /foods | 396,465 | `9b05920ab74a2b97…` (`9b05920ab74a2b9728372a2e3a5ab684ac8e6e22b118d6b526cee55ec4fdad0a`) | USDA FoodData Central SR Legacy API batch (FDC 168153 kiwi, 170000 onion, 167575 vanilla ice cream, 168810 strawberry ice cream, 169640 honey, 170851 ricotta, 173418 cream cheese, 171265 whole milk, 171278 goat milk, 171275 sweetened condensed milk, 171284 plain whole-milk yogurt, 174852 regular cola, 173190 red wine). |
| `USDA_FDC_Agave` | `dataset` | USDA FDC 170277 | 81,412 | `7c0bb76f156c0554…` (`7c0bb76f156c0554ac1204dfcbc6d003d787bb3f7dbb6438a0e06e6ad5aa5a6c`) | USDA FoodData Central SR Legacy Search: Sweetener, syrup, agave (FDC 170277). |
| `USDA_FDC_Blackberry` | `dataset` | USDA FDC 173946, 2727581 | 70,190 | `bf5e61ff9b4b1fde…` (`bf5e61ff9b4b1fde4d64cf37ca60e159468e1aeba7c15cf1435b35e6c98d1078`) | USDA FoodData Central SR Legacy (FDC 173946) & Foundation (FDC 2727581): Blackberries, raw. |
| `PubMed_Batch1` | `abstract` | NCBI E-utilities PubMed XML | 153,253 | `e5784e890caafc8a…` (`e5784e890caafc8a770a768400045f88b8bc7869ece4c1b20fd970ddef95fde4`) | NCBI PubMed XML batch 1: Lee (2015) PMID 25053101; Jung et al. (2011) PMID 21317261; Kalač (2013) PMID 23172575; Yao et al. (2014) PMID 23909813; Biesiekierski et al. (2011) PMID 21332832; Kęszycka et al. (2017) PMID 29182277; Wood et al. (2011) PMID 21351247. |
| `PubMed_Batch2_v2` | `abstract` | NCBI E-utilities PubMed XML | 222,174 | `1d4a3d2f1cdb361c…` (`1d4a3d2f1cdb361c58ea14644b9204234133c7c4301abe8b0fbc70e36877e075`) | NCBI PubMed XML batch 2: Ispiryan et al. (2021) PMID 33189480; Ispiryan et al. (2021) PMID 34710210; Ispiryan et al. (2022) PMID 35122383; Einolghozati et al. (2023) PMID 35727404. |
| `PubMed_Batch3_v3` | `abstract` | NCBI E-utilities PubMed XML | 917,200 | `69afca882f40d45b…` (`69afca882f40d45bda58b7149b1a79fd22eb66c2805e6715e3dc28150591ecc9`) | NCBI PubMed XML batch 3 (56 PMIDs): Owen et al. (2000) PMID 10908812; Barrangou et al. (2002) PMID 12039745; Jiang et al. (2020) PMID 32337733; Matsuo (1996) PMID 8829521; Ma et al. (2025) PMID 41046892; Maniaci et al. (2026) PMID 42285475; Swain et al. (1985) PMID 4019987; Siener et al. (2006) PMID 16608223; Muir et al. (2007) PMID 17625872; Tuck et al. (2018) PMID 29473657; Varney et al. (2017) PMID 28244665. |
| `PubMed_Batch4_v4` | `abstract` | NCBI E-utilities PubMed XML | 919,876 | `49bf5d032a63824b…` (`49bf5d032a63824bfbadc38e48f10e2c3354fedae8078c644557fd81b1374842`) | NCBI PubMed XML batch 4 (38 PMIDs): Muir et al. (2009) PMID 19123815; EFSA CONTAM (2020) PMID 33193868; Esposito et al. (2019) PMID 31597389; Chai & Liebman (2005) PMID 15826055. |

## 2. Level Changes, Quantitative Corrections, Factual Fixes & Primary Conflicts

### #480 `cocoa powder` — Salicylate (`LEVEL_CHANGE`)

- **Before:** NONE (no note)
- **After:** HIGH (4-language note + level_reviews.json corrected)
- **Primary source:** Malakar et al. (2017), Table 1d (p. 35) & Table 2c (p. 38)
- **Verbatim primary evidence:** > Table 1d: 'Drinking chocolate^a | powder | Victoria original, Nestle Alpenblend, Abundant Earth organic | 51.48' (^a Expressed in mg/kg); Table 2c: 'Drinking chocolate | 14 [g] | 0.72 [mg/serve]'; Table 1d Sugars (Caster sugar, Maple syrup, Soft brown sugar): 'nd'.
- **Scientific rationale:** Internal contradiction (Dark chocolate MODERATE, Milk chocolate LOW, cocoa powder NONE) directly disproved by Malakar Table 1d: cocoa diluted with sugar (which measures 'nd') already reaches 51.48 mg/kg (>30 mg/kg HIGH band). Raised to HIGH with explicit caveat that pure unsweetened cocoa powder was not assayed separately.

### #85 `kiwi` — Salicylate (`QUANTITATIVE_TYPO_FIX`)

- **Before:** LOW (note & review printed '13.4 mg/kg')
- **After:** LOW (corrected to '16.61 mg/kg' across all 4 languages & level_reviews.json)
- **Primary source:** Malakar et al. (2017), Table 1b (p. 34) & Table 2b (p. 37)
- **Verbatim primary evidence:** > Table 1b: 'Kiwi fruit | - | 16.61' (mg/kg); Table 2b: 'Kiwifruit | - | 85 [g] | 1.14 [mg/serve]'.
- **Scientific rationale:** Prior note back-calculated 1.14 / 0.085 = 13.4 mg/kg instead of using the published Table 1b concentration 16.61 mg/kg. Both stay inside the ~2-18 mg/kg LOW band.

### #369 `barley` — Oligosaccharides & FODMAPs (`FACTUAL_PROSE_CORRECTION`)

- **Before:** HIGH (unsourced notes claimed 'Barley carries longer fructan chains than wheat, and more of them')
- **After:** HIGH (corrected to 0.9-4.2 g/100 g dw, mean 2.0%, max DP 19-20 matching wheat; Nemeth 2014 + Ispiryan 2021)
- **Primary source:** Nemeth et al. (2014), Food Nutr Sci 5(6): 581-589, Table 1 & pp. 584, 586; Ispiryan et al. (2021) PMID 33189480
- **Verbatim primary evidence:** > Abstract (p. 581): 'There was significant genotypic variation in grain fructan content ranging from 0.9% to 4.2% of grain dry weight.' Section 3.2 (p. 584): 'The highest DP counted from fructan peaks on the HPAEC-PAD chromatograms was 19 - 20, which was in agreement with findings in wheat described by Haskå et al. [6].' Section 3.3 (p. 586): 'The majority of the molecules had a DP < 10, with a variation between 68.3% - 87.9% in the different barley lines and cultivars (Table 1).'
- **Scientific rationale:** Direct full-text reading disproved the unsourced claim that barley fructan chains are longer than wheat; level HIGH is confirmed by 0.9-4.2% dw fructan content and Ispiryan 2021 ('barley and wheat (naturally high in fructans)').

### #356 `wine` — Histamine (+liberators / DAO inhibitors) (`QUANTITATIVE_CORRECTION`)

- **Before:** HIGH (unsourced note claimed 'red wine holds roughly 20-30x more than white')
- **After:** HIGH (replaced with measured median 2.45 vs 0.28 mg/L, mean 2.36 vs 0.76 mg/L, 95th percentile 9.32 vs 2.41 mg/L; Esposito 2019 + EFSA 2011)
- **Primary source:** Esposito et al. (2019), Molecules 24(19): 3629 (PMC6804232), Tables 1, 2 & 5
- **Verbatim primary evidence:** > Table 1 (White wines): 'Histamine | Mean 0.76 | Median 0.28 | 95th pctl 2.41 | EFSA 2011 Mean 0.8-0.9 | 95th pctl 2.6'; Table 2 (Red wines): 'Histamine | Mean 2.36 | Median 2.45 | 95th pctl 9.32 | EFSA 2011 Mean 3.6-3.7 | 95th pctl 12.3-12.4'; Table 5 (Tap wine causing symptoms): 'Histamine | 9.97 +/- 0.21 mg/L'.
- **Scientific rationale:** Primary measurements show red wine carries ~3x higher mean and ~9x higher median histamine than white wine (not 20-30x).

### #915 `white wine vinegar` — Salicylate (`ERRONEOUS_CITATION_REMOVED`)

- **Before:** HIGH / needs-source (cited 'Malakar ... Table 2c for the spices' on a vinegar)
- **After:** HIGH / needs-source (bogus Malakar spice citation removed across all 4 languages)
- **Primary source:** Malakar et al. (2017), Tables 1a-1d & 2a-2c
- **Verbatim primary evidence:** > Tables 1a-1d contain 112 Australian foods with zero vinegar entries; Table 2c covers herbs, spices, nuts, seeds and beverages (coffee, drinking chocolate, tea).
- **Scientific rationale:** A spice table cannot be cited on white wine vinegar; citation removed while keeping cautious HIGH / needs-source.

### #914 `red wine vinegar` — Salicylate (`UNSOURCED_SUPERLATIVE_REMOVED`)

- **Before:** HIGH / needs-source (note claimed 'the highest of the wine vinegars')
- **After:** HIGH / needs-source (unsourced comparative superlative removed across all 4 languages)
- **Primary source:** Malakar et al. (2017); Swain et al. (1985) PMID 4019987; PubMed search
- **Verbatim primary evidence:** > No directly opened analytical paper compares salicylic acid across wine vinegars.
- **Scientific rationale:** Removed unsubstantiated comparative superlative while retaining cautious HIGH / needs-source.

### #74 `blackberry` — Sorbitol & FODMAPs (`PRIMARY_LITERATURE_CONFLICT_TRACED`)

- **Before:** HIGH (unsourced dogmatic notes: 'Blackberry is the one berry with a meaningful sorbitol load')
- **After:** HIGH / needs-source (rewritten in 4 languages citing Lee 2015 PMID 25053101 conflict; added to level_reviews.json as needs-source)
- **Primary source:** Lee J. (2015), Food Chem 174: 240-244 (PMID 25053101); USDA FDC 173946 & 2727581
- **Verbatim primary evidence:** > PMID 25053101 Abstract: 'Numerous research groups have reported zero detectable amounts of sugar alcohol in fully ripe Rubus fruit, with the exception of three out of 82 Rubus fruit samples (cloudberry 0.01 g/100 g, red raspberry 0.03 g/100 g, and blackberry 4.8 g/100 g(*); (*)highly unusual as 73 other blackberry samples contained no detectable sorbitol).'
- **Scientific rationale:** Directly contradicts the unsourced categorical claim; retained cautiously at HIGH pending direct inspection of full Monash/Muir 2009 analytical table (behind ACS paywall), with the conflict transparently documented.

### #85 `kiwi` — Fructose (`NEEDS_SOURCE_RESOLVED`)

- **Before:** LOW / needs-source (Mikulic-Petkovsek 2012 only: '71.9% sucrose', no g/100 g figure)
- **After:** LOW / correct (USDA FDC 168153 quantitative sugar profile added)
- **Primary source:** USDA FoodData Central SR Legacy FDC 168153 (Kiwifruit, green, raw)
- **Verbatim primary evidence:** > FDC 168153 JSON: Fructose = 4.35 g, Glucose = 4.11 g, Sucrose = 0.15 g, Lactose = 0.0 g, Total Sugars = 8.99 g per 100 g.
- **Scientific rationale:** Resolves needs-source with direct quantitative measurement (+0.24 g/100 g slight excess fructose -> confirms LOW).

### #140 `onion` — Fructose (`NEEDS_SOURCE_RESOLVED`)

- **Before:** LOW / needs-source (Jaime 2001 only: no g/100 g figure)
- **After:** LOW / correct (USDA FDC 170000 quantitative sugar profile added alongside Jaime 2001)
- **Primary source:** USDA FoodData Central SR Legacy FDC 170000 (Onions, raw); Jaime et al. (2001) PMID 11262060
- **Verbatim primary evidence:** > FDC 170000 JSON: Fructose = 1.29 g, Glucose = 1.97 g, Sucrose = 0.99 g, Lactose = 0.0 g, Total Sugars = 4.24 g per 100 g.
- **Scientific rationale:** Resolves needs-source with direct quantitative measurement (fructose < glucose in raw bulb, rising during storage hydrolysis per Jaime 2001 -> confirms LOW).

## 3. Verbatim-Phrase Trace for All 55 Audited Food-Axis Entries

| ID | Food | Axis | Level / Status | Primary Source | Verbatim Phrase or Table Row |
|---:|---|---|---|---|---|
| 480 | `cocoa powder` | Salicylate | HIGH (was NONE) | Malakar2017 (full-text) | Table 1d (p. 35): 'Drinking chocolate^a \| powder \| 51.48' mg/kg; Table 2c (p. 38): '0.72' mg/14 g serve; Table 1d Sugars: 'nd'. |
| 85 | `kiwi` | Salicylate | LOW (13.4->16.61) | Malakar2017 (full-text) | Table 1b (p. 34): 'Kiwi fruit \| 16.61' mg/kg; Table 2b (p. 37): 'Kiwifruit \| 85 [g] \| 1.14 [mg/serve]'. |
| 915 | `white wine vinegar` | Salicylate | HIGH (needs-source) | Malakar2017 (absence verified) | Tables 1a-1d contain zero vinegar items; prior bogus 'Table 2c for the spices' citation removed. |
| 914 | `red wine vinegar` | Salicylate | HIGH (needs-source) | Malakar2017 / Swain1985 abstract | No opened primary study measures salicylic acid in wine vinegar; unsourced superlative removed. |
| 475 | `olive oil` | Salicylate | HIGH (needs-source) | Malakar2017 (full-text) + Owen2000 (abstract) vs SIGHI | Malakar Table 1d: 'Olive \| Balducci extra virgin, Moro, Bertolli \| nd'; p. 37: 'olive oil, although containing simple phenolics, secoiridoids and lignans, are devoid of SA (Owen et al., 2000)'; Owen PMID 10908812: 'olive oils contained 196 +/- 19 mg/kg total phenolics ... extra virgin (232 +/- 15 mg/kg) ... refined virgin (62 +/- 12 mg/kg) ... simple phenols (hydroxytyrosol and tyrosol) ... secoiridoids and lignans'. |
| 85 | `kiwi` | Fructose | LOW (resolved -> correct) | USDA FDC 168153 (dataset) + Mikulic-Petkovsek2012 | FDC 168153 Kiwifruit, green, raw: 'Fructose: 4.35 g, Glucose: 4.11 g, Sucrose: 0.15 g, Total Sugars: 8.99 g' per 100 g. |
| 140 | `onion` | Fructose | LOW (resolved -> correct) | USDA FDC 170000 (dataset) + Jaime2001 | FDC 170000 Onions, raw: 'Fructose: 1.29 g, Glucose: 1.97 g, Sucrose: 0.99 g, Total Sugars: 4.24 g' per 100 g. |
| 103 | `pineapple` | Nickel | MODERATE (needs-source) | EFSA2020Nickel PMC7643711 (full-text) | Table 7: 'Fruit and fruit products \| n=2,130 \| 34% LC \| Mean LB 81, UB 107 \| Median LB 29, UB 50 \| P95 LB 274, UB 440' ug/kg (0 occurrences of 'pineapple' in full XML). |
| 366 | `almond` | Salicylate | HIGH | Malakar2017 (full-text) | Table 1c (p. 35): 'Almond \| fresh \| 47.09^b' mg/kg; Table 2c (p. 38): 'Almond \| 24 [g] \| 1.13 [mg/serve]'. |
| 9 | `avocado` | Salicylate | HIGH | Malakar2017 (full-text) | Table 1b (p. 34): 'Avocado \| haas \| 29.72' mg/kg; Table 2b (p. 37): 'Avocado \| haas \| 80 [g] \| 2.38 [mg/serve]'. |
| 20 | `beetroot` | Salicylate | HIGH | Malakar2017 (full-text) | Abstract (p. 31): '1.28-26.93 (vegetables)'; Table 1a (p. 33): 'Beetroot \| 26.93' mg/kg; Table 2a (p. 37): 'Beetroot \| 41 [g] \| 1.10 [mg/serve]'. |
| 81 | `date` | Salicylate | HIGH | Malakar2017 (full-text) | Abstract (p. 31): '2.13-36.90 (fruits)'; Table 1b (p. 34): 'Dates dry \| 36.90' mg/kg; Table 2b (p. 37): 'Dates \| dry \| 96 [g] \| 3.54 [mg/serve]'. |
| 161 | `sweet potato` | Salicylate | MODERATE | Malakar2017 (full-text) | Table 1a (p. 33): 'Potato \| sweet yellow \| 21.15' mg/kg; Table 2a (p. 37): 'Potato \| sweet yellow \| 140 [g] \| 2.96 [mg/serve]'. |
| 369 | `barley` | Oligosaccharides | HIGH | Nemeth2014 (full-text) + Ispiryan2021 (abstract) | Nemeth p. 581/584: '0.9% to 4.2% of grain dry weight', mean '2.0%', 'highest DP ... was 19 - 20, which was in agreement with findings in wheat'; Table 1: DP 3-9 '68.3% - 87.9%'; Ispiryan PMID 33189480: 'barley and wheat (naturally high in fructans)'. |
| 402 | `pistachio nuts` | Oligosaccharides | HIGH | FedewaRao2014 PMC3934501 (full-text) | Table 2 High FODMAPs - Fructans: 'Wheat ... barley, Brussels sprouts, cabbage, broccoli, pistachio, artichoke, inulin or chickory root'. |
| 422 | `wheat flour` | Oligosaccharides | HIGH | Ispiryan2021 (abstract) + FedewaRao2014 (full-text) | Ispiryan PMID 33189480: 'barley and wheat (naturally high in fructans)'; Fedewa Table 2 Fructans: 'Wheat including bread, pasta, couscous etc.' |
| 2 | `broccoli` | Oligosaccharides | MODERATE | FedewaRao2014 PMC3934501 (full-text) | Table 2 High FODMAPs - Fructans: '... barley, Brussels sprouts, cabbage, broccoli, pistachio, artichoke ...'. |
| 622 | `Edamame` | Oligosaccharides | MODERATE | Jiang2020 PMID 32337733 (abstract) | Abstract: 'Mature soybean also exhibited the highest concentrations of stachyose and total sugars, followed by unshelled-dried and shelled-dried edamame.' |
| 712 | `Miso` | Oligosaccharides | MODERATE | Matsuo1996 PMID 8829521 (abstract) + FedewaRao2014 (full-text) | Matsuo: 'okara fermented by Aspergillus oryzae (a fungus for making Miso Koji) ... The levels of raffinose and stachyose in the OK diet were lower than those in the OC diet'; Fedewa Table 2 Galactans: 'Soy milk, soy protein isolate, miso ...'. |
| 560 | `Pasta` | Oligosaccharides | MODERATE | FedewaRao2014 PMC3934501 (full-text) | Table 2 High FODMAPs - Fructans: 'Wheat including bread, pasta, couscous etc.'. |
| 74 | `blackberry` | Sorbitol | HIGH (needs-source) | Lee2015 PMID 25053101 (abstract) | Abstract: 'zero detectable amounts of sugar alcohol in fully ripe Rubus fruit, with the exception of three out of 82 Rubus fruit samples (cloudberry 0.01 g/100 g, red raspberry 0.03 g/100 g, and blackberry 4.8 g/100 g(*); (*)highly unusual as 73 other blackberry samples contained no detectable sorbitol).' |
| 101 | `pear` | Sorbitol | HIGH | FedewaRao2014 (full-text) + Yao2014 PMID 23909813 (abstract) | Fedewa Table 2 Polyols: 'apples, plums, cherries, pear, cauliflower, sweet corn, snow peas, mushrooms'; Yao PMID 23909813: 'Certain fruits and sugar-free gum contained sorbitol ... Polyols induced gastrointestinal symptoms in patients with IBS independently of their absorptive patterns'. |
| 155 | `shiitake` | Sorbitol | HIGH | Kalac2013 PMID 23172575 (abstract) | Abstract: 'Dry matter (DM) is low: commonly about 100 g kg-1 ... The main carbohydrates are chitin, glycogen, trehalose and mannitol.' |
| 137 | `mushroom` | Sorbitol | MODERATE | Kalac2013 (abstract) + FedewaRao2014 (full-text) | Kalač PMID 23172575: 'The main carbohydrates are chitin, glycogen, trehalose and mannitol'; Fedewa Table 2 Polyols: '... mushrooms'. |
| 146 | `porcini mushroom` | Sorbitol | MODERATE | Kalac2013 PMID 23172575 (abstract) | Abstract: 'Fruit bodies of about 200 mushroom species are consumed ... The main carbohydrates are chitin, glycogen, trehalose and mannitol.' |
| 924 | `kimchi` | Sorbitol | MODERATE | Jung2011 PMID 21317261 (abstract) | Abstract: 'the kimchi microbiome was dominated by members of three genera: Leuconostoc, Lactobacillus, and Weissella ... heterotrophic lactic acid fermentation of carbohydrates, which was supported by the detection of mannitol, lactate, acetate, and ethanol as fermentation products.' |
| 923 | `sauerkraut` | Sorbitol | MODERATE | Barrangou2002 PMID 12039745 (abstract) | Abstract: 'the six selected sauerkraut isolates were Leuconostoc fallax strains ... compared to those of Leuconostoc mesenteroides ... The final pH of cabbage juice fermentation was 3.6, and the main fermentation end products were lactic acid, acetic acid, and mannitol for both species.' |
| 63 | `surimi` | Sorbitol | MODERATE | Ma2025 PMID 41046892 (abstract) | Abstract: 'Compared to the traditional commercial cryoprotectant (CA, composed of 4 % sucrose and 4 % sorbitol) ... of surimi gel stored at -20 C for 30 days.' |
| 369 | `barley` | FODMAPs | HIGH | Nemeth2014 (full-text) + Ispiryan2021 (abstract) | Nemeth p. 581/584: '0.9% to 4.2% of grain dry weight' (mean 2.0%), max DP 19-20; Ispiryan PMID 33189480: 'barley and wheat (naturally high in fructans) ... barley and wheat malts had slightly elevated fructan-levels'. |
| 74 | `blackberry` | FODMAPs | HIGH (needs-source) | Lee2015 PMID 25053101 (abstract) + USDA FDC 173946/2727581 | Lee PMID 25053101: 73 of 74 blackberry samples had zero detectable sorbitol, 1 outlier 4.8 g/100 g; USDA FDC 173946: Fructose 2.4 g, Glucose 2.31 g. |
| 31 | `chickpea` | FODMAPs | HIGH | Ispiryan2021 (abstract) + FedewaRao2014 (full-text) | Ispiryan PMID 33189480: 'lentils and chickpeas (high in galactooligosaccharides)'; Fedewa Table 2 Galactans: 'dried beans and peas, lentils, butter/lima beans, humus'. |
| 194 | `cream cheese` | FODMAPs | HIGH | USDA FDC 173418 (dataset) + FedewaRao2014 (full-text) | USDA FDC 173418 Cheese, cream: 'Lactose: 3.76 g, Total Sugars: 3.76 g' per 100 g; Fedewa Table 2 Lactose: 'Soft cheeses including ricotta, cottage and cream cheese'. |
| 202 | `goat milk` | FODMAPs | HIGH | USDA FDC 171278 & 171265 (dataset) | USDA FDC 171278 Milk, goat, fluid: 'Total Sugars: 4.45 g' per 100 g vs FDC 171265 Whole cow milk 'Lactose: 5.05 g'. |
| 614 | `Hummus` | FODMAPs | HIGH | FedewaRao2014 PMC3934501 (full-text) | Table 2 High FODMAPs - Galactans: '... humus'; Fructans: '... garlic ...'. |
| 133 | `lentils` | FODMAPs | HIGH | Ispiryan2021 (abstract) + FedewaRao2014 (full-text) | Ispiryan PMID 33189480: 'lentils and chickpeas (high in galactooligosaccharides)'; Fedewa Table 2 Galactans: '... lentils ...'. |
| 214 | `milk` | FODMAPs | HIGH | USDA FDC 171265 (dataset) + FedewaRao2014 (full-text) | USDA FDC 171265 Milk, whole: 'Lactose: 5.05 g' per 100 g; Fedewa Table 2 Lactose: '... milk, cream, yoghurt, butter, ice-cream'. |
| 137 | `mushroom` | FODMAPs | HIGH | Kalac2013 (abstract) + FedewaRao2014 (full-text) | Kalač PMID 23172575: 'The main carbohydrates are chitin, glycogen, trehalose and mannitol'; Fedewa Table 2 Polyols: '... mushrooms'. |
| 402 | `pistachio nuts` | FODMAPs | HIGH | FedewaRao2014 PMC3934501 (full-text) | Table 2 High FODMAPs - Fructans: '... pistachio ...'; Low FODMAPs: 'small amounts of almonds and walnuts'. |
| 104 | `plum` | FODMAPs | HIGH | FedewaRao2014 (full-text) + Makinen2016 PMC5093271 (full-text) | Fedewa Table 2 Polyols: 'apples, plums, cherries, pear ...'; Mäkinen PMC5093271: 'The concentration of d-glucitol in dried fruit, such as prunes, may reach levels that can contribute to diarrhea'. |
| 223 | `ricotta` | FODMAPs | HIGH | Maniaci2026 PMID 42285475 (abstract) + FedewaRao2014 (full-text) | Maniaci: 'lactose remained predominantly in the whey (86.6%). Integrated ricotta production significantly contributed to the overall recovery of nutrients'; Fedewa Table 2 Lactose: 'Soft cheeses including ricotta, cottage and cream cheese'. |
| 155 | `shiitake` | FODMAPs | HIGH | Kalac2013 PMID 23172575 (abstract) | Abstract: 'The main carbohydrates are chitin, glycogen, trehalose and mannitol.' |
| 212 | `whole milk` | FODMAPs | HIGH | USDA FDC 171265 (dataset) + FedewaRao2014 (full-text) | USDA FDC 171265 Milk, whole, 3.25% milkfat: 'Lactose: 5.05 g' per 100 g; Fedewa Table 2 Lactose: 'milk'. |
| 35 | `xylitol` | FODMAPs | HIGH | Makinen2016 PMC5093271 (full-text) + FedewaRao2014 (full-text) | Mäkinen Table 2: 'Maximum bolus doses of some dietary sugar alcohols not causing catharsis ... Xylitol \| Male 0.3 \| Female 0.3 g/kg body weight'; Fedewa Table 2 Polyols: 'Artificial sweeteners (xylitol, sorbitol etc.)'. |
| 228 | `yogurt` | FODMAPs | HIGH | USDA FDC 171284 (dataset) + FedewaRao2014 (full-text) | USDA FDC 171284 Yogurt, plain, whole milk: 'Total Sugars: 4.66 g' per 100 g; Fedewa Table 2 Lactose: '... yoghurt ...'. |
| 712 | `Miso` | FODMAPs | MODERATE | Matsuo1996 (abstract) + FedewaRao2014 (full-text) | Matsuo PMID 8829521: 'Aspergillus oryzae (a fungus for making Miso Koji) ... levels of raffinose and stachyose ... were lower'; Fedewa Table 2 Galactans: 'miso'. |
| 146 | `porcini mushroom` | FODMAPs | MODERATE | Kalac2013 PMID 23172575 (abstract) | Abstract: 'The main carbohydrates are chitin, glycogen, trehalose and mannitol.' |
| 63 | `surimi` | FODMAPs | MODERATE | Ma2025 PMID 41046892 (abstract) | Abstract: 'traditional commercial cryoprotectant (CA, composed of 4 % sucrose and 4 % sorbitol)'. |
| 427 | `agave syrup` | Fructose | HIGH | USDA FDC 170277 (dataset) | FDC 170277 Sweetener, syrup, agave: 'Fructose: 55.6 G, Glucose: 12.4 G, Sucrose: 0.0 G, Total Sugars: 68.0 G' per 100 g. |
| 444 | `honey` | Fructose | HIGH | USDA FDC 169640 (dataset) | FDC 169640 Honey: 'Fructose: 40.94 g, Glucose: 35.75 g, Sucrose: 0.89 g, Total Sugars: 82.12 g' per 100 g. |
| 223 | `ricotta` | Lactose | MODERATE | Maniaci2026 (abstract) + FedewaRao2014 (full-text) | Maniaci PMID 42285475: 'lactose remained predominantly in the whey (86.6%). Integrated ricotta production ...'; Fedewa Table 2 Lactose: 'Soft cheeses including ricotta'. |
| 356 | `wine` | Histamine (+liberators / DAO inhibitors) | HIGH | Esposito2019 PMC6804232 (full-text) + EFSA2011 | Esposito Table 1 (white wine): Histamine mean 0.76, median 0.28, P95 2.41 mg/L; Table 2 (red wine): Histamine mean 2.36, median 2.45, P95 9.32 mg/L (EFSA 2011 P95 12.3-12.4); Table 5 (tap wine symptoms): Histamine 9.97 +/- 0.21 mg/L. |
| 167 | `bacon` | Histamine (+liberators / DAO inhibitors) | MODERATE | Sun2025 PMC12154260 (full-text) | Table 2 (Bacon samples B1-B12): Histamine 0.15 to 70.99 mg/kg (B1 70.99, B4 48.54, B10 46.67, B9 37.78 mg/kg); Tyramine 1.43 to 56.79 mg/kg. |
| 931 | `sourdough` | Histamine (+liberators / DAO inhibitors) | MODERATE | Hassan2024 PMC11274339 (full-text) | Section 3.1: 'Figure 3A summarizes the changes in histamine content during natural fermentation. The content reached 6.64 mg/kg from an initial nondetectable (ND) level during the first 24 h of the first fermentation.' Abstract: 'The primary BAs detected in naturally fermented kisra were tyramine, histamine, putrescine, and cadaverine'. |
| 337 | `soy milk` | Histamine (+liberators / DAO inhibitors) | MODERATE | SanchezPerez2018 PMC6306728 (full-text) | Table 1: 'Soybean milk \| n=3 \| Histamine: nd \| Tyramine: nd \| Putrescine: 1.02 (0.73), range 0.39-1.81 mg/kg'; Table 4: 'Soybean or soybean sprouts \| Histamine: nd \| Putrescine: 2-57 \| Spermidine: 33-389 mg/kg'. |
| 158 | `spinach` | Histamine (+liberators / DAO inhibitors) | MODERATE | SanchezPerez2018 PMC6306728 (full-text) + Tsiasioti2022 PMC9601828 (full-text) | Sánchez-Pérez Table 1: 'Spinach \| n=18 \| Histamine Mean 31.77 (17.02), Range 9.46-69.71 mg/kg'; Tsiasioti Table 3: 'Spinach Sample 1 (fresh) 30.2 (+/-2.9), Sample 2 (frozen) 33.7 (+/-2.1), Sample 3 (frozen) 17.9 (+/-1.0) mg/kg'. |

## 4. Audit Status of `needs-source` Entries Among the 200 Public Foods

- **Resolved (`needs-source` -> `correct`, 2):**
  - `#85 kiwi / Fructose` (`LOW`): resolved by official USDA FDC SR Legacy `168153` (`4.35 g` fructose, `4.11 g` glucose, `0.15 g` sucrose, `8.99 g` total sugars per 100 g).
  - `#140 onion / Fructose` (`LOW`): resolved by official USDA FDC SR Legacy `170000` (`1.29 g` fructose, `1.97 g` glucose, `0.99 g` sucrose, `4.24 g` total sugars per 100 g) + Jaime et al. (2001).
- **Enriched with direct primary evidence, honestly kept `needs-source` (2):**
  - `#475 olive oil / Salicylate` (`HIGH`): enriched with Owen et al. (2000) (`PMID 10908812`) alongside Malakar (2017) (`nd`) vs SIGHI conflict.
  - `#103 pineapple / Nickel` (`MODERATE`): enriched with EFSA CONTAM Panel (2020) (`PMC7643711`, Table 7 European `Fruit and fruit products` `n = 2,130`, mean `81–107 µg/kg`, median `29–50`, P95 `274–440 µg/kg`); no standalone pineapple row exists in EFSA 2020.
- **Cleaned of erroneous citation / unsourced superlative, honestly kept `needs-source` (2):**
  - `#915 white wine vinegar / Salicylate` (`HIGH`): removed erroneous Malakar Table 2c spice citation; no open primary wine-vinegar salicylic acid assay found.
  - `#914 red wine vinegar / Salicylate` (`HIGH`): removed unsourced superlative; no open primary wine-vinegar salicylic acid assay found.
- **Newly flagged `needs-source` due to primary-literature conflict uncovered (2):**
  - `#74 blackberry / Sorbitol` & `#74 blackberry / FODMAPs` (`HIGH`): Lee (2015) (`PMID 25053101`) reports `73/74` blackberry samples had zero detectable sorbitol and `1` outlier at `4.8 g/100 g`; retained cautiously at `HIGH` pending direct opening of full Monash/Muir 2009 analytical table.
- **Remaining `needs-source` entries among the 200 public foods (11, verified honestly pending primary data):**
  - `#449 mustard / Salicylate` (`HIGH`), `#449 mustard / Gluten` (`POSSIBLE`, multi-form entry), `#449 mustard / Tyramine` (`NONE`, multi-form entry), `#411 walnut / Salicylate` (`HIGH`, absent from Malakar 2017), `#982 ice cream / Sucrose` (`HIGH`, USDA FDC `167575` reports `21.22 g` total sugars without sucrose breakdown), `#982 ice cream / Histamine` (`LOW`, absent from SIGHI), `#568 Nutritional yeast / Oxalates` (`LOW`, no direct yeast oxalate assay), `#77 cantaloupe / Oligosaccharides` & `#84 galia melon / Oligosaccharides` (`LOW`, Muir 2007 full table behind ACS paywall), `#387 Couscous / Oxalates` (`LOW`, Siener 2006 does not separate refined vs wholegrain), `#85 kiwi / FODMAPs` (`LOW`, fructan/GOS table behind paywall).

## 5. Uncatalogued Foods Measured in Directly Opened Primary Sources (Absent from the dataset)

All nine foods below were verified directly in `Malakar2017.pdf` (Tables 1a–1d & 2a–2c), confirmed absent from `Food` (`name`, `nameTwo`, `nameThree`) and `Translation` (`language='en'`), and appended to the future-expansion backlog:

| Food (absent from DB) | Axis | Band Found | Malakar Table Location | Verbatim Table Values |
|---|---|---|---|---|
| `drinking chocolate powder` | Salicylate | **HIGH** | Malakar2017 Table 1d (p. 35) & Table 2c (p. 38) | Drinking chocolate^a \| powder \| Victoria original, Nestle Alpenblend, Abundant Earth organic \| 51.48 mg/kg; Table 2c: 14 g serve -> 0.72 mg/serve. |
| `coriander powder` | Salicylate | **HIGH** | Malakar2017 Table 1c (p. 35) & Table 2c (p. 38) | Coriander \| powder \| 207.18^a mg/kg; Table 2c: Coriander seed^b \| 2 g serve -> 0.41 mg/serve. |
| `chamomile tea` | Salicylate | **LOW** | Malakar2017 Table 1d (p. 35) & Table 2c (p. 38) | Tea \| Chamomile \| Lipton, Tasty, Twinnings \| 4.72 mg/L; Table 2c: 2 g tea bag in 250 mL for 2 min -> 1.18 mg/serve (highest per-serve beverage). |
| `peppermint tea` | Salicylate | **LOW** | Malakar2017 Table 1d (p. 35) & Table 2c (p. 38) | Tea \| Peppermint \| Twinnings, Tasty, Nerada \| 2.19 mg/L; Table 2c: 2 g tea bag in 250 mL for 2 min -> 0.55 mg/serve. |
| `swede` | Salicylate | **LOW** | Malakar2017 Table 1a (p. 33) & Table 2a (p. 37) | Swede \| - \| 9.40 mg/kg; Table 2a: 70 g serve -> 0.66 mg/serve. |
| `choy sum` | Salicylate | **LOW** | Malakar2017 Table 1a (p. 33) & Table 2a (p. 37) | Choy sum \| - \| 6.89 mg/kg; Table 2a: 60 g serve -> 0.01 mg/serve (printed verbatim; likely typographical error in paper for 0.41 mg). |
| `sugar snap peas` | Salicylate | **LOW** | Malakar2017 Table 1a (p. 33) & Table 2a (p. 37) | Peas \| sugar snap \| 4.85 mg/kg; Table 2a: 60 g serve -> 0.29 mg/serve. |
| `bean sprouts` | Salicylate | **LOW** | Malakar2017 Table 1a (p. 33) & Table 2a (p. 37) | Bean sprouts \| - \| 1.28 mg/kg (lowest detected vegetable in study); Table 2a: 102 g serve -> 0.13 mg/serve. |
| `nashi pear` | Salicylate | **LOW** | Malakar2017 Table 1b (p. 34) & Table 2b (p. 37) | Nashi pear \| - \| 3.23 mg/kg; Table 2b: 187 g serve -> 0.6 mg/serve. |

## 6. Unavailable / Closed Primary Routes Logged (unavailable / paywalled routes)

- **ANSES Ciqual 2020 (`ciqual.anses.fr`):** Returned `HTTP 503 Maintenance en cours` on `2026-12-07`; logged in the audit log.
- **Muir et al. (2007, 2009) full composition tables:** Behind ACS paywall (`closed` per prior Unpaywall/Semantic Scholar lookups and verified in `sources registry`).
- **Swain et al. (1985) 333-food HPLC table:** Abstract only (`PMID 4019987`); full table behind paywall and not opened.
- **USDA FDC SR Legacy `167575` (`Ice creams, vanilla`):** Reports `Total Sugars = 21.22 g/100 g` without an individual sucrose line; `ice cream / Sucrose` therefore stays `needs-source`.
- **EFSA CONTAM Panel (2020) (`PMC7643711`):** Full XML contains zero mentions of `pineapple` or `Ananas`; only the `Fruit and fruit products` group (`n = 2,130`) is tabulated.


---

## Pass 2 — Second Primary-Source Pass & the candidate reading queue Verification (`2026-12-07`)

**Key outcome:** 40 food-axis entries updated across all 4 languages (`en`/`fr`/`es`/`de`), 23 previously unsourced HIGH/MODERATE warnings directly sourced, HIGH `needs-source` `#982 ice cream / Sucrose` resolved (`needs-source -> correct`), 2 major factual errors corrected (`#564 Sweetened condensed milk / FODMAPs`, `#82 fig / Fructose`), 8 of 15 the candidate reading queue candidates promoted into `VERIFIED` (`sources registry`), and 7 uncatalogued foods from `Liljebo2020_SuppTables1-6.pdf` traced into the future-expansion backlog. Full-text verified sources doubled from `15 -> 29` (`154` verified of `241` mirrored references).

### P2.1 Directly Downloaded Pass 2 Primary Source Manifest (with SHA-256)

| Source ID | Depth | Official Identifier | Bytes | SHA-256 (prefix / full) | Citation |
|---|---|---|---:|---|---|
| `Liljebo2020_XML` | `full-text` | PMID 32963797 / PMCID PMC7499970 / DOI 10.1186/s40795-020-00374-3 | 90,984 | `ff839716267b7c39…` (`ff839716267b7c39306b420087767fd4c1a27b1d9646226c6ecd5ac9e5cdd61e`) | Liljebo T., Störsrud S. & Andreasson A. (2020). Presence of FODMAPs in commonly eaten foods: extension of a database. BMC Nutrition 6, 47. |
| `Liljebo2020_SuppPDF` | `full-text` | Additional file 1 (40795_2020_374_MOESM1_ESM.pdf, 15 pp.) | 487,983 | `f3f6a36ce9c419b6…` (`f3f6a36ce9c419b6f5cd58159c0bad7d91068c98db7f4929d51d977e3875128d`) | Liljebo T. et al. (2020). Additional file 1 Supplementary Tables 1-6 (1,060-food Swedish FODMAP database top lists & primary methods/references). |
| `LacornHektor2025` | `full-text` | PMID 39656943 / PMCID PMC11879208 / AOAC 2024.05 | 262,329 | `5364df2b52581051…` (`5364df2b52581051b388fa063241dac6287331ae639da7e2883d50614d1367d8`) | Lacorn M. & Hektor T. (2025). Validation of Enzytec Liquid Combi Sucrose/D-Glucose (AOAC Official Method 2024.05). J AOAC Int 108(2), 151-172. |
| `SanchezPerez2021` | `full-text` | PMID 33919293 / PMCID PMC8143338 / DOI 10.3390/nu13051395 | 136,265 | `1eedc4c148c17c96…` (`1eedc4c148c17c96f9ca870c1a5334d3cd56309341e1d1f5770aa130b122b9de`) | Sánchez-Pérez S., Comas-Basté O., Veciana-Nogués M.T. & Latorre-Moratalla M.L. (2021). Low-Histamine Diets: Is the Exclusion of Foods Justified by Their Histamine Content? Nutrients 13(5), 1395. |
| `Chumpitazi2018` | `full-text` | PMID 29706489 / PMCID PMC6063767 / DOI 10.1016/j.jpeds.2018.03.038 | 66,268 | `ef2814f872ad10b5…` (`ef2814f872ad10b5b08a29e0869494a99fc836e2fe7a446d1ffbc318f3f06a4d`) | Chumpitazi B.P., Lim J., McMeans A.R. & Shulman R.J. (2018). Evaluation of FODMAP Carbohydrates Content in Selected Foods in the United States. J Pediatr 199, 252-255. |
| `Matias2024` | `full-text` | PMID 38642193 / PMCID PMC11178640 / DOI 10.1007/s11130-024-01177-8 | 68,811 | `2fa9ebebd3ceccdd…` (`2fa9ebebd3ceccddf071d84b1f9ef75b953930a2708b3c9485ea0b5fb172de92`) | Matias S., Perez-Junkera G., Martínez O. & Miranda J. (2024). FODMAP Content Like-by-like Comparison in Spanish Gluten-free and Gluten-containing Cereal-based Products. Plant Foods Hum Nutr 79(2), 545-550. |
| `Gloria2025` | `full-text` | PMID 41256231 / PMCID PMC12620675 / DOI 10.1002/fsn3.71151 | 547,658 | `053dde9652a755ac…` (`053dde9652a755ac766481a6abc5ca2efdf3e4b87bdf93565b5a7ff6ba0ae255`) | Gloria M.B.A. et al. (2025). Histamine in Brazilian Foods: A Comprehensive Review (secondary review, 513 rows across 156 studies; retained as reference only). Food Sci Nutr 13(11), e71151. |
| `Vogelsang2020` | `full-text` | PMID 32098081 / PMCID PMC7074439 / DOI 10.3390/foods9020230 | 179,027 | `7f391657796124d8…` (`7f391657796124d8ca691e5702dc44f0350e65103f85f9ec0a0576ea1fe7cc4f`) | Vogelsang-O'Dwyer M. et al. (2020). Comparison of Faba Bean Protein Ingredients Produced Using Dry Fractionation and Isoelectric Precipitation (lupin GOS up to 10% DM). Foods 9(2), 230. |
| `Costa2024` | `full-text` | PMID 39595833 / PMCID PMC11592047 / DOI 10.3390/brainsci14111070 | 105,887 | `728a267bc0819421…` (`728a267bc081942150ea5d1d9a26ad85c57dfcfa6b1e6d5dc22dab39db6b7256`) | Costa R.F. et al. (2024). Topiramate Inhibits Capsaicin-Induced Mast Cell Degranulation and CGRP Release in Rat Dura Mater. Brain Sciences 14(11), 1070. |
| `Miranda2020` | `full-text` | PMID 32823689 / PMCID PMC7459496 / DOI 10.3390/ijerph17165882 | 139,391 | `80b0ad72cdd3b31d…` (`80b0ad72cdd3b31d30a03a602aec85e53e4fd561ddb033d6ad4b4f19ff929dda`) | Miranda J. et al. (2020). FODMAP Intake in Spanish Population: Open Approach for Risk Assessment (87 foods assayed by Megazyme K-FRUCHK; Table 4). Int J Environ Res Public Health 17(16), 5882. |
| `Mascellani2021` | `full-text` | PMID 34579394 / PMCID PMC8471620 / DOI 10.3390/plants10091861 | 99,235 | `328dc9192f20e3d9…` (`328dc9192f20e3d927ce00498b074412d9dbd6879155ba18fca237354cd87ec5`) | Mascellani A. et al. (2021). Moderate Salinity Stress Affects Soluble Carbohydrate Content in Ripe Fig Fruits (Ficus carica L. cv. Dottato; Table 1 qNMR). Plants 10(9), 1861. |
| `Laughter2024` | `full-text` | PMID 39554320 / PMCID PMC11561827 / DOI 10.1002/fsn3.4292 | 57,589 | `9bd9a5c0abc57b7c…` (`9bd9a5c0abc57b7c5074d3aa745a7a20fe002f896e19d8e0b53af07817d631b5`) | Laughter J.A., Brown B.D. & Anantheswaran R.C. (2024). Effect of curing conditions on heat resistance in white chocolate (44% sucrose formulation). Food Sci Nutr 12(9), 6735-6741. |
| `JungMyung2023` | `full-text` | PMID 35645323 / PMCID PMC10169513 / DOI 10.5217/ir.2021.00136 | 78,131 | `1fdf7b07f4cd7d83…` (`1fdf7b07f4cd7d831a40b56c23da9874c650cdef937aeca10988467cbeaabf12`) | Jung K.W. & Myung S.-J. (2023). An Asian perspective on irritable bowel syndrome (kimchi garlic/napa cabbage/onion FODMAP profile). Intest Res 21(2), 189-195. |
| `daSilva2025` | `full-text` | PMID 41517168 / PMCID PMC12785879 / DOI 10.3390/foods15010102 | 173,038 | `c686d200d14c1988…` (`c686d200d14c1988b5eaabb9d9a1d1f969f211897371678ec32bfda44837557b`) | da Silva A.d.S. et al. (2025). Development and Characterization of Craft Beers Prepared with Tamarind Pulp (Table A1 tamarind pulp pH 2.97, 5.32 g/100 g tartaric acid, 25.35 Brix). Foods 15(1), 102. |
| `Briao2024` | `full-text` | PMID 39330532 / PMCID PMC11433986 / DOI 10.3390/membranes14090191 | 137,504 | `0aac37a5268a680c…` (`0aac37a5268a680ccb7318442d62c050a9e5dcb240915891a94a2f50de06a8c9`) | Brião V.B. et al. (2024). Integrating Whey Processing: Ultrafiltration, Nanofiltration, and Water Reuse from Diafiltration (Table 2 liquid whey 73.01 g/100 g vs diafiltered WPC ND). Membranes 14(9), 191. |
| `Dekker2019` | `full-text` | PMID 30841534 / PMCID PMC6471712 / DOI 10.3390/nu11030551 | 113,647 | `dbea7137670fc0c6…` (`dbea7137670fc0c6387e5266eb40a821342800f0c1355eac6c9370634070747a`) | Dekker P.J.T., Koenders D. & Bruins M.J. (2019). Lactose-Free Dairy Products: Market Developments, Production, Nutrition and Health Benefits. Nutrients 11(3), 551. |
| `PubMed_ReadNext` | `abstract` | NCBI E-utilities PubMed XML (15 PMIDs) | 259,840 | `4f998a70fc73fbd9…` (`4f998a70fc73fbd98222157015035784c4bc9cbec0e3435174ba0d9d5215dafe`) | All 15 candidate reading queue abstracts including Varney 2017 (PMID 28244665), Njoumi 2019 (PMID 30614326), Schuler 2023 (PMID 37691281), Świder 2020 (PMID 31891502), Kęszycka 2017, Kotha 2020, Cubadda 2020, Kalala 2018, Dohnalová 2017, Suliburska 2024. |
| `PubMed_Pass2_Extra` | `abstract` | NCBI E-utilities PubMed XML (32 PMIDs) | 538,655 | `aaab3164cb623af4…` (`aaab3164cb623af41f983c857e703389d09acf8eea75b120cd1afbcb54cbff3f`) | Pass 2 primary abstracts including Chai & Liebman 2004 (PMID 15311007) and Attalla et al. 2014 (PMID 25168533). |
| `PubMed_Pass2_Gaps` | `abstract` | NCBI E-utilities PubMed XML (55 PMIDs, 2 batches) | 663,269 | `509f6a96921482ea…` (`509f6a96921482ea553b0880acc176eaad6f21e058290bab65793dfb08f5c980`) | Pass 2 gap search XML batch 0/1 including Guillaume et al. 2007 (PMID 17308189), Hu et al. 2025 (PMID 40695758), Bedford et al. 2017 (PMID 28304196). |
| `USDA_CondensedMilk` | `dataset` | USDA FDC Foundation 2758990 & SR Legacy 171275 | 88,924 | `5df606ba4a0337d6…` (`5df606ba4a0337d6ab75db29f0be7c029a57cb9a9fd91b59090777b81f986485`) | USDA FoodData Central API JSON: Sweetened condensed milk (Foundation 2758990: Sucrose 44.8 g, Lactose 9.23 g, Total Sugars 54.1 g/100 g). |
| `USDA_Pineapple` | `dataset` | USDA FDC SR Legacy 169124, 168193 | 104,234 | `4d1f5c2463bb0aa2…` (`4d1f5c2463bb0aa2e1220032d1d73c668df3a04df1375e9d85975a0e8406d371`) | USDA FoodData Central API JSON: Pineapple, raw, all varieties (Sucrose 5.99 g, Fructose 2.12 g, Glucose 1.73 g, Total Sugars 9.85 g/100 g). |
| `USDA_Watermelon` | `dataset` | USDA FDC SR Legacy 167765 & Foundation 2747675 | 55,200 | `d84f506a272d0676…` (`d84f506a272d0676ea52e3e6cfe3e16f8481c7da0bf06917a2ec9203382adcbe`) | USDA FoodData Central API JSON: Watermelon, raw (Fructose 3.36 g, Glucose 1.58 g, Sucrose 1.21 g/100 g; Foundation seedless flesh 3.25 g F / 1.47 g G). |
| `USDA_WheyIsolate` | `dataset` | USDA FDC SR Legacy 173177 | 81,479 | `5430b6dd37fd9105…` (`5430b6dd37fd91051c100ace345ed5e54a8cd0b5b8aa1b69a73c022b63e566b6`) | USDA FoodData Central API JSON: Beverages, Whey protein powder isolate (Total Sugars 1.16 g/100 g). |
| `USDA_Fig` | `dataset` | USDA FDC SR Legacy 173021 | 82,395 | `dd463db14ad74cca…` (`dd463db14ad74ccaa2127825d8646e14cf176b6b943be2273143b622235ae30b`) | USDA FoodData Central API JSON: Figs, raw (Total Sugars 16.3 g/100 g). |
| `USDA_Tamarind` | `dataset` | USDA FDC SR Legacy 167763, 167786 | 76,142 | `eee04c207ab08998…` (`eee04c207ab0899864c11e03070ef555655892cda4ab614f21792024f3ec661c`) | USDA FoodData Central API JSON: Tamarinds, raw (Total Sugars 38.8 g/100 g) and Tamarind nectar, canned (Fructose 6.07 g, Glucose 5.92 g, Sucrose 0.13 g/100 g). |

### P2.2 Pass 2 Resolved `needs-source`, Factual Fixes & Primary-Literature Conflicts

- **`#982 ice cream / Sucrose` (`HIGH`, `needs-source -> correct`):** **Lacorn & Hektor (2025)** (`PMC11879208`, AOAC Official Method 2024.05, **Table 8**) directly measured non-spiked commercial blueberry ice cream (`n = 6`) at **`10.52 g/100 g` sucrose** (`10.40–10.65 g`, D-glucose `2.96 g/100 g`), resolving the sucrose-speciation gap alongside USDA FDC `167575` (`21.22 g/100 g` total sugars) and `168810` (`4.43 g/100 g` lactose).
- **`#564 Sweetened condensed milk / FODMAPs` (`HIGH`, factual error fixed):** Prior note falsely stated *"Two FODMAP questions arrive together"* (sucrose is **not** a FODMAP). Corrected to explain lactose is the FODMAP (**Dekker et al. 2019** `PMC6471712`; USDA Foundation FDC `2758990` `9.23 g/100 g` lactose) while sucrose (`44.8 g/100 g` USDA Foundation; `43.92 g/100 g` **Lacorn & Hektor 2025** Table 9) belongs strictly to the Sucrose axis.
- **`#82 fig / Fructose` (`HIGH`, factual error fixed + conflict flagged `needs-source`):** Prior note falsely claimed *"Fresh fig runs fructose-dominant"*. Directly contradicted by **Mascellani et al. (2021)** (`PMC8471620`, Table 1 qNMR: control ripe Dottato fresh fig `242.68 ± 7.73 mg/g` D-fructose vs `240.92 ± 15.71 mg/g` D-glucose dry pulp, glucose/fructose ratio `99.22 ± 3.76%`, sorbitol `0.99 mg/g`) and **Liljebo et al. (2020)** (`PMC7499970` Supp Table 2: dried figs `26.5 g` fructose vs `30.0 g` glucose = `0 g` excess fructose). False claim removed; cautious `HIGH` retained pending multi-cultivar fresh assays.
- **`#74 blackberry / Sorbitol & FODMAPs` (`HIGH`, conflict provenance resolved transparently):** **Liljebo et al. (2020)** Additional file 1 **Supplementary Table 6** (p. 14) publishes the exact Australian HPLC-ELSD measurement relayed from **Muir et al. (2009)** of **`4.76 g/100 g` sorbitol**, directly explaining the divergence against **Lee (2015)** (`PMID 25053101`: `73/74` samples `nd`, `1` outlier `4.8 g/100 g`). Both figures are now cited side-by-side in all 4 languages.
- **`#624 Tamarind / Fructose & Sucrose` (`MODERATE`, flagged `needs-source`):** **USDA FDC `167763`** (`Tamarinds, raw`) measures **`38.8 g/100 g` total sugars** without individual speciation, **da Silva et al. (2025)** (`PMC12785879` Table A1) documents `pH 2.97`, `5.32 g/100 g` tartaric acid and `25.35 °Brix`, while canned nectar (`FDC 167786`) measures `6.07 g` fructose, `5.92 g` glucose and only `0.13 g` sucrose. Cautious `MODERATE` retained pending raw-pulp HPLC speciation.

### P2.3 Verbatim-Phrase & Table-Row Trace for Pass 2 Audited Entries

| ID | Food | Axis | Level / Status | Primary Source | Verbatim Phrase or Table Row |
|---:|---|---|---|---|---|
| 982 | `ice cream` | Sucrose | HIGH (`resolved -> correct`) | Lacorn & Hektor 2025 (`PMC11879208`) + USDA | Table 8 (non-spiked blueberry ice cream, n=6): Sucrose mean `10.52 g/100 g` (`10.40–10.65`), D-glucose `2.96 g/100 g`. |
| 564 | `Sweetened condensed milk` | FODMAPs / Sucrose / Lactose | HIGH (factual fix + sourced) | Dekker 2019 (`PMC6471712`) + Lacorn 2025 (`PMC11879208`) + USDA FDC `2758990` | Lacorn Table 9 (n=6): Sucrose `43.92 g/100 g` (`43.29–44.51`); USDA Foundation `2758990`: `Sucrose 44.8 g, Lactose 9.23 g, Total Sugars 54.1 g`. |
| 340 | `cola` | FODMAPs | HIGH (sourced, regional split) | Varney 2017 (`PMID 28244665`) + Liljebo 2020 (`PMC7499970` Supp Table 1) | Varney: *'In the USA, the use of high-fructose corn syrups may contribute to the higher FODMAP levels detected (via excess fructose) in some processed foods.'* Liljebo Supp Table 1: `'Cola drinks | Fructose 3.4 | Glucose 3.5 | Excess fructose 0 | Total FODMAP 0'`. |
| 444 | `honey` | FODMAPs | HIGH (sourced) | Liljebo 2020 (`PMC7499970` Supp Table 2) | Supp Table 2 (p. 7): `'Honey | Fructose 38.5 | Glucose 32 | Excess fructose 6.5 | Chromatographic analyze'`. |
| 417 | `lupin flour` | FODMAPs | HIGH (sourced) | Vogelsang-O'Dwyer 2020 (`PMC7074439`) | Full text: *'Lupin seeds, and pulses in general, are known to contain high amounts of FODMAPs, of which galactooligosaccharides (GOS) are the most abundant non-digestible, fermentable sugars, contributing up to 10% of the total dry matter'*. |
| 550 | `Milk chocolate` | FODMAPs | MODERATE (sourced) | Liljebo 2020 (`PMC7499970` Supp Table 4) | Supp Table 4 (p. 10): `'Milk chocolate with and without added sugar | Lactose 10 g/100 g'` (`7.7 g` with nuts). |
| 551 | `White chocolate` | FODMAPs | MODERATE (sourced) | Liljebo 2020 (`PMC7499970` Supp Table 4) | Supp Table 4 (p. 10): `'Chocolate white | Lactose 10 g/100 g'`. |
| 550 | `Milk chocolate` | Sucrose | HIGH (sourced) | Lacorn & Hektor 2025 (`PMC11879208` Table 6) + Hu 2025 (`PMID 40695758`) | Lacorn Table 6: `'LGC 7016 Chocolate Confectionery | Certified 46.5 g/100 g | Measured 46.05 +/- 0.89 g/100 g (n=18)'`; Hu: `'sucrose, with a content of 30.0 to 48.0 g/100 g'`. |
| 551 | `White chocolate` | Sucrose | HIGH (sourced) | Laughter 2024 (`PMC11561827`) + Hu 2025 (`PMID 40695758`) | Laughter: *'white chocolate (30% whole milk powder, 44% sucrose, and 26% cocoa butter)'*; Hu: `'30.0 to 48.0 g/100 g'` sucrose. |
| 549 | `Dark chocolate` | FODMAPs & Lactose | MODERATE / LOW (sourced) | Bedford 2017 (`PMID 28304196`) | Abstract: `'In 75% of the chocolate bar products with a milk advisory statement, milk concentrations were above LOQ (2.5 ppm), majority >1,000 ppm ... Even for chocolates with no reference to milk on the label, 33% contained 60 to 3,400 ppm of milk.'` |
| 552 | `Tomato sauce` | FODMAPs | MODERATE (sourced) | Fedewa & Rao 2014 (`PMC3934501` Table 1) + Liljebo 2020 (Supp Tables 1-2) | Fedewa Table 1 High fructose: `'tomato paste, tomato products (canned tomatoes, ketchup)'`; Liljebo Supp Table 1 `'Tomato | Fructose 1.4 | Glucose 1.4 | Fructan 0.09'` vs Supp Table 2 `'Sundried tomatoes | Fructose 12.6 | Glucose 10.3 | Excess fructose 2.3'`. |
| 517 | `Whey protein` | Lactose & FODMAPs | MODERATE (sourced) | USDA FDC `173177` + Brião 2024 (`PMC11433986` Table 2) + Dekker 2019 | USDA `173177` Whey protein isolate `'Total Sugars: 1.16 g/100 g'`; Brião Table 2 `'Liquid Whey 73.01 +/- 4.53 g/100 g | Dry WPC (88% protein) ND'`. |
| 82 | `fig` | Fructose | HIGH (factual fix; `needs-source`) | Mascellani 2021 (`PMC8471620` Table 1) + Liljebo 2020 (Supp Table 2) + USDA `173021` | Mascellani Table 1 (control fresh Dottato): `'D-Fructose 242.68 +/- 7.73 | D-Glucose 240.92 +/- 15.71 mg/g dry pulp | Glucose/Fructose 99.22%'`; Liljebo Supp Table 2: `'Figs dried | Fructose 26.5 | Glucose 30 | Excess 0'`; USDA `173021`: `'Total Sugars 16.3 g'`. |
| 363 | `white wine` | Fructose & FODMAPs | HIGH (sourced) | Miranda 2020 (`PMC7459496` Table 4) + Guillaume 2007 (`PMID 17308189`) | Miranda Table 4 (adult excess fructose): `'8th | Sweet white wine | Mean 0.03 | SD 0.36 g/d'`; Guillaume: `'Hxt3 hexose transporter plays a key role in determining the glucose/fructose utilization ratio during fermentation'`. |
| 114 | `watermelon` | Oligosaccharides & Fructose | HIGH (sourced) | Miranda 2020 (`PMC7459496` Table 4) + USDA FDC `167765` / `2747675` | Miranda Table 4 (adult total fructan): `'9th | Watermelon | Mean 0.02 | SD 0.07 g/d'`; USDA `167765`: `'Fructose 3.36 g, Glucose 1.58 g, Sucrose 1.21 g'`. |
| 924 | `kimchi` | Oligosaccharides | MODERATE (sourced) | Jung & Myung 2023 (`PMC10169513`) + Liljebo 2020 (Supp Table 3) | Jung: *'kimchi is a traditional Korean side dish that contains FODMAP-rich ingredients, such as garlic, napa cabbage, and onion'*; Liljebo Supp Table 3: `'Garlic 17.40 | Onion 6.30 g/100 g fructan'`. |
| 117 | `chili pepper` | Histamine | MODERATE (sourced) | Costa 2024 (`PMC11592047`) + Sánchez-Pérez 2021 (`PMC8143338`) | Costa: capsaicin raised mast cell degranulation `'18 +/- 3% vs 74 +/- 3%'` (females) and `'28 +/- 2% vs 74 +/- 3%'` (males, p=0.016); Sánchez-Pérez: `'exclusion of 32% of foods could be explained by high histamine ... histamine-liberators, although the mechanism responsible has not yet been elucidated'`. |
| 366 | `almond` | Oxalates | HIGH (sourced) | Chai & Liebman 2004 (`PMID 15311007`) | Abstract: *'a high oxalate containing nut (almonds)'*, `'average oxalate absorption from almonds (5.9%) was significantly higher than from black beans (1.8%)'` (120 mg load). |
| 97 | `orange` | Oxalates & Fructose | MODERATE / LOW (sourced) | Attalla 2014 (`PMID 25168533`) + Chumpitazi 2018 (`PMC6063767` Table 1) | Attalla: oranges `'2.07-10.64 mg/100 g'`; Chumpitazi Table 1: `'Orange, navel | Fructose 2.01 | Glucose 3.01 | Lactose/Polyols/FOS/GOS ND'`. |
| 103 | `pineapple` | Sucrose & Fructose | MODERATE / LOW (sourced) | USDA FDC `169124` / `168193` + Chumpitazi 2018 (`PMC6063767` Table 1) | USDA `169124`: `'Sucrose 5.99 g, Fructose 2.12 g, Glucose 1.73 g, Total Sugars 9.85 g'`; Chumpitazi Table 1: `'Pineapple | Fructose 1.91 | Glucose 2.97 | rest ND'`. |
| 624 | `Tamarind` | Fructose & Sucrose | MODERATE (`needs-source`) | USDA FDC `167763` / `167786` + da Silva 2025 (`PMC12785879` Table A1) | USDA `167763`: `'Total Sugars 38.8 g'`; `167786` nectar: `'Fructose 6.07 g, Glucose 5.92 g, Sucrose 0.13 g'`; da Silva Table A1: `'pH 2.97, TTA 5.32 g tartaric acid/100 g, TSS 25.35 Brix'`. |
| 74 | `blackberry` | Sorbitol & FODMAPs | HIGH (`needs-source`, enriched) | Liljebo 2020 (Supp Table 6 relaying Muir 2009) + Lee 2015 | Liljebo Supp Table 6: `'Blackberry fresh and frozen | 4.76 g/100 g | HPLC with ELSD | Sorbitol'` vs Lee 2015 `73/74 ND`, `1` outlier `4.8 g/100 g`. |
| 31 / 133 | `chickpea` & `lentils` | Oligosaccharides | HIGH (enriched) | Njoumi 2019 (`PMID 30614326`) + Liljebo 2020 (Supp Table 5) | Njoumi: raw chickpea `'2500 mg/100 g'` alpha-GOS; soaking cuts `'10% (lentil) to 40% (chickpea)'`; Liljebo Supp Table 5: `'Lentils red/green boiled 0.46 g/100 g GOS'`. |
| 560 | `Pasta` | Oligosaccharides | MODERATE (enriched) | Matias 2024 (`PMC11178640` Table 1) + Liljebo 2020 (Supp Table 1) | Matias Table 1: GC pasta `'0.70 +/- 0.06 g/100 g'` vs GF pasta `'0.06 +/- 0.07 g/100 g'` fructan (`p < 0.05`); Liljebo Supp Table 1: `'Wheat pasta 0.34 g/100 g fructan'`. |
| 378 / 411 / 480 | `cashew nuts`, `walnut`, `cocoa powder` | Nickel | HIGH (enriched) | Schuler 2023 (`PMID 37691281`) | Abstract (660 Luxembourgish samples): `'high concentrations of nickel in cashew nuts, walnuts, hemp and sunflower seeds, dried peas, oregano, and cocoa powder'`. |
| 158 / 923 | `spinach` & `sauerkraut` | Histamine | MODERATE / HIGH (enriched) | Sánchez-Pérez 2021 (`PMC8143338` Table 1) + Świder 2020 (`PMID 31891502`) | Sánchez-Pérez Table 1: `'Spinach n=18 mean 31.77 mg/kg'`, `'Sauerkraut n=5 mean 43.74 mg/kg'`; Świder: 85 Polish fermented veg samples dominated by `'putrescine (42%), tyramine (20%), cadaverine (18%), and histamine (8%)'`. |

### P2.4 Pass 2 Uncatalogued Foods Traced (`Liljebo2020_SuppTables1-6.pdf` -> the future-expansion backlog)

| Food (absent from DB) | Axis | Band Found | Liljebo 2020 Location | Verbatim Table Value |
|---|---|---|---|---|
| `whey cheese (brunost / messmör)` | Lactose | **HIGH** | Supp Table 4 (p. 10) | `48 g/100 g` (49% fat) & `49 g/100 g` (5% fat original whey cheese) by HPLC — #1 highest lactose food in database. |
| `prunes (dried plums)` | Sorbitol | **HIGH** | Supp Tables 2 & 6 (pp. 7, 14) | `10.80 g/100 g` sorbitol (HPLC-ELSD, Yao 2014); `14.6 g` fructose / `14.4 g` glucose (`0.2 g` excess). |
| `rye crisp bread` | Oligosaccharides | **HIGH** | Supp Table 3 (p. 9) | `4.27 g/100 g` fructan (non-yeast air-leavened) and `3.20 g/100 g` (yeast/sourdough) by enzymatic analysis. |
| `semolina` | Oligosaccharides | **HIGH** | Supp Table 3 (p. 9) | `2.25 g/100 g` fructan (enzymatic analysis, Haskå 2008). |
| `wheat germ` | Oligosaccharides | **HIGH** | Supp Table 3 (p. 9) | `2.25 g/100 g` fructan (enzymatic analysis, Haskå 2008). |
| `snow peas` | FODMAPs | **HIGH** | Supp Table 6 (p. 14) | `1.16 g/100 g` mannitol (HPLC-ELSD, Muir 2009). |
| `yellow split pea` | Oligosaccharides | **HIGH** | Supp Table 5 (p. 12) | `0.73 g/100 g` GOS in yellow split pea soup (HPLC-ELSD, Biesiekierski 2011 / SNFA). |

### P2.5 Pass 2 Paywalled / Unavailable Routes Logged (unavailable / paywalled routes)

- **6 the candidate reading queue paywalled full texts (PubMed abstracts opened, full tables closed):** `Kęszycka 2017` (`PMID 29182277`, ACS), `Kotha 2020` (`PMID 32422052`, ACS), `Cubadda 2020` (`PMID 33068654`, Elsevier), `Kalala 2018` (`PMID 29252035`, Taylor & Francis), `Dohnalová 2017` (`PMID 27664658`, Elsevier), `Suliburska 2024` (`PMID 37897072`, OUP).
- **ANSES Ciqual (`ciqual.anses.fr`):** Re-verified on Pass 2 — still returning `HTTP 503 Server Unavailable`.
- **USDA FDC SR Legacy / Foundation:** Zero standalone entries for `skyr` or `mascarpone` (leaving `#211 mascarpone / FODMAPs` and `#227 skyr / Lactose & FODMAPs` honestly unsourced pending European dairy tables).

---

## Pass 3 — Resolution of All Remaining Non-Paywalled HIGH/MODERATE Gaps (`2026-12-08`)

**Key outcome:** Resolved all **7** remaining non-paywalled HIGH/MODERATE gaps (`vermouth / Sucrose`, `mascarpone / FODMAPs`, `skyr / Lactose & FODMAPs`, `cashew nuts / Oligosaccharides`, `bacon / Sorbitol`, `coconut water / FODMAPs`) + enriched `mascarpone / Lactose`, dropping total unsourced HIGH/MODERATE warnings in the 200 public foods from **18 → 11** (now **100% Salicylate paywall-blocked**; **0 remaining** across all 11 other axes!). Verified sources rose to **160** (of **246** mirrored refs), including **32 full-text**, **8 datasets**, and **8 legal texts**.

### P3.1 Directly Downloaded Pass 3 Primary Source Manifest (with SHA-256)

| Source ID | Depth | Official Identifier | Bytes | SHA-256 (prefix / full) | Citation |
|---|---|---|---:|---|---|
| `EUR_Lex_251_2014` | `legal-text` | CELEX:32014R0251 (Official EU Regulation HTML) | 238,766 | `eb80ce751563ef23…` (`eb80ce751563ef2351c1e4b33d2aed8220cac85c6c53e9a0fba6f4355246c7cb`) | Regulation (EU) No 251/2014 on aromatised wine products (Annex II Part A(3) Vermouth definition; Article 6(1)(a)-(e) sugar brackets). |
| `Matvaretabellen_EN` | `dataset` | matvaretabellen.no/api/en/foods.json (2,121 foods) | 13,690,405 | `89b8f5f494a79731…` (`89b8f5f494a79731bf7d8d98065ee66c55263ccdbb519e7c87941218be6c948d`) | Norwegian Food Composition Database (Norwegian Food Safety Authority): 01.263 Mascarpone, 01.233/01.307/01.306 Skyr, 13.052 Sweet vermouth, 03.090/03.509 Pork bacon. |
| `Matvaretabellen_Sources` | `dataset` | matvaretabellen.no/api/en/sources.json | 97,245 | `71917dadc84a5218…` (`71917dadc84a5218bb3a78327cda6945c48eb6b2e72e4ee7fbf0c23ab7f6778d`) | Norwegian Food Composition Database official per-nutrient source provenance index. |
| `Livsmedelsverket_1591` | `dataset` | dataportal.livsmedelsverket.se No. 1591 | 33,383 | `5f1a22c4de286c01…` (`5f1a22c4de286c0181481322db19a28f4f8e86318c45710e3f04249b87b57300`) | Swedish Food Agency (Livsmedelsverket) official nutrient profile: Coconut water (4.0 g total sugars, 1.8 g sucrose, 2.2 g monosaccharides, 0 g added sugar). |
| `Livsmedelsverket_3243` | `dataset` | dataportal.livsmedelsverket.se No. 3243 | 33,724 | `8e3aa70981a26a9b…` (`8e3aa70981a26a9bd3754c14ba40ecfdd746259eb26912d01adb0f0ea75fa4f5`) | Swedish Food Agency (Livsmedelsverket) official nutrient profile: Plain quark 0.2% fat (3.2 g disaccharides, 0 g added sugar). |
| `Livsmedelsverket_1003_1004` | `dataset` | dataportal.livsmedelsverket.se Nos. 1003 & 1004 | 28,377 | `016c1022f7559f5e…` (`016c1022f7559f5ef7e4957dcf50ac6381d6162e282e865f64a12ef9b4faf991`) | Swedish Food Agency (Livsmedelsverket) official nutrient profile: Pork bacon raw/fried (0.0-0.1 g total sugars, 0 g added sugar). |
| `Fanelli2023` | `full-text` | PMID 36915937 / PMCID PMC10164479 / DOI 10.5713/ab.22.0359 | 164,097 | `930f8dc347dadd82…` (`930f8dc347dadd82981f737530ac23e2960c2534426682541ea2d857b132bfcb`) | Fanelli N.S., Torres-Mendoza L.J., Abelilla J.J. & Stein H.H. (2023). Chemical composition of copra, palm kernel, and cashew co-products and almond hulls (Table 5 HPLC). Animal Bioscience 36(5), 768-775. |
| `Zhou2023` | `full-text` | PMID 36845517 / PMCID PMC9943751 / DOI 10.1016/j.fochx.2022.100543 | 102,246 | `4745292b92649f99…` (`4745292b92649f994eaaa7a2cccefdc1abc8bc9e3f725da0e360353471171ecc`) | Zhou Y., Zhou Y., Wan J. & Zhu Q. (2023). Effects of sorbitol-mediated curing on loin ham during fermentation and ripening. Food Chemistry: X 17, 100543. |
| `Siragusa2025` | `full-text` | PMID 40806081 / PMCID PMC12348238 / DOI 10.3390/nu17152496 | 339,727 | `af51e6c6d8342240…` (`af51e6c6d8342240732d88fb5d32234c92ee5516e9765ffa230191349de84bf0`) | Siragusa N., Baldassari G., Ferrario L. & Passera L. (2025). The Ten Dietary Commandments for Patients with IBS (Table 1 clinical FODMAP list). Nutrients 17(15), 2496. |

### P3.2 Pass 3 Factual Corrections & Verbatim Trace

| ID | Food | Axis | Level / Status | Primary Source | Verbatim Primary Evidence |
|---:|---|---|---|---|---|
| 360 | `vermouth` | Sucrose | MODERATE (`correct`) | Reg (EU) 251/2014 (`legal-text`) + Matvaretabellen `13.052` (`dataset`) | Reg (EU) 251/2014 Art. 6(1): `'extra-dry' < 30 g/L`, `'dry' < 50 g/L`, `'semi-dry' 50 to < 90 g/L`, `'semi-sweet' 90 to < 130 g/L`, `'sweet' >= 130 g/L` (invert sugar); Matvaretabellen `13.052` sweet vermouth 15% vol: `'Mono+Di 13.3 g, Sukker (added) 9.2 g'` / 100 g. |
| 211 | `mascarpone` | FODMAPs & Lactose | HIGH / MODERATE (`correct`, factual fix) | Matvaretabellen `01.263` (`dataset`) + Siragusa 2025 (`PMC12348238` Table 1) | Matvaretabellen `01.263` Cheese, Mascarpone: `'Mono+Di 4.3 g, Sukker 0.0 g, Fett 44.5 g'` vs `01.150` Cream cheese plain `'2.7 g'` and `01.266` Ricotta `'0.8 g'` (disproving prior false note claim that mascarpone carries less per gram than cream cheese); Siragusa Table 1 lists `'mascarpone'` under High FODMAP / Foods to Avoid. |
| 227 | `skyr` | Lactose & FODMAPs | MODERATE / HIGH (`correct`) | Matvaretabellen `01.233`, `01.307`, `01.306` + Livsmedelsverket `3243` + EFSA 2010 | Matvaretabellen: `01.233` Skyr `'Mono+Di 4.0 g, Sukker 0.0 g'`, `01.307` Skyr raspberry `'Mono+Di 3.0 g, Sukker 0.0 g'`, `01.306` Skyr banana `'Mono+Di 8.0 g, Sukker 2.1 g'`; Livsmedelsverket `3243` plain quark 0.2% fat `'Disaccharides 3.2 g, Sucrose 0.0 g, Monosaccharides 0.0 g'`. |
| 378 | `cashew nuts` | Oligosaccharides | HIGH (`correct`) | Fanelli et al. 2023 (`PMC10164479`, Table 5 HPLC) | Table 5 (88% DM basis): `'Cashew nut meal | Raffinose 0.90% | Stachyose 0.28% | Sucrose 1.37% | Glucose 0.59% | Fructose 0.22%'` vs `'Almond hulls | Raffinose ND | Stachyose ND'`. |
| 167 | `bacon` | Sorbitol | MODERATE (`correct`) | Zhou et al. 2023 (`PMC9943751`) + Matvaretabellen `03.090`/`03.509` + Livsmedelsverket `1003`/`1004` | Zhou: *'sorbitol being a humectant with multiple oxhydryl in its molecular structure which ... can bind to proteins in meat products ... converting some of the free water'*; Matvaretabellen `03.090`/`03.509` `'Mono+Di 0.1-0.2 g, Sukker 0.0 g'`; Livsmedelsverket `1003`/`1004` `'Sugar total 0.0-0.1 g, Added sugar 0 g'`. |
| 334 | `coconut water` | FODMAPs | MODERATE (`needs-source`, factual fix) | Livsmedelsverket `1591` (`dataset`) + Siragusa 2025 (`PMC12348238` Table 1) | Livsmedelsverket `1591` Coconut water: `'Sugar total 4.0 g, Sucrose 1.8 g, Monosaccharides 2.2 g, Added sugar 0 g'`; Siragusa Table 1: `'coconut water (small amounts)'`. Prior unsupported `'carries sorbitol'` phrasing removed pending primary polyol/fructan assay. |

---

## Pass 4 — Legacy `"cited"` Source Audit, Mis-Citation Cleanup & Final ALL-CAPS Normalization (`2026-12-08`)

**Key outcome:** Directly reopened **19** legacy `"cited"` references used by the 200 public foods (**5 full-text PDFs/XML**, **1 official UK dataset**, **2 EUR-Lex legal texts**, **11 verbatim PubMed/Crossref/OpenAlex abstracts**), raising total verified references from **160 → 179** (of **246** mirrored refs: **37 full-text**, **9 datasets**, **10 legal texts**, **112 abstracts**, **11 partial**). Fixed **29** food-axis notes (×4 languages), **1** traced level downgrade (`#334 coconut water / Nickel: HIGH → LOW`), **4** factual contradictions (`#5 green asparagus / Oligosaccharides`, `#219 paneer / Lactose`, `#201 goat cheese / Nickel`, `#333 Coconut Milk / Nickel`), **15+** wrong-food or wrong-axis legacy mis-citations, and **23** remaining 2–3 letter ALL-CAPS emphasis rows. Also fixed 10 UTF-8 mojibake dashes in the source registry and 326 stylistic ALL-CAPS emphasis rows in Step 1.

### P4.1 Directly Downloaded Pass 4 Primary Source Manifest (with SHA-256)

| Source ID | Depth | Official Identifier | Bytes | SHA-256 (prefix / full) | Citation |
|---|---|---|---:|---|---|
| `Shiomi2007` | `full-text` | DOI 10.5458/jag.54.187 (J-STAGE 8 pp. OA PDF) | 442,026 | `0fab8b108c317527…` (`0fab8b108c317527adf8c740ce62ee2656d49fffaf2fef88a3d7403053e4107a`) | Shiomi N. et al. (2007). Saccharide and Fructooligosaccharide Contents in Green Asparagus Spears during Storage. J Appl Glycosci 54(3), 187–194. |
| `Szczyrba2024` | `full-text` | DOI 10.26444/monz/188320 (MONZ 9 pp. OA PDF) | 689,709 | `5047e54bf1e5d927…` (`5047e54bf1e5d927e68225600c5b1e20ae591b9d5f3f376f7454c5c37ef00034`) | Szczyrba A. et al. (2024). Histamine concentration in selected types of cow's milk taking into account storage conditions. Med Og Nauk Zdr 30(2), 137–145. |
| `Guerra2012` | `full-text` | DOI 10.1590/s0103-90162012000100008 (SciELO 7 pp. OA PDF) | 289,917 | `d83da590a057cece…` (`d83da590a057cece2f620806c1e62dd6461db96d7b3fcf739626070847cfd88f`) | Guerra F. et al. (2012). Heavy metals in vegetables and potential risk for human health (CEAGESP São Paulo, 223 samples / 83 species). Scientia Agricola 69(1), 54–60. |
| `Jorhem2017` | `full-text` | Livsmedelsverket rapportserie nr 28/2017 (93 pp. official PDF) | 3,086,118 | `76fc31e31c8e173a…` (`76fc31e31c8e173a72a950a8dc3bcc3dc3a42aadd0235e4f90c70f24146b0e44`) | Jorhem L. et al. (2017). Metaller i kött, chark, mejerivaror och drycker — fyra decenniers analyser (Table 12, pp. 68–78). Swedish Food Agency. |
| `Ababneh2017` | `full-text` | PMID 29123548 / PMCID PMC5662839 (full PMC XML) | 94,054 | `e8deb6f7b7ea78ae…` (`e8deb6f7b7ea78ae1eab2212db2bffa1aba43a52f9b386f6a7ef1e7245cffbf9`) | Ababneh F. (2017). The Hazard Content of Cadmium, Lead, and Other Trace Elements in Some Medicinal Herbs and Their Water Infusions (Tables 1–4). Int J Anal Chem 2017, 6971916. |
| `CoFID2021` | `dataset` | GOV.UK PHE McCance & Widdowson CoFID 2021 xlsx | 4,629,542 | `436e9445ef2adb2a…` (`436e9445ef2adb2a75f3d7edd51302de3adad25385f9795fc94ba58bd030e97d`) | Public Health England / GOV.UK (2021). McCance & Widdowson's Composition of Foods Integrated Dataset (Sheet 1.3 Proximates lactose column). |
| `EUR_Lex_1334_2008` | `legal-text` | CELEX:32008R1334 (Official Journal L 354/34) | 208,408 | `fea1f87aafdf096b…` (`fea1f87aafdf096b40a97dff65cd8d1ca0496cd0dbcf292e53dee77fb661cf9e`) | Regulation (EC) No 1334/2008 on flavourings and certain food ingredients with flavouring properties (Articles 15–16). |
| `EUR_Lex_257_2010` | `legal-text` | CELEX:32010R0257 (Official Journal L 80/19) | 109,587 | `47c6aaf3a1ebc2b9…` (`47c6aaf3a1ebc2b98ad648d88e7f6f4f4afc8fce8cb3d16bae85e7b6f180e8ed`) | Commission Regulation (EU) No 257/2010 setting up EFSA's re-evaluation programme for approved food additives (Articles 1 & 3). |
| `Legacy_PubMed_Batch` | `abstract` | PMIDs 23676355, 18991103, 17320892, 8178576, 3244375, 29123548 | 77,170 | `a6bcef24eef40af7…` (`a6bcef24eef40af7f68b2188aea2360802647c3d8d93be277d568c2907735efa`) | NCBI PubMed XML batch: Ferraro 2013, Duran 2008, De Borba 2007, Simon-Sarkadi 1994, Ruick 1988, Ababneh 2017. |
| `Legacy_Crossref_Exact` | `abstract` | DOIs 10.1111/j.1365-2621.1969.tb14354.x, 1989.tb05182.x, ajgw.12462, etc. | 10,116 | `74ca8b63012f749a…` (`74ca8b63012f749a1996ac3f33114ca940197419d5a2f14093dbe547c526fc41`) | Crossref + OpenAlex exact DOI metadata and verbatim abstracts: Sen 1969, Veciana-Nogués 1989, Emer 2021; exact paywalled titles for Wang 2010, Marcobal 2005, Gad 1982, Ahmed 2024. |
| `Legacy_OpenAlex_Batch` | `abstract` | DOIs 10.1080/10942912.2012.680221, 10.1016/j.jcs.2013.06.002, etc. | 22,394 | `90efa90f241b5b93…` (`90efa90f241b5b930d0c83b387a907949ddf117f93a8bd20e07e3247c527027a`) | OpenAlex verbatim abstracts: Jovanovic-Malinovska 2014, Brouns 2013; exact paywalled metadata for Reddy 1984, Ramos 2009, Schröder 2011. |
| `PlantMilk2024_OA` | `abstract` | DOI 10.1016/j.foodcont.2024.111005 | 1,777 | `5dd398a2e0495fdf…` (`5dd398a2e0495fdfc7b04d4570b1de0e79e892f076028c85c9c891b995c76251`) | Food Control (2024). Plant-based milk alternatives: chemical and microbiological contaminants in 42 Italian soy, oat, rice and almond beverages. |

### P4.2 Pass 4 Traced Level Change, Factual Corrections & Mis-Citations Removed

| ID | Food | Axis | Action / Level | Primary Evidence & Defect Corrected |
|---:|---|---|---|---|
| 334 | `coconut water` | Nickel | **`HIGH → LOW` (`corrected`)** | Removed bogus `Ahmed 2024` (actual Crossref title is *coconut milk*, not coconut water). Cited **Jorhem et al. (2017)** Table 12 row `439 Kokosvatten`: **`0.045 mg/kg`** (`45 µg/kg`, ~`11 µg` per 250 mL glass), comparable to almond drink (`<0.033 mg/kg`) and 3–11× below oat (`0.12–0.17`) and soy (`0.17–0.52 mg/kg`). |
| 382 | `coconut` | Nickel | HIGH (`needs-source`) | Removed bogus `Ahmed 2024` (coconut milk only); cited `Flyvholm 1984`, `EFSA CONTAM 2020`, and `Jorhem 2017` comparison; flagged `needs-source` pending primary coconut-flesh Ni assay. |
| 5 | `green asparagus` | Oligosaccharides | HIGH (factual fix) | Fixed false legacy claim *"the spear spends them after cutting"*: **Shiomi et al. (2007)** full text (p. 189, Fig. 2) shows `1-kestose (0.80%)` and `nystose (0.18%)` actually **increased** late in storage, most markedly at `20 °C`. |
| 219 | `paneer` | Lactose | LOW (factual fix) | Fixed false legacy claim *"sits at the top of the fresh cheeses"*: **CoFID 2021** (`12-495`) measures paneer at **`0.9 g/100 g`** lactose — lower than feta (`1.4 g`), ricotta (`2.0 g`), cream cheese (`3.0 g`), cottage cheese (`3.1 g`), and mascarpone (`4.3 g`). |
| 201 | `goat cheese` | Nickel | LOW (factual fix) | Replaced unverified legacy `13.6 µg/kg` goat-milk figure (absent from Jorhem 2017) with **Jorhem et al. (2017)** Table 12 row `389` chèvre goat cheese **`0.025 mg/kg`** (`25 µg/kg`) and row `388` Norwegian whey goat cheese `0.085 mg/kg`. |
| 366 | `almond` | Oligosaccharides | LOW (mis-citation fix) | Stripped wrong-food-group pulse citations (`Reddy 1984`, `Wang 2010`) and *"Pulse oligosaccharides"* boilerplate; cited **Fedewa & Rao (2014)** + **Fanelli et al. (2023)** Table 5 (`almond hulls: raffinose ND, stachyose ND`). |
| 357 | `rosé wine` | Oligosaccharides | LOW (mis-citation fix) | Stripped wrong-food-group `Jovanovic-Malinovska 2014` (fruits & vegetables, no wine) and banned `Muir`; cited **Guillaume et al. (2007)**. |
| 551 | `White chocolate` | Histamine, Tyramine, Oxalates, Salicylate, Nickel | NONE (5-axis mis-citation fix) | Stripped copy-pasted wrong-axis citations from all 5 axes (`Pastore 2005` kept on Histamine/Tyramine only; `Schröder 2011` on Oxalates only; `Friendly Food` on Salicylate only; `Flyvholm 1984` + `Jorhem 2017` cocoa `5.4–6.9 mg/kg` on Nickel only). |
| 344 | `green tea` | Nickel | LOW (scope clarification) | Clarified **Ababneh (2017)** (`PMC5662839`) assayed 54 Jordanian medicinal herb samples (`31%` mean Ni transfer to water infusion, Table 4) and did **not** include *Camellia sinensis*; paired with `EFSA CONTAM 2020`. |
| 624 | `Tamarind` | Nickel | LOW (mis-citation fix) | Stripped `Duran 2008` (`PMID 18991103`: 9 dried fruits from Kayseri, Turkey — no tamarind); cited `EFSA CONTAM 2020`. |
| 4 / 154 | `artichoke` & `shallot` | Nickel | LOW (mis-citation fix) | Stripped `Guerra 2012` from `artichoke` (absent from Guerra Tables 2–5); clarified on `shallot` that Guerra Table 5 measured closely related onion (*Allium cepa*) at `0.06 mg/kg` FW. |
| 4 | `artichoke` | Tyramine | LOW (mis-citation fix) | Stripped `Simon-Sarkadi 1994` (`PMID 8178576`: 4 leafy vegetables only — Chinese cabbage, endive, iceberg lettuce, radicchio); kept `Ly 2008` + `McCabe-Sellers 2006`. |
| 374 / 419 / 409 | `buckwheat`, `wheat`, `rye` | Oxalates | MODERATE (mis-citation fix) | Stripped `Gad 1982` (*leafy vegetables and dry legumes*, no cereals/pseudocereals) from all 3; retained/cited **Siener et al. (2006)** (cereals & cereal products). |
| 340 / 332 / 333 | `cola`, `Almond Milk`, `Coconut Milk` | Tyramine | LOW (mis-citation fix) | Stripped `Sen 1969` (cheeses, alcoholic drinks, other foods; no cola or modern plant milks); cited **EFSA BIOHAZ (2011)** fermentation mechanism. |
| 617 | `Smoked salmon` | Histamine | HIGH (mis-citation fix) | Stripped `Veciana-Nogués 1989` (anchovies, canned tuna, herring, mackerel, sardines only — no smoked salmon); kept `Reg. (EC) 2073/2005` + `SIGHI (2024-08-29)`. |
| 517 / 564 | `Whey protein` & `Sweetened condensed milk` | Histamine | LOW (scope clarification) | Clarified **Szczyrba et al. (2024)** assayed 41 liquid cow's milk samples (`0.56–0.85 mg/L` medians, max `2.13%` sensitive-adult NOAEL), not whey powder or condensed milk directly. |
| 158 | `spinach` | Nickel | HIGH (enriched) | Cited exact **Guerra et al. (2012)** Table 3 figure (`0.48 mg/kg` FW, *Tetragonia expansa*) alongside `EFSA CONTAM 2020`. |
| 333 | `Coconut Milk` | Nickel | MODERATE (title fix) | Corrected misquoted title `"across coconut products"` → `"in coconut milk"` matching Crossref DOI `10.1016/j.jfca.2023.105943`. |
| 351 + 10 foods | `champagne` + 10 foods | Various | Final ALL-CAPS cleanup | Normalized remaining 2–3 letter stylistic ALL-CAPS emphasis (`IN THE`, `AND`/`ET`/`UND`, `NOT`/`PAS`/`NO`) across all 4 languages in the 200 public foods. |

---

## Pass 5 — Open-Access PMC Resolution of Remaining `needs-source` & Salicylate Gaps (`2026-12-08`)

**Key outcome:** Added **11** newly verified open-access full-text PMC primary articles (**0 paywalled articles**), raising repo verified sources to **190** (of **257** mirrored refs, including **48 full-text**). Resolved **3** non-paywalled `needs-source` reviews to `correct` (`#103 pineapple / Nickel`, `#382 coconut / Nickel`, `#85 kiwi / FODMAPs`), added verified open-access primary LC-MS/GC-MS/HPLC evidence to **6** previously unsourced `HIGH`/`MODERATE` Salicylate entries (`#914 red wine vinegar`, `#915 white wine vinegar`, `#449 mustard`, `#402 pistachio nuts`, `#4 artichoke`, `#74 blackberry`), enriched `#334 coconut water / Nickel` with maturity-staged ICP-MS data, and added an open-access human urinary oxalate trial (`PMC6213556`) to `#549 Dark chocolate / Oxalates`. Unsourced `HIGH`/`MODERATE` warnings across the 200 public foods dropped from **11 → 5** (**362 / 367 = 98.6% sourced**).

### P5.1 Directly Downloaded Pass 5 Open-Access PMC Manifest (with SHA-256)

| Source ID | Depth | Official Identifier | Bytes | SHA-256 (prefix / full) | Citation |
|---|---|---|---:|---|---|
| `Chen2018` | `full-text` | PMID 29694795 / PMCID PMC6306662 / DOI 10.1089/jmf.2018.4179 | 51,888 | `1a99987cd35e2e40…` (`1a99987cd35e2e406e5084b0e57b58aca70a2debc425677eca0457b35d1183d3`) | Chen A.G.Y. et al. (2018). Green kiwifruit human H2/CH4 breath-test pilot trial (Table 2: 0/20 positive). J Med Food 21(10), 1002–1007. |
| `Kaspar2022` | `full-text` | PMID 35209145 / PMCID PMC8874619 / DOI 10.3390/molecules27041356 | 102,730 | `e0facca8163eccab…` (`e0facca8163eccab41cc9bb84df2c78709bdc6e36932a03cfaedd652a1ed97a0`) | Kašpar M. et al. (2022). Phenolic profile of 14 wine-derived balsamic vinegars by LC-MS & GC-MS (Table 2: salicylic acid 0.26–1.51 mg/L). Molecules 27(4), 1356. |
| `Uysal2025` | `full-text` | PMID 41227637 / PMCID PMC12610971 / DOI 10.3390/foods14213665 | 235,306 | `db2b7bad34918a26…` (`db2b7bad34918a26974077e32e4e7617f3f6747c7dac46d15211a3efac771f53`) | Uysal R.S. et al. (2025). Jerez and fresh wine vinegar volatile profile (Table 2: methyl salicylate 0.20–0.25 mg/L). Foods 14(21), 3665. |
| `LiuQ2019` | `full-text` | PMID 30934715 / PMCID PMC6523695 / DOI 10.3390/antiox8040078 | 118,590 | `26eb59460feb4cb0…` (`26eb59460feb4cb017aa50fd0ca69aabdac13bc8acb3067eccec5a251cfb0e19`) | Liu Q. et al. (2019). Phenolic profiles of 23 commercial fruit vinegars (Table 1: red wine vinegars 396–994 vs white wine vinegars 117–230 mg GAE/L). Antioxidants 8(4), 78. |
| `Ghallab2025` | `full-text` | PMID 41219224 / PMCID PMC12606101 / DOI 10.1038/s41538-025-00606-5 | 226,779 | `d03d78e5ddcc8965…` (`d03d78e5ddcc89652cfeedb4f357e1293f04aa4af3cbdb25aca56b9c65563c17`) | Ghallab D.S. et al. (2025). Brown mustard seed (Brassica juncea) UPLC-MS/MS metabolomics (Table 1 row 21: salicylic acid-O-hexoside). npj Sci Food 9, 250. |
| `Izol2026` | `full-text` | PMID 42016237 / PMCID PMC13093297 / DOI 10.1002/fsn3.71656 | 169,692 | `7e29008f890e0d35…` (`7e29008f890e0d359cf6586423e0ff2e8ada6eb6f09146f4393af17f59c3d404`) | İzol E. et al. (2026). LC-MS/MS of 3 Turkish pistachio varieties (Table 1 row 29: free salicylic acid not detected in Halebi, Tekin, Uzun). Food Sci Nutr 14, e71656. |
| `BenSalem2019` | `full-text` | PMID 31240213 / PMCID PMC6556340 / DOI 10.1155/2019/4851279 | 127,857 | `8f4f287e1f4dfa7c…` (`8f4f287e1f4dfa7c362efcf7b12127d44492a371750ade5d30edd7e690cc57c1`) | Ben Salem M. et al. (2019). LC-MS/MS phenolic profiling of Cynara scolymus leaf extract (Table 1 Peak 1: salicylic acid-O-hexoside). Biomed Res Int 2019, 4851279. |
| `KabbasJunior2023` | `full-text` | PMID 37514233 / PMCID PMC10386244 / DOI 10.3390/plants12142618 | 185,730 | `1e81536d2c801275…` (`1e81536d2c8012757f0a8d11ed9eb97038a980996933a09ba994137d37c9ad0e`) | Kabbas Junior T. et al. (2023). HPLC of grape and blackberry seed extracts (Table 7: blackberry salicylic acid 0.2 ± 0.0 mg/100 g vs grape ND). Plants 12(14), 2618. |
| `CostaBauza2018` | `full-text` | PMID 30332783 / PMCID PMC6213556 / DOI 10.3390/nu10101516 | 101,402 | `af68dce02c6b3874…` (`af68dce02c6b3874b6346f8da58fa34e483b08a2299f6905e440a260979bbe92`) | Costa-Bauza A. et al. (2018). Human crossover trial (n = 20, Table 1): dark chocolate raises urinary oxalate vs baseline & cocoa powder (p < 0.05). Nutrients 10(10), 1516. |
| `LiuX2026` | `full-text` | PMID 42737378 / PMCID PMC13564526 / DOI 10.3390/foods15173136 | 161,496 | `38773f4cef17de39…` (`38773f4cef17de3911ee45de195a3b21bfe9cc1c0dceeb5151704caf60b47968`) | Liu X. et al. (2026). ICP-MS of fresh coconut meat across maturity (Table 4: Ni 0.47, 0.39, 0.35 mg/kg FW). Foods 15(17), 3136. |
| `Zhang2024` | `full-text` | PMID 38540856 / PMCID PMC10969476 / DOI 10.3390/foods13060863 | 236,618 | `e67649f741a45660…` (`e67649f741a45660baa5ed2f682602f6892f61018d15ca687938a4792bdec62e`) | Zhang Y. et al. (2024). ICP-MS of coconut water across maturity (Table 5: Ni 0.04–0.06 mg/kg young vs 0.39–0.42 mg/kg mature). Foods 13(6), 863. |

### P5.2 Pass 5 Verbatim Resolutions & Open-Access Salicylate Additions

| ID | Food | Axis | Status / Level | Primary Open-Access Evidence |
|---:|---|---|---|---|
| 103 | `pineapple` | Nickel | MODERATE (`needs-source → correct`) | **Guerra et al. (2012)** Table 2: `'Hawai' Pineapple 0.15 mg/kg`, `'Pérola' Pineapple 0.16 mg/kg` Ni FW; **EFSA CONTAM (2020)** Table 7 fruit mean `81–107 µg/kg`. |
| 382 | `coconut` | Nickel | HIGH (`needs-source → correct`) | **Liu X. et al. (2026)** (`PMC13564526` Table 4 ICP-MS): fresh coconut meat `0.47 ± 0.02` (8 mo), `0.39 ± 0.01` (10 mo), `0.35 ± 0.01 mg/kg` (12 mo) FW. |
| 334 | `coconut water` | Nickel | LOW (enriched) | **Jorhem (2017)** Table 12 row 439 (`0.045 mg/kg`) + **Zhang et al. (2024)** (`PMC10969476` Table 5): young `0.04–0.06 mg/kg` vs mature `0.39–0.42 mg/kg`. |
| 85 | `kiwi` | FODMAPs | LOW (`needs-source → correct`) | **Chen et al. (2018)** (`PMC6306662` Table 2): `0/20` positive H2/CH4 breath tests after 2 green kiwifruit (vs `70%` lactulose, `21%` fructose). |
| 914 / 915 | `red wine vinegar` & `white wine vinegar` | Salicylate | HIGH (sourced; `needs-source` for unaged plain total SA) | **Liu Q. et al. (2019)** (`PMC6523695` Table 1: red `396–994` vs white `117–230 mg GAE/L`), **Kašpar et al. (2022)** (`PMC8874619` Table 2: salicylic acid `0.26–1.51 mg/L`), **Uysal et al. (2025)** (`PMC12610971` Table 2: methyl salicylate `0.20–0.25 mg/L`). |
| 449 | `mustard` | Salicylate | HIGH (sourced; `needs-source` for mg/kg) | **Ghallab et al. (2025)** (`PMC12606101` Table 1 row 21): `Salicylic acid-O-hexoside` identified in raw, roasted & sprouted *Brassica juncea* seeds (~6× higher on germination). |
| 402 | `pistachio nuts` | Salicylate | HIGH (sourced; `needs-source` conflict flagged) | **İzol et al. (2026)** (`PMC13093297` Table 1 row 29): free salicylic acid not detected (`—`) across 3 *Pistacia vera* varieties (`Halebi`, `Tekin`, `Uzun`); cautious HIGH retained pending hydrolyzed bound-salicylate assays. |
| 4 | `artichoke` | Salicylate | MODERATE (sourced) | **Ben Salem et al. (2019)** (`PMC6556340` Table 1 Peak 1): `Salicylic acid-O-hexoside` identified in *Cynara scolymus* leaf extract. |
| 74 | `blackberry` | Salicylate | MODERATE (sourced) | **Kabbas Junior et al. (2023)** (`PMC10386244` Table 7): `0.2 ± 0.0 mg/100 g` salicylic acid in lyophilized blackberry seed extract (grape seed `ND`). |
| 549 | `Dark chocolate` | Oxalates | HIGH (open-access companion added) | **Costa-Bauza et al. (2018)** (`PMC6213556` Table 1, `n = 20`): dark chocolate significantly raised urinary oxalate vs baseline and chocolate powder (`p < 0.05`). |

---

## Pass 6 — IP-Hardening & Independent Primary-Literature Consolidation (`2026-12-08`)

**Key outcome:** Replaced all **12** Monash University App / serving-table references and removed all **102** SIGHI `0–3` compatibility-list extractions across the 200 public foods (all 4 languages: EN/FR/ES/DE) so the public dataset relies **exclusively** on peer-reviewed scientific literature, open national food composition tables, and EU regulations (`0` proprietary third-party app/list dependencies).

- **12 FODMAP/Sorbitol rows upgraded to peer-reviewed papers:** `almond` (`Fedewa & Rao 2014`, `Fanelli 2023`), `Almond Milk` (`Fedewa & Rao 2014`, `Tuck 2018`), `cashew nuts` (`Fanelli 2023` Table 5: `0.90%` raffinose + `0.28%` stachyose), `Coconut Milk` FODMAPs & Sorbitol (`Tuck 2018` `0.24 g/serve`, `Yao 2014`), `kimchi` (`Jung & Myung 2023`, `Jung 2011`, `Liljebo 2020`), `mustard` (`Chumpitazi 2018` `PMC6063767` FODMAP-free assay, `USDA FDC`), `Nutritional yeast` (`Tuck 2018` `0.01 g/serve`), `oat milk` (`Tuck 2018`, `Biesiekierski 2011`), `psyllium husk` (`Timm 2010`), `sauerkraut` (`Barrangou 2002`, `Liljebo 2020`), and `sourdough` (`Liljebo 2020` `3.20` vs `4.27 g/100 g` fructan, `Biesiekierski 2011`).
- **7 previously SIGHI-only `MODERATE` Histamine rows upgraded or honestly flagged:** `mushroom` & `porcini mushroom` (`Sánchez-Pérez 2018` `PMC6306728` Tables 1 & 4: fresh histamine `nd`, putrescine up to `156 mg/kg`, spermidine `9–155 mg/kg`), `Tofu` (`Sánchez-Pérez 2018` `n=6` fresh tofu histamine `nd`, putrescine `0.76`, cadaverine `0.67 mg/kg` vs fermented soy `>486 mg/kg` in `Sánchez-Pérez 2021`), `mustard` (`Ordóñez 2013` vinegar biogenic amines `23–1,445 µg/L` + `Sánchez-Pérez 2021`), while `raspberry`, `rhubarb`, and `buckwheat` cite `Sánchez-Pérez 2021` (`PMC8143338`) on unproven histamine-liberator / low-consensus status and are transparently marked `needs-source`.
- **Remaining 95 Histamine/Salicylate rows (`olive oil`, `butter`, `cinnamon`, `pear`, berries, and 86 other foods):** Stripped all proprietary `0-to-3` score extractions while preserving every independent peer-reviewed paper, EU regulation (`Reg. (EC) 2073/2005`), and analytical measurement (`pear` enriched with `Sánchez-Pérez 2018` Table 4 polyamines).



