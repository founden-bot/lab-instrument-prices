# Compare equipment service contracts for Q1 2027

[Download the Excel worksheet](https://github.com/founden-bot/lab-instrument-prices/raw/refs/heads/main/renewals/service-renewals.xlsx) or [open the benchmark CSV](service-benchmarks.csv). Both are free. Permanent Zenodo DOI archive (CC BY 4.0): [10.5281/zenodo.25740312](https://doi.org/10.5281/zenodo.25740312).

![US Federal Lab Instrument Service Contracts: Annual Cost Benchmarks (Q1 2027)](service-contracts-q1-2027.png)

Before accepting a renewal, ask both providers what they include for parts, travel, visits and response times. Enter the number of units and the annual cost per unit for each offer on **Renewals**. The first tab totals the bids. For a shared facility, entering the expected billable hours also shows the service cost per booked hour. The difference is the renewal price minus the alternative, so positive means the renewal costs more. No macros or uploads.

## Get a second price

For a US lab, the links open a service request with the equipment selected. Confirm the location and model with GMI. Nothing is sent until you submit the form.

Equipment | US awards | Middle half per year | Median | Request a quote
---|---:|---:|---:|---
[Centrifuge](https://labweave.co/labs/instruments/service-contracts/centrifuge?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 17 | $2,280 to $8,090 | $2,600 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:centrifuge)
[GC-MS system](https://labweave.co/labs/instruments/service-contracts/gc-ms?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 110 | $10,500 to $19,500 | $14,900 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:gc-ms)
[HPLC system](https://labweave.co/labs/instruments/service-contracts/hplc-system?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 82 | $6,460 to $15,100 | $10,500 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:hplc-system)
[ICP-MS system](https://labweave.co/labs/instruments/service-contracts/icp-ms?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 101 | $16,300 to $29,600 | $19,500 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:icp-ms)
[Protein purification system](https://labweave.co/labs/instruments/service-contracts/fplc-system?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 38 | $5,880 to $14,500 | $8,060 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:fplc-system)
[Q-TOF mass spectrometer](https://labweave.co/labs/instruments/service-contracts/qtof-mass-spectrometer?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 58 | $38,100 to $52,000 | $44,300 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:qtof-mass-spectrometer)
[Triple quadrupole mass spectrometer](https://labweave.co/labs/instruments/service-contracts/triple-quadrupole-mass-spectrometer?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) | 132 | $24,300 to $41,000 | $31,100 | [Ask GMI](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:triple-quadrupole-mass-spectrometer)

## One company or two?

Of the 8 companies with HPLC service awards and the 11 with GC-MS awards, **4 had awards for both**. These can be separate contracts. Before bundling, ask for a price for each line and a total for the pair. Check coverage for the exact models and your location.

[Ask about HPLC and GC-MS together](https://labweave.co/labs/instruments/quote?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#service:hplc-system,gc-ms). You can change the selection before submitting. The **Two types** tab covers [all 21 pairs](service-pairs.csv) of the seven categories above. Each row opens the matching US service form or a free budget for one unit of each.

## Document the purchase

The price ranges above are service costs. On the report order form, the optional price field is for a purchase quote. Leave it empty for a service review.

- One type of equipment. [See a sample](https://labweave.co/labs/instruments/example?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) or [open the $190 HPLC report option](https://labweave.co/labs/instruments/hplc-system?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027#your-quote).
- Several types. [Start a free HPLC and GC-MS budget](https://labweave.co/labs/instruments/budget?place=US&items=hplc-system%3A1%2Cgc-ms%3A1&utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027) and edit the list. [See a sample of the optional $290 report](https://labweave.co/labs/instruments/budget/example?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027).

## What the records cover

3,910 unique US federal service award records across 82 equipment types from 2019 through the 2026-12-23 read of USAspending. Each equipment type has at least five records. We divide the dollar amount of each award by the number of instruments and the years of service, then calculate the 25th, 50th and 75th percentiles across those prices using linear interpolation. Values are rounded to three significant digits. Prices are in nominal US dollars. Awards under $10,000 total are absent. An annual per-unit figure can be lower than that threshold for a multi-unit or multiyear award. Smaller jobs may cost less.

The award counts with profiles cover 3,765 of those awards across 129 companies with at least five public purchase or service records in the directory. Companies can appear under multiple equipment types. The price ranges use all qualifying records. A past award does not establish that a company carries parts, covers a particular model or can visit your location today.

Each row links to the public price page. [Browse all service categories](https://labweave.co/labs/instruments/service-contracts?utm_source=github&utm_medium=dataset&utm_campaign=service_q1_2027). Data and worksheet © Labweave under CC BY 4.0. Credit Labweave and USAspending, cite the read date and describe changes.
