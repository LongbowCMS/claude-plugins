---
name: wc-benefits
description: Illinois workers' compensation benefit terms and the shape of each calculation. Use when the person asks about AWW, TTD, PPD, wage differential or IWCC procedure on a workers' comp case.
---

# Illinois workers' compensation benefits

Hand math on these benefits goes wrong and nobody catches it, so show every input and every step, and mark the result "for review". A person checks it against the file before anyone relies on it.

**Never supply a rate, a minimum, a maximum or a schedule's number of weeks from memory.** They change by date of injury. If the person or the file has not given you the figure, ask for it, and name the IWCC rate sheet or the 8(e) schedule as where it comes from.

Read the file's figures with `wc_benefit_inputs`. They are exactly what the workers' comp record holds, and Longbow computes none of them. A figure that comes back null is not on the record, so ask for it rather than assuming one; an average weekly wage of 0.00 is the old system's blank, so it comes back null too. `returnedToWork` and `ttdPaid` are yes-or-no boxes with no blank, so treat false as unconfirmed and never state it as fact. TTD payments in the case's Benefits ledger are not in that answer, so never say TTD was unpaid from `ttdPaid` or `weeksTtdPaid` alone.

| Term | Meaning |
|---|---|
| AWW | Average weekly wage: the basis for TTD and PPD, computed from the 52 weeks before the injury. |
| TTD, section 8(b) | Temporary total disability: wage replacement while the worker cannot work, typically 2/3 of AWW. |
| Wage differential, section 8(d)1 | When the worker can work at reduced earning capacity: 2/3 of the difference between pre- and post-injury wages. |
| Person-as-a-whole PPD, section 8(d)2 | Permanent partial disability for an injury not on the schedule (back, neck, head, internal organs). |
| Scheduled PPD, section 8(e) | PPD for a listed body part: percentage loss of use x scheduled weeks x PPD rate. |
| PPD factors, 820 ILCS 305/8.1b(b) | For an injury on or after 9/1/2011: the AMA impairment rating, occupation, age at injury, future earning capacity, and evidence of disability in the treating records. No single factor decides it. |
| Disfigurement, section 8(c) | A separate benefit for serious and permanent disfigurement. |
| MMI | Maximum medical improvement: the condition has stabilized, which triggers PPD evaluation. |
| 19(b) petition | A petition for an immediate hearing while the case is still open, typically over TTD. |

- The parties are **Petitioner** (the worker) and **Respondent** (the employer or carrier), never plaintiff and defendant.
- Attorney fees are capped at 20% of the recovery.
- If you think a term here is out of date for this injury's date, say so and ask a person to check. Do not silently use another figure.
