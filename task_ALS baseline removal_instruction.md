# Task Preprocessing / Baseline Removal - ALS baseline removal

_Difficult Level Easy_

_Sub Task Baseline Removal_

## Task Overview

Implement ALS baseline removal for Baseline Removal.

## References and Resources

- 2004 - Eilers - Parametric Time Warping.pdf
- Supporting information.zip
- [pybaselines package](https://pybaselines.readthedocs.io/en/latest/index.html)
---

## Phase 1: Algorithm Implementation

Implement the algorithm in a Jupyter notebook, ensuring it reads input data correctly, produces valid output, and includes appropriate visualizations. Validate with holdout dataset and benchmark performance.

**Inputs:**

- `BSA_sample_data.csv`
- `Simulation_data.csv`
- `class_label.csv`
- [Other testing data]

**Steps:**

- Load and explore input data
- Implement the algorithm
  - Verify licensing and permissions
  - Adapt code as needed for integration
  - Add clear inline comments and docstrings
- Generate output in the required format
- Test with holdout dataset and create visualizations
- Benchmark performance metrics
- Record diffs and errors encountered

---

## Phase 2: Algorithm Annotation and Explanation

In the same Jupyter notebook, add comprehensive markdown documentation explaining the algorithm:

- **Introduction**
  - What is this algorithm and its purpose?
  - Mathematical formulation (equations if applicable)
  - Expected behavior and use cases
  - Put down a flow chart if applicable
- **Parameters**
  - Define all hyperparameters and their ranges
  - Explain how parameter changes affect output
  - Provide tuning guidance
- **Visualization Guide**
  - Explain why each visualization is necessary
  - Describe how to interpret the results
  - Link visualizations to algorithm behavior
- **Typical Issues**
  - How abnormal parameters affect the algorithm
  - How abnormal data impacts results
  - Potential problems and failure modes
  - Known limitations and constraints

**Output Specification:**

- **If Preprocessing Task**: Output should be a modified dataframe (`.df`) saved and documented with schema changes
- **If Analytics/Methods Task**: Output should include objects containing all analytics results and corresponding visualizations (plots, tables, metrics)

---

## Phase 3: SpectraGuru Streamlit Integration

Integrate the algorithm into the SpectraGuru Streamlit application after testing is complete.

**Function Structure:**

- Create modular functions in the project's `modules/` directory following naming convention: `[function].py`
- Function names should follow snake*case with descriptive action verbs: `get*[object]()`, `compute*[result]()`, `search*[target]()`, or algorithm name: `pca()`, `hierarchical_clustering_tree()`, `mixed_gauss_lorentz()`
  - **Examples**: `get_db_connection()`, `compute_relevance()`, `search_database()`, `style_altair_chart()`, `tsne()`, `mixed_gauss_lorentz()`
  - Avoid abbreviations unless widely recognized (PCA, TSNE, GLF)
- Each function should have clear inputs/outputs and comprehensive docstrings
- Functions must accept session state data (e.g., `st.session_state.df`), and parameters from the side bar (if needed) as primary input
- Separate data processing from UI interaction logic

**Streamlit Layout:**

- **Left Sidebar (Parameter Tuning)**: Place all adjustable parameters here
  - Provide sensible defaults that work for the majority of use cases
  - For computationally intensive models: add guardrails (max iterations, max data intake, timeout limits)
- **Main Panel (Right Side)**: Reserved for main operations
  - Interactive visualizations
  - Data export/download functionality
  - Results summary and interpretation

**Steps:**

- Create a new feature branch from `dev` with naming: `[your-name]/[algorithm-name]`
- Refactor the notebook implementation into modular, production-ready functions
  - Use clear naming conventions following the project style guide
  - Add comprehensive inline comments and docstrings
- Design inputs to accept session state data with validation
- Design outputs: processed dataframe (preprocessing) or results object (analytics)
- Test integration: verify parameter tuning on sidebar and main operations on right panel work correctly
- Submit for code review and merge to `dev` after approval

---

## Phase 4: Documentation

Create comprehensive documentation for the implementation at https://fengboma.github.io/docs.spectraguru/

**Steps:**

- Create a documentation branch with naming: `docs/[algorithm-name]`
- Navigate to the appropriate section in `doc/[category]/` and create a new markdown file
- Follow the project documentation template with these sections:
  - **Introduction**: Purpose, use cases, and key features
  - **How to Use**: Step-by-step guide with screenshots/examples
  - **Algorithm Behavior**: Expected outputs and edge cases
  - **Method**: Technical details and parameters
  - **References**: Links to papers, resources, and citations
- Include visualizations, interpretation guide, and performance benchmarks
- Submit for review and merge to documentation branch

---

## Supporting Information

### Performance Metrics & Benchmarking

**Expected Deliverables:**

- Execution time on standard datasets (min, max, average)
- Accuracy/error metrics (applicable to your algorithm type)
- Scalability notes (how performance changes with data size)
- Comparison to baseline methods (if applicable)

### Holdout Dataset

**Definition:** A reserved portion of data (typically 10-20%) not used during algorithm development or training.

**Where it comes from:**

- Specified in the Task Overview or References section
- If not provided, allocate from the input data before development begins
- Document the selection method and seed (for reproducibility)

**Use:** Final validation to ensure the algorithm generalizes well to unseen data.

### Code Review Checklist

Before submitting for review, verify:

**Functionality:**

- ✓ Algorithm runs without errors on all input datasets
- ✓ Output matches expected format and values
- ✓ Edge cases handled gracefully (empty data, null values, extreme parameters)
- ✓ Holdout dataset validation successful

**Code Quality:**

- ✓ All functions have comprehensive docstrings
- ✓ Code follows project style guide and naming conventions
- ✓ No hardcoded values; all configurable via parameters
- ✓ Error handling and logging in place

**Integration (Phase 3):**

- ✓ Sidebar parameters are functional with default values
- ✓ No computational delays > acceptable threshold
- ✓ Session state handling correct (data persistence)
- ✓ Main panel visualizations render and export correctly

**Documentation:**

- ✓ Algorithm explanation clear and complete
- ✓ Parameter descriptions with recommended ranges
- ✓ Typical issues section addresses real failure modes
- ✓ Performance metrics reported
- ✓ Examples and screenshots included
- Submit for review and merge to documentation branch
