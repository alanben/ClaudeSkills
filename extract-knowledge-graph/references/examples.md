# Examples

## Rule: `rules/no-transport-on-sundays.md`

```markdown
---
id: no-transport-on-sundays
type: Rule
concerns: [move-in-transport-booking]
usesTerm: [transport-date]
---
# No transport on Sundays

Move-in transport cannot be booked for a Sunday. This applies to both trucks and trailers.

## Conditions
- Applies to every branch.

## Exceptions
- None.

## Links
- **Concerns:** [Move-in transport booking](../entities/move-in-transport-booking.md)
- **Uses term:** [Transport date](../terms/transport-date.md)

## Linked from
- **Governs:** [Book move-in truck](../use-cases/book-move-in-truck.md), [Book move-in trailer](../use-cases/book-move-in-trailer.md)

## Evidence
- `templates/RentAStore/FormsX/Scripts/FldTransport.js` L210–224: Sundays disabled in the date selection
- `Booking/Brokers/Broker.Transport.cs` L88–97: availability week skips Sundays
```

## Entity: `entities/vehicle.md`

```markdown
---
id: vehicle
type: Entity
usesTerm: [truck-size]
---
# Vehicle

A truck or trailer a branch makes available for move-in transport.

## Key facts
- Each vehicle belongs to one branch.
- Trucks come in sizes. A trailer has no size.
- A vehicle can be booked for one time slot per day (truck) or for the whole day (trailer).

## Links
- **Uses term:** [Truck size](../terms/truck-size.md)

## Linked from
- **Has:** [Branch](branch.md)
- **Is subject to:** [One booking per vehicle per slot](../rules/one-booking-per-vehicle-per-slot.md)
- **Is used by:** [Book move-in truck](../use-cases/book-move-in-truck.md)

## Evidence
- Table `Vehicle` (`BranchId`, `VehicleType`, `Size`)
```

## README: what to avoid

This is an index of links, not an explanation. It's alphabetical, it repeats links that live in the node files, and its counts mean nothing to a reader.

```markdown
# Entities

- **[Branch](branch.md)**: A Rent-A-Store storage facility.
  - Has: [Storage unit](storage-unit.md), [Vehicle](vehicle.md)
  - Rules about it: 5
- **[Move-in transport booking](move-in-transport-booking.md)**: A booking of one vehicle on a date and slot.
  - Belongs to: [Unit reservation](unit-reservation.md)
  - Rules about it: 21
```

## README: good, `entities/README.md`

````markdown
# Entities

These are the things the business keeps track of when a new tenant moves in with free transport.

## How they fit together

Everything starts at a **branch**. A branch rents out storage units and keeps its own trucks and trailers. A customer has a **tenant account**, and through it reserves a **storage unit** from an occupation date. That **unit reservation** is where the move-in transport is decided. It can carry one **move-in transport booking**, for one of the branch's **vehicles**, and the signed **transport agreement** that goes with it. **Public holidays** are kept separately and decide which days a truck can be booked.

```mermaid
graph TD
  Branch --> StorageUnit[Storage unit]
  Branch --> Vehicle
  TenantAccount[Tenant account] --> UnitReservation[Unit reservation]
  UnitReservation --> Booking[Move-in transport booking]
  UnitReservation --> Agreement[Transport agreement]
```

## The entities

**[Branch](branch.md)**
A Rent-A-Store storage facility. It rents units and has its own trucks and trailers for move-in transport.

**[Storage unit](storage-unit.md)**
A unit or parking bay that a customer rents. Its type and designation decide which free transport it qualifies for.

**[Vehicle](vehicle.md)**
A truck or trailer belonging to a branch. Trucks come in a large and a small size.
````

## README: good, `use-cases/README.md` (extract)

```markdown
# Use cases

This describes how a new tenant gets free move-in transport, from choosing it to signing for it. The rules that apply at each step are in the [rules README](../rules/README.md).

## Online, while completing a rental

**[Choose move-in transport](choose-move-in-transport.md)**
When a customer takes up a unit reservation online, they choose, for each unit, no transport, a free truck and driver, or a free trailer.

**[Book move-in truck](book-move-in-truck.md)** or **[Book move-in trailer](book-move-in-trailer.md)**
The customer then picks a date (and for a truck, a morning or afternoon slot), and a vehicle from the unit's branch is booked for them.

**[Change occupation date](change-occupation-date.md)**
If the transport they want is only available before their occupation date, or is fully booked on it, the customer can move the occupation date, and then chooses transport again.

## By phone

**[Book transport by phone](book-transport-by-phone.md)**
Instead of booking online, a customer can phone the branch. Admin staff then book the vehicle for them, from the same availability the website uses.
```
