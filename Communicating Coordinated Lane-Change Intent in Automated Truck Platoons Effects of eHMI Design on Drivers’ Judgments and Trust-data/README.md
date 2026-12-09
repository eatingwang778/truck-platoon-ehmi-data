# Non-EEG data for the truck-platoon eHMI experiment

This dataset accompanies the manuscript *Communicating Coordinated Lane-Change Intent in Automated Truck Platoons: Effects of eHMI Design on Drivers’ Judgments and Trust*. The video-based experiment crossed two traffic scenarios, two eHMI spatial configurations, and two platoon state-coding designs in a within-participant design with 36 participants.

## Files

| File | Data unit | Rows, excluding header |
| --- | --- | ---: |
| `conditions.csv` | Experimental condition | 8 |
| `behavior_trials.csv` | Formal judgment trial | 864 |
| `behavior_by_condition.csv` | Participant by condition: accuracy and response time | 288 |
| `trust_by_condition.csv` | Participant by condition: trust items and scores | 288 |
| `design_preference_counts.csv` | Preference question by design combination | 20 |
| `distractor_summary.csv` | Pooled description of distractor trials | 1 |

Files are comma-delimited UTF-8 CSVs; empty numeric cells indicate missing or ineligible values as explained below. EEG files, participant-level EEG metrics, demographic records, original participant identifiers, recording timestamps, session and stimulus identifiers, and original event logs are not included. Separate study IDs were assigned for behavior (`B` prefix) and trust (`T` prefix); do not link participants across those prefixes. Behavioral trial records retain no presentation order; rows are sorted for export, not in the order in which trials occurred.

## Conditions

Join the condition-level and formal-trial tables to `conditions.csv` using `condition_id`.

- `traffic_scenario`: `single_sided` or `two_sided` merging.
- `spatial_configuration`: `independent` displays on the truck about to change lanes, or `platoon_linked` displays that illuminate together.
- `state_coding`: `platoon_level` (all four dots on each active display) or `current_vehicle` (one illuminated dot identifying the truck about to change lanes).

## Behavior

`behavior_trials.csv` contains the three formal trials per participant and condition. `trial_outcome` is `hit` for a correct coordinated-lane-change judgment, `miss` for a missed target, or `early_response` for a response before first eHMI activation. `judgment_correct` is 1 for a hit and 0 otherwise. `rt_trial_included` is 1 when the formal trial was correct and the interval from first eHMI activation to the first valid keypress was recorded and at least 200 ms. `valid_rt_ms` stores that interval in milliseconds only for eligible trials.

In `behavior_by_condition.csv`, `formal_trial_count` is the accuracy denominator and `correct_judgment_count` is the numerator. `judgment_accuracy` is a proportion from 0 to 1. `valid_rt_trial_count` is the number of eligible trials contributing to `mean_rt_ms`; the mean is blank when no trial was eligible. Use all 36 participants for the judgment-accuracy analysis. For the repeated-measures response-time analysis, retain only participants with `rt_complete_case = 1` (34 participants with nonmissing means in all eight conditions). The available means for the other two participants are included in the export but were excluded from that analysis.

`distractor_summary.csv` reports the correct-rejection and false-alarm counts across distractor trials. `correct_rejection_rate` is a proportion from 0 to 1. Those trials were not used for the formal-trial ANOVAs.

## Trust ratings

`U1`–`U4` are the four System Understanding item scores. `P1`–`P5` are the five System Performance item scores. The item response scale is 1–7. `system_understanding_mean` is the mean of U1–U4, `system_performance_mean` the mean of P1–P5, and `overall_trust_mean` the mean of all nine items. Scores use the same direction and scale as the retained item responses. The 36 participants have complete scores for all eight conditions.

## Design preferences

`design_preference_counts.csv` reports responses aggregated over the two traffic scenarios. `question` identifies one of the five preference questions. `design_id` identifies one of the four combinations of spatial configuration and state coding; both factor levels are provided explicitly. `selection_count` is the number of participants who chose that design, `responses` is the number who answered the question, and `selection_pct` is the selection percentage (100 × selection count ÷ responses).
