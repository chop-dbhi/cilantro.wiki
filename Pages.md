### Workspace

The workspace page is the landing page for Cilantro. This should contain introductory material, high-level information about the data, saved queries, public queries, etc.

#### Layout

General two-column layout with stacked sections.

- left column
  - data summary table
- right column
  - saved queries
  - public queries

### Query

The query page supports search and browse-based interfaces for finding query-enabled concepts. One found, filters can be applied on behalf of the concept.

#### Layout

Two fixed sidebars with main content area.

- left sidebar
  - search input (filters the concept index)
  - collapsable concept index
- main content
  - welcome message (default view)
  - query concept view
    - category, name, description
    - population statistics
    - chart (optional)
    - query control and form for adding filters
- right sidebar
  - distinct count (based on root model)
  - button for clearing all filters
  - list of filters
  - view results button

### Results

The results page displays rows of data relative to the root model. Results are filtered based on the filters applied and the pre-selected columns.

#### Layout

Full page layout with a collapsable right sidebar of filters.

- main content
  - toolbar
    - result count (relative to selected columns)
    - pagination controls
    - page # / page count
    - change columns button
    - export button
    - save/share query button
    - show filters button
- right sidebar (same as on query page)