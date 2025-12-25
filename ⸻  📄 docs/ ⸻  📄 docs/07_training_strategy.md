# Training Strategy

Training proceeds in stages:

## Stage 1: Backbone Pretraining
General language modeling on diverse corpora.

## Stage 2: Specialization Warm-Up
Each expert is trained on domain-specific data.

## Stage 3: Joint Training
Experts operate together with:
- routing regularization
- load balancing
- redundancy penalties

## Collapse Prevention
Auxiliary losses prevent a single expert from dominating all queries.
