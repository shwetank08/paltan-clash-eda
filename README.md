# Paltan Clash EDA

Cleaning and exploring messy player data from **Paltan Clash**, a fictional free-to-play mobile game, using Python and pandas.

This is an end-term case study for an EDA and data wrangling course. The goal is to turn a raw player export into data that can support three business decisions:

1. Where should the studio spend its user-acquisition budget?
2. Should the starter pack cost ₹49 or ₹99?
3. Did a buggy update do lasting damage?

> **Status: in progress.** Most of the category, date and unit cleaning is done. The business analysis has not been started.

## Dataset

The raw file has **4,920 rows and 30 columns**, where each row is meant to be one install. It covers six countries, with a snapshot date of 30 June 2026.

| Group | Columns |
|---|---|
| Identity | `player_id`, `username`, `device_id` |
| Install and device | `install_ts`, `country`, `platform`, `device_ram`, `acquisition_channel`, `age` |
| Engagement | `tutorial_completed`, `sessions_first_7d`, `total_playtime`, `max_level`, `clan_joined` |
| Retention | `active_d1`, `active_d3`, `active_d7`, `active_d14`, `active_d30`, `last_login_date`, `days_since_last_login`, `churned` |
| Monetisation | `iap_spend`, `num_purchases`, `first_purchase_day`, `ad_impressions`, `ad_revenue_usd`, `starter_pack_arm` |
| Feedback | `survey_rating`, `player_feedback` |

The data is synthetic. The company, players and usernames are all fictional.

## Cleaning so far

| Column | Problem | Fix |
|---|---|---|
| All | 50 exact duplicate rows | Removed, leaving 4,870 rows |
| `country` | 26 spellings, such as `IND` and `Bharat` | Mapped to 6 countries |
| `platform` | 8 spellings, such as `Andriod` and `iPhone` | Mapped to Android and iOS |
| `device_ram` | Mix of GB, MB and values with no unit | Converted to numbers in `device_ram_mb` and `device_ram_gib`; values with no unit are treated as GB |
| `install_ts` | Mix of epoch milliseconds, IST and UTC | Converted to UTC in `install_ts_utc` |
| `last_login_date` | Two date formats | Parsed to a single date type |
| `tutorial_completed`, `clan_joined` | Mixed flags, such as `Y`, `TRUE`, `1` and `done` | Standardised to `yes` and `no` |
| `acquisition_channel` | Inconsistent names, such as `paid_social` and `AdNet` | Main variants merged; missing values kept |
| `starter_pack_arm` | 8 labels for 2 test groups | Mapped to `A_49` and `B_99`; missing values kept |

## Next steps

- [ ] Finish grouping `acquisition_channel` (for example, Facebook, Instagram Ads and Meta Ads are still separate)
- [ ] Convert `iap_spend` to USD and `total_playtime` to minutes
- [ ] Fix invalid values, such as impossible ages and install dates after the snapshot
- [ ] Decide how to handle missing values in each column
- [ ] Separate reinstalls from shared devices
- [ ] Analyse retention, revenue, acquisition channels and player feedback
- [ ] Evaluate the ₹49 vs ₹99 starter pack test
- [ ] Build a day-7 churn model without data leakage

## Repository contents

| File | Description |
|---|---|
| [paltan_clash_EDA.ipynb](paltan_clash_EDA.ipynb) | Data profiling and cleaning notebook |
| [Copy of paltan_clash_players.csv](Copy%20of%20paltan_clash_players.csv) | Raw player data |
| [Copy of Case_B_PaltanClash_Business_Questions.pdf](Copy%20of%20Case_B_PaltanClash_Business_Questions.pdf) | Case brief, data dictionary and business questions |

## Running the notebook

You need Python 3. The notebook was last checked with pandas 3.1.2.

```bash
git clone https://github.com/shwetank08/paltan-clash-eda.git
cd paltan-clash-eda
pip install pandas notebook
jupyter notebook paltan_clash_EDA.ipynb
```

Run the cells from top to bottom. Keep the CSV in the same folder as the notebook and don't rename it, because the notebook loads it by filename.
