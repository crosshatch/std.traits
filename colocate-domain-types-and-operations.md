---
name: colocate-domain-types-and-operations
path: "**/*.{ts,tsx,mts,cts}"
subject: Core domain types that a module exports, and functions that operate on a domain type imported from another module or build one from another domain type. Types that are not exported, or that no other module imports, are out of scope, such as a stored row, a script's record or a function's options.
assertion: Each definition lives in the module it belongs to. An exported type that other modules import without the rest of its module, and that shares no field, input or result with the other types there, has a module of its own. An exported function that operates on an imported domain type, and whose body refers to nothing else declared in its own file, lives in the module of that type. So does a function, exported or private, that does nothing but build the type from another domain type, which is then named from<Source> and called through that module. Allowed are related types in one module, such as a record with its parts, or a request with its answer; a function that refers to a constant, helper or type of its own file; a function whose move would make the type's module import a module it does not import yet; a function whose only imported domain types are identifiers or units, such as a WorkspaceId or a time in milliseconds; a parser that builds the type from text or another outside format; a function that only scripts or tests call and that stays with them; a closure over the enclosing operation's local values; and a direct call to a schema's own constructor.
purpose: Someone looking for what can be done with a type finds it beside the type, and adapters don't grow domain rules of their own. Rules that rest on a module's own constants stay with them, so a widely used type's module doesn't gather every rule that touches it, nor what those rules depend on.
---

```diff
 // Invoice.ts
 export const Invoice = S.Struct({ id: InvoiceId, total: Money, lines: S.Array(InvoiceLine) })
 export const InvoiceLine = S.Struct({ item: S.String, price: Money }) // a part of Invoice: stays
-export const Refund = S.Struct({ reason: S.String, amount: Money })
+export const fromOrder = (order: Order) => Invoice.make({ id: order.id, total: order.total, lines: order.lines })
+export const isOverdue = (invoice: Invoice, now: Date) => invoice.dueAt < now

+// Refund.ts: imported by itself elsewhere
+export const Refund = S.Struct({ reason: S.String, amount: Money })

-// isInvoiceOverdue.ts
-export const isInvoiceOverdue = (invoice: Invoice, now: Date) => invoice.dueAt < now

 // Billing.ts
-const invoiceOf = (order: Order) => Invoice.make({ id: order.id, total: order.total, lines: order.lines })
-const invoice = invoiceOf(order)
+const invoice = Invoice.fromOrder(order)

 // Reminders.ts
 const REMIND_AFTER_DAYS = 14
 // Uses this file's own constant: stays
 export const needsReminder = (invoice: Invoice, now: Date) => daysBetween(invoice.dueAt, now) > REMIND_AFTER_DAYS
```
