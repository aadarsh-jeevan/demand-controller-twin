# Demand Controller Twin

**An interactive teaching simulator of a maximum demand (MD) controller in a small powerloom unit.** The unit is on a low-tension industrial connection with a 20 kW tariff line.

**Live page:** https://aadarsh-jeevan.github.io/demand-controller-twin/

![Overview](images/overview.png)

## The problem

A small loom shed sits just under 20 kW. Stay at or under the line and the bill is a flat fee plus a rate per kWh. Cross it for a few months and, in some DISCOM areas, the connection moves automatically and for good to the "above 20 kW" category: a demand charge on every kVA, a higher rate, kVAh billing and a bigger security deposit.

A demand controller can hold the line by tripping a loom when the demand in a meter slot would cross it. But every trip stops production, and a sudden stop can leave a fault in the fabric. So is it worth it? And why do owners often distrust it?

## What the twin does

- It simulates **every 15-minute meter slot of a month** (2,880 slots) for a shed of looms, lights and an extra machine, with a fixed random seed, so every scenario sees the same month.
- The **controller clips demand** (19 kW by default) by tripping looms in the order the weavers chose, or in rotation.
- It **compares, over 24 months:** ignoring the line (penalty months, then the permanent change) against using the controller (its cost, lost loom-hours and fabric faults).
- It shows **how the warning before a trip matters.** In a loud shed a buzzer is easy to miss; a strobe or a wristband gives the weaver time to stop cleanly.

## Scenarios and reference results

| Scenario | What it shows |
|---|---|
| **Ignore it** | Maximum demand 20.6 kW, 35 slots over the line. Penalty months cost little; from month 4 the bill rises by about ₹36,000 a month, for good. About ₹8.1 lakh extra over 24 months. |
| **Monitor only** | The controller only counts: 118 slots where it would have tripped, about 38 loom-hours. This is how an owner learns to trust it. |
| **Controller, as installed** | About ₹5.2 lakh over 24 months, including lost production and fabric faults: **₹2.9 lakh saved** against ignoring it. |
| **Better warnings + rotation** | About ₹6.1 lakh saved: the same trips, far fewer faults, the loss shared across looms. |
| **Outgrown: 22 looms** | Tripping costs more than it saves. Time to plan the higher category properly, with power factor correction. |

With 30- or 60-minute meter slots, short surges average out and this unit never crosses the line.

![Results](images/results.png)

## Lessons from the field

The hardest part of a demand controller pilot is not the electrics; it is trust. Owners worry that tripping a loom costs more than the penalty. Weavers in a loud shed often don't notice a warning until the loom stops. The twin puts numbers on both, and shows why a "monitor only" phase and a warning that people can actually notice come before any tripping.

## Sources and assumptions

- **Tariff:** LT industry rates for FY 2026-27 from the Maharashtra regulator's order (MERC Case No. 75 of 2025, 25 March 2026): up to 20 kW, ₹650 a connection a month + ₹7.86/kWh; above 20 kW, ₹420/kVA a month + ₹9.19/kVAh (energy + wheeling).
- **Assumed, and editable:** the penalty per kVA above the line (twice the demand charge), the extra security deposit, and the automatic, permanent category change after a set number of months (a rule reported from the field in a Maharashtra DISCOM area). Use the figures from your own supply conditions.
- **Loom loads, run shares, margin per loom-hour, fault cost and controller price** are illustrative values, not any real mill's data.

This is a teaching model with assumed values. Check every number, and the current tariff, on site before any decision.

## How it works

It is a single HTML file with no build step and no data leaving the browser. Open `index.html` locally or use the live page.

## Related

- [LT Industry Bill and Penalty Calculator](https://github.com/aadarsh-jeevan/lt-bill-calculator): what crossing 20 kW does to one month's bill, line by line.
- [DG Backup Twin](https://github.com/aadarsh-jeevan/dg-backup-twin): the cost of running a diesel generator underloaded and poorly maintained.

## About

Built by Aadarsh from his field experience in energy audits and demand controller pilots, with AI assistance (Claude).

Licence: [CC BY-NC-SA 4.0](LICENSE).
