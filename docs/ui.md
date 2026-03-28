# UI Coding Standards

## Component Library

**Only shadcn/ui components may be used for UI in this project.**

- Do not create custom UI components (buttons, inputs, cards, dialogs, etc.)
- Do not use any other component library (MUI, Chakra, Radix directly, etc.)
- If a shadcn/ui component does not exist for a use case, install it via the CLI:
  ```bash
  npx shadcn@latest add <component-name>
  ```
- All installed components live in `src/components/ui/` and must not be modified

## Date Formatting

Use `date-fns` for all date formatting. Dates must follow this format:

```
1st Sep 2025
2nd Aug 2025
3rd Jan 2026
4th Jun 2024
```

Use the `do MMM yyyy` format token with `format` from `date-fns`:

```ts
import { format } from "date-fns";

format(date, "do MMM yyyy"); // → "1st Sep 2025"
```

Never use `Date.prototype.toLocaleDateString`, `Intl.DateTimeFormat`, or any other date formatting utility.
