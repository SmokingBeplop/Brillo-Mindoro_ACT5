# Lab 5 Acceptance Evidence Index

Captured during the local guided run on 2026-11-27 (Asia/Singapore). Each numbered image is grouped by acceptance test.

## T01

- [01.png](screenshots/lab5/T01/01.png) — Health endpoint 200
- [02.png](screenshots/lab5/T01/02.png) — Equipment list 200
- [03.png](screenshots/lab5/T01/03.png) — Borrowing history 200
- [04.png](screenshots/lab5/T01/04.png) — OpenAPI 200 and version
- [05.png](screenshots/lab5/T01/05.png) — Unknown route 404
- [06.png](screenshots/lab5/T01/06.png) — Wrong method 405
- [07.png](screenshots/lab5/T01/07.png) — Missing student 404
- [08.png](screenshots/lab5/T01/08.png) — Empty search and invalid status

## T02

- [01.png](screenshots/lab5/T02/01.png) — Before snapshot
- [02.png](screenshots/lab5/T02/02.png) — Created student in SQL
- [03.png](screenshots/lab5/T02/03.png) — Student update 200
- [04.png](screenshots/lab5/T02/04.png) — Updated student in SQL
- [05.png](screenshots/lab5/T02/05.png) — Eligibility update 200
- [06.png](screenshots/lab5/T02/06.png) — Eligibility in SQL
- [07.png](screenshots/lab5/T02/07.png) — Duplicate and blank student rejections
- [08.png](screenshots/lab5/T02/08.png) — After snapshot
- [09.png](screenshots/lab5/T02/09.png) — Student read after API restart

## T03

- [01.png](screenshots/lab5/T03/01.png) — Fixture before snapshot
- [02.png](screenshots/lab5/T03/02.png) — Equipment create 201
- [03.png](screenshots/lab5/T03/03.png) — Created equipment in SQL
- [04.png](screenshots/lab5/T03/04.png) — Equipment update 200
- [05.png](screenshots/lab5/T03/05.png) — Updated equipment in SQL
- [06.png](screenshots/lab5/T03/06.png) — Duplicate equipment code 409
- [07.png](screenshots/lab5/T03/07.png) — Blank equipment code 400
- [08.png](screenshots/lab5/T03/08.png) — Protected availability field 400
- [09.png](screenshots/lab5/T03/09.png) — Borrowing history before edit
- [10.png](screenshots/lab5/T03/10.png) — Edit with active history 200
- [11.png](screenshots/lab5/T03/11.png) — Borrowing history after edit
- [12.png](screenshots/lab5/T03/12.png) — Final equipment and history SQL

## T04

- [01.png](screenshots/lab5/T04/01.png) — Before snapshot
- [02.png](screenshots/lab5/T04/02.png) — Single borrow 201
- [03.png](screenshots/lab5/T04/03.png) — Active borrow SQL state
- [04.png](screenshots/lab5/T04/04.png) — Return 200
- [05.png](screenshots/lab5/T04/05.png) — Returned state SQL snapshot
- [06.png](screenshots/lab5/T04/06.png) — Repeated return 409
- [07.png](screenshots/lab5/T04/07.png) — GET after API restart
- [08.png](screenshots/lab5/T04/08.png) — Eligibility and unavailable conflicts
- [09.png](screenshots/lab5/T04/09.png) — Missing student and past date errors
- [10.png](screenshots/lab5/T04/10.png) — Direct availability check after return

## T05

- [01.png](screenshots/lab5/T05/01.png) — Before snapshot
- [02.png](screenshots/lab5/T05/02.png) — Two-item checkout 201
- [03.png](screenshots/lab5/T05/03.png) — Successful checkout SQL state
- [04.png](screenshots/lab5/T05/04.png) — Before limit rollback
- [05.png](screenshots/lab5/T05/05.png) — Limit rejection 409
- [06.png](screenshots/lab5/T05/06.png) — After rollback SQL verification
- [07.png](screenshots/lab5/T05/07.png) — Invalid one-item request 400

## T06

- [01.png](screenshots/lab5/T06/01.png) — Fixture reset
- [02.png](screenshots/lab5/T06/02.png) — Case-insensitive Ada search
- [03.png](screenshots/lab5/T06/03.png) — Active status filter
- [04.png](screenshots/lab5/T06/04.png) — Returned status filter
- [05.png](screenshots/lab5/T06/05.png) — Combined Cara and Active filter
- [06.png](screenshots/lab5/T06/06.png) — Expected return date descending
- [07.png](screenshots/lab5/T06/07.png) — Empty search and invalid status
- [08.png](screenshots/lab5/T06/08.png) — Student borrowing history

## T07

- [01.png](screenshots/lab5/T07/01.png) — API list while desktop was closed
- [02.png](screenshots/lab5/T07/02.png) — Desktop borrow success
- [03.png](screenshots/lab5/T07/03.png) — Desktop active history
- [04.png](screenshots/lab5/T07/04.png) — Desktop return success
- [05.png](screenshots/lab5/T07/05.png) — Desktop student registration
- [06.png](screenshots/lab5/T07/06.png) — Desktop student edit form
- [07.png](screenshots/lab5/T07/07.png) — API confirms edited student
- [08.png](screenshots/lab5/T07/08.png) — Desktop refreshed full history

## T08

- [01.png](screenshots/lab5/T08/01.png) — Desktop transport error when API unreachable
- [02.png](screenshots/lab5/T08/02.png) — Safe HTTP 500 response
- [03.png](screenshots/lab5/T08/03.png) — Health check after recovery
- [04.png](screenshots/lab5/T08/04.png) — Equipment read after database recovery
- [05.png](screenshots/lab5/T08/05.png) — Borrowing read after database restart
- [06.png](screenshots/lab5/T08/06.png) — Desktop history after recovery

## Evidence notes

- T01: the student-list request was run and reported successful, but its response screenshot was not included. The OpenAPI endpoint and version were captured; the path-count display was not a clean numeric count.
- T02: the POST create response was reported as expected; the database after-snapshot confirms the created row.
- T08: the user chose to skip capturing the desktop UI error shown specifically during HTTP 500. The safe HTTP 500 response, post-recovery API reads, earlier no-response desktop message, and refreshed UI history are included.
