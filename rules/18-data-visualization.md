# Data Visualization and Dashboard UX

## Choose a chart for the question

- **Comparison:** bars or dot plots are often clearest.
- **Trend over time:** line charts or area charts when cumulative magnitude matters.
- **Part-to-whole:** stacked bars or a pie/donut only when there are few categories and the whole is meaningful.
- **Distribution:** histogram, box plot, violin plot, or density plot according to audience and detail.
- **Relationship:** scatter plot; use trend lines only when statistically appropriate.
- **Geography:** maps only when spatial location is meaningful to the decision.
- **Composition over time:** stacked area or stacked bars only when segment changes remain interpretable.
- **Exact lookup:** use a table rather than forcing a chart.

Do not choose a chart because it looks attractive. State the analytical question first.

## Visual integrity

- Use honest scales and clearly label truncated axes.
- Start bar charts at zero unless there is a clear, disclosed reason not to; avoid distorted comparisons.
- Label units, dates, categories, and definitions.
- Show data source and freshness for operational or business dashboards.
- Do not imply precision beyond the source data.
- Use consistent scales when comparing similar charts.
- Avoid 3D charts and unnecessary decoration.
- Minimize non-data ink while preserving context and readability.
- Use direct labels or a clear legend.
- Do not use color alone to distinguish series; provide labels, patterns, or table alternatives.
- Use accessible contrast and color palettes that remain distinguishable for color-vision differences.

## Dashboard layout

- Put the most decision-relevant metrics first.
- Define each KPI, calculation, time window, unit, target, and owner.
- Show context: change over time, comparison baseline, segment, and freshness.
- Avoid mixing incompatible time periods or grains.
- Keep filters visible and communicate when a filter changes the data.
- Provide drill-down paths for users who need detail.
- Design loading, empty, error, partial-data, and stale-data states.
- Keep totals, subtotals, and filters mathematically consistent.

## Advanced visual forms

- **Sparklines:** use for compact trend context; label the period and avoid implying exact values when none are shown.
- **Heatmaps:** use for intensity across two dimensions; include scale and clear labels.
- **Treemaps:** use for nested part-to-whole data; provide a table or list alternative for precise comparison.
- **Small multiples:** use repeated charts with consistent scales to compare segments.
- **Data tables:** support sorting, filtering, pagination, sticky headers only when helpful, and accessible row/column headers.
- **Real-time updates:** show when data was last updated and avoid jumping values that disrupt reading.
- **Missing data:** distinguish zero, null, unavailable, suppressed, and not applicable.

## Analytical integrity

- Do not infer causation from correlation.
- Explain denominators and cohort definitions.
- Account for outliers, missing values, duplicates, and time-zone boundaries.
- Make aggregation logic explicit.
- Do not hide inconvenient categories or cherry-pick date ranges.
- Provide a table or downloadable detail when users need exact values.
- Keep calculations reproducible and test transformations.
