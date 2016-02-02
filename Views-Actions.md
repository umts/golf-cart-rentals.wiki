###Home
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

###Reservations
#####New
- drop down for RentableType
  - calendar showing available dates for given item
    - select start_date
    - show available contiguous end_dates after start_date
    - disclaimer listing responsibilities for this item type

#####Create
- within transaction
  - if rentable_item with requested availability exists
    - create rental object for it with requested date range
  - else return error

#####Delete
- only allowable until day of?

###Rental Report
- table showing all rentals/user info for a given date range

###Check out/in reservation
- set reservation_status appropriately

###Admin only
- new/edit/destroy Department
- new/edit/destroy User
- new/edit/destroy Group
- new/edit/destroy RentableType
- new/edit/destroy RentableItem