# India Elections 2024 – SQL Data Analysis

## 01. Analytical Objectives
Analyze large-scale multi-table election results across 543 parliamentary constituencies, 36 states/UTs, and 42 winning/listed parties to evaluate seat distribution, party and alliance performance (NDA, I.N.D.I.A, and OTHER), vote-channel breakdowns (EVM vs. postal votes), top vote-getters, constituency-level winners/runners-up, and state-level dynamics such as Maharashtra.

## 02.Project Overview

This project analyzes the **India Elections 2024** dataset using **SQL** to answer election-related analytical questions at the constituency, state, party, and alliance levels.

The project focuses on transforming raw election data into meaningful insights using SQL concepts such as:

- `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`
- Aggregate functions such as `COUNT()` and `SUM()`
- `CASE WHEN` statements
- `INNER JOIN`
- Filtering and ranking
- Calculated fields
- Candidate-level and constituency-level analysis
- Alliance-level classification and analysis

The analysis contains **16 business/election questions**, ranging from the total number of seats and alliance performance to candidate votes, constituency winners/runners-up, and state-level election statistics.

## 03.Key Questions Answered

1. What are the total number of seats in the election?
2. What is the total number of seats in each state?
3. What is the total number of seats won by the NDA Alliance?
4. What are the seats won by individual NDA alliance parties?
5. What is the total number of seats won by I.N.D.I.A Alliance parties?
6. What are the seats won by individual I.N.D.I.A Alliance parties?
7. How can parties be classified into NDA, I.N.D.I.A, and OTHER alliances?
8. What is the total number of seats won by each alliance?
9. What is the detailed breakdown of seats won by each alliance?
10. Who was the winning candidate, which party did they represent, how many votes did they receive, and what was their victory margin for a selected constituency?
11. What is the distribution of EVM votes versus postal votes for candidates in a selected constituency?
12. Which parties won the most seats in a selected state?
13. What is the state-wise breakdown of seats won by NDA, I.N.D.I.A, and OTHER?
14. Which candidates received the highest number of EVM votes across constituencies (Top 10)?
15. Which candidate won and which candidate was the runner-up in each constituency of a selected state?
16. For Maharashtra, what are the total seats, candidates, parties, total votes, EVM votes, and postal votes?

## 04.Dataset Description

The project uses five CSV files.

| Dataset | Rows | Columns | Description |
|---|---:|---:|---|
| `constituencywise_details.csv` | 8,902 | 8 | Candidate-level voting details for constituencies |
| `constituencywise_results.csv` | 543 | 8 | Winning candidate and constituency-level results |
| `partywise_results.csv` | 42 | 3 | Party-wise seats won |
| `states.csv` | 36 | 2 | State master/reference table |
| `statewise_results.csv` | 543 | 9 | State/constituency-level election results |

**Total records across the five source files:** 10,066 rows.

The analysis identifies **543 total parliamentary seats** in the election.

## 05.Data Dictionary

### 1. `constituencywise_details.csv`

| Column | Description |
|---|---|
| `S.N.` | Serial number of the candidate record |
| `Candidate` | Name of the candidate |
| `Party` | Political party represented by the candidate |
| `EVM Votes` | Votes received through EVMs |
| `Postal Votes` | Votes received through postal ballots |
| `Total Votes` | Total votes received by the candidate |
| `% of Votes` | Percentage of votes received |
| `Constituency ID` | Unique identifier for the constituency |

### 2. `constituencywise_results.csv`

| Column | Description |
|---|---|
| `S.No` | Serial number |
| `Parliament Constituency` | Parliamentary constituency identifier/name |
| `Constituency Name` | Name of the constituency |
| `Winning Candidate` | Candidate who won the constituency |
| `Total Votes` | Total votes received by the winning candidate |
| `Margin` | Victory margin |
| `Constituency ID` | Unique constituency identifier |
| `Party ID` | Identifier of the winning candidate's party |

### 3. `partywise_results.csv`

| Column | Description |
|---|---|
| `Party` | Political party name |
| `Won` | Number of seats won by the party |
| `Party ID` | Unique party identifier |

### 4. `states.csv`

| Column | Description |
|---|---|
| `State ID` | Unique state identifier |
| `State` | State/Union Territory name |

### 5. `statewise_results.csv`

| Column | Description |
|---|---|
| `Constituency` | Constituency reference |
| `Const. No.` | Constituency number |
| `Parliament Constituency` | Parliamentary constituency |
| `Leading Candidate` | Leading candidate |
| `Trailing Candidate` | Trailing candidate |
| `Margin` | Current/result margin |
| `Status` | Result/leading status |
| `State ID` | State identifier |
| `State` | State name |

## 06.Tools Used

| Tool | Purpose |
|---|---|
| **SQL (SQL Server / Query Editor)** | Multi-table joins, conditional aggregation, schema alteration/classification, CTEs, and window functions |
| **CSV** | Source data format |

## 07.Data Preparation
- Structured and linked five relational tables using keys such as `Parliament_Constituency`, `Constituency_ID`, `Party_ID`, and `State_ID`
- Standardized party alliance classification by adding a `party_alliance` column (`VARCHAR(50)`) to `partywise_results` and assigning parties into `NDA`, `I.N.D.I.A`, or `OTHER` (defaulting remaining records via `IS NULL` checks)
- Computed candidate total votes (`EVM_Votes + Postal_Votes`) and checked distinct seat counts (`COUNT(DISTINCT ...)`) to avoid duplicate counting across joins

## 08. Key Metrics

| Key Metric | Result |
|---|---:|
| Total Seats | 48 |
| Total Candidates | 1,114 |
| Total Parties | 7 |
| Total Votes | 57,179,133 |
| Total EVM Votes | 56,969,710 |
| Total Postal Votes | 209,423 |

## 09. Analysis Methodology
- **Macro & State Seat Mapping:** Aggregated 543 total seats and joined constituency, statewise, and state master tables to map seat counts by state
- **Alliance & Party Benchmarking:** Used `CASE WHEN` conditional sums and `GROUP BY` aggregations to compare seat totals and party rankings across NDA (292), I.N.D.I.A (234), and OTHER (17)
- **Constituency & Vote-Channel Inspection:** Joined candidate details with constituency and state tables to inspect vote margins, EVM vs. postal ballot splits, and top EVM vote counts
- **Ranking & State Deep-Dive:** Applied a CTE with `ROW_NUMBER() OVER (PARTITION BY Constituency_ID ORDER BY Total_Votes DESC)` to identify winners and runners-up, and ran a multi-join summary for Maharashtra (48 seats, 1,114 candidates, 57,179,133 total votes)

## 10. Key Queries / Techniques
- Multi-table `INNER JOIN` / `JOIN` across `constituencywise_results`, `constituencywise_details`, `statewise_results`, `states`, and `partywise_results`
- Conditional aggregation with `CASE WHEN` and `SUM()` for alliance seat counts and state-wise alliance matrices
- Schema updates with `ALTER TABLE ... ADD` and `UPDATE` for `party_alliance` grouping
- CTE + `ROW_NUMBER()` window function to rank candidates within each constituency for winner vs. runner-up extraction
- `TOP 10` filtering and `GROUP BY` / `ORDER BY` aggregations for candidate and state summaries

## 11.Key Insights

### 1. Overall Election

The analysis identifies **543 parliamentary seats** in the 2024 election.

### 2. Alliance Performance

The alliance classification produced the following seat distribution:

- **NDA – 292 seats**
- **I.N.D.I.A – 234 seats**
- **OTHER – 17 seats**

This shows that NDA had the largest seat share among the three alliance categories used in the analysis.

### 3. Leading Individual Parties

The party-level results show:

| Party | Seats Won |
|---|---:|
| Bharatiya Janata Party (BJP) | 240 |
| Indian National Congress (INC) | 99 |
| Samajwadi Party (SP) | 37 |
| All India Trinamool Congress (AITC) | 29 |
| Dravida Munnetra Kazhagam (DMK) | 22 |
| Telugu Desam (TDP) | 16 |
| Janata Dal (United) – JD(U) | 12 |

### 4. Candidate-Level Voting

The candidate-level dataset contains **8,902 records**, allowing analysis of EVM votes, postal votes, total votes and vote share at the candidate/constituency level.

The Top-10 EVM analysis identifies **RAKIBUL HUSSAIN** as having the highest EVM vote count in the supplied dataset, with **1,468,549 EVM votes**.

### 5. Maharashtra

The Maharashtra analysis covers **48 seats and 1,114 candidates**, with more than **57 million total votes** recorded across EVM and postal voting.

## 12.Dashboard
No standalone BI dashboard file (such as Power BI or Tableau) was included in this SQL-focused repository; outputs are structured via SQL result sets and documented query tables.

## 13.Analysis based Recommendations
- **Target High-Swing / Competitive Constituencies:** Pair winner vs. runner-up margin analysis with vote-channel splits (EVM vs. postal ballots) to prioritize voter outreach and campaign resources in closely contested seats i.e where win margin is small.
- **Segment State-Level Strategy by Alliance Share:** Use state-wise alliance seat breakdowns (`NDA` vs. `I.N.D.I.A` vs. `OTHER`) to tailor state-specific coalition and candidate strategies rather than relying one national approach
- **Audit Postal vs. EVM Turnout Gaps:** Track postal vote share alongside EVM totals across constituencies to identify administrative or demographic differences in ballot turnout
- **Watch top vote-getting candidates and major party strongholds to see where support is concentrated
