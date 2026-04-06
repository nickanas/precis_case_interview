# AI Assistant Chatlog

## Configuration
- **Agent**: Claude Opus 4.6 (Anthropic)
- **Interface**: Claude.ai web chat
- **Custom instructions / system prompts**: None. Default Claude configuration with no custom rules or skills.

## How AI Was Used

The AI assistant was used as a **collaborative analysis partner** throughout this case. 
The workflow followed a structured pattern: I would describe my analytical intent, 
write the code myself, and then use Claude to review my approach, debug issues, 
and deepen my understanding of concepts I was less familiar with.

### What was NOT outsourced to AI:
- All code was written by me and run locally in Jupyter
- Analytical decisions (which specifications to run, how to define clean windows) were mine
- Data exploration and discovery of key findings was driven by my own investigation
- Final interpretations and business recommendations are my own

## Conversation Transcript (Used Ctr+A to copy all chatlogs)
**User**

You are helping me complete a data science case interview for a digital marketing agency in. 

## Context A Scandinavian fashion brand ran a geo-lift experiment called "Drive to Store" to test whether additional online ad spend drives incremental in-store revenue across Swedish cities. 
- 20 cities total, split into treatment (10) and control (10) 
- Treatment cities: Goteborg, Uppsala, Vasteras, Orebro, Linkoping, Karlstad, Jonkoping, Sundsvall, Umea, Gavle
 - Control cities: Kungsbacka, Malmo, Lund, Helsingborg, Boras, Eskilstuna, Norrkoping, Halmstad, Vaxjo, Trollhattan 
- Baseline period: weeks 1-26 (Jan-Jun 2025), business as usual - Test period: weeks 27-34 (Jul-Aug 2025), Drive to Store launched in treatment cities only 
- Two datasets: daily revenue per city, and daily ad spend per city/campaign/adset

Please help me continue the analysis step by step, explaining your reasoning as we go. I am an MSc Applied Data Science student so I understand technical concepts but I am not yet familiar with causal inference methods like DiD and Synthetic Control — please explain them clearly as we work through them.

**Claude**

Apr 2
Great, Nickanas! This is a solid geo-lift experiment setup — exactly the kind of causal inference problem that comes up in digital marketing. Let me help you work through this systematically.

Before we dive into code, let me lay out the analytical framework and explain the key methods, then we'll build the analysis together.

The Core Question
Did the additional online ad spend in treatment cities cause incremental in-store revenue?

This is a causal question, not just a correlation question — which is why they designed an experiment.

Key Causal Inference Methods We'll Use
1. Difference-in-Differences (DiD)

The intuition is simple: you can't just compare treatment cities' revenue during the test period to their own baseline, because something else might have changed (seasonality, macro trends, etc.). And you can't just compare treatment to control during the test period, because they might have been different to begin with.

DiD solves this by taking two differences:

Difference 1: How did treatment cities change from baseline to test?
Difference 2: How did control cities change from baseline to test?
The DiD estimate = Difference 1 minus Difference 2
This removes both the pre-existing level differences between groups and any common time trends. The key assumption is parallel trends — that absent the treatment, both groups would have followed the same trajectory. We'll need to check this.

2. Synthetic Control (we may get to this)

Instead of using the raw control group, you construct a weighted combination of control cities that best mimics the treatment group's pre-treatment trajectory. This is more flexible but more complex — we'll start with DiD.

Analytical Roadmap
Here's how I'd structure this for a case interview:

Data exploration — understand the shape, quality, and patterns
Pre-treatment balance check — are treatment and control groups comparable?
Parallel trends check — the critical DiD assumption
DiD estimation — the core causal estimate
Ad spend analysis — connect spend to the revenue lift
ROI / iROAS calculation — the business bottom line
Do you have the datasets ready to upload, or should we start by setting up the analysis framework in code first? If you have the CSVs, go ahead and upload them and we'll jump straight into exploration.

**User**

I want to actualyl create a notebook with python code for and not receive everything from you. Give me a guide step by step how to do that

**Claude**

Apr 2
You're right — you should be building this yourself. Let me give you a roadmap of what to do at each step, so you can write the code and learn the methods as you go. I'll explain the what and why, and you write the how.

Step-by-step roadmap (you code it)
Step 1: Load & inspect the data

Load both CSVs with pandas. Parse dates. Check shapes, dtypes, nulls, unique values for every column. Get comfortable with what each row represents — revenue is one row per city per day, spend is one row per city per campaign per adset per day.

Step 2: Define your constants

Create lists for treatment cities and control cities. Define your cutoff date for baseline vs test period (the test starts around June 30 / Week 27). Add columns to both dataframes for group (treatment/control) and period (baseline/test).

Step 3: Explore the spend data — understand the campaign structure

This is where the case gets interesting. Ask yourself: which campaigns exist? When do they run? Which cities do they run in? Group the spend data by campaign and look at date ranges, city coverage, and total spend. You're looking for anything that breaks the "only DtS is different between groups" assumption.

Specifically, investigate: the Drive to Store campaign (treatment only, test only — good), the Mid-Season Sale campaign (when does it start? which cities? how is spend distributed?), and whether the always-on campaigns (Brand Search, Generic Search) stayed stable between baseline and test.

Step 4: Explore the revenue data — find anomalies

Aggregate revenue to the city-week level. Plot every treatment city's weekly revenue as its own line. Do the same for control cities. You're looking for anything weird — sudden drops, spikes, or changes that don't match the group pattern. Check for zero-revenue days in any city.

Step 5: Quantify the issues you found

Once you spot the anomalies (you will), quantify their impact. How much revenue was "lost" from the Uppsala issue? How much extra revenue did the Malmö sale spending generate? Put numbers on it — this is what makes your case interview presentation convincing.

Step 6: Parallel trends check

Aggregate to weekly average revenue per city, separately for treatment and control groups. Plot both lines on the same chart with a vertical line at the treatment start. The pre-treatment trends should move roughly in parallel (they can be at different levels, but they should move in the same direction week to week). This is your visual check for the DiD assumption.

Step 7: Run DiD — start simple, then build up

Start with the simplest possible DiD: just compute the four means (treatment-before, treatment-after, control-before, control-after) and take the double difference. Then move to a regression version using statsmodels: regress weekly revenue on treat, post, and treat × post — the interaction coefficient is your DiD estimate.

Run multiple specifications: (a) full period with all cities, (b) clean window weeks 27–30 only excluding Uppsala, (c) full period excluding Uppsala and controlling for Mid-Season Sale spend. Compare the results.

Step 8: Calculate iROAS

Take your DiD estimate (incremental revenue attributable to DtS) and divide by the total DtS spend (1,341,328 SEK). That's your incremental return on ad spend.

Step 9: Make presentation-ready visualizations

Create clean versions of your key plots: the parallel trends chart, a bar chart showing the DiD decomposition, a spend breakdown showing the Mid-Season Sale imbalance, and the Uppsala revenue gap.

Practical tips
For packages, you'll need pandas, matplotlib/seaborn, and statsmodels. For the regression DiD, look at statsmodels.formula.api.ols — it lets you write formulas like 'revenue ~ treat * post' which is very readable.

For your notebook structure, I'd suggest one notebook with clear markdown headers for each step, or separate notebooks if you prefer (01_exploration, 02_data_issues, 03_did_analysis, 04_visualizations).

When you get stuck or want me to check your work on a specific step, just share your code and I'll review it. Should we start with Step 1?

**User**

ok can I give you what I have untill now?

**Claude**

Apr 2
Yes, go ahead and share what you've got so far — paste the code or upload the notebook and I'll review it.

**User**

1775151807822_image.png
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

revenue_df = pd.read_csv('c:/Users/naili/Downloads/revenue.csv - revenue.csv')
spend_df = pd.read_csv('c:/Users/naili/Downloads/spend.csv - spend.csv')

revenue_df.head(20)


date    city    region    revenue_sek    transactions
0    2025-01-01    Boras    Vastra Gotaland    66866.93    99
1    2025-01-01    Eskilstuna    Sodermanland    64413.53    98
2    2025-01-01    Gavle    Gavleborg    69744.08    104
3    2025-01-01    Goteborg    Vastra Gotaland    232221.00    307
4    2025-01-01    Halmstad    Halland    56329.08    85
5    2025-01-01    Helsingborg    Skane    114007.83    154
6    2025-01-01    Jonkoping    Jonkoping    76195.33    107
7    2025-01-01    Karlstad    Varmland    63403.42    91
8    2025-01-01    Kungsbacka    Vastra Gotaland    64784.93    91
9    2025-01-01    Linkoping    Ostergotland    91413.02    129
10    2025-01-01    Lund    Skane    95397.57    130
11    2025-01-01    Malmo    Skane    143976.32    188
12    2025-01-01    Norrkoping    Ostergotland    75293.99    110
13    2025-01-01    Orebro    Orebro    88258.38    127
14    2025-01-01    Sundsvall    Vasternorrland    64582.65    97
15    2025-01-01    Trollhattan    Vastra Gotaland    50920.62    75
16    2025-01-01    Umea    Vasterbotten    64513.34    92
17    2025-01-01    Uppsala    Uppsala    116780.18    165
18    2025-01-01    Vasteras    Vastmanland    80621.46    117
19    2025-01-01    Vaxjo    Kronoberg    56796.98    85


print(f'The revenue df looks like {revenue_df.shape}')
print(f'\n Names of lists {revenue_df.columns.tolist()}')
print(f'\n Data types\n{revenue_df.dtypes}')
print(f'\nNull values\n{revenue_df.isnull().sum()}')
print(f'\n Dups {revenue_df.duplicated().sum()}')
print(f'\nBasic Descriptive stats\n{revenue_df.describe()}')

The revenue df looks like (4760, 5)

 Names of lists ['date', 'city', 'region', 'revenue_sek', 'transactions']

 Data types
date             object
city             object
region           object
revenue_sek     float64
transactions      int64
dtype: object

Null values
date            0
city            0
region          0
revenue_sek     0
transactions    0
dtype: int64

 Dups 0

Basic Descriptive stats
         revenue_sek  transactions
count    4760.000000   4760.000000
mean    88495.188882    124.166387
std     48771.017132     61.762630
min         0.000000      0.000000
25%     60194.717500     88.000000
50%     74212.285000    107.000000
75%     97088.915000    136.000000
max    364091.110000    484.000000

Interesting finding that the min of the revenue is 0. This is either an error in data entry or something happened. Maybe a closed store? Additionally date is an object

revenue_df['date'] = pd.to_datetime(revenue_df['date'])
revenue_df['week'] = revenue_df['date'].dt.isocalendar().week

#seperate in control and treatment groups to compare their revenue
treatment_cities = ['Goteborg', 'Uppsala', 'Vasteras', 'Orebro', 
                    'Linkoping', 'Karlstad', 'Jonkoping', 
                    'Sundsvall', 'Umea', 'Gavle'] 

revenue_df['group'] = revenue_df['city'].apply(lambda x: 'treatment' if x in treatment_cities else 'control')


revenue_by_city = revenue_df.groupby('city').agg({'revenue_sek':'sum'}).reset_index()
revenue_by_group = revenue_df.groupby(['group']).agg({'revenue_sek':'sum'}).reset_index()


fig, ax = plt.subplots(2,1, figsize = (8,9))

plt1 = ax[0].barh(revenue_by_city['city'],revenue_by_city['revenue_sek'])
plt1[3].set_color('Red')
ax[0].set_title('Revenue by city')
ax[0].set_xlabel('Revenue (SEK)')
ax[0].set_ylabel('City')

plt2 = ax[1].barh(revenue_by_group['group'], revenue_by_group['revenue_sek'], )
ax[1].set_title('Revenue by Group')
ax[1].set_xlabel('Revenue (SEK)')
ax[1].set_ylabel('Group')
plt.tight_layout()
plt.show()
Show more

**Claude**

Apr 2
Good start! You've got the basics covered — loading, inspecting, type conversion, group assignment, and a first visualization. Here's my feedback and what to do next.

What's working well:

Clean data inspection (shape, dtypes, nulls, duplicates, describe)
Good catch on the min revenue being 0
Group assignment logic is correct
The barh chart gives a nice overview of city sizes
Suggestions on what you have:

Your plot shows total revenue across all 34 weeks, which mixes baseline and test periods together. That's fine as a first look, but it doesn't tell you much about the treatment effect. You'll want to split by period soon.
Consider coloring all treatment cities in one color and control in another (not just Göteborg in red). That makes the group imbalance immediately visible.
Add a period column now — you'll need it for everything going forward:
python
revenue_df['period'] = np.where(revenue_df['week'] >= 27, 'test', 'baseline')
Your next step (Step 3): Explore the spend data the same way

Do the same inspection you did for revenue — shape, dtypes, nulls, describe. But then go deeper because spend has campaign and adset columns. The key questions to answer with your code:

What are the unique campaigns and adsets?
What is the date range for each campaign? (Use a groupby('campaign')['date'].agg(['min','max']))
Which cities does each campaign run in?
Which campaigns run only during the test period, and only in certain cities?
This is where you'll discover the campaign structure I outlined in the guide — and that discovery process is what you want to show in your notebook. Write a markdown cell before each code block explaining what you're investigating and why.

Once you've mapped out the campaigns, come back and show me what you found. The spend data is where the most important insights are hiding.

**User**

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

revenue_df = pd.read_csv('c:/Users/naili/Downloads/revenue.csv - revenue.csv')
spend_df = pd.read_csv('c:/Users/naili/Downloads/spend.csv - spend.csv')

revenue_df.head(20)

print(f'The revenue df looks like {revenue_df.shape}')
print(f'\n Names of lists {revenue_df.columns.tolist()}')
print(f'\n Data types\n{revenue_df.dtypes}')
print(f'\nNull values\n{revenue_df.isnull().sum()}')
print(f'\n Dups {revenue_df.duplicated().sum()}')
print(f'\nBasic Descriptive stats\n{revenue_df.describe()}')

revenue_df['date'] = pd.to_datetime(revenue_df['date'])
revenue_df['week'] = revenue_df['date'].dt.isocalendar().week

#seperate in control and treatment groups to compare their revenue
treatment_cities = ['Goteborg', 'Uppsala', 'Vasteras', 'Orebro', 
                    'Linkoping', 'Karlstad', 'Jonkoping', 
                    'Sundsvall', 'Umea', 'Gavle'] 

revenue_df['group'] = revenue_df['city'].apply(lambda x: 'treatment' if x in treatment_cities else 'control')


revenue_by_city = revenue_df.groupby('city').agg({'revenue_sek':'sum'}).reset_index()
revenue_by_group = revenue_df.groupby(['group']).agg({'revenue_sek':'sum'}).reset_index()


fig, ax = plt.subplots(2,1, figsize = (8,9))

plt1 = ax[0].barh(revenue_by_city['city'],revenue_by_city['revenue_sek'])
plt1[3].set_color('Red')
ax[0].set_title('Revenue by city')
ax[0].set_xlabel('Revenue (SEK)')
ax[0].set_ylabel('City')

plt2 = ax[1].barh(revenue_by_group['group'], revenue_by_group['revenue_sek'], )
ax[1].set_title('Revenue by Group')
ax[1].set_xlabel('Revenue (SEK)')
ax[1].set_ylabel('Group')
plt.tight_layout()
plt.show()

spend_df.head(15)
print(f'The spend df looks like {spend_df.shape}')
print(f'\n Names of lists {spend_df.columns.tolist()}')
print(f'\n Data types\n{spend_df.dtypes}')
print(f'\nNull values\n{spend_df.isnull().sum()}')
print(f'\n Dups {spend_df.duplicated().sum()}')
print(f'\nBasic Descriptive stats\n{spend_df.describe()}')

spend_df['date'] = pd.to_datetime(spend_df['date'])
spend_df['week'] = spend_df['date'].dt.isocalendar().week

spend_df['group'] = spend_df['city'].apply(lambda x: 'treatment' if x in treatment_cities else 'control')
spend_df

spend_df.groupby(['group','campaign']).agg({
    'spend_sek' : 'sum'
}).reset_index()

drive_to_store = spend_df[spend_df['campaign']=='Drive to Store']
print(drive_to_store.groupby('week').agg({
    'spend_sek':'sum'
}))
Now I was considering merging and examining all together?

**Claude**

Show more
Apr 2
Good progress! You've found the key facts — Drive to Store only runs in treatment cities, and you can see its weekly spend. Before merging though, there are a few more things to investigate in the spend data that will be critical for your analysis.

What you should do before merging:

First, check the date range per campaign — not just which group spends what, but when each campaign starts and ends:

Second, investigate which cities each campaign runs in. You already know DtS is treatment-only, but check the Mid-Season Sale:

Third, check the Mid-Season Sale spend distribution by city — this is where the biggest confounder hides:

Fourth, check whether the always-on campaigns (Brand Search, Generic Search) stayed stable between baseline and test. This confirms the experiment wasn't contaminated by spend changes in those campaigns:

Then we can talk about how to merge. The merge itself needs thought because revenue is at the city-day level but spend is at the city-day-campaign-adset level, so you'll need to aggregate spend to city-day first. Go ahead and run those four checks and share what you find.

**User**

I am not sure how this impacts me that I care about Drive to Store campaign, if the mid season has over spend?

**Claude**

Apr 2
Great question — this is actually the core insight of the whole case. Let me explain.

The problem is about how you measure the treatment effect.

Your DiD compares total in-store revenue between treatment and control cities, before and after the campaign launch. You're not comparing campaign-level revenue (you can't — the brief says in-store revenue can't be attributed to specific campaigns). You're comparing all revenue in city X vs all revenue in city Y.

So here's what happens: during the test period, control cities — especially Malmö — get a massive injection of Mid-Season Sale ad spend that treatment cities don't get at the same scale. That sale spend drives extra foot traffic and extra in-store revenue in control cities. When you then compare treatment vs control revenue, the control group looks like it's doing better than it "naturally" would have — not because DtS failed, but because control cities got an unplanned revenue boost from the sale.

Think of it this way. The DiD logic is: "whatever changed in control cities represents what would have happened to treatment cities without the DtS campaign." But if control cities got a separate revenue boost from the Mid-Season Sale that treatment cities didn't equally receive, then the control group is no longer a clean counterfactual. It's been contaminated.

In numbers: Malmö alone received 477k SEK in sale spend and its daily revenue nearly doubled (138k → 303k) during that period. That extra revenue gets attributed to the "control group doing well," which makes it look like DtS didn't create any lift — when actually you're comparing DtS treatment cities against sale-boosted control cities.

What you should do about it:

You have a few options. The cleanest is to run your DiD on weeks 27–30 only (before the Mid-Season Sale starts on July 30), so you get a clean comparison window. Alternatively, you can run the full period but control for Mid-Season Sale spend as a variable in your regression. Either way, you need to flag this in your presentation as the main reason the initial result looked negative.

Does that make sense? Go run those spend checks and see the Malmö numbers for yourself — it'll click when you see the data.

**User**

drive_to_store = spend_df[spend_df['campaign']=='Drive to Store']
print(drive_to_store.groupby('week').agg({
    'spend_sek':'sum'
}))

brand_search = spend_df[spend_df['campaign'] == 'Brand Search']

print(f"\n Brand Search campagin took place \n{brand_search.groupby('week').agg({'spend_sek':'sum'})}")

generic_search = spend_df[spend_df['campaign']== 'Generic Serach']
print(f"\n Generic Search Took place \n {generic_search.groupby('week').agg({'spend_sek':'sum'})}")

mid_season_sale = spend_df[spend_df['campaign'] == 'Mid-Season Sale']
print(f"\n Mid Season Sale took place \n {mid_season_sale.groupby('week').agg({'spend_sek':'sum'})}")

      spend_sek
week           
27    105153.15
28    152185.38
29    153956.23
30    164057.63
31    167081.67
32    175787.91
33    181718.77
34    188786.77
35     52600.27

 Brand Search campagin took place 
      spend_sek
week           
1     301148.20
2     401555.48
3     391571.42
4     397489.04
5     402654.03
6     391605.64
7     395612.89
8     390964.86
9     387067.54
10    388047.89
11    392049.05
12    390163.66
13    386401.43
14    394783.53
15    385299.34
16    383806.83
17    382532.65
18    390000.27
19    386054.97
20    392221.78
21    388810.64
22    390039.77
23    389019.07
24    393413.84
25    390464.39
26    390444.22
27    388851.08
28    396527.58
29    399267.86
30    399928.64
31    397973.29
32    401792.97
33    401999.16
34    403978.73
35    111104.96

 Generic Search Took place 
 Empty DataFrame
Columns: [spend_sek]
Index: []

 Mid Season Sale took place 
       spend_sek
week           
31    210903.03
32    284077.68
33    283026.60
34    285256.92
35     76896.21

why is generic searck empy?
Show more

**Claude**

Apr 2
You have a typo — look at your filter:

python
generic_search = spend_df[spend_df['campaign']== 'Generic Serach']
That says "Serach" instead of "Search". Fix the spelling and it'll work.

Also, good — you can already see some important patterns from what you've printed. Brand Search runs all 34 weeks with very stable spend (~390k/week). Mid-Season Sale only appears in weeks 31–35. Drive to Store runs weeks 27–35.

After you fix the typo and confirm Generic Search also runs all 34 weeks, your next step is the one I mentioned: check which cities the Mid-Season Sale runs in, and how spend is distributed across cities. That's where the confounder lives:

python
mid_season_sale.groupby(['city', 'group'])['spend_sek'].sum().sort_values(ascending=False)
Also check:

python
# Which cities are in Mid-Season Sale?
print(sorted(mid_season_sale['city'].unique()))
print(f"Number of cities: {mid_season_sale['city'].nunique()}")
Compare that list against your 20 cities — is anyone missing?

**User**

precis_case_interview.ipynb
ipynb

this is what i have done by now

**Claude**

Apr 2

Read the full notebook contents
Read the full notebook contents
Good work so far, Nickanas. You've covered a lot of ground. Here's where you stand and what to do next.

What you've done well:

Clean data inspection on both dataframes
Found the Uppsala zero-revenue anomaly and documented it
Mapped out all four campaigns, their timelines, and city coverage
Spotted that Kungsbacka is missing from Mid-Season Sale
Noted the Malmö overspend
Checked always-on campaign stability
Issues to fix:

Your merge in Cell 30 is wrong. You're merging on date alone, which creates a massive cross-join (every city in revenue gets matched with every city in spend for that date). You need to aggregate spend to city-day level first, then merge on both date and city:
python
# Aggregate spend to city-day level
spend_daily = spend_df.groupby(['date', 'city'])['spend_sek'].sum().reset_index()
spend_daily.rename(columns={'spend_sek': 'total_spend'}, inplace=True)

# Merge on BOTH date and city
df = revenue_df.merge(spend_daily, on=['date', 'city'], how='left')
Add a period column to your revenue_df too — you added it to spend_df but not revenue_df. You'll need it for the DiD.
Your next step: the parallel trends plot

This is the most important visualization in your entire analysis. Before you run any DiD, you need to show that treatment and control groups were trending similarly before the intervention. Here's what to build:

Aggregate revenue to weekly average per city for each group
Plot treatment and control as two lines over weeks 1–34
Add a vertical line at week 27 (treatment start)
Optionally add a second vertical line at week 31 (Mid-Season Sale start)
This is the chart that tells your whole story visually. Give it a try and show me what you get.

**User**

How can I add those in my code?

**Claude**

10:47 AM
You already found the zero-revenue days in Cell 11. Now you just need to quantify the impact. Add these calculations after that cell:

For the revenue loss estimate:

python
# What does Uppsala normally earn per day? Use baseline average
uppsala_baseline = revenue_df[
    (revenue_df['city'] == 'Uppsala') & 
    (revenue_df['week'] < 27)
]['revenue_sek'].mean()

print(f"Uppsala avg daily revenue (baseline): {uppsala_baseline:,.0f} SEK")
print(f"Estimated revenue lost (10 days): {uppsala_baseline * 10:,.0f} SEK")
For the wasted ad spend:

python
# Spend in Uppsala during the closure (Aug 4-13)
uppsala_wasted = spend_df[
    (spend_df['city'] == 'Uppsala') & 
    (spend_df['date'] >= '2025-08-04') & 
    (spend_df['date'] <= '2025-08-13')
]['spend_sek'].sum()

print(f"Ad spend during Uppsala closure: {uppsala_wasted:,.0f} SEK")
For the Malmö impact, same logic:

python
# Malmö revenue before vs during mid-season sale
malmo_pre_sale = revenue_df[
    (revenue_df['city'] == 'Malmo') & 
    (revenue_df['date'] >= '2025-06-30') & 
    (revenue_df['date'] < '2025-07-30')
]['revenue_sek'].mean()

malmo_during_sale = revenue_df[
    (revenue_df['city'] == 'Malmo') & 
    (revenue_df['date'] >= '2025-07-30')
]['revenue_sek'].mean()

print(f"Malmö avg daily revenue pre-sale: {malmo_pre_sale:,.0f} SEK")
print(f"Malmö avg daily revenue during sale: {malmo_during_sale:,.0f} SEK")
print(f"Increase: {((malmo_during_sale / malmo_pre_sale) - 1) * 100:.0f}%")

print(f"Estimated revenue lost (10 days): {uppsala_baseline * 10:,.0f} SEK")

**User**

Why do we do that since it is in baseline and the 10 days are in week test

**Claude**

10:54 AM
You're right to question that. We use the baseline average as a proxy for what Uppsala would have earned during those 10 days if the store had been open. Since we don't know the "true" test-period revenue for a closed store, the baseline daily average is our best estimate of the missing revenue.

You could make it more precise by using the weeks just before the closure instead — for example, Uppsala's average daily revenue in weeks 27–31 (the test period before the closure). That would account for any seasonality difference between baseline and test:

python
uppsala_test_before_closure = revenue_df[
    (revenue_df['city'] == 'Uppsala') & 
    (revenue_df['week'] >= 27) & 
    (revenue_df['date'] < '2025-08-04')
]['revenue_sek'].mean()

print(f"Uppsala avg daily revenue (test, pre-closure): {uppsala_test_before_closure:,.0f} SEK")
print(f"Estimated revenue lost (10 days): {uppsala_test_before_closure * 10:,.0f} SEK")
Either approach is a reasonable estimate. Pick whichever you think is more defensible and add a markdown cell explaining your choice.

Now go build that parallel trends plot!

#Uppsala's average cost for 10 days of test period Drive to store excluding the 10 days that it was closed. What could it look like

uppsala_test_without_closure = revenue_df[
    (revenue_df['city'] == 'Uppsala') & 
    (revenue_df['week'] >= 27) & 
    (revenue_df['revenue_sek'] != 0)
]['revenue_sek'].mean()

print(f"Uppsala avg daily revenue (test, pre-closure): {uppsala_test_without_closure:,.0f} SEK")
print(f"Estimated revenue lost (10 days): {uppsala_test_without_closure * 10:,.0f} SEK")

**User**

what about this?
Show more

**Claude**

11:05 AM
That works well — arguably better than my version since it uses all the non-zero test-period days (both before and after the closure), giving you a larger sample. The logic is sound: "what did Uppsala earn on days it was actually open during the test period?"

One small note: filtering on revenue_sek != 0 is fine here because you already confirmed all the zeros are from that specific 10-day closure. But if you want to be extra precise in your notebook, you could filter on the actual dates instead:

python
(revenue_df['date'] < '2025-08-04') | (revenue_df['date'] > '2025-08-13')
Either way the numbers will be nearly identical. Go with yours — it's clean and defensible. Add a markdown cell explaining your reasoning, then move on to the Malmö quantification and the parallel trends plot.

**User**

Ad spend during Uppsala closure: 122,191 SEK
Uppsala avg daily revenue (test, pre-closure): 107,625 SEK Estimated revenue lost (10 days): 1,076,248 SEK

**Claude**

11:07 AM
Those numbers tell a clear story: 1.08M SEK of revenue lost from the treatment group due to a store closure that has nothing to do with the DtS campaign, plus 122k SEK of ad spend completely wasted on a closed store.

For context, the total DtS spend across all 10 treatment cities was 1.34M SEK — so the Uppsala closure alone wiped out almost an entire campaign's worth of revenue from the treatment group total.

Now do the same quantification for Malmö, then build the parallel trends plot. That's where everything comes together visually.

#spend in uppsala during the closure Aug 4-13 to see how much they wasted
uppsala_wasted = spend_df[
    (spend_df['city'] == 'Uppsala') & 
    (spend_df['date'] >= '2025-08-04') & 
    (spend_df['date'] <= '2025-08-13') &
    (spend_df['campaign'] == 'Drive to Store')
]['spend_sek'].sum()

print(f"Ad spend during Uppsala closure for Drive to Store: {uppsala_wasted:,.0f} SEK")

uppsala_wasted_total = spend_df[
    (spend_df['city'] == 'Uppsala') & 
    (spend_df['date'] >= '2025-08-04') & 
    (spend_df['date'] <= '2025-08-13')]['spend_sek'].sum()

print(f"Ad spend during Uppsala closure: {uppsala_wasted_total} SEK")

**User**
Ad spend during Uppsala closure for Drive to Store: 27,470 SEK
Ad spend during Uppsala closure: 122190.65 SEK

**Claude**

11:21 AM
Yes, this is great — you're breaking it down nicely. The 27k wasted on DtS specifically is a useful number, but the 122k total wasted is also worth showing because all ad spend was pointless during a store closure in a "Drive to Store" context.

Good thinking to separate DtS spend from total spend. In your presentation you can say something like: "During the 10-day Uppsala closure, 122k SEK of total ad spend was wasted — including 27k of DtS spend — while the treatment group lost an estimated 1.08M SEK in revenue that had nothing to do with the campaign."

Now do the Malmö quantification and then the parallel trends plot. You're building a solid evidence base — just keep moving forward.

**User**

Now do the Malmö quantification remind me again

**Claude**

11:23 AM
You want to show that Malmö (control city) got a huge boost from the Mid-Season Sale that inflated the control group's revenue. Calculate:

python
# Malmö daily revenue: early test (before sale) vs during sale
malmo_pre_sale = revenue_df[
    (revenue_df['city'] == 'Malmo') & 
    (revenue_df['date'] >= '2025-06-30') & 
    (revenue_df['date'] < '2025-07-30')
]['revenue_sek'].mean()

malmo_during_sale = revenue_df[
    (revenue_df['city'] == 'Malmo') & 
    (revenue_df['date'] >= '2025-07-30')
]['revenue_sek'].mean()

print(f"Malmö avg daily revenue pre-sale: {malmo_pre_sale:,.0f} SEK")
print(f"Malmö avg daily revenue during sale: {malmo_during_sale:,.0f} SEK")
print(f"Increase: {((malmo_during_sale / malmo_pre_sale) - 1) * 100:.0f}%")
Then show how Malmö's sale spend compares to other cities:

python
mid_season_sale.groupby(['city', 'group'])['spend_sek'].sum().sort_values(ascending=False).head(5)
The point you're building: Malmö received ~5× more sale spend than any other city, its revenue roughly doubled, and since it's a control city, this makes the control group look artificially strong during the test period.

**User**

Malmö avg daily revenue pre-sale: 138,263 SEK Malmö avg daily revenue during sale: 303,442 SEK Increase: 119%

**Claude**

12:09 PM
That's a massive number — Malmö's revenue more than doubled during the sale period. And this is a control city, so all that extra revenue makes the control group look better, which makes the DtS treatment look worse by comparison.

Worth noting: the next-highest Mid-Season Sale spend was Göteborg at ~93k SEK (a treatment city), while Malmö got 477k SEK. So this isn't a "the sale boosted all cities equally" situation — Malmö got special treatment.

You now have your three quantified findings:

Uppsala closure: 1.08M SEK revenue lost from treatment group, 122k SEK ad spend wasted
Malmö sale boost: 119% revenue increase from disproportionate sale spend (477k vs ~30k for typical cities), inflating control group
Kungsbacka: excluded from Mid-Season Sale entirely (minor, but worth noting)
Now build the parallel trends plot — this is your most important visualization. It will show everything at once: the pre-treatment parallel movement, the divergence after week 27, the control group surge at week 31 when the sale kicks in, and the treatment dip at week 32 from Uppsala. Give it a try.

**User**

ok

**Claude**

12:21 PM
Go for it — weekly average revenue per city, one line for treatment, one for control, vertical line at week 27. Show me what you get.

**User**

weekly_average_rev = df.groupby(['week','city','group']).agg({'revenue_sek':'mean'})

**Claude**

12:33 PM
Close, but you want to aggregate differently. You need the weekly total per city first (sum the daily revenue within each week), then average across cities within each group. Also use revenue_df not df (your merge was broken, remember):

python
# Step 1: weekly total revenue per city
weekly_city = revenue_df.groupby(['week', 'city', 'group'])['revenue_sek'].sum().reset_index()

# Step 2: average across cities within each group
weekly_group = weekly_city.groupby(['week', 'group'])['revenue_sek'].mean().reset_index()
Then pivot and plot:

python
weekly_pivot = weekly_group.pivot(index='week', columns='group', values='revenue_sek')
weekly_pivot.plot(figsize=(12, 5))
plt.axvline(x=27, color='red', linestyle='--', label='DtS starts')
plt.title('Weekly Avg Revenue per
Claude's response was interrupted
cntrl = weekly_group[weekly_group['group'] == 'control']
trt = weekly_group[weekly_group['group'] == 'treatment']

**User**

fig,ax = plt.subplots(figsize=(8,4))

line1 = ax.plot(trt, weekly_group['revenue_sek'])

cant something like this work?

**Claude**

12:37 PM
You're on the right track but the filtering is a bit off. When you plot, you need to specify x and y explicitly from each filtered dataframe:

python
fig, ax = plt.subplots(figsize=(12, 5))

ax.plot(cntrl['week'], cntrl['revenue_sek'], label='Control')
ax.plot(trt['week'], trt['revenue_sek'], label='Treatment')
ax.axvline(x=27, color='red', linestyle='--', label='DtS starts')
ax.legend()
ax.set_xlabel('Week')
ax.set_ylabel('Avg Weekly Revenue per City (SEK)')
ax.set_title('Parallel Trends: Treatment vs Control')
plt.show()
Try that and show me the result.

**User**

1775213014439_image.png

**Claude**

12:43 PM
This is excellent — you can already see the whole story in one chart. Let me walk you through what to point out:

Pre-treatment (weeks 1–26): The two lines move in parallel at different levels. Treatment is consistently ~100k higher, but the shape is similar. This supports the parallel trends assumption for DiD.

Weeks 27–30 (DtS starts, before Mid-Season Sale): Treatment stays above control, the gap looks roughly maintained or even slightly widened. This is your clean window.

Week 31 onward (Mid-Season Sale kicks in): The control line suddenly surges upward — that's the Malmö sale spend effect boosting control group revenue.

Week 32: Treatment dips while control spikes — that's Uppsala's closure dragging treatment down at the same time Malmö is pushing control up. This is the moment that makes the naive analysis look negative.

Week 35: Both drop because it's a partial week (only a few days of data).

Two things to improve on this chart for your presentation: add a second vertical line at week 31 labeled "Mid-Season Sale starts", and consider dropping week 35 since it's incomplete and distorts the visual.

Now you're ready for the DiD analysis. Do you want to start with the simple 2×2 calculation, or jump straight to the regression version?

**User**

1775213376952_image.png
How does that look. 
be as explainable as you can possible

**Claude**

12:49 PM
That chart looks great — it tells the whole story visually. You can clearly see the parallel movement pre-treatment, and then the chaos after week 31.

Now let's do the simple 2×2 DiD. Here's the concept:

DiD asks one question: How much did the gap between treatment and control change after the campaign started?

You compute four numbers:

Treatment before    Treatment after
Control before      Control after
Then:

DiD = (Treatment_after - Treatment_before) - (Control_after - Control_before)
Why does this work? The first difference (Treatment_after - Treatment_before) captures the treatment change, but it includes both the campaign effect AND any general time trend (like seasonality). The second difference (Control_after - Control_before) captures ONLY the time trend (since control didn't get the campaign). Subtracting the second from the first removes the time trend, leaving you with just the campaign effect.

Now code it. 

treatment_before = revenue_df[
    (revenue_df['group'] == 'treatment') & 
    (revenue_df['week'] < 27)
]['revenue_sek'].mean()

treatment_after = revenue_df[
    (revenue_df['group'] == 'treatment') & 
    (revenue_df['week'] >= 27) & 
    (revenue_df['week'] <= 34)
]['revenue_sek'].mean()

control_before = revenue_df[
    (revenue_df['group'] == 'control') & 
    (revenue_df['week'] < 27)
]['revenue_sek'].mean()

control_after = revenue_df[
    (revenue_df['group'] == 'control') & 
    (revenue_df['week'] >= 27) & 
    (revenue_df['week'] <= 34)
]['revenue_sek'].mean()

did = (treatment_after - treatment_before) - (control_after - control_before)

print(f"Treatment before: {treatment_before:,.0f}")
print(f"Treatment after:  {treatment_after:,.0f}")
print(f"Control before:   {control_before:,.0f}")
print(f"Control after:    {control_after:,.0f}")
print(f"\nDiD estimate:     {did:,.0f} SEK per city per day")

**User**

but that includes all the campaigns right?
Treatment before: 94,862 Treatment after:  95,912 Control before:   80,243 Control after:    86,101  DiD estimate:     -4,808 SEK per city per day

**Claude**

1:04 PM
Right on both counts.

On your question: Yes, this includes all campaigns and all the data issues. That's the point — this is the "naive" DiD that produces the negative result the brief mentions. The -4,808 means that after accounting for the general time trend, treatment cities appear to have lost ~4,800 SEK per city per day compared to what we'd expect. But we know this is contaminated by Uppsala's closure dragging treatment down and Malmö's sale boosting control up.

Now run the clean version. Weeks 27–30 only (before Mid-Season Sale), exclude Uppsala.

clean = revenue_df[
    (revenue_df['city'] != 'Uppsala') & 
    (revenue_df['week'] <= 34)
]

treatment_before_clean = clean[
    (clean['group'] == 'treatment') & 
    (clean['week'] < 27)
]['revenue_sek'].mean()

treatment_after_clean = clean[
    (clean['group'] == 'treatment') & 
    (clean['week'] >= 27) & 
    (clean['week'] <= 30)
]['revenue_sek'].mean()

control_before_clean = clean[
    (clean['group'] == 'control') & 
    (clean['week'] < 27)
]['revenue_sek'].mean()

control_after_clean = clean[
    (clean['group'] == 'control') & 
    (clean['week'] >= 27) & 
    (clean['week'] <= 30)
]['revenue_sek'].mean()

did_clean = (treatment_after_clean - treatment_before_clean) - (control_after_clean - control_before_clean)

print(f"Treatment before: {treatment_before_clean:,.0f}")
print(f"Treatment after:  {treatment_after_clean:,.0f}")
print(f"Control before:   {control_before_clean:,.0f}")
print(f"Control after:    {control_after_clean:,.0f}")
print(f"\nClean DiD estimate: {did_clean:,.0f} SEK per city per day")
Compare this number to the naive -4,808. The difference is the story of your entire presentation.

**User**

week city 32 Uppsala 7 33 Uppsala 3 dtype: int64 date city region revenue_sek transactions week group period 4317 2025-08-04 Uppsala Uppsala 0.00 0 32 treatment test 4337 2025-08-05 Uppsala Uppsala 0.00 0 32 treatment test 4357 2025-08-06 Uppsala Uppsala 0.00 0 32 treatment te

pasted

**Claude**

1:06 PM
There it is — that's the key result of your whole analysis.

Naive DiD: -4,808 SEK per city per day (looks like DtS hurt revenue)

Clean DiD: +1,869 SEK per city per day (DtS actually generated a positive lift)

The sign flipped from negative to positive just by removing the two confounders. That's exactly the story the case wants you to tell.

Now let's calculate the iROAS (incremental Return on Ad Spend) from the clean estimate. This is the business metric that tells stakeholders whether the campaign was worth the money:

**User**

Estimated incremental revenue: 471,079 SEK DtS spend (weeks 27-30, excl Uppsala): 515,114 SEK iROAS: 0.91

**Claude**

1:08 PM
So the iROAS is 0.91 — meaning for every 1 SEK spent on DtS, the brand got back 0.91 SEK in incremental in-store revenue. That's below breakeven but it's close, and importantly it's a very different story from "the campaign had a negative effect."

How to present this honestly:

The campaign isn't a clear winner on raw iROAS, but there are reasons to be optimistic. First, this is only measuring in-store revenue — the ads may also drive online purchases, brand awareness, or future visits that aren't captured here. Second, the clean window is only 4 weeks with 9 cities, so there's a lot of uncertainty around that 0.91 number. Third, DtS spend was ramping up during weeks 27–30 (105k → 164k/week), so the campaign may not have reached full effectiveness yet.

What to do next — you have two remaining tasks:

Run the regression version of DiD — this gives you confidence intervals and a p-value, so you can say whether the effect is statistically significant or not. This is important for the technical slides. Use statsmodels:
python
import statsmodels.formula.api as smf

# Use your clean data (exclude Uppsala, weeks 1-30)
reg_data = revenue_df[
    (revenue_df['city'] != 'Uppsala') & 
    (revenue_df['week'] <= 30)
].copy()

reg_data['treat'] = (reg_data['group'] == 'treatment').astype(int)
reg_data['post'] = (reg_data['week'] >= 27).astype(int)
reg_data['treat_post'] = reg_data['treat'] * reg_data['post']

model = smf.ols('revenue_sek ~ treat + post + treat_post', data=reg_data).fit()
print(model.summary())
The treat_post coefficient should match your clean DiD estimate of ~1,869. But now you'll also see the standard error, t-statistic, p-value, and confidence interval.

Build your presentation slides — you have all the content now. Do you want to tackle the regression first, or start structuring the slides?

**User**
so for every 1 sek they made back 0.9? They lost money

**Claude**
1:09 PM
Yes, technically they lost about 0.09 SEK per SEK spent — but context matters here, and this is exactly the kind of nuanced thinking the interviewers want to see.

Why "they lost money" is too simple a conclusion:

First, we're only measuring in-store revenue. The DtS campaign ran Display and Social Awareness ads — these also build brand recognition, drive online browsing, and create future store visits. None of that shows up in this data.

Second, the iROAS of 0.91 is based on only 4 weeks and 9 cities. The confidence interval around that number is wide — the true iROAS could easily be above 1.0 or well below. You'll see this when you run the regression and look at the p-value.

Third, the campaign was still ramping up. Weekly DtS spend went from 105k in week 27 to 164k in week 30 — the campaign was gaining scale. Ad campaigns often take time to optimize targeting and build frequency before they reach full effectiveness.

How to frame this in your presentation:

For the marketing manager, say something like: "The initial analysis suggested the campaign hurt revenue. After correcting for data issues, we find it generated a small positive lift — roughly 0.91 SEK return per SEK spent. While this is slightly below breakeven on in-store revenue alone, the campaign was only running for 4 weeks, was still ramping up, and these numbers don't capture online or long-term brand effects. I'd recommend extending the test with a cleaner setup before making a final decision."

That's an honest, data-driven answer that doesn't oversell or undersell. Now run the regression to get the confidence interval — that will tell you whether 0.91 is significantly different from 1.0 or not.

**User**

help me with the regression

**Claude**

1:11 PM
The regression DiD does the same thing as your simple calculation, but gives you standard errors, p-values, and confidence intervals. Here's what each variable means:

treat — captures the baseline difference between treatment and control (treatment cities are bigger)
post — captures the time trend that affected everyone (seasonality from baseline to test)
treat_post — this is the DiD estimate, the extra change in treatment cities beyond what control experienced
python
import statsmodels.formula.api as smf

# Clean data: exclude Uppsala, weeks 1-30 only
reg_data = revenue_df[
    (revenue_df['city'] != 'Uppsala') & 
    (revenue_df['week'] <= 30)
].copy()

reg_data['treat'] = (reg_data['group'] == 'treatment').astype(int)
reg_data['post'] = (reg_data['week'] >= 27).astype(int)
reg_data['treat_post'] = reg_data['treat'] * reg_data['post']

model = smf.ols('revenue_sek ~ treat + post + treat_post', data=reg_data).fit()
print(model.summary())
The treat_post coefficient should be close to your 1,869 number. Look at three things in the output: the coefficient value, the p-value (is it below 0.05?), and the confidence interval (does it include zero?).

Run it and show me the summary table.

**User**

what a bout  a t-test?

**Claude**

1:13 PM
Good question. A t-test and a DiD regression answer different questions:

T-test would compare treatment vs control revenue during the test period. But that ignores the fact that treatment cities were already bigger before the campaign. You'd be picking up the pre-existing difference, not just the campaign effect.

DiD regression accounts for that pre-existing difference by looking at the change in each group. That's why we need the interaction term treat_post — it isolates the campaign effect from the level difference.

That said, you could use a t-test in a specific way that's valid — test whether the pre-to-post change differs between groups:

python
from scipy import stats

# Calculate the change per city from baseline to test
city_baseline = revenue_df[
    (revenue_df['city'] != 'Uppsala') & 
    (revenue_df['week'] < 27)
].groupby(['city', 'group'])['revenue_sek'].mean()

city_test = revenue_df[
    (revenue_df['city'] != 'Uppsala') & 
    (revenue_df['week'] >= 27) & 
    (revenue_df['week'] <= 30)
].groupby(['city', 'group'])['revenue_sek'].mean()

city_change = (city_test - city_baseline).reset_index()

treat_changes = city_change[city_change['group'] == 'treatment']['revenue_sek']
control_changes = city_change[city_change['group'] == 'control']['revenue_sek']

t_stat, p_value = stats.ttest_ind(treat_changes, control_changes)
print(f"t-statistic: {t_stat:.3f}")
print(f"p-value: {p_value:.3f}")
But I'd recommend running the regression first — it's the standard approach for DiD and what the interviewers will expect. The t-test on changes is a nice supplement. Run both and compare.

**User**


OLS Regression Results                             ============================================================================== Dep. Variable:            revenue_sek   R-squared:                       0.024 Model:                            OLS   Adj. R-squared:                  0.024 Method:                 Least Squares   F-statistic:                     32.71 Date:                Fri, 03 Apr 2026   Prob (F-statistic):           7.10e-21 Time:                        13:18:25   Log-Likelihood:                -47992. No. Observations:                3952   AIC:                         9.599e+04 Df Residuals:                    3948   BIC:                         9.602e+04 Df Model:                           3                                          Covariance Type:            nonrobust                                          ==============================================================================                  coef    std err          t      P>|t|      [0.025      0.975] ------------------------------------------------------------------------------ Intercept   8.024e+04   1072.133     74.844      0.000    7.81e+04    8.23e+04 treat       1.307e+04   1557.773      8.393      0.000       1e+04    1.61e+04 post       -8636.7254   2922.141     -2.956      0.003   -1.44e+04   -2907.678 treat_post  1869.3613   4245.773      0.440      0.660   -6454.752    1.02e+04 ============================================================================== Omnibus:                     1855.116   Durbin-Watson:                   2.103 Prob(Omnibus):                  0.000   Jarque-Bera (JB):             8533.182 Skew:                           2.323   Prob(JB):                         0.00 Kurtosis:                       8.499   Cond. No.                         7.66 ==============================================================================  Notes: [1] Standard Errors assume that the covariance matrix of the errors is correctly specified.

Show more

**Claude**

1:18 PM
Here's how to read this:

The treat_post coefficient is 1,869 — exactly matching your simple DiD calculation. This is the estimated daily incremental revenue per city from the DtS campaign.

But the p-value is 0.660 — far above the 0.05 threshold. This means the effect is not statistically significant. The confidence interval runs from -6,455 to +10,193, which includes zero. So we can't confidently say the campaign had a positive or negative effect.

What does this mean practically? The data is too noisy and the sample too small (9 treatment cities × 28 days) to detect an effect of this size. The effect might be real but we don't have enough statistical power to prove it.

The other coefficients make sense:

Intercept (80,243): average daily revenue for control cities in baseline
treat (13,074): treatment cities earn ~13k more per day than control (the pre-existing size difference)
post (-8,637): all cities dipped during weeks 27–30 vs baseline (seasonality), significant at p=0.003
How to present this honestly: "After correcting for data issues, the DiD estimate suggests a positive lift of ~1,869 SEK per city per day, but this result is not statistically significant (p=0.66). The experiment lacked sufficient power to detect an effect of this magnitude. We cannot conclude the campaign worked, but we also cannot conclude it failed."

Now, one thing that would improve this model is adding city fixed effects — this controls for the size differences between individual cities and reduces the error variance, which can improve your power:

python
model_fe = smf.ols('revenue_sek ~ C(city) + post + treat_post', data=reg_data).fit()
print(model_fe.summary())
Notice that treat drops out because the city dummies already capture it. Try this and see if the p-value improves.

**User**

ok and what would you suggest ?

**Claude**

1:25 PM
Run the city fixed effects model — it's a one-line change and it should meaningfully reduce your standard errors. The reason is that right now, most of the variance in your data comes from Göteborg being 3× bigger than Trollhättan. City fixed effects absorb those level differences, leaving less noise for the model to deal with.

After that, you have a choice for how deep to go. My suggestion for your presentation:

Show three specifications side by side:

Naive DiD (full period, all cities) → -4,808, tells the "initial negative result" story
Clean simple DiD (weeks 27–30, no Uppsala) → +1,869, shows the effect flips after fixing data issues
Clean DiD with city fixed effects → same coefficient but tighter confidence interval
This progression tells a compelling story: "the initial result was wrong because of data contamination, and here's how I systematically corrected it."

Run the city fixed effects model and share the output. Then we can talk about structuring your slides.

**User**

precis_case_interview.ipynb
ipynb

Would this be enought to submit?

**Claude**

4:20 PM

Read the full notebook to assess completeness
Read the full notebook to assess completeness
Good notebook — you've covered a lot. But it's not quite ready to submit yet. Here's what's missing and what needs polishing:

What you still need to add:

A proper introduction — Add a markdown cell at the top explaining what this notebook is about (the case, the question, your approach). The interviewers will read this before your code.
The city fixed effects results — Cell 54 runs the model but you haven't discussed the output. Add a markdown cell interpreting it. Did the p-value improve?
A summary/conclusion section — End the notebook with a markdown section that states your findings clearly: the naive result, why it was wrong, the corrected result, the iROAS, and your recommendation.
The always-on campaign stability check needs interpretation — Cell 34 runs the groupby but you never wrote what it means. Add a markdown cell saying Brand Search and Generic Search spend was stable across periods, confirming DtS was genuinely incremental spend.
Things to clean up:

Cell 42 is empty — remove it
Cell 29 says "Molmo" instead of "Malmö"
Cell 43 is cut off mid-sentence ("GB is a larget ma...")
Some markdown cells are very brief — flesh them out. The interviewers are assessing your thought process, so explain why you're doing each step, not just what you found
Nice to have but not essential:

Color treatment/control cities differently in the barh chart
A bar chart showing the DiD decomposition (the four means)
A spend breakdown chart showing Malmö's disproportionate Mid-Season Sale spend
Do you want to clean up and add the missing pieces yourself, or should I help with any specific part?

**User**

Of course it needs polishing but over i mean does it answer the task?

**Claude**

4:25 PM
Yes, it answers the task. Let me check against the three assignment requirements:

01 — Investigate the surprising negative result: You identified all three data issues (Uppsala closure, Malmö overspend, Kungsbacka exclusion), quantified their impact with numbers, and explained why they bias the initial result. This is solid.

02 — Re-evaluate with a causal method: You ran DiD in multiple specifications (naive, clean, regression, city fixed effects) and calculated iROAS. You explained why you chose DiD and what the parallel trends assumption means. This is covered.

03 — Present for technical and non-technical audiences: This is the part you haven't done yet. The notebook is your code deliverable, but you still need to create a slide deck (PowerPoint or Google Slides) with a couple of slides for each audience. That's a separate deliverable.

So the analysis is complete — the notebook answers the question. What remains is the polish I mentioned, creating the slides, and making sure your GitHub repo has the code plus the AI chatlog markdown file.

Do you want to start on the slides next?

**User**

no







