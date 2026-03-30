![][image1]  
![][image2]

Based on the data provided, here are three charts illustrating the landscape of investors in the climate technology sector.

### **Key Insights**

* **Dominance of Debt and Credit Capital:** The most common investor types are **Private Debt / Credit Funds** (48) and **Specialized Lenders** (34). This suggests a strong ecosystem for non-dilutive and asset-based financing within this dataset.  
* **Sector Focus on Energy:** The **Energy & Grid** sector is the primary area of interest, with 95 investors indicating a preference for this vertical. Other significant sectors include **Infrastructure & Industry** (29) and **Transport & Mobility** (25).  
* **Geographic Concentration:** Investors are primarily concentrated in the **USA** (79) or operate with a **Global** mandate (78). **Europe** and **North America** also show strong representation.

### **Detailed Breakdown**

**Top Investor Types**

The dataset includes a diverse range of funding sources. The top 5 are:

1. **Private Debt / Credit Fund:** 48 investors (e.g., Arosa Capital Management, Ultra Capital, Enduring Planet).  
2. **Specialized Lender:** 34 investors (e.g., Lendistry, Tangible, Kineo Finance).  
3. **Private Equity (Buyout / Roll up):** 30 investors (e.g., Kineo Finance, Antin Infrastructure Partners, GIC).  
4. **CVC (Corporate VC):** 23 investors (e.g., Marubeni Ventures, Capricorn Investment Group, Equinor Ventures).  
5. **Bank / Institutional Lender:** 16 investors (e.g., SVB, BDC Capital, Banc of California).

   **Top Sectors by Investor Interest**

   Many investors target specific verticals. The top 5 sectors are:  
6. **Energy & Grid:** 95 investors.  
7. **All sectors:** 43 investors (generalist approach).  
8. **Infrastructure & Industry:** 29 investors.  
9. **Transport & Mobility:** 25 investors.  
10. **Waste Water & Remediation:** 15 investors.

    **Top Geographies**

    The primary regions where these investors are active include:  
11. **USA:** 79 investors.  
12. **Global:** 78 investors.  
13. **Europe:** 32 investors.  
14. **North America:** 30 investors.  
15. **Canada:** 16 investors.

    *Note: For analysis, "US" was merged into "USA" and "Transportation & Mobility" was merged into "Transport & Mobility" to ensure consistency.*

The user wants to generate a chart based on the provided data.

The data is from a Google Sheet named nocodb\_rows\_all.csv.

The columns available are:

* Investor (Company or Angel)  
* Investor Type  
* Description  
* Preference notes / Specialization  
* Structure  
* Stage  
* Tech stack  
* Min Check Size  
* Max Check Size  
* Sector / Vertical Industry  
* Geo  
* Id

The user's selection is just a single cell (A1), so I should use the full dataset.

I'll start by inspecting the data to see what kind of chart would be most insightful.

Possible charts:

* Count of investors by Investor Type.  
* Distribution of Min/Max Check Sizes (after cleaning).  
* Count of investors by Geo.  
* Count of investors by Sector.

Since many columns like 'Investor Type', 'Sector / Vertical Industry', and 'Geo' seem to contain comma-separated values (e.g., "B2:Investment Manager,Private Debt / Credit Fund,Early VC"), I'll need to handle that if I want to count occurrences accurately.

Let's start by loading the data and inspecting it.  
Show code  
Python  
`import pandas as pd`

`# Load the data`  
`file_path = 'nocodb_rows_all-nocodb_rows_all.csv-A1:L240-20260330060531.csv'`  
`df = pd.read_csv(file_path, header=None)`

`# Display the first few rows and info`  
`print(df.head())`  
`print(df.info())`

Code output  
                            `0                                                       1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      2                                                                                                                                                                                                                                                                                                                                                                                                                                                    3                                                                           4                              5                  6               7               8                                                                                                  9                     10    11`  
`0  Investor (Company or Angel)                                           Investor Type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            Description                                                                                                                                                                                                                                                                                                                                                                                                                    Preference notes / Specialization                                                                   Structure                          Stage         Tech stack  Min Check Size  Max Check Size                                                                         Sector / Vertical Industry                   Geo    Id`  
`1     Arosa Capital Management  Investment Manager,Private Debt / Credit Fund,Early VC                                                                                                                                                                                                                                                                                                                                                                                                                 Alternative investment firm founded in 2013 by Till Bechtolsheimer and Abraham Joseph, focused on energy and energy transition. Invests across asset classes and capital structures via four sub-portfolios: Opportunistic (public equities/commodities), Credit (fixed income across energy), Private Investment (private companies/assets), and Alternative Energy/Ventures (early-stage cleantech). ~$795M AUM. Venture portfolio includes climate tech investments in battery materials (ACT-ion, NanoGraf), carbon capture (Mantel), hydrogen (Ammobia), water infrastructure (NEER), surfactants (Sironix), and more. Team of ~10 with 6 partners. Offices in Miami Beach, Dallas, and New York.                                                                                                                                                                                                                                                                                                                                                                                                                                                  NaN                       Equity_TopCo-level,Debt_TopCo-level,Debt_Venture Debt  Seed,Series A,Series B,Growth                NaN             NaN             NaN                                  Energy & Grid,Infrastructure & Industry,Transportation & Mobility             US,Global  1101`  
`2                   BPI France                                           Asset Manager                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       Bpifrance is a sovereign wealth fund that is based in Paris, France. The firm offers financing, investment, and investment banking services to companies at every stage of their development and supports the growth of SMEs throughout France.   Bpifrance invests into innovation funds at any stage of maturity:\n\n• Acceleration: funds targeting start-ups at a very early stage (sometimes even at their inception)\n• Seed: funds targeting start-ups before their commercial proof of concept\n• Venture Capital: funds targeting early, mid and late stage start-ups\n• Growth Capital: funds targeting tech companies at their high-growth stage (build up, international expansion, etc.)                                                                      Grants       Seed,Seed through Growth  Hardware,Software             NaN             NaN                                                                          [Ag],Transport & Mobility                France   733`  
`3      Cool Climate Collective                                        Investor Network                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       Cool Climate Collective brings together investors and startups to increase the pace of scaling climate solutions                                                                                                                                                                                                                                                                                                                                                                                                                                                  NaN                                                          Equity_TopCo-level                           Seed                NaN             NaN             NaN                                                                                                NaN                   NaN   742`  
`4                    Lendistry                                      Specialized Lender  Small business lending - Loan amounts starting at $25,000 | Longer terms, up to 10 years.<br>Lendistry is a minority-led fintech and certified CDFI (Community Development Financial Institution) that provides specialized lending products for small businesses and underserved communities, with a focus on climate finance and clean energy transition. They have a dedicated climate division called Lendistry Green that supports small businesses in accessing capital for clean energy projects, energy efficiency upgrades, and climate resilience measures.<br><br>Focused on providing flexible financing solutions designed to fill critical timing gaps and loan sizes to support community-level and emerging company needs in the clean energy space. Specializes in helping small businesses access capital through the Greenhouse Gas Reduction Fund (GGRF) and other climate finance initiatives. Their Small Business Loan Fund provides loans ranging from $25k to $4 million with below-market rates and terms up to 5 years. Target businesses need 620+ credit score and 2+ years in business.                                                                                                                                                                                                                                                                                                                                                                                                                                                  NaN  Debt_Asset-Based Lending,Debt_Venture Debt,Concessionary / Blended Capital           Seed,Series A,Growth                NaN           25000           4e+06  Energy & Grid,Infrastructure & Industry,Built Environment & Real Estate,Transportation & Mobility  USA,San Francisco CA  1065`  
`<class 'pandas.core.frame.DataFrame'>`  
`RangeIndex: 240 entries, 0 to 239`  
`Data columns (total 12 columns):`  
 `#   Column  Non-Null Count  Dtype`   
`---  ------  --------------  -----`   
 `0   0       240 non-null    object`  
 `1   1       240 non-null    object`  
 `2   2       229 non-null    object`  
 `3   3       220 non-null    object`  
 `4   4       234 non-null    object`  
 `5   5       228 non-null    object`  
 `6   6       184 non-null    object`  
 `7   7       108 non-null    object`  
 `8   8       107 non-null    object`  
 `9   9       162 non-null    object`  
 `10  10      228 non-null    object`  
 `11  11      240 non-null    object`  
`dtypes: object(12)`  
`memory usage: 22.6+ KB`  
`None`

The data is loaded. I need to:

1. Set the first row as the header.  
2. Clean the data.  
3. Choose a chart.

A good chart would be "Number of Investors by Investor Type".

Since "Investor Type" can contain multiple values separated by commas, I'll need to split and explode them to get an accurate count.

Another interesting chart would be "Top Sectors by Number of Investors".

Similarly, "Sector / Vertical Industry" needs to be split and exploded.

Let's go with "Top 10 Investor Types" and "Top 10 Sectors". I'll create two separate charts.

Wait, I should check the 'Min Check Size' and 'Max Check Size' columns too. They seem to have some numeric values but are currently objects.

Let's try to visualize the distribution of "Investor Type" first.

Steps:

1. Load data, set header.  
2. Clean 'Investor Type' (split by comma, strip whitespace).  
3. Count occurrences.  
4. Plot Top 10\.

I'll also do the same for 'Sector / Vertical Industry'.

One more thing: the first row is the header. I'll drop it after setting it as the header.

Wait, I used header=None in pd.read\_csv, so row 0 is the header.

Let's refine the plan:

1. Set header and drop row 0\.  
2. Clean 'Investor Type' and 'Sector / Vertical Industry'.  
3. Create a bar chart for Top 10 Investor Types.  
4. Create a bar chart for Top 10 Sectors.

I will check the data for any sub-headers or totals. The df.info() showed 240 entries, which matches the range A1:L240. Row 0 is the header, so there are 239 data rows.

Let's look at the 'Investor Type' column (column index 1).

Example: "Investment Manager,Private Debt / Credit Fund,Early VC"

I'll split this by comma.

Wait, I should also check 'Geo' (column 10).

Let's start with 'Investor Type'.  
Show code  
Python  
`# Set header`  
`df.columns = df.iloc[0]`  
`df = df[1:].reset_index(drop=True)`

`# Clean Investor Type`  
`# Some values might be NaN`  
`investor_types = df['Investor Type'].dropna().str.split(',')`  
`# Flatten the list`  
`all_types = [item.strip() for sublist in investor_types for item in sublist]`  
`type_counts = pd.Series(all_types).value_counts().reset_index()`  
`type_counts.columns = ['Investor Type', 'Count']`

`# Clean Sector / Vertical Industry`  
`sector_data = df['Sector / Vertical Industry'].dropna().str.split(',')`  
`all_sectors = [item.strip() for sublist in sector_data for item in sublist]`  
`# Some sectors have brackets like [Ag], [Industrial]. Let's keep them as is or clean if needed.`  
`sector_counts = pd.Series(all_sectors).value_counts().reset_index()`  
`sector_counts.columns = ['Sector', 'Count']`

`print("Top Investor Types:")`  
`print(type_counts.head(10))`  
`print("\nTop Sectors:")`  
`print(sector_counts.head(10))`

Code output  
`Top Investor Types:`  
                       `Investor Type  Count`  
`0         Private Debt / Credit Fund     48`  
`1                 Specialized Lender     34`  
`2  Private Equity (Buyout / Roll up)     30`  
`3                 CVC (Corporate VC)     23`  
`4        Bank / Institutional Lender     16`  
`5                                Gov     15`  
`6                           Early VC     11`  
`7                      Family Office     11`  
`8                      Asset Manager     10`  
`9                               Bank     10`

`Top Sectors:`  
                            `Sector  Count`  
`0                    Energy & Grid     95`  
`1                      All sectors     43`  
`2        Infrastructure & Industry     29`  
`3             Transport & Mobility     16`  
`4        Waste Water & Remediation     15`  
`5  Built Environment & Real Estate     13`  
`6           AgTech Food & Forestry     13`  
`7        Transportation & Mobility      9`  
`8                    Manufacturing      9`  
`9                             [Ag]      5`

Okay, I have the counts. I'll create two charts:

1. Top 10 Investor Types.  
2. Top 10 Sectors.

I'll also check the 'Geo' column (column 10).

Wait, I should also check 'Min Check Size' and 'Max Check Size'. They are currently objects.

I'll try to convert them to numeric and see if I can plot a distribution or something.

Actually, 'Min Check Size' and 'Max Check Size' are often empty or have strings like "N/A" or "0.5M".

Let's stick to the categorical counts for now.

Wait, I should also check if 'Geo' is interesting.

Let's see the 'Geo' counts.  
Show code  
Python  
`# Clean Geo`  
`geo_data = df['Geo'].dropna().str.split(',')`  
`all_geos = [item.strip() for sublist in geo_data for item in sublist]`  
`geo_counts = pd.Series(all_geos).value_counts().reset_index()`  
`geo_counts.columns = ['Geo', 'Count']`

`print("\nTop Geos:")`  
`print(geo_counts.head(10))`

Code output  
`Top Geos:`  
             `Geo  Count`  
`0         Global     78`  
`1            USA     72`  
`2         Europe     32`  
`3  North America     30`  
`4         Canada     16`  
`5           Asia     13`  
`6             EU     13`  
`7             US      7`  
`8  South America      7`  
`9             UK      6`

Okay, I have 3 potential charts. I'll create them.

1. Top 10 Investor Types.  
2. Top 10 Sectors.  
3. Top 10 Geos.

Wait, I should also check if 'Min Check Size' and 'Max Check Size' can be cleaned.

They seem to have values like "5e+06", "2e+07", "0.5M", "650M".

I'll try to clean them and see if I can get a distribution of 'Min Check Size'.

Actually, I'll stick to the categorical ones as they are cleaner and more representative of the whole dataset (many missing values in check sizes).

Wait, the prompt asks for "a chart". I'll create 3 separate charts.

I'll use Altair.

Wait, I should check for any sub-headers or totals.

The df.info() showed 240 entries. Row 0 was header.

Let's check the last few rows.  
Show code  
Python  
`print(df.tail())`

Code output  
`0   Investor (Company or Angel)                      Investor Type                              Description                 Preference notes / Specialization                                                                     Structure                                             Stage         Tech stack Min Check Size Max Check Size            Sector / Vertical Industry                   Geo   Id`  
`234    UK Export Finance - UKEF                                Gov      UK government export finance agency   Supporting UK-linked climate projects globally.                                                                        Grants       FOAK (TRL 8),Repeat (TRL 9),Pilot (TRL 6-7)           Hardware            NaN            NaN                           All sectors                    UK  621`  
`235                       Vitol                 CVC (Corporate VC)        Energy focused strategic investor    $10-200M investments in energy infrastructure.                                       Equity_TopCo-level,Equity_Project-level                       Repeat (TRL 9),FOAK (TRL 8)           Hardware          1e+07          2e+08                         Energy & Grid                Global  627`  
`236                  Wavelength                           Early VC    Climate tech focused venture investor  $500K to $5M investments with hands-on approach.                                           Equity_TopCo-level,Debt_TopCo-level  Prototype (TRL 4-5),FOAK (TRL 8),Pilot (TRL 6-7)  Hardware,Software         500000          5e+06                           All sectors  Europe,North America  629`  
`237                     Wollemi  Private Equity (Buyout / Roll up)  Infrastructure and agriculture investor         $20M+ tickets across multiple structures.  Equity_TopCo-level,Equity_Project-level,Debt_Project-level / Project Finance                       FOAK (TRL 8),Repeat (TRL 9)           Hardware          2e+07            NaN  AgTech Food & Forestry,Energy & Grid                Global  631`  
`238                  World Bank                               Bank                  Global development bank          $10M-1B investments in climate projects.                  Grants,Debt_TopCo-level,Debt_Project-level / Project Finance                       FOAK (TRL 8),Repeat (TRL 9)           Hardware          1e+07          1e+09                         Energy & Grid                Global  632`

The tail looks fine. No obvious sub-headers or totals.

I'll create the 3 charts.

Wait, I should check if there are any duplicate values in 'Investor Type' after cleaning (e.g., 'Bank' and 'Bank / Institutional Lender').

Actually, 'Bank' and 'Bank / Institutional Lender' seem to be distinct in the counts (10 vs 16).

I'll keep them as they are.

I'll also check 'Sector'. 'Energy & Grid' has 95\. 'All sectors' has 43\.

'Transport & Mobility' (16) and 'Transportation & Mobility' (9) should probably be merged.

I'll do some basic cleaning.

Wait, I should also check 'Geo'. 'USA' (72) and 'US' (7) should be merged.

Cleaning:

* 'Investor Type': Strip whitespace.  
* 'Sector': Strip whitespace, merge 'Transportation & Mobility' into 'Transport & Mobility'.  
* 'Geo': Strip whitespace, merge 'US' into 'USA'.

Let's do this.  
Show code  
Python  
`import altair as alt`

`# Clean Investor Type`  
`investor_types = df['Investor Type'].dropna().str.split(',')`  
`all_types = [item.strip() for sublist in investor_types for item in sublist]`  
`type_counts = pd.Series(all_types).value_counts().reset_index()`  
`type_counts.columns = ['Investor Type', 'Count']`  
`top_10_types = type_counts.head(10)`

`# Clean Sector / Vertical Industry`  
`sector_data = df['Sector / Vertical Industry'].dropna().str.split(',')`  
`all_sectors = [item.strip() for sublist in sector_data for item in sublist]`  
`# Merge 'Transportation & Mobility' into 'Transport & Mobility'`  
`all_sectors = ['Transport & Mobility' if s == 'Transportation & Mobility' else s for s in all_sectors]`  
`sector_counts = pd.Series(all_sectors).value_counts().reset_index()`  
`sector_counts.columns = ['Sector', 'Count']`  
`top_10_sectors = sector_counts.head(10)`

`# Clean Geo`  
`geo_data = df['Geo'].dropna().str.split(',')`  
`all_geos = [item.strip() for sublist in geo_data for item in sublist]`  
`# Merge 'US' into 'USA'`  
`all_geos = ['USA' if g == 'US' else g for g in all_geos]`  
`geo_counts = pd.Series(all_geos).value_counts().reset_index()`  
`geo_counts.columns = ['Geo', 'Count']`  
`top_10_geos = geo_counts.head(10)`

`# Chart 1: Top 10 Investor Types`  
`chart1 = alt.Chart(top_10_types).mark_bar().encode(`  
    `x=alt.X('Count:Q', title='Number of Investors'),`  
    `y=alt.Y('Investor Type:N', sort='-x', title='Investor Type'),`  
    `color=alt.Color('Investor Type:N', legend=None)`  
`).properties(`  
    `title='Top 10 Investor Types',`  
    `width=600,`  
    `height=300`  
`)`  
`chart1.save('top_10_investor_types.json')`

`# Chart 2: Top 10 Sectors`  
`chart2 = alt.Chart(top_10_sectors).mark_bar().encode(`  
    `x=alt.X('Count:Q', title='Number of Investors'),`  
    `y=alt.Y('Sector:N', sort='-x', title='Sector'),`  
    `color=alt.Color('Sector:N', legend=None)`  
`).properties(`  
    `title='Top 10 Sectors by Investor Interest',`  
    `width=600,`  
    `height=300`  
`)`  
`chart2.save('top_10_sectors.json')`

`# Chart 3: Top 10 Geos`  
`chart3 = alt.Chart(top_10_geos).mark_bar().encode(`  
    `x=alt.X('Count:Q', title='Number of Investors'),`  
    `y=alt.Y('Geo:N', sort='-x', title='Geography'),`  
    `color=alt.Color('Geo:N', legend=None)`  
`).properties(`  
    `title='Top 10 Geographies for Investors',`  
    `width=600,`  
    `height=300`  
`)`  
`chart3.save('top_10_geos.json')`

I have generated three charts:

1. Top 10 Investor Types.  
2. Top 10 Sectors by Investor Interest.  
3. Top 10 Geographies for Investors.

I'll now provide the final response summarizing the findings and referencing the charts.

Key takeaways:

* **Private Debt / Credit Funds** and **Specialized Lenders** are the most common investor types in this dataset, indicating a strong presence of debt-focused capital for climate tech.  
* **Energy & Grid** is by far the most popular sector for investors, followed by generalists ("All sectors") and infrastructure.  
* **USA** and **Global** are the top geographies, with significant representation from Europe and North America.

I'll also list some examples as per the guidelines.

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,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>