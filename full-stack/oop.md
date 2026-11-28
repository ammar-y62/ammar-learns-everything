# OOP: state, behavior, and who owns the rule

A class is worth it when something has identity, a lifecycle, and a rule that must stay true. A function is worth it when the same inputs should always produce the same output and nothing is being protected. OOP is not “make a class for every noun.”

| Kind | Use it for |
| --- | --- |
| Class | Identity, lifecycle, invariants (`Report.submit` only from `draft`) |
| Function | A calculation with no memory (`rate * hours`) |
| Module | Related functions, types, and constants |
| Plain object | Passive data |

```ts
class BankAccount {
  private balance = 100;
  withdraw(amount: number) {
    if (amount <= 0 || amount > this.balance) throw new Error('Invalid withdrawal');
    this.balance -= amount;
  }
}
```

Callers cannot set `balance` to a negative number through the public API. A public setter that accepts any number is not encapsulation. The class also does not serialize two pods. The persisted balance still needs the atomic update in [threading](./threading.md).

`calculateEmissions(rate, hours)` does not need a hierarchy or a stateful service. `class UserFormatter { formatName(first, last) { return `${first} ${last}`; } }` is a function wearing a class.

## Inheritance, composition, polymorphism

`Admin extends User` shares fields and behavior. It also couples the child to the parent’s implementation. Deep trees and a base class that every change has to touch are the usual cost.

Composition passes `AuthService` and `PermissionService` in. Those pieces change without a subclass. Prefer it when the relationship is “uses,” not “is a kind of.” Inheritance is still a fit for a real shared contract, not a ban.

Polymorphism is several implementations of one contract. The caller uses `NotificationSender.send` and does not care whether the sender is email or Slack. Direct measurement, an engineering estimate, and an emission-factor method can share an `EmissionCalculator` interface when the inputs, outputs, and failure rules really match. An interface that exists only so every class has an `I` prefix is ceremony. TypeScript interfaces disappear at runtime. Nest injects a provider token, not the interface type.

**Dependency injection** is receiving `calculator` instead of calling `new DirectCalculator()` inside the method. **Dependency inversion** is the use case depending on that contract instead of on Drizzle or the SDK. DI is how you wire it. DIP is which way the knowledge points. They are not the same idea. The layering version of that is in [backend architecture styles](./backend-architecture-styles.md).

| Principle | The useful reading |
| --- | --- |
| SRP | One coherent reason to change. A `generate()` that calls validate, calculate, save, PDF, email, and S3 is a problem when those details live in the method. A thin coordinator that delegates them can still be one job |
| OCP | Add a behavior at a real extension point. Do not build extension points for variations you do not have |
| LSP | A subtype must keep the promises callers of the base already rely on |
| ISP | Small contracts. Do not force a caller to implement methods it does not have |
| DIP | Policy depends on a stable contract. Infrastructure implements it |

## Where the rule lives

An **anemic** model is data, with the rules in services. Fine for simple CRUD. A **rich** model keeps the transition on the object:

```ts
class Report {
  private status = 'draft';
  submit() {
    if (this.status !== 'draft') throw new Error('Only drafts can be submitted');
    this.status = 'submitted';
  }
}
```

That rule does not belong only in React, and it should not be reimplemented in every controller. The database still has to reject a conflicting write. The object does not see the other request.

An **entity** is this report, identified by id. A **value object** is a quantity and a unit, identified by the values. A **DTO** is `CreateReportDto` at the boundary. A **persistence model** is the row. Those four can differ. A **domain service** holds a rule that does not sit naturally on one entity. Full domain-driven folders pay off when the invariants and the rate of business change justify them.

Mutating a shared object couples everyone who holds it. A copy (`{ ...report, status: 'submitted' }`) makes the transition explicit. Immutability does not fix two pods writing one row.

Smells: a god class, a service that is a junk drawer, a deep hierarchy, an interface per class, get/set with no rule, a pattern with no variation, a cycle, a hidden side effect, a singleton that is secretly global mutable state.

## In this codebase

**Workflow state.** `BaseWorkflowStateService` is a template method: shared navigation and the rule that an archived workflow cannot be edited. Many state services extend it. Seven generic parameters make the base hard to read, and a subclass can assume things the base does not show. The inheritance is justified only while the lifecycle really is shared. A row lock or a transaction on the write is not inherited for free. Check the write path. See [code quality](./code-quality.md) for the same base class as a change-risk.

**Additive reconciliation.** A subclass overrides `assertAdjustmentsExistForSelection()` with an empty body. Additive L5 does not use an adjustment list. Callers of the base helper can no longer trust that the assertion ran. That is the Liskov question: the subtype dropped a guarantee. A strategy selected for the additive case would make the difference explicit. Some independent reads use `Promise.all`. The sequential writes across groups were assumed necessary and not fully proven.

**Unit of work.** The transaction sits in async context instead of a parameter. Nested calls join it. That is a real trade for less noise, and the dependency is no longer in the constructor. After commit, using the context should fail. Savepoints and `Promise.all` on one transaction do not compose. This is the case where an ambient dependency is deliberate and has to be documented.

**Calculation template.** `BaseCalculationService` runs pre-check, calculate, post-check, and turns thrown failures into a `CalculationResult`. The default post-check is `output as TOutput`. That cast does not prove the value matches the type. A subclass that does not override it can let a bad output through. A caller that forgets to check the success flag might commit it. Inspected subclasses do override the check. Not every subclass and caller was audited.

**Functions.** The ensemble calculator and the token-block index are input to output. The index may use a local map and then hand workers a cloneable snapshot. Those do not need a Nest class to be testable.

## Review questions

- Does this type have identity and a rule, or is it a calculation?
- If a subclass overrides a hook, what promise of the base did it drop?
- Can two requests break the invariant the object thinks it owns?
- Is the collaborator in the constructor, or hiding in async context?
- Would a new variation be a new implementation of a contract you already have, or a new layer you do not need?

## Corrected misunderstandings

| Wrong | Right |
| --- | --- |
| Domain logic belongs in a class | A stateless calculation is a function. A class earns its place by protecting state |
| A private field makes the balance safe in production | It stops casual mutation in this process. Concurrent requests need the database |
| Inheritance is always worse than composition | Inheritance fits a shared contract. It hurts when children are forced to change together or when a subclass drops a base guarantee |
| One interface per class is good design | Add an interface where callers must vary the implementation |
| DI and dependency inversion are the same | DI wires the object. Inversion means the policy does not import the database client |
| SRP means one method, or means the coordinator cannot call email and S3 | It means one reason to change. Delegation can leave a thin orchestration function |
| The React form is enough to guard `draft → submitted` | The rule lives with the domain behavior, and the write path has to enforce it again |
| `as TOutput` checked the result | It tells the compiler to trust you. The subclass override is what actually validates |
