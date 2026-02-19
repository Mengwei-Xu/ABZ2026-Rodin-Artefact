# ABZ 2026 Rodin Models (Event-B)

This repository contains an Event-B development for Rodin, including contexts, machines, and Event-B theories (e.g. inductive datatypes / theory operators) used in the paper artefacts. The models are provided as a Rodin project archive:



## Instructions

1. Download Rodin from the official Event-B / Rodin pages.



2. This development uses **Event-B Theories**, so you will typically want the **Theory plug-in** enabled.


3. Import the models into Rodin.


4. Open the models.
In the **Event-B Explorer**:
- **BeliefTheory** defines the theory for belief formluas and belief entailment.
- **ABZTheoryBDI** defines terms, predicates, and action descriptions for BDI agents.
- **ABZModelsBDI** defines the contexts and machines for this belief-action reasoning for CAN. 



5. Typical “sanity checks”.
- All projects compile with no type errors.
- Theories are present and well-defined.
- Machines have their POs generated; key POs are discharged.



## Contact:
If you encounter problems, please directly contact one of the following:

Peter Rivière – priviere@jaist.ac.jp

Mengwei Xu – Mengwei.Xu@newcastle.ac.uk