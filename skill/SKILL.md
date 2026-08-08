---
name: react-testing
description: React component testing with React Testing Library, Vitest or Jest, MSW network mocking, axe accessibility assertions, and clear boundaries between component and Playwright or Cypress end-to-end tests. Use when writing or fixing tests for React components, hooks, or pages.
origin: ECC
---

# React Testing

Write behavior-focused tests for React components, hooks, and pages. Prefer tests that describe user-visible outcomes and remain stable when implementation details change.

## When to Activate

Use this skill when:

- Writing or repairing tests for React components, hooks, or pages
- Adding coverage to legacy components
- Migrating from Enzyme or implementation-focused tests
- Configuring Vitest or Jest for React
- Mocking HTTP requests
- Adding automated accessibility checks
- Choosing between JSDOM component tests, browser component tests, and end-to-end tests

## Core Principle

Test what users can observe and do.

A good test should:

- Render the component with its production providers
- Find elements through accessible roles, names, labels, or visible text
- Interact through `userEvent`
- Assert visible output or observable side effects
- Cover loading, success, empty, and error states when applicable

Do not:

- Inspect component state
- Assert props passed to child components
- Verify that internal hooks were called
- Mock React or the component under test
- Count renders unless render frequency is itself a documented requirement
- Depend on CSS classes or DOM nesting that users cannot observe

Mock external boundaries such as HTTP APIs, time, storage, browser APIs, and third-party SDKs. Prefer real internal modules.

## Choose the Test Lane

| Lane | Use when |
|---|---|
| React Testing Library with Vitest | The project uses Vite, Remix, or native ESM |
| React Testing Library with Jest | The project uses Next.js, CRA, or an established Jest setup |
| Playwright Component Testing | Behavior requires a real browser engine, layout, focus, CSS, canvas, media, or browser APIs |
| Cypress Component Testing | The project already standardizes on Cypress component tests |
| Playwright or Cypress E2E | The behavior crosses pages, browser storage, authentication, backend services, or complete user journeys |

Keep each behavior in the cheapest reliable lane. Do not duplicate the same assertions across RTL, browser component tests, and E2E tests.

Examples:

- Form validation and submission callback: RTL
- Hook loading and error states: RTL with MSW
- Focus trapping in a modal: browser component test
- Color contrast and responsive layout: browser test
- Login, checkout, or route-to-route workflow: E2E

## Query Priority

Use queries in this order:

1. `getByRole` with an accessible name
2. `getByLabelText`
3. `getByPlaceholderText`, `getByText`, or `getByDisplayValue`
4. `getByAltText` or `getByTitle`
5. `getByTestId` only when no meaningful accessible query exists

```tsx
screen.getByRole("button", { name: /save/i });
screen.getByLabelText(/email/i);
screen.getByTestId("canvas-surface"); // Acceptable for a non-semantic canvas.
```

Choose the variant by timing and expected cardinality:

- `getBy*`: the element must exist now
- `queryBy*`: the element may be absent, especially for absence assertions
- `findBy*`: the element should appear asynchronously
- `getAllBy*`, `queryAllBy*`, `findAllBy*`: multiple matches are expected

Scope repeated content with `within`:

```tsx
const row = screen.getByRole("row", { name: /alice/i });
expect(within(row).getByRole("button", { name: /delete/i })).toBeEnabled();
```

Do not use `queryBy*` before `waitForElementToBeRemoved`. If the element is already missing, the test can pass without observing the transition.

## User Interaction

```tsx
import userEvent from "@testing-library/user-event";

test("submits the entered email", async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(<UserForm onSubmit={onSubmit} />);

  await user.type(screen.getByLabelText(/email/i), "user@example.com");
  await user.click(screen.getByRole("button", { name: /save/i }));

  expect(onSubmit).toHaveBeenCalledWith({ email: "user@example.com" });
});
```

Rules:

- Create one `userEvent.setup()` instance per test
- Await every `userEvent` call
- Prefer `userEvent` to `fireEvent`
- Use `fireEvent` only for low-level events that `userEvent` does not support
- Do not wrap `userEvent` calls in `act`; Testing Library handles them
- Use fake timers only when time is part of the behavior, and connect them to `userEvent.setup({ advanceTimers })`

Vitest timer example:

```tsx
vi.useFakeTimers();
const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });

await user.click(screen.getByRole("button", { name: /start/i }));
await vi.advanceTimersByTimeAsync(1_000);

expect(screen.getByText(/finished/i)).toBeInTheDocument();
vi.useRealTimers();
```

Restore real timers in cleanup if the test can fail before the final line.

## Async Behavior

```tsx
expect(await screen.findByText(/loaded/i)).toBeInTheDocument();

await waitFor(() => {
  expect(saveSpy).toHaveBeenCalledTimes(1);
});

await waitForElementToBeRemoved(
  screen.getByRole("status", { name: /loading/i }),
);
```

Use:

- `findBy*` for one element that will appear
- `waitFor` for an assertion that must eventually pass
- `waitForElementToBeRemoved` for an existing element that must disappear

Do not:

- Add arbitrary `setTimeout` delays
- Put interactions inside `waitFor`
- Use `waitFor` when a synchronous `getBy*` assertion is enough
- Catch a failed query merely to make the test continue

When asserting absence after an interaction, wait for the triggering state change first, then use `queryBy*`.

## Network Mocking with MSW

Use MSW at the network boundary so the component and its data-fetching code run normally.

### Shared Setup

```ts
// test/server.ts
import { HttpResponse, http } from "msw";
import { setupServer } from "msw/node";

export const handlers = [
  http.get("/api/users/:id", ({ params }) =>
    HttpResponse.json({ id: params.id, name: "Alice" }),
  ),

  http.post("/api/users", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: "new-id", ...body }, { status: 201 });
  }),
];

export const server = setupServer(...handlers);
```

```ts
// test/setup.ts
import "@testing-library/jest-dom/vitest";
import { server } from "./server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

For Jest, import `@testing-library/jest-dom` instead.

Keep `onUnhandledRequest: "error"` enabled. Unexpected requests should fail tests rather than reach a real service. Tests must not depend on external network access.

### Per-Test Overrides

```tsx
test("shows an error when loading fails", async () => {
  server.use(
    http.get("/api/users/:id", () =>
      HttpResponse.json({ message: "Failed" }, { status: 500 }),
    ),
  );

  renderWithProviders(<UserPage id="1" />);

  expect(
    await screen.findByRole("alert", { name: /something went wrong/i }),
  ).toBeInTheDocument();
});
```

Add explicit tests for relevant edge cases:

- Empty results
- Validation errors
- Unauthorized responses
- Server errors
- Slow responses and loading UI
- Request cancellation or unmounting
- Malformed payloads, if the application handles them

Do not assert MSW implementation details. Assert the UI result or capture the request only when its method, URL, or payload is part of the contract.

## Provider Wrapping

Centralize production-like providers in a test utility. Create stateful provider instances once per render.

```tsx
// test/test-utils.tsx
import type { ReactElement, ReactNode } from "react";
import {
  render,
  type RenderOptions,
} from "@testing-library/react";
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";

type Options = Omit<RenderOptions, "wrapper"> & {
  route?: string;
};

export function renderWithProviders(
  ui: ReactElement,
  { route = "/", ...options }: Options = {},
) {
  window.history.pushState({}, "Test", route);

  const queryClient = new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });

  function Wrapper({ children }: { children: ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <MemoryRouter initialEntries={[route]}>
          {children}
        </MemoryRouter>
      </QueryClientProvider>
    );
  }

  return {
    queryClient,
    ...render(ui, { wrapper: Wrapper, ...options }),
  };
}

export * from "@testing-library/react";
```

Import shared utilities consistently:

```tsx
import {
  renderWithProviders,
  screen,
} from "../test/test-utils";
```

Important edge cases:

- Do not share a `QueryClient`, store, or mutable provider instance across tests
- Disable retries to prevent slow or flaky failure tests
- Provide route entries when route parameters or navigation matter
- Expose provider instances only when a test needs to inspect a public cache or dispatch an external update
- Clean up global state, mocks, storage, and timers after each test

## Custom Hook Testing

Use `renderHook` when the hook has a meaningful public API that is difficult to exercise through a component. Prefer a component test when the hook exists only to support that component.

```tsx
import { act, renderHook, waitFor } from "@testing-library/react";

test("useCounter changes the count", () => {
  const { result } = renderHook(() => useCounter(0));

  act(() => result.current.increment());
  expect(result.current.count).toBe(1);

  act(() => result.current.decrement());
  expect(result.current.count).toBe(0);
});
```

For context-dependent hooks, instantiate providers outside the wrapper function:

```tsx
test("useUser loads a user", async () => {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  }

  const { result } = renderHook(() => useUser("1"), {
    wrapper: Wrapper,
  });

  await waitFor(() => {
    expect(result.current.isSuccess).toBe(true);
  });

  expect(result.current.data).toEqual({ id: "1", name: "Alice" });
});
```

Rules:

- Wrap direct synchronous state changes in `act`
- Test only the hook's public return value and observable effects
- Use `rerender` to test changing inputs
- Use `unmount` to test cleanup behavior
- Do not recreate clients or stores during wrapper rerenders

## Accessibility Assertions

Use semantic assertions in every interaction test. Add axe as a supplemental automated check.

```tsx
import { axe, toHaveNoViolations } from "jest-axe";

expect.extend(toHaveNoViolations);

test("UserCard has no detected accessibility violations", async () => {
  const { container } = render(<UserCard user={mockUser} />);

  expect(await axe(container)).toHaveNoViolations();
});
```

Use the equivalent Vitest integration when the project uses Vitest.

Also test behavior that axe cannot prove:

- Every control has the correct accessible name
- Keyboard users can reach and operate controls
- Focus moves correctly after opening or closing dialogs
- Errors are associated with their fields
- Status updates are announced when required
- Disabled and expanded states are exposed semantically

JSDOM does not provide reliable layout, rendered CSS, color contrast, or full focus behavior. Test those concerns in a real browser.

Automated axe checks do not replace manual accessibility review.

Cross-reference `../accessibility/SKILL.md` when that skill exists in the repository.

## Snapshot Tests

Avoid large snapshots of rendered component trees. They are noisy, couple tests to markup, and are easy to approve without review.

A small snapshot can be appropriate for:

- A stable serialized data structure
- A compact generated configuration
- A deliberate, reviewable accessibility tree fragment
- A regression where exact text formatting is the contract

Prefer focused assertions for component behavior.

## Concrete Example

The following test covers loading, successful rendering, user interaction, and an HTTP mutation without mocking component internals:

```tsx
import { HttpResponse, http } from "msw";
import userEvent from "@testing-library/user-event";
import {
  renderWithProviders,
  screen,
  waitForElementToBeRemoved,
} from "../test/test-utils";
import { server } from "../test/server";
import { UserPage } from "./UserPage";

test("loads a user and saves the edited name", async () => {
  const user = userEvent.setup();
  let submittedBody: unknown;

  server.use(
    http.get("/api/users/1", () =>
      HttpResponse.json({ id: "1", name: "Alice" }),
    ),
    http.put("/api/users/1", async ({ request }) => {
      submittedBody = await request.json();
      return HttpResponse.json({ id: "1", name: "Alicia" });
    }),
  );

  renderWithProviders(<UserPage id="1" />);

  await waitForElementToBeRemoved(
    screen.getByRole("status", { name: /loading user/i }),
  );

  const nameInput = screen.getByRole("textbox", { name: /name/i });
  await user.clear(nameInput);
  await user.type(nameInput, "Alicia");
  await user.click(screen.getByRole("button", { name: /save/i }));

  expect(
    await screen.findByRole("status", { name: /user saved/i }),
  ).toBeInTheDocument();
  expect(submittedBody).toEqual({ name: "Alicia" });
});
```

## Completion Checklist

Before finishing:

- Tests assert behavior rather than implementation
- Queries use accessible roles and names where possible
- Every `userEvent` call is awaited
- Async assertions use `findBy*`, `waitFor`, or removal helpers
- Unexpected network requests fail through MSW
- Stateful providers are isolated per test
- Loading, success, empty, and error states are covered as appropriate
- Global mocks, storage, timers, and handlers are restored
- Browser-dependent behavior is assigned to a browser test
- The test fails for the intended reason when the behavior is broken