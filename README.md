# Airline Personal Item Sizes

A machine-readable snapshot of under-seat bag limits for 10 airlines. It covers the small personal item and includes separate cabin variants or shared cabin-baggage weight limits where the source dataset records them.

Use the [Personal Item Checker](https://personalitemchecker.com/) to compare the outside measurements of a packed bag across airlines. The [machine-readable site index](https://personalitemchecker.com/llms.txt) lists the airline guides and policy references.

## Data fields

| Field | Meaning |
| --- | --- |
| `snapshotDate` | Date this dataset was exported from Personal Item Checker. |
| `sourceVerificationPeriod` | Month of verification recorded by the source dataset, in YYYY-MM format. |
| `airlines[].id`, `name` | Stable airline identifier and display name. |
| `comparisonUnit` | Unit used by the source calculator for that airline, either `in` or `cm`. |
| `officialPolicyUrl`, `officialFeeUrl` | Airline policy link and optional official fee schedule. |
| `verifiedOn` | Exact verification date where the source record provides one. |
| `personalItem.dimensions.in`, `.cm` | The three outside measurements from the source dataset, in inches and centimeters, in the source order. |
| `personalItem.weight` | Recorded weight values in `kg` and `lb`. A `null` value means the dataset has no separate numeric limit for the item. Check any combined allowance too. |
| `personalItem.fareAllowance`, `.notes` | Short fare and measurement notes. |
| `combinedCabinWeight`, `cabinVariants` | Combined weight across cabin pieces and cabin-specific personal-item limits, where recorded. The combined weight object may also include paid-upgrade amounts. |

The source dataset records verification in **December 2026**. Exact checks are documented for Allegiant Air and easyJet on **2026-12-14**. This snapshot was exported on **2026-12-15**. Some figures in the two units are rounded or separately published. Check the airline’s linked policy in its stated unit if your bag is close to the limit, and reconfirm the allowance before flying.

The data compilation and documentation are available under the [MIT License](LICENSE).
