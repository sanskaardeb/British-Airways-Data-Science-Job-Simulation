# Task: Heathrow Terminal 3 Lounge Eligibility Estimation

## Project Objective

The objective of this task was to develop a simple lookup framework that enables British Airways to estimate the number of passengers eligible for lounge access at Heathrow Terminal 3.

Instead of calculating eligibility for every individual flight, flights were grouped into categories with similar passenger characteristics. This approach allows future flight schedules to be evaluated quickly without rebuilding the model.

---

## Flight Grouping Strategy

Flights were grouped based on similar operational characteristics, including:

- Route type
- Destination region
- Flight distance
- Passenger profile

Each group was assigned an estimated lounge eligibility percentage.

---

## Assumptions

The following assumptions were made while building the lookup table:

- Flights with similar destinations generally have similar passenger demographics.
- Long-haul routes typically have a higher proportion of premium passengers.
- Tier 1 groups have the lowest estimated lounge eligibility.
- Tier 3 groups have the highest estimated lounge eligibility.
- Eligibility percentages can be refined when additional passenger or loyalty data becomes available.

---

## Approach

1. Reviewed the British Airways summer flight schedule.
2. Grouped similar flights into categories.
3. Assigned estimated lounge eligibility percentages to each group.
4. Built a reusable lookup table for future schedules.

---

## Business Value

This framework helps British Airways:

- Estimate daily lounge demand.
- Improve lounge capacity planning.
- Support operational decision-making.
- Adapt quickly to future flight schedule changes without rebuilding the model.

---

## Deliverables

- Lounge Eligibility Lookup Table
- Flight Grouping Framework
- Assumptions Documentation

## Disclaimer

This project was completed as part of the British Airways Data Science Virtual Experience Program on Forage. The analysis, assumptions, and recommendations were developed for educational purposes using the datasets and business scenarios provided in the simulation.