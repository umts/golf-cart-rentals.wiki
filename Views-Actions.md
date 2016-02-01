Home
- show calendar (weekly, monthly, daily views)
- default: users current rented items
- type drop down:
  - all
  - carts
  - etc
- status drop down:
  - my rentals
  - available
  - privelaged only:
    - all
    - all rented
    - all available
    - all in-use


New Reservation
- drop down for RentableType
  - drop down for RentableItem
    - calendar showing available dates for given item
    - disclaimer listing responsibilities for this item type

Create Reservation
- lock RentableItem
  - check that all dates are available
    - return error if not
  - for each date selected
    - create a Reservation
    - attach to current_user and selected RentableItem
- unlock RentableItem

Delete Reservation
- only allowable until day of?


Rental Report
- table showing all rentals/user info for a given date range


Check out/in RentableItem
- set in_use on rentable_item appropriately


Admin Only
- new/edit/destroy Department
- new/edit/destroy User
- new/edit/destroy Group
- new/edit/destroy RentableType
- new/edit/destroy RentableItem