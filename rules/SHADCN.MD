# shadcn projects (shadcn style)

- shadcn components are generated into `src/shared/components/ui/`. Treat the generated primitives as read-only.
- **Treat shadcn-generated files as read-only.** Files produced by `shadcn` (everything
  inside `src/shared/components/ui/`) are strictly read-only. Leave them unmodified
  unless the user explicitly asks you to. If you need
  different behavior, create a wrapper component or add a new variant in your
  own code rather than patching the generated source.
- **Check available variants and props first.** Always inspect the component's CVA definition and exported props before styling. If an existing `variant`, `size`, or prop handles the visual treatment or behavior, use it instead of adding custom classes or wrapper elements.
- Compose compositions by **props and variants** (`variant`, `size`), not by overriding internal styles.
- **Button icons & hierarchy:** Place icons on the right (trailing) side of buttons; in two-button horizontal layouts make the primary button larger, and in vertical layouts place the primary button on top.
- **Colors & badges:** Style destructive actions as dimmed (not red), avoid green for success, and use badge `variant` props rather than color overrides for state.
- Styling stays in the component definitions. When you must extend, prefer a new variant in the `cva()` config over ad-hoc `className` soup.
- Utility helpers (`cn`, `cva`, `tailwind-merge`) are fine - they are the shadcn mechanism. The ban on `className` applies to **Mantine** projects.
