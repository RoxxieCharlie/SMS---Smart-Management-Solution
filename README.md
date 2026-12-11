# SMS: Smart Management Solution

A role-based store and inventory management system built with Django. SMS controls how materials leave a store: every issuance starts as a request, passes a supervisor's approval, and is fulfilled by the storekeeper, with each step recorded against a user and a timestamp.

## What it does

Many stores run on paper notes, verbal approvals or spreadsheets, so when materials go missing there is no record of who requested them or who approved the release. SMS replaces that with a structured workflow. Nothing leaves the store without a request, stock updates as items are received and issued, and the full history stays on record.

## Who it's for

Maintenance companies and similar operations that keep tools, spare parts and consumables in a store and need accountability over what is issued. 

## Features

- **Request workflow:** staff submit itemised requests, which a supervisor approves, reduces, rejects (with a written reason) or escalates
- **Controlled fulfillment:** storekeepers see approved quantities beside current stock before issuing, and each issuance records who collected the items, who issued them, the quantity and the time
- **Time-limited corrections:** after fulfillment, a storekeeper has 6 hours to correct fulfilled quantities, with a mandatory reason. The record then locks
- **Stock-in:** deliveries are logged with an optional document upload
- **Live inventory:** stock levels update on every movement, with In Stock, Low Stock and Out of Stock status based on reorder levels
- **Reports:** weekly consumption by department (Monday to Sunday), exported to Excel
- **Activity log:** requests, fulfillments, stock movements and edits are recorded with the user and time
- **Dashboards:** a separate dashboard for each role
- **Mobile support:** works in a phone browser as well as on desktop

## Permissions and access control

Access is role-based. An admin assigns each user one role, and that role determines which pages they can open and which actions they can take.

| Role | Access |
| --- | --- |
| Staff | Raise requests, edit them before fulfillment, track status, search their own history |
| Supervisor | Approve, reduce, reject (with reason) or escalate requests |
| Storekeeper | Fulfill approved requests, record stock-in, correct fulfilled quantities within the 6-hour window |
| Management | Monitor all activity, review escalated requests, export reports |
| Admin | Manage users, roles, items and departments |

Permissions also change with the stage of a request.

**Before fulfillment**
- Staff can add, edit, increase, decrease or remove items.
- Supervisors can reduce quantities but never approve more than was requested.
- Storekeepers can edit, reduce or remove items. They can increase a quantity only up to available stock.

**After fulfillment**
- Staff can no longer change the request. It becomes a historical record.
- Storekeepers can edit fulfilled quantities only, for 6 hours. They cannot add items or exceed the requested quantity, and must give a reason.
- After 6 hours the record is locked for everyone.

A fulfilled request is evidence of what left the store, so once it is final it cannot be altered.

## Tech stack

- Python, Django
- PostgreSQL (Supabase)
- HTML, CSS, JavaScript
- WhiteNoise
- Render

## Screenshots

Screenshots of each role's dashboard and the mobile view are in the [screenshots folder](docs/screenshots).

## Demo video

A walkthrough of one request moving from staff, to supervisor, to storekeeper:

[Watch the demo](# SMS: Smart Management Solution

A role-based store and inventory management system built with Django. SMS controls how materials leave a store: every issuance starts as a request, passes a supervisor's approval, and is fulfilled by the storekeeper, with each step recorded against a user and a timestamp.

## What it does

Many stores run on paper notes, verbal approvals or spreadsheets, so when materials go missing there is no record of who requested them or who approved the release. SMS replaces that with a structured workflow. Nothing leaves the store without a request, stock updates as items are received and issued, and the full history stays on record.

## Who it's for

Maintenance companies and similar operations that keep tools, spare parts and consumables in a store and need accountability over what is issued. [Add one sentence on why you built it.]

## Features

- **Request workflow:** staff submit itemised requests, which a supervisor approves, reduces, rejects (with a written reason) or escalates
- **Controlled fulfillment:** storekeepers see approved quantities beside current stock before issuing, and each issuance records who collected the items, who issued them, the quantity and the time
- **Time-limited corrections:** after fulfillment, a storekeeper has 6 hours to correct fulfilled quantities, with a mandatory reason. The record then locks
- **Stock-in:** deliveries are logged with an optional document upload
- **Live inventory:** stock levels update on every movement, with In Stock, Low Stock and Out of Stock status based on reorder levels
- **Reports:** weekly consumption by department (Monday to Sunday), exported to Excel
- **Activity log:** requests, fulfillments, stock movements and edits are recorded with the user and time
- **Dashboards:** a separate dashboard for each role
- **Mobile support:** works in a phone browser as well as on desktop

## Permissions and access control

Access is role-based. An admin assigns each user one role, and that role determines which pages they can open and which actions they can take.

| Role | Access |
| --- | --- |
| Staff | Raise requests, edit them before fulfillment, track status, search their own history |
| Supervisor | Approve, reduce, reject (with reason) or escalate requests |
| Storekeeper | Fulfill approved requests, record stock-in, correct fulfilled quantities within the 6-hour window |
| Management | Monitor all activity, review escalated requests, export reports |
| Admin | Manage users, roles, items and departments |

Permissions also change with the stage of a request.

**Before fulfillment**
- Staff can add, edit, increase, decrease or remove items.
- Supervisors can reduce quantities but never approve more than was requested.
- Storekeepers can edit, reduce or remove items. They can increase a quantity only up to available stock.

**After fulfillment**
- Staff can no longer change the request. It becomes a historical record.
- Storekeepers can edit fulfilled quantities only, for 6 hours. They cannot add items or exceed the requested quantity, and must give a reason.
- After 6 hours the record is locked for everyone.

A fulfilled request is evidence of what left the store, so once it is final it cannot be altered.

## Tech stack

- Python, Django
- PostgreSQL (Supabase)
- HTML, CSS, JavaScript
- WhiteNoise
- Render

## Screenshots

Screenshots of each role's dashboard and the mobile view are in the [screenshots folder](docs/screenshots).

## Demo video

A walkthrough of one request moving from staff, to supervisor, to storekeeper:

[Watch the demo](https://youtu.be/ZEfLXd56Zxw)

## Current status

The application is complete and working, but it is not hosted publicly, so there is no live link. The demo video and screenshots show it running. Phone Interface 90% complete to further enhance SMS Flexibility

## Author

[Roxxie Charlie] · [Wilcoxpriscillia@gmail.com]

## Author

[Your Name] · [Email or LinkedIn]
