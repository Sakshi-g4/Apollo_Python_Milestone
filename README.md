# Apollo_Python_Milestone

# Apollo Hospitals: Appointment No-Show and Patient Engagement Analysis

An end-to-end Exploratory Data Analysis (EDA) project in Python examining appointment volume trends, no-show drivers, reminder and membership impact, patient demographics, revenue leakage, and doctor utilisation across Apollo Hospitals.

## Project Overview

Apollo Hospitals operates across 15 cities in India offering in-clinic consultations, video consults, and home visits booked via the Apollo App, website, call centre, walk-in, and partner apps. High appointment no-shows affect doctor utilisation, clinic revenue, and patient care continuity. This project analyzes appointment and doctor data to uncover patterns and actionable recommendations.

## Scope of Analysis

1. **Business Overview:** Monthly and quarterly appointment trends (2022–2024), outcome split (`Completed`, `No-Show`, `Cancelled`, `Scheduled`), and booking channel mix.
2. **No-Show Analysis:** No-show rates across specialties, cities, booking lead times, evening/weekend slots, appointment types, and booking channels.
3. **Reminder and Engagement Effectiveness:** Impact of reminder types vs. no reminders, prior no-show history on future no-shows, and attendance of Apollo members and repeat patients vs. non-members and first-time patients.
4. **Patient and Demographic Segmentation:** No-show patterns by age group, gender, and chronic condition status; common visit reasons and dropout rates; and age distributions in specialties such as Paediatrics, Gynaecology, and Psychiatry.
5. **Financial Performance:** Revenue lost to no-shows, average revenue across specialties and appointment types, top revenue-generating cities, payment mode mix, and insurance coverage vs. out-of-pocket spend.
6. **Doctor Utilisation and Service Quality:** Highest and lowest doctor utilisation rates by specialty, wait time variation by specialty and time of day, correlation between consultation duration and patient satisfaction, and correlation between doctor experience and actual fee charged

## Concepts, Tools & Analytical Rules

- **Tools & Libraries:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`.
- **Key Techniques:** Data filtering, `groupby` multi-level aggregations, relational joins (`merge` on `doctor_id`), correlation analysis (`.corr()`), and categorical/time-series grouping.
 **Valid `"None"` Values:** `"None"` in `chronic_condition`, `membership_type`, `insurance_provider`, and `cancellation_reason` is treated as *not applicable*, not as missing data.
