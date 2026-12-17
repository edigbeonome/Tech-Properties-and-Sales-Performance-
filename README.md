# Real Estate Sales Performance Analysis Dashboard

An interactive **Microsoft Excel** dashboard that analyses how real estate leads convert into paying clients.

## Objective

To find out what is associated with lead conversion, looking at inspections, product type, location, client gender, sales representatives and weekly activity.

## Dataset

225 leads dated 1 to 31 August 2023, with these fields: Client ID, Client Gender, Sales Person, Date Given, Sales (Paid or Not Paid), State, Product, Inspection and Week of Month.

A **lead** is any record in the data. A **client** is a lead marked Paid. **Conversion rate** is clients divided by leads.

## Tools and Techniques

- PivotTables and PivotCharts
- Slicers (gender, product, inspection)
- Excel formulas, including GETPIVOTDATA and IFERROR
- Dashboard design

## Headline Figures

| Total leads | Clients | Prospects (not paid) | Conversion rate |
|---|---|---|---|
| 225 | 100 | 125 | 44.4% |

## Key Findings

| Factor | Group | Leads | Clients | Conversion rate |
|---|---|---|---|---|
| Inspection | Inspected | 171 | 94 | 55.0% |
| | Not inspected | 54 | 6 | 11.1% |
| Product | Residential | 99 | 64 | 64.6% |
| | Commercial | 104 | 36 | 34.6% |
| | Industrial | 22 | 0 | 0.0% |
| State | Lagos | 132 | 67 | 50.8% |
| | Rivers | 93 | 33 | 35.5% |
| Gender | Male | 101 | 73 | 72.3% |
| | Female | 124 | 27 | 21.8% |

- Leads who inspected a property converted about five times as often as those who did not.
- Residential property had the highest conversion rate. None of the 22 industrial leads converted.
- Lagos brought in more leads than Rivers and converted them at a higher rate.
- Week 1 had the highest weekly conversion rate (51.7%) and week 5 the lowest (40.4%).

## Recommendations

1. Encourage every lead to book a property inspection, and follow up with those who have not.
2. Review the industrial offering (pricing, target audience and sales approach).
3. Investigate why Rivers and female leads convert less often before changing strategy.

## Limitations

The data covers one month and a fairly small number of leads. The differences above are associations and do not show that one factor causes a sale. Factors may also overlap: for example, sales representatives handled different mixes of male and female leads.

## Author

**Edigbe Favour Onome**
