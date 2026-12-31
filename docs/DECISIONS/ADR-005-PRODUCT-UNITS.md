# ADR-005: Product Units and Historical Conversion

- **Status:** Accepted
- **Date:** 2026-12-31
- **Terminology:** this ADR first called a Bundle an "Additional Unit". The name was changed on 2026-12-31. The decision is the same.

## Context

Organizations buy and sell the same Product in different units. Eggs, for example, can be bought by the Kaun and sold by the Dozen or the Piece. Other Products are traded only in kg.

## Problem Statement

How are quantities and prices recorded in different units while stock and financial history stay correct?

## Decision

1. Each Product has exactly one **Base Unit**.
2. A Product can have optional **Bundles**. Each has a custom name and a **Conversion Quantity** relative to the Base Unit.
3. A Purchase or Sale line is entered in any unit configured for the Product. Its quantity and price both refer to that unit.
4. The inventory ledger holds quantities in the Base Unit only.
5. Each line preserves the values as entered, together with the Conversion Quantity used and the resulting Base Unit quantity. Later changes to a Product's units do not affect it.
6. There is no fixed or global unit list, and no automatic conversion between unrelated measurement types.

The rules are PRD-1 to PRD-9 in [Business Requirements](../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#products-and-units).

This decision does not define quantity precision or rounding (PD-36), or default Product prices (PD-37). Changing a Base Unit or Conversion Quantity that is in use, deactivating a Bundle, and the displayed breakdown were approved later, as PRD-10 to PRD-13.

## Alternatives Considered

The approved requirements stated this model directly. These alternatives are recorded for context:

| Alternative | Trade-off |
|---|---|
| One unit per Product, with no conversion | Simpler, but Users would have to convert quantities themselves |
| A global unit list with standard conversions | Consistent names, but cannot express Product-specific units, and is explicitly excluded |
| Look up the current conversion when reading history | Stores less, but editing a unit would silently change past quantities |

## Consequences

**Positive**

- Users enter what is on their receipt, and stock stays comparable in one unit.
- Historical quantities and financial results do not change when units are edited.

**Negative**

- Each transaction line stores more values, and they must be consistent when saved.
- Quantity totals across Products must be kept separate for each Base Unit.

## Related Decisions

- [ADR-002: Multi-tenant architecture](ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- Units of measure: [PD-16](README.md#resolved), Accepted
- Pending: PD-15 (currency and rounding), PD-21 (costing method), PD-36, PD-37
