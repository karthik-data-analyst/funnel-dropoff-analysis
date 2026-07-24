# Website/App User Funnel Drop-off Analysis

## Objective

Analyze event-level signup and checkout data to measure user conversion through each stage of the funnel and identify the largest drop-off point.

## Tools Used

- Python
- Pandas
- Google Colab

## Funnel Stages

- Visited Site
- Signup Started
- Details Filled
- Email Verified
- Purchase Completed

## Method

- Loaded the dataset using Pandas.
- Counted unique users at each funnel stage.
- Calculated stage-to-stage conversion rates.
- Computed drop-off percentages.
- Identified the stage with the highest user abandonment.

## Results

| Stage | Users | Conversion | Drop-off |
|-------|------:|-----------:|----------:|
| Visited Site | 200 | 100.00% | 0.00% |
| Signup Started | 150 | 75.00% | 25.00% |
| Details Filled | 96 | 64.00% | 36.00% |
| Email Verified | 52 | 54.17% | 45.83% |
| Purchase Completed | 44 | 84.62% | 15.38% |

## Key Insight

The highest user drop-off occurs between **Details Filled** and **Email Verified**, with a **45.83%** drop-off. This indicates that the email verification process is the biggest point of friction.

## Recommendations

- Simplify email verification.
- Enable OTP or one-click verification.
- Improve email delivery.
- Allow easy resend of verification emails.
