*⏱ 15 min · updated 2026-10-26 · [Version française](Maintenance-(GMAO)-(FR))*

**Register your equipment, plan preventive maintenance, generate and follow work orders, report a breakdown and keep the intervention history of each machine.**

**Goal**: keep the maintenance of the workshop machines up to date. Every intervention,
preventive or after a breakdown, is recorded on the equipment concerned.

> [!TIP]
> Screenshots show the French interface; button names are given as they appear in the English interface.

**Who is it for**: the maintenance manager and the workshop manager.

**Example used**: the workshop press brake. Its hydraulic oil change is planned every
month, and a leak on a cylinder has to be reported.

## Before you start

- The **GMAO** menu only appears with the **asset_manager** permission. The equipment list
  also requires **asset-menu**.
- The machine must exist as a **resource** in Methods (see the guide "Methods"): the CMMS
  equipment is linked to it.

## Overview

**1.** Equipment → **2.** Maintenance plan → **3.** Work order → **4.** Intervention → **5.** Closing


The **GMAO** menu has three entries: **Dashboard**, **Assets** (the equipment) and
**Work orders**. Maintenance plans are opened from the dashboard or from an equipment
record.

---

## 1. The dashboard

![CMMS dashboard](images/gmao/01-tableau-de-bord.png)

- **Work orders**: the number of work orders, by status;
- **Preventive maintenance**: the number of active plans, with the **New Work Order** and
  **Maintenance Plans** buttons;
- **Recent work orders**: the latest orders created.

> [!WARNING]
> The indicators at the top (MTBF, MTTR, availability, cost, preventive / corrective
> share) stay at "—": they are not computed yet.

---

## 2. Register a piece of equipment

Menu **GMAO › Assets**, then **New Asset**.

![New equipment](images/gmao/02-equipement-creation.png)

1. **Name**: a name the workshop recognises, with the machine's tag.
2. **Resource**: the Methods machine this equipment matches.
3. **Acquisition value**: the purchase value. Acquisition date and depreciation duration
   in months are optional.
4. **Submit**.

The **equipment record** gathers its work orders and maintenance plans.

![Equipment record](images/gmao/03-equipement-fiche.png)

1. **New Work Order**: a one-off intervention (breakdown, adjustment).
2. **New Maintenance Plan**: a recurring maintenance.

> [!WARNING]
> The **Delete** button of the record deletes the equipment **without asking for
> confirmation**. The same goes for plans and work orders.

---

## 3. Plan preventive maintenance

From the equipment record, **New Maintenance Plan**: the equipment is already selected.

![New maintenance plan](images/gmao/04-plan-creation.png)

1. **Trigger type**: time-based, machine hours, cycles or fixed date.
2. **Trigger value**: the frequency, in plain words ("monthly", "500 hours"…).
3. **Fixed date**: the date of the next intervention.

Fill in the **estimated duration**, the **required skill**, the **list of actions** and
the **required parts**: they are copied into each work order.

![Plan record](images/gmao/05-plan-fiche.png)

1. **Generate Work Order** creates the intervention from the plan.

> [!WARNING]
> Work orders are **not** generated automatically when due: you have to click the button.
> Each click creates a new work order, so click only once.

---

## 4. The work order

The generated order is **Planned**, of type **Preventive**, on the plan's due date.

![Generated work order](images/gmao/06-ot-genere.png)

Statuses follow this order:

| Status | Meaning |
|---|---|
| Draft | draft, not planned yet |
| Planned | planned on a date |
| In progress | intervention under way |
| Completed | intervention finished |
| Closed | order closed, nothing left to do |

---

## 5. Carry out the intervention

**Edit Work Order**, then record the intervention:

![Status, technician and times](images/gmao/07-ot-execution.png)

1. **Status**: "In progress" during the intervention, "Completed" once finished.
2. **Assigned technician**.
3. **Started at** and **Finished at**.

![Report](images/gmao/08-ot-compte-rendu.png)

1. **Actual duration** in minutes, to compare with the estimated duration.
2. **Actions performed**: what was done and what was found.
3. **Parts consumed**.

Save.

> [!TIP]
> The **Machine stopped** field matters: a work order with the machine stopped removes the
> intervention period from the resource's **capacity** in the load planning.

---

## 6. Close

Once the intervention is checked, reopen the order: status **Closed**, then
**Completed at**.

![Closing](images/gmao/09-ot-cloture.png)

1. **Completed at**: the closing date.
2. **Save**.

![Closed order](images/gmao/10-ot-fiche.png)

The record shows the full timeline: requested, planned, started, finished, and the
estimated duration next to the actual one.

---

## 7. Report a breakdown

From the equipment record, **New Work Order**.

![Corrective order](images/gmao/11-ot-correctif.png)

1. **Type**: **Corrective** for a repair (Preventive for planned upkeep).
2. **Priority**: Low, Medium, High or Critical.

At the bottom of the form, describe the breakdown:

![Breakdown description](images/gmao/12-ot-panne.png)

1. **Failure type**: the nature of the breakdown.
2. **Severity**.
3. **Machine stopped**: YES if the machine can no longer produce.
4. **Failure started at**: date and time of the stop.

Then follow the intervention as in sections 5 and 6.

> [!WARNING]
> If a field is wrongly filled in, the page reloads **without an error message** and the
> order is not created. Check that it appears in the list.

---

## 8. Follow the interventions

Menu **GMAO › Work orders**: all work orders, with their equipment, type, priority,
status and technician.

![Work orders list](images/gmao/13-ot-liste.png)

The **equipment record** keeps the history of its interventions:

![Equipment history](images/gmao/14-equipement-historique.png)

## Frequently asked questions

**My maintenance plan created no work order when it was due.**
That is expected: work orders are generated with the "Generate Work Order" button of the
plan record.

**MTBF and MTTR stay at "—".**
They are not computed yet. The actual duration and the failure start entered on each work
order will be used to compute them.

**My machine is not in the equipment's resource list.**
Create it first in Methods › Resources.

---
*This guide is also available in the application: Guides menu.*
