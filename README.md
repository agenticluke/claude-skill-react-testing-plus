# claude-skill-react-testing-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-orange) ![Skill version](https://img.shields.io/badge/skill-v1.0-blue) ![Dependencies](https://img.shields.io/badge/dependencies-zero-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (238,703 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A zero-dependency Claude Code skill for writing stable, behavior-focused React tests with Testing Library, Vitest or Jest, MSW, axe, and `userEvent`.**

## 🎯 Why

React tests often become coupled to component state, internal hooks, CSS classes, or DOM structure.

This skill is for React developers who want tests based on what users can see and do. It helps Claude choose the right test lane, mock external boundaries, use accessible queries, and cover loading, success, empty, and error states.

It plugs into your existing Claude Code workflow as a single `SKILL.md` file.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/react-testing-plus && curl -fsSL https://raw.githubusercontent.com/claude-skill-react-testing-plus/claude-skill-react-testing-plus/main/skill/SKILL.md -o ~/.claude/skills/react-testing-plus/SKILL.md
```

No package install or runtime dependency is required.

## 🧪 Usage

Ask Claude Code for a behavior-focused test:

```text
Write React Testing Library tests for UserList.

It fetches /api/users, shows a loading status, renders users in a table,
shows an empty message when no users exist, and displays an alert when
the request fails. Use Vitest, MSW, and userEvent.
```

Expected output:

```tsx
test("shows users after loading", async () => {
  render(<UserList />);

  expect(
    screen.getByRole("status", { name: /loading/i }),
  ).toBeInTheDocument();

  expect(
    await screen.findByRole("row", { name: /alice/i }),
  ).toBeInTheDocument();

  expect(
    screen.queryByRole("status", { name: /loading/i }),
  ).not.toBeInTheDocument();
});
```

Claude should keep HTTP mocking at the MSW boundary, leave internal modules real, and select the cheapest reliable lane:

| Behavior | Test lane |
|---|---|
| Form validation or hook states | RTL with Vitest or Jest |
| Focus, layout, canvas, or browser APIs | Browser component test |
| Authentication or cross-page journeys | Playwright or Cypress E2E |

## 🔧 What we changed vs upstream

- Reframed the guidance around stable, user-observable behavior and added explicit coverage of loading, success, empty, and error states.
- Expanded mocking guidance to target external boundaries while keeping internal modules real.
- Replaced the basic library comparison with clearer RTL, browser-component, and E2E test lanes, including concrete examples and a “cheapest reliable lane” rule.
- Refined accessible-query priority and added multiple-match variants, `within` scoping, and a warning about false-positive removal tests.
- Tightened wording and modernized activation criteria while preserving the original React Testing Library, Vitest/Jest, MSW, axe, and `userEvent` focus.

## 📄 License

Released under the [MIT License](LICENSE). The original upstream MIT license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).