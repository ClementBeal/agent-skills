---
name: unit-test-outcome-first
description: Write, refactor, or review unit tests with an outcome-first black-box approach. Use when creating tests in any language/framework, especially when tests are coupled to internals (mock call counts, private helper calls, internal call order) instead of validating observable behavior such as returned values, thrown errors, and state/output changes.
---

# Unit Test Outcome First

## Execution Contract

Treat the unit as a black box.
Assert observable results, not internal steps.
Keep each test as short as possible while preserving clarity.
Prefer one behavior per test.

## Hard Rules

Assert only outcomes that matter to the caller:
- Return value
- Thrown error
- Observable state change
- Observable output (event, message, persisted record)

Ban assertions tied to implementation details:
- Internal function call assertions
- Private/helper method call assertions
- Internal call order assertions
- Assertions on intermediate internal variables

Use mocks to control test boundaries, not to prove internal execution paths.

## Mocking Policy

Use mocks/stubs only for external boundaries or nondeterministic dependencies:
- Database/repository access
- HTTP/API/network access
- File system
- Time, randomness, process environment

Do not mock internal pure helpers from the same unit domain only to observe calls.

When using mocks, keep assertion priority strict:
1. Assert return value, thrown error, or observable state/output.
2. Treat interaction assertions as secondary and optional.

Ban `toHaveBeenCalled*` assertions by default in business-logic unit tests.

Allow interaction assertions only for adapter/proxy/bridge units where forwarding the call is the public contract.
When using this exception, state it explicitly in the test name or comment.

## Naming Rules

Name tests by behavior and condition, not by implementation.
Use patterns like:
- `returns <result> when <condition>`
- `throws <error> when <condition>`
- `updates <state> when <action>`

Avoid names like:
- `calls helperX`
- `invokes serviceY twice`
- `uses branch Z`

## Writing Workflow

1. Identify the public contract of the unit.
2. Pick representative inputs: nominal case, edge case, failure case.
3. Assert only the expected observable result.
4. Remove unnecessary mocks and interaction assertions.
5. Check refactor resistance: the test must still pass after internal rewrites that keep behavior identical.

## Good vs Bad Examples

Bad (implementation-coupled):

```ts
it('calls multiply once', () => {
  const spy = vi.spyOn(math, 'multiply');
  power2(4);
  expect(spy).toHaveBeenCalledTimes(1);
});
```

Good (outcome-first):

```ts
it('returns 16 when input is 4', () => {
  expect(power2(4)).toBe(16);
});
```

Bad (internal flow assertion):

```ts
it('calls normalize before hashing', () => {
  const normalizeSpy = vi.spyOn(utils, 'normalize');
  const hashSpy = vi.spyOn(utils, 'hash');
  processEmail(' A@B.COM ');
  expect(normalizeSpy).toHaveBeenCalledBefore(hashSpy);
});
```

Good (behavior assertion):

```ts
it('returns the same id for equivalent email formats', () => {
  expect(processEmail(' A@B.COM ')).toBe(processEmail('a@b.com'));
});
```

Bad (mocking used to test implementation):

```ts
it('calls repo once with id', async () => {
  const spy = vi.spyOn(userRepo, 'findById').mockResolvedValue({ id: 'u1', name: 'Lea' });
  await getUserProfile('u1');
  expect(spy).toHaveBeenCalledWith('u1');
});
```

Good (mocking used to control dependency, assert behavior):

```ts
it('returns public profile when user exists', async () => {
  vi.spyOn(userRepo, 'findById').mockResolvedValue({ id: 'u1', name: 'Lea', email: 'lea@acme.dev' });
  await expect(getUserProfile('u1')).resolves.toEqual({ id: 'u1', displayName: 'Lea' });
});
```

## Review Checklist

Reject a unit test if any statement is true:
- It mainly verifies that another function was called.
- It breaks when internals are refactored but public behavior is unchanged.
- It contains more setup/mocking than behavior assertion.
- Its name describes implementation steps instead of expected behavior.
- It uses only `toHaveBeenCalled*` assertions for business logic.
- It mocks internal helpers only to observe interactions.

Accept a unit test when all statements are true:
- It validates a clear user-visible or caller-visible outcome.
- It is short, readable, and behavior-focused.
- It would remain valid after internal refactoring.
- If it uses interaction assertions, the unit is explicitly an adapter/proxy/bridge.
