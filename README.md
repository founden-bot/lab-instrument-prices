# Lab instrument prices: what public buyers paid

Makers of lab instruments rarely print a price. Public buyers have to publish what they paid. This dataset puts those purchases side by side: confocal microscopes, sequencers, mass spectrometers, freezers, centrifuges, autoclaves and more, by kind and by model.

**Records read: 2026-12-23** · 10,295 purchases · 112 kinds of instrument · 173 models

| File | What it holds |
|---|---|
| [`data/instrument-prices.csv`](data/instrument-prices.csv) / [`json`](data/instrument-prices.json) | One row per instrument or model, region and kind of record: number of records, lowest, lower quarter, middle, upper quarter and highest price |
| [`data/instrument-offers.csv`](data/instrument-offers.csv) / [`json`](data/instrument-offers.json) | How many offers European public buyers got, by kind of instrument and by country: open calls with one offer, two or three, four or more, and purchases without an open call |
| [`data/federal-spending.csv`](data/federal-spending.csv) / [`json`](data/federal-spending.json) | What US federal agencies bought each fiscal year: purchases and dollars in total, by quarter, by agency, by kind of instrument and by the listed company that made them |

## The middle price of each kind of instrument

The number of records is in brackets. An empty cell means fewer than 5. US prices are in dollars, European prices in euros. Where a kind is often cheaper than $20,000, single purchases of it are mostly missing from the records, so the table shows what each one cost when a buyer ordered several.

### Light microscopes

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Confocal microscope](https://labweave.co/labs/instruments/confocal-microscope) | $531,000 (74) | €445,000 (106) | $24,000 (188) |
| [Spinning disk confocal](https://labweave.co/labs/instruments/spinning-disk-confocal) | $597,000 (11) | €460,000 (28) | $27,000 (27) |
| [Two-photon microscope](https://labweave.co/labs/instruments/multiphoton-microscope) | $469,000 (15) | €550,000 (17) | $27,000 (15) |
| [Super-resolution microscope](https://labweave.co/labs/instruments/super-resolution-microscope) | $534,000 (14) | €557,000 (30) | $20,000 (17) |
| [Light sheet microscope](https://labweave.co/labs/instruments/light-sheet-microscope) | $424,000 (10) | €444,000 (19) | $34,500 (13) |
| [Slide scanner](https://labweave.co/labs/instruments/slide-scanner) | $208,000 (56) | €216,000 (16) | $19,400 (69) |
| [Fluorescence microscope](https://labweave.co/labs/instruments/fluorescence-microscope) | $51,400 (309) | €88,000 (35) | $15,100 (16) |
| [High-content imager](https://labweave.co/labs/instruments/high-content-imager) | $639,000 (14) | €420,000 (13) | $61,300 (25) |
| [Cell imaging reader](https://labweave.co/labs/instruments/cell-imaging-reader) | $94,500 (87) |  | $10,900 (19) |
| [Live-cell analyzer](https://labweave.co/labs/instruments/live-cell-analyzer) | $127,000 (33) | €265,000 (7) | $16,000 (73) |

### Electron microscopes

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Cryo-electron microscope](https://labweave.co/labs/instruments/cryo-electron-microscope) |  | €2,400,000 (7) | $197,000 (21) |
| [Transmission electron microscope](https://labweave.co/labs/instruments/transmission-electron-microscope) | $622,000 (13) | €723,000 (50) | $37,900 (62) |
| [Scanning electron microscope](https://labweave.co/labs/instruments/scanning-electron-microscope) | $285,000 (85) | €384,000 (130) | $24,100 (156) |
| [FIB-SEM](https://labweave.co/labs/instruments/fib-sem) |  | €1,260,000 (36) | $82,500 (24) |
| [Ultramicrotome](https://labweave.co/labs/instruments/ultramicrotome) | $66,200 (13) |  |  |
| [Plunge freezer](https://labweave.co/labs/instruments/plunge-freezer) | $62,200 (13) |  |  |

### Flow cytometers and cell sorters

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Flow cytometer](https://labweave.co/labs/instruments/flow-cytometer) | $146,000 (177) | €234,000 (63) | $22,200 (414) |
| [Cell sorter](https://labweave.co/labs/instruments/cell-sorter) | $283,000 (76) | €396,000 (59) | $29,300 (145) |
| [Imaging flow cytometer](https://labweave.co/labs/instruments/imaging-flow-cytometer) |  | €295,000 (7) | $36,500 (14) |

### Sequencers and genomics

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Short-read sequencer](https://labweave.co/labs/instruments/dna-sequencer) | $130,000 (301) | €552,000 (27) | $23,200 (420) |
| [Long-read sequencer](https://labweave.co/labs/instruments/long-read-sequencer) | $71,900 (76) | €420,000 (18) | $48,300 (56) |
| [Capillary sequencer](https://labweave.co/labs/instruments/capillary-sequencer) | $100,000 (53) | €159,000 (10) | $16,000 (76) |
| [Single-cell system](https://labweave.co/labs/instruments/single-cell-system) | $73,200 (60) |  | $15,000 (18) |
| [Spatial biology system](https://labweave.co/labs/instruments/spatial-biology-system) | $179,000 (36) | €352,000 (31) | $30,200 (24) |
| [Real-time PCR system](https://labweave.co/labs/instruments/qpcr-system) | $35,000 (444) | €45,500 (13) | $10,100 (79) |
| [Digital PCR system](https://labweave.co/labs/instruments/digital-pcr-system) | $65,600 (122) | €97,300 (9) | $18,100 (62) |
| [Automated DNA and RNA extractor](https://labweave.co/labs/instruments/nucleic-acid-extractor) | $52,300 (203) | €40,400 (6) | $10,700 (31) |
| [Microarray scanner](https://labweave.co/labs/instruments/microarray-scanner) | $180,000 (14) |  | $16,900 (29) |
| [DNA and RNA fragment analyzer](https://labweave.co/labs/instruments/nucleic-acid-analyzer) | $39,100 (178) | €63,600 (8) | $7,800 (15) |

### Mass spectrometers and chromatographs

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Orbitrap mass spectrometer](https://labweave.co/labs/instruments/orbitrap-mass-spectrometer) | $624,000 (49) | €624,000 (36) | $43,500 (70) |
| [Q-TOF mass spectrometer](https://labweave.co/labs/instruments/qtof-mass-spectrometer) | $474,000 (40) | €527,000 (57) | $44,300 (58) |
| [Triple quadrupole mass spectrometer](https://labweave.co/labs/instruments/triple-quadrupole-mass-spectrometer) | $392,000 (144) | €353,000 (146) | $31,100 (132) |
| [MALDI-TOF mass spectrometer](https://labweave.co/labs/instruments/maldi-tof-mass-spectrometer) | $241,000 (42) | €266,000 (37) | $28,000 (51) |
| [GC-MS system](https://labweave.co/labs/instruments/gc-ms) | $128,000 (216) | €201,000 (128) | $14,900 (110) |
| [ICP-MS system](https://labweave.co/labs/instruments/icp-ms) | $246,000 (73) | €256,000 (82) | $19,500 (101) |
| [ICP-OES system](https://labweave.co/labs/instruments/icp-oes) | $100,000 (65) | €87,200 (12) | $12,700 (54) |
| [Isotope ratio mass spectrometer](https://labweave.co/labs/instruments/isotope-ratio-mass-spectrometer) | $198,000 (16) | €338,000 (24) | $21,700 (12) |
| [Elemental analyzer](https://labweave.co/labs/instruments/elemental-analyzer) | $73,600 (82) | €80,500 (17) | $17,700 (6) |
| [HPLC system](https://labweave.co/labs/instruments/hplc-system) | $77,400 (227) | €69,200 (88) | $10,500 (82) |

### NMR, X-ray and biophysics

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [NMR spectrometer](https://labweave.co/labs/instruments/nmr-spectrometer) | $649,000 (20) | €531,000 (24) | $38,400 (44) |
| [Benchtop NMR](https://labweave.co/labs/instruments/benchtop-nmr) | $127,000 (19) | €114,000 (10) |  |
| [X-ray diffractometer](https://labweave.co/labs/instruments/x-ray-diffractometer) | $174,000 (41) | €322,000 (24) | $23,800 (54) |
| [SPR instrument](https://labweave.co/labs/instruments/spr-instrument) | $247,000 (20) | €272,000 (10) | $27,400 (29) |
| [Biolayer interferometer](https://labweave.co/labs/instruments/bli-instrument) | $265,000 (31) |  | $19,700 (19) |
| [Calorimeter (ITC and DSC)](https://labweave.co/labs/instruments/calorimeter) | $129,000 (13) |  |  |
| [Circular dichroism spectrometer](https://labweave.co/labs/instruments/circular-dichroism-spectrometer) | $129,000 (7) | €125,000 (8) |  |
| [EPR spectrometer](https://labweave.co/labs/instruments/epr-spectrometer) | $169,000 (6) | €129,000 (7) |  |
| [Particle size analyzer](https://labweave.co/labs/instruments/particle-size-analyzer) | $86,600 (96) | €76,200 (11) | $11,400 (14) |

### Surface and materials analysis

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [X-ray photoelectron spectrometer](https://labweave.co/labs/instruments/xps-instrument) | $879,000 (6) | €662,000 (19) | $41,500 (13) |
| [Atomic force microscope](https://labweave.co/labs/instruments/atomic-force-microscope) | $312,000 (15) | €299,000 (40) | $16,200 (10) |
| [Raman microscope](https://labweave.co/labs/instruments/raman-microscope) | $220,000 (23) | €255,000 (34) | $14,400 (12) |
| [FTIR spectrometer](https://labweave.co/labs/instruments/ftir-spectrometer) | $64,900 (102) | €138,000 (50) | $16,500 (30) |
| [X-ray fluorescence spectrometer](https://labweave.co/labs/instruments/x-ray-fluorescence-spectrometer) | $172,000 (40) | €233,000 (32) | $16,300 (20) |
| [UV-Vis spectrophotometer](https://labweave.co/labs/instruments/uv-vis-spectrophotometer) | $30,400 (45) | €28,500 (12) |  |
| [Spectrofluorometer](https://labweave.co/labs/instruments/spectrofluorometer) | $50,000 (19) | €77,300 (14) |  |
| [Thermal analyzer (DSC, TGA)](https://labweave.co/labs/instruments/thermal-analyzer) | $84,000 (75) | €141,000 (21) | $18,500 (14) |
| [Rheometer](https://labweave.co/labs/instruments/rheometer) | $82,600 (25) |  |  |
| [Mechanical testing machine](https://labweave.co/labs/instruments/mechanical-tester) | $162,000 (21) | €155,000 (5) | $8,080 (7) |
| [Optical profiler](https://labweave.co/labs/instruments/optical-profiler) | $149,000 (21) | €140,000 (5) |  |
| [Ellipsometer](https://labweave.co/labs/instruments/ellipsometer) | $163,000 (10) | €190,000 (7) |  |
| [Thin film deposition system](https://labweave.co/labs/instruments/thin-film-deposition-system) | $580,000 (15) |  |  |
| [Plasma etcher](https://labweave.co/labs/instruments/plasma-etcher) | $60,100 (5) |  | $36,900 (5) |
| [Lithography system](https://labweave.co/labs/instruments/lithography-system) | $715,000 (5) |  | $107,000 (7) |
| [X-ray microscope (micro-CT)](https://labweave.co/labs/instruments/micro-ct-scanner) | $1,230,000 (9) | €926,000 (9) | $60,900 (20) |

### Animal imaging

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Optical in vivo imager](https://labweave.co/labs/instruments/optical-in-vivo-imager) | $334,000 (13) |  | $19,200 (21) |
| [Preclinical ultrasound](https://labweave.co/labs/instruments/preclinical-ultrasound) | $250,000 (11) |  | $19,400 (17) |
| [Small animal irradiator](https://labweave.co/labs/instruments/small-animal-irradiator) | $155,000 (5) |  |  |

### Automation and assay instruments

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Liquid handling robot](https://labweave.co/labs/instruments/liquid-handling-robot) | $99,700 (180) | €258,000 (21) | $18,800 (136) |
| [Cell metabolism analyzer](https://labweave.co/labs/instruments/metabolic-analyzer) | $172,000 (36) | €290,000 (10) | $18,600 (55) |
| [Plate reader](https://labweave.co/labs/instruments/plate-reader) | $35,400 (473) | €45,100 (17) | $12,100 (80) |
| [Multiplex immunoassay reader](https://labweave.co/labs/instruments/multiplex-immunoassay-reader) | $64,900 (127) |  | $14,500 (42) |
| [Automated western blot system](https://labweave.co/labs/instruments/protein-analyzer) | $89,500 (6) |  | $13,200 (8) |
| [Gel and blot imager](https://labweave.co/labs/instruments/gel-and-blot-imager) | $37,400 (272) | €39,100 (5) | $7,860 (8) |
| [Laser microdissection system](https://labweave.co/labs/instruments/laser-microdissection-system) | $244,000 (5) | €250,000 (5) | $12,600 (9) |
| [Cryostat](https://labweave.co/labs/instruments/cryostat) | $37,900 (142) |  | $5,180 (8) |
| [Automated slide stainer](https://labweave.co/labs/instruments/slide-stainer) | $106,000 (76) | €112,000 (6) | $18,000 (58) |
| [Tissue processor](https://labweave.co/labs/instruments/tissue-processor) | $69,300 (114) |  | $15,600 (22) |
| [Bioreactor](https://labweave.co/labs/instruments/bioreactor) | $158,000 (35) |  |  |
| [Ultracentrifuge](https://labweave.co/labs/instruments/ultracentrifuge) | $58,800 (77) |  |  |
| [Freeze dryer](https://labweave.co/labs/instruments/freeze-dryer) | $30,100 (89) |  |  |

### Freezers, incubators and centrifuges

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Ultra-low (-80) freezer](https://labweave.co/labs/instruments/ultra-low-freezer) | $13,400 each (49 orders of several) |  |  |
| [Liquid nitrogen storage freezer](https://labweave.co/labs/instruments/cryogenic-storage-freezer) | $18,800 each (5 orders of several) |  |  |
| [CO2 incubator](https://labweave.co/labs/instruments/co2-incubator) | $10,800 each (14 orders of several) |  |  |
| [Shaking incubator](https://labweave.co/labs/instruments/shaking-incubator) | $16,700 each (9 orders of several) | €23,300 (5) |  |
| [Growth or climate chamber](https://labweave.co/labs/instruments/growth-chamber) | $15,100 each (41 orders of several) |  | $12,700 (5) |
| [Anaerobic or hypoxia chamber](https://labweave.co/labs/instruments/anaerobic-chamber) | $35,500 (19) |  | $12,000 (5) |
| [Centrifuge](https://labweave.co/labs/instruments/centrifuge) | $11,600 each (15 orders of several) |  | $2,600 (17) |

### Sterilizers, cabinets and washers

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Autoclave](https://labweave.co/labs/instruments/autoclave) | $47,000 (166) |  | $11,600 (76) |
| [Biosafety cabinet](https://labweave.co/labs/instruments/biosafety-cabinet) | $10,900 each (27 orders of several) |  |  |
| [Glove box](https://labweave.co/labs/instruments/glove-box) | $35,400 (42) |  |  |
| [Laboratory glassware washer](https://labweave.co/labs/instruments/glassware-washer) | $44,500 (42) |  |  |
| [Cage and rack washer](https://labweave.co/labs/instruments/cage-washer) | $226,000 (22) |  | $10,300 (18) |
| [Ventilated cage rack](https://labweave.co/labs/instruments/animal-cage-system) | $69,400 (34) |  |  |
| [Aquatic housing system](https://labweave.co/labs/instruments/aquatic-housing-system) | $50,000 (6) |  |  |
| [Lab water purification system](https://labweave.co/labs/instruments/water-purification-system) | $18,700 each (15 orders of several) |  | $6,890 (25) |

### Chemistry and sample preparation

| Instrument | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Gas chromatograph](https://labweave.co/labs/instruments/gas-chromatograph) | $55,100 (165) | €81,800 (36) | $13,200 (21) |
| [Ion chromatograph](https://labweave.co/labs/instruments/ion-chromatograph) | $89,300 (78) | €133,000 (15) | $12,800 (42) |
| [Protein purification system](https://labweave.co/labs/instruments/fplc-system) | $67,400 (146) | €82,400 (9) | $8,060 (38) |
| [Flash and preparative chromatography system](https://labweave.co/labs/instruments/flash-chromatography-system) | $37,400 (26) | €51,900 (8) |  |
| [Atomic absorption spectrometer](https://labweave.co/labs/instruments/atomic-absorption-spectrometer) | $46,300 (15) |  |  |
| [Mercury analyzer](https://labweave.co/labs/instruments/mercury-analyzer) | $44,400 (50) |  |  |
| [Total organic carbon analyzer](https://labweave.co/labs/instruments/toc-analyzer) | $44,700 (59) | €58,800 (6) | $7,670 (6) |
| [Nutrient and discrete analyzer](https://labweave.co/labs/instruments/nutrient-analyzer) | $61,900 (35) |  |  |
| [Microwave digestion system](https://labweave.co/labs/instruments/microwave-digester) | $44,200 (50) |  |  |
| [Solvent extraction system](https://labweave.co/labs/instruments/extraction-system) | $51,000 (21) |  |  |
| [Titrator](https://labweave.co/labs/instruments/titrator) | $50,100 (61) |  | $9,240 (5) |
| [Scintillation or gamma counter](https://labweave.co/labs/instruments/scintillation-counter) | $56,300 (46) | €107,000 (6) | $9,550 (10) |
| [DNA or peptide synthesizer](https://labweave.co/labs/instruments/dna-synthesizer) | $95,700 (15) |  | $11,000 (10) |
| [Tissue homogenizer](https://labweave.co/labs/instruments/tissue-homogenizer) | $32,100 (62) | €27,900 (5) | $17,300 (11) |
| [Laboratory oven](https://labweave.co/labs/instruments/lab-oven) | $19,900 each (5 orders of several) |  |  |
| [Laboratory gas generator](https://labweave.co/labs/instruments/gas-generator) | $21,500 each (7 orders of several) |  | $7,090 (34) |
| [Electrophysiology system](https://labweave.co/labs/instruments/electrophysiology-rig) | $60,900 (22) | €265,000 (5) |  |

## Models with the most purchases

| Model | United States | Europe | Service contract, a year (US) |
|---|---|---|---|
| [Bio-Rad CFX](https://labweave.co/labs/instruments/bio-rad-cfx) | $28,800 (156) |  |  |
| [ChemiDoc](https://labweave.co/labs/instruments/chemidoc) | $37,300 (125) |  |  |
| [Agilent TapeStation](https://labweave.co/labs/instruments/agilent-tapestation) | $39,300 (108) |  |  |
| [Cytiva AKTA](https://labweave.co/labs/instruments/cytiva-akta) | $68,100 (98) |  | $10,400 (25) |
| [BioTek Synergy](https://labweave.co/labs/instruments/biotek-synergy) | $33,400 (91) |  | $4,300 (7) |
| [QIAcube](https://labweave.co/labs/instruments/qiacube) | $36,100 (89) |  | $8,100 (11) |
| [MiSeq i100](https://labweave.co/labs/instruments/miseq-i100) | $114,000 (80) |  |  |
| [Thermo EVOS](https://labweave.co/labs/instruments/thermo-evos) | $35,000 (79) |  |  |
| [KingFisher](https://labweave.co/labs/instruments/kingfisher) | $64,700 (74) |  |  |
| [SpectraMax](https://labweave.co/labs/instruments/spectramax) | $48,600 (72) |  | $12,400 (26) |
| [Luminex 200](https://labweave.co/labs/instruments/luminex-200) | $65,400 (69) |  | $8,610 (12) |
| [BioTek Cytation](https://labweave.co/labs/instruments/biotek-cytation) | $99,900 (68) |  | $11,200 (16) |
| [Leica CM1950](https://labweave.co/labs/instruments/leica-cm1950) | $33,500 (68) |  |  |
| [QuantStudio 5](https://labweave.co/labs/instruments/quantstudio-5) | $45,200 (64) |  | $7,340 (7) |
| [NextSeq 2000](https://labweave.co/labs/instruments/nextseq-2000) | $249,000 (61) |  | $44,700 (92) |
| [Agilent GC-MS](https://labweave.co/labs/instruments/agilent-gc-ms) | $111,000 (61) |  | $11,400 (21) |
| [10x Chromium](https://labweave.co/labs/instruments/10x-chromium) | $74,400 (55) |  | $15,000 (18) |
| [MiSeq](https://labweave.co/labs/instruments/miseq) | $102,000 (54) |  | $14,100 (193) |
| [QIAcuity](https://labweave.co/labs/instruments/qiacuity) | $55,300 (46) |  |  |
| [LI-COR Odyssey](https://labweave.co/labs/instruments/li-cor-odyssey) | $56,100 (46) |  |  |
| [iBright](https://labweave.co/labs/instruments/ibright) | $33,800 (46) |  |  |
| [Sakura Tissue-Tek VIP](https://labweave.co/labs/instruments/sakura-tissue-tek-vip) | $66,700 (42) |  |  |
| [GridION](https://labweave.co/labs/instruments/gridion) | $71,000 (36) |  | $12,500 (12) |
| [Agilent Bioanalyzer](https://labweave.co/labs/instruments/agilent-bioanalyzer) | $26,400 (35) |  |  |
| [SCIEX 6500+](https://labweave.co/labs/instruments/sciex-6500-plus) | $398,000 (34) |  | $33,500 (34) |
| [Leica HistoCore PEARL](https://labweave.co/labs/instruments/leica-histocore-pearl) | $192,000 (34) |  | $24,600 (6) |
| [QuantStudio 7](https://labweave.co/labs/instruments/quantstudio-7) | $80,600 (31) |  | $12,400 (9) |
| [INTEGRA ASSIST PLUS](https://labweave.co/labs/instruments/integra-assist-plus) | $39,200 (30) |  | $16,500 (9) |
| [Bruker MALDI Biotyper](https://labweave.co/labs/instruments/bruker-maldi-biotyper) | $230,000 (28) |  | $25,300 (23) |
| [Octet](https://labweave.co/labs/instruments/octet) | $265,000 (28) |  | $19,700 (19) |
| [Incucyte](https://labweave.co/labs/instruments/incucyte) | $130,000 (28) |  | $16,000 (73) |
| [Nicolet iS50](https://labweave.co/labs/instruments/nicolet-is50) | $59,400 (28) |  | $12,700 (5) |
| [Leica CM3050 S](https://labweave.co/labs/instruments/leica-cm3050-s) | $57,700 (28) |  |  |
| [SeqStudio](https://labweave.co/labs/instruments/seqstudio) | $61,400 (27) |  |  |
| [EnVision](https://labweave.co/labs/instruments/envision) | $43,000 (27) |  | $15,500 (10) |
| [Applied Biosystems 7500](https://labweave.co/labs/instruments/applied-biosystems-7500) | $60,600 (26) |  | $12,500 (20) |
| [Waters ACQUITY](https://labweave.co/labs/instruments/waters-acquity) | $87,300 (26) |  | $12,800 (16) |
| [MESO QuickPlex SQ 120](https://labweave.co/labs/instruments/meso-quickplex-sq-120) | $64,000 (26) |  | $18,500 (16) |
| [iSeq 100](https://labweave.co/labs/instruments/iseq-100) | $22,300 (25) |  |  |
| [Bio-Rad QX200](https://labweave.co/labs/instruments/bio-rad-qx200) | $119,000 (25) |  | $17,900 (45) |

## How many companies bid

Of 1,442 open calls for lab instruments in Europe that led to a purchase, **934 got a single offer (65%)**. Another 249 instruments were bought without an open call. A call that nobody answered has no award, so it is not counted. [What this means for sellers and buyers](https://labweave.co/blog/sell-lab-equipment-to-universities).

| Country | Open calls | Got one offer |
|---|---|---|
| Poland | 226 | 86% |
| Romania | 32 | 78% |
| Czechia | 293 | 77% |
| Spain | 148 | 74% |
| Germany | 122 | 69% |
| Austria | 43 | 65% |
| Sweden | 40 | 65% |
| Italy | 86 | 64% |
| Belgium | 34 | 53% |
| Ireland | 51 | 35% |
| Hungary | 33 | 27% |
| France | 100 | 26% |
| Switzerland | 38 | 21% |

## What US federal agencies spend

| Fiscal year | Purchases | Dollars |
|---|---|---|
| 2020 | 1,216 | 144 million |
| 2021 | 1,210 | 152 million |
| 2022 | 1,098 | 122 million |
| 2023 | 1,121 | 161 million |
| 2024 | 956 | 133 million |
| 2025 | 673 | 87 million |
| 2026 | 916 | 139 million |

A fiscal year runs from October to September. The file also has each agency, kind of instrument and listed company. [The same numbers with the names behind them](https://labweave.co/labs/instruments/federal-spending).

## How it was made

- US purchases come from [USAspending.gov](https://www.usaspending.gov): federal contracts for laboratory and optical instruments from $20,000, and maintenance contracts from $10,000, since 2019. European purchases come from award notices with one lot on [Tenders Electronic Daily](https://ted.europa.eu), since 2024.
- An AI model read what each record says was bought. Every line it filed was read a second time, and a stronger model decided where the two readings differed. Some records were not read, and records that name no clear instrument are left out.
- A price is the contract's total divided by the number of instruments. It can include accessories, installation, training or service years. A service contract's price is its total divided by its years and instruments.
- In the files, rows named "price of a new one, each in orders of several" count only purchases of two or more. For cheap equipment they come closest to what one costs, because a single purchase under $20,000 is not in the records.
- Prices far from all others of their kind are left out: they are usually a part, a fleet or a slip in the record.
- Universities, hospitals and other bodies below central government in the EU have to publish a purchase only from €216,000 up, so many cheaper ones are missing from the European numbers.
- European amounts are converted to euros at the European Central Bank's rate of 2026-12-22. Dollars and euros are never mixed.

## Use it

- **You have a quote:** open your instrument on [Labweave](https://labweave.co/labs/instruments), type the amount and see how many buyers paid less. Every purchase leads to its official record.
- **You write a budget or a grant:** [what lab equipment costs](https://labweave.co/blog/lab-equipment-cost) explains what moves the price, and what the years after the purchase cost. [The price list for everyday equipment](https://labweave.co/blog/lab-equipment-price-list) adds up a first cell culture lab.
- **You sell or follow this market:** the site also reads who made each instrument. [Market shares by maker](https://labweave.co/labs/instruments/market) are there for each kind with enough purchases, and [this guide](https://labweave.co/blog/lab-instrument-market-share) says what stands out.
- **You may not need to own one:** each page lists the labs that have the instrument and take outside work.

A number that looks wrong is worth an issue here.

## Cite and license

Labweave. *Prices of laboratory instruments in public purchases, US and Europe* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25557229](https://doi.org/10.5281/zenodo.25557229)

The compiled data and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Labweave is not connected to the makers, the sellers or the buyers.
