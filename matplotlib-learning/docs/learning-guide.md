# Matplotlib quick guide

## The figure and axes

A **Figure** is the complete output image. An **Axes** is one chart area. The common pattern `fig, ax = plt.subplots()` creates both. Use `ax.*` methods to make edits to that chart; this makes notebooks easier to extend to multiple charts.

## Common functions

| Function | Use |
| --- | --- |
| `ax.plot(x, y)` | Show ordered values or trends as lines. |
| `ax.bar(labels, values)` | Compare a small set of named categories. |
| `ax.barh(labels, values)` | Compare categories horizontally, useful for long labels. |
| `ax.scatter(x, y)` | Inspect a relationship between paired numeric values. |
| `ax.hist(values, bins=...)` | See how numeric observations are distributed. |
| `ax.pie(values, labels=...)` | Show a small, meaningful part-to-whole breakdown. |
| `plt.subplots(r, c)` | Create a grid of axes for related charts. |

## Make charts readable

- Add a title with `ax.set_title()` or `ax.set(title=...)`.
- Label axes with `set_xlabel()` and `set_ylabel()`; include units where relevant.
- Use `label=` on plotted series and `ax.legend()` when there is more than one.
- Use markers to make individual measurements visible and a light grid to help read values.
- Call `fig.tight_layout()` to prevent labels from colliding.
- Call `plt.show()` in scripts to display the finished figure.

## Typical problems

- **Mismatched lengths:** x and y need the same number of values.
- **Unclear categories:** bars compare categories; line plots imply ordered progression.
- **Overcrowded pie:** use a bar chart when there are many slices.
- **Unreadable scale:** add units and consider whether the axis range hides differences.
- **CSV path errors:** use paths relative to the project root instead of a personal absolute path.
