 WorkbookX
Enterprise Spreadsheet Intelligence & Change Risk Analysis Platform

WorkbookX is an intelligent spreadsheet change analysis platform that helps identify, explain, and assess modifications across Excel workbooks and CSV files.

Unlike conventional file comparison tools, WorkbookX analyzes spreadsheet changes at the cell and formula levels, maps calculation dependencies, detects circular references, evaluates potential downstream impact, and provides structured risk insights.

The platform combines spreadsheet processing, formula intelligence, graph algorithms, and deterministic risk analysis into a unified workflow.

---

 Product Preview

<!-- Add actual application screenshots to the screenshots/ directory before enabling these images. -->

 Dashboard
![WorkbookX Dashboard](<img width="1895" height="846" alt="Screenshot 2026-12-09 002947" src="https://github.com/user-attachments/assets/6df4844f-5f64-493a-84c5-6289aec28ecd" />
)

 Spreadsheet Comparison
![WorkbookX Comparison Results](<img width="1087" height="692" alt="Screenshot 2026-12-09 003029" src="https://github.com/user-attachments/assets/7502a376-a265-40be-b08d-1c9856d9ded7" />
)

 Formula Dependency Analysis
![WorkbookX Dependency Graph](<img width="1420" height="477" alt="Screenshot 2026-12-09 003015" src="https://github.com/user-attachments/assets/d9def540-ddbf-427b-bdf9-f8d9e359427a" />
)

---

 Key Features

 1. Spreadsheet Comparison
- Compare Excel (`.xlsx`, `.xls`) and CSV files.
- Detect added and removed worksheets.
- Identify added, removed, and modified cells.
- Distinguish value changes from formula modifications.
- Detect formulas replaced by hardcoded constants.
- Apply floating-point tolerance to reduce precision-related false differences.

 2. Formula Intelligence
- Tokenize formulas into operators, references, and ranges.
- Identify formula operator changes.
- Extract cross-sheet cell references.
- Detect broken spreadsheet references and common formula errors.
- Explain formula modifications through structured analysis.

 3. Dependency Graph Analysis
- Build directed graphs representing formula dependencies.
- Visualize relationships using Cytoscape.js.
- Detect circular dependencies using graph algorithms.
- Identify direct and indirect dependent cells.
- Trace downstream impact paths using Breadth-First Search.

4. What-If Scenario Simulation
- Simulate selected input changes.
- Evaluate supported spreadsheet expressions using a controlled recursive-descent evaluator.
- Recalculate supported downstream dependencies.
- Handle unsupported formula functions safely.

 5. Formula Anomaly Detection
- Identify inconsistent formula patterns within spreadsheet columns.
- Detect potential formula gaps and hardcoded values in formula sequences.
- Highlight formula-pattern deviations for review.

 6. Data Quality Validation
- Validate non-negative numeric values.
- Identify missing required values.
- Check numeric ranges.
- Detect duplicate identifiers.

 7. Risk Analysis & Governance
- Calculate a deterministic composite risk score.
- Consider change severity and downstream impact.
- Identify circular dependency and formula anomaly findings.
- Support review and sign-off workflows.

 8. Version History & Audit Reports
- Maintain file-based spreadsheet snapshots.
- Compare saved versions.
- Generate structured audit information.
- Export supported reports in JSON and CSV formats.

---

 System Architecture

WorkbookX follows a modular client-server architecture.

```mermaid
flowchart TD
    A[User] --> B[React Client]
    B --> C[Express REST API]
    C --> D[File Upload and Validation]
    D --> E[Spreadsheet Parser - SheetJS]
    E --> F[Workbook Comparison Engine]
    F --> G[Formula Intelligence]
    G --> H[Dependency Graph Analysis]
    H --> I[Impact Analysis]
    F --> J[Formula Anomaly Detection]
    F --> K[Data Quality Validation]
    I --> L[Risk Analysis and Governance]
    J --> L
    K --> L
    L --> M[Structured Results and Audit Reports]
    M --> B
```

 Architecture Components

| Component | Responsibility |
|---|---|
| React Client | User interface and result visualization |
| Express REST API | Request handling and API orchestration |
| SheetJS Parser | Spreadsheet content extraction |
| Comparison Engine | Worksheet and cell-level change detection |
| Formula Intelligence | Formula tokenization and change analysis |
| Dependency Graph | Formula relationship representation |
| Impact Analysis | Direct and indirect dependency analysis |
| Risk Engine | Deterministic risk evaluation |
| Audit Services | Snapshot and report management |

---

 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 18, JavaScript, Vite 6 |
| UI & Visualization | Cytoscape.js, Lucide React, CSS3 |
| Backend | Node.js, Express.js |
| Spreadsheet Processing | SheetJS |
| Graph Algorithms | Tarjan's SCC, DFS, BFS |
| Formula Processing | Formula Tokenization, Recursive-Descent Parsing |
| Testing | Node.js Native Test Runner, Vitest |
| Development Tools | npm, Git, GitHub, Visual Studio Code |

---

 Core Engineering Concepts

WorkbookX applies fundamental computer science concepts to practical spreadsheet analysis.

- **Set-based comparison:** Identifies differences between worksheet and cell address collections.
- **Formula tokenization:** Extracts structured references, ranges, and operators from spreadsheet expressions.
- **Directed graphs:** Represents relationships between formula-dependent cells.
- **Tarjan's Strongly Connected Components:** Identifies circular dependency components.
- **Breadth-First Search:** Traces downstream dependencies and shortest impact paths.
- **Depth-First Search:** Supports graph traversal and cycle detection.
- **Recursive-descent parsing:** Evaluates supported formula expressions without using JavaScript `eval()`.
- **Deterministic risk scoring:** Combines weighted findings and impact-related penalties into a transparent risk index.

---

 How It Works

1. **Upload:** Provide the original and modified spreadsheet files.
2. **Parse:** Extract worksheet data, cell values, and formulas.
3. **Compare:** Identify worksheet-level and cell-level differences.
4. **Analyze Formulas:** Tokenize formulas and inspect changes in references and operators.
5. **Build Dependencies:** Construct a directed graph of formula relationships.
6. **Trace Impact:** Analyze downstream dependencies and circular references.
7. **Evaluate Risk:** Process findings using deterministic risk rules.
8. **Review Results:** Explore comparison findings, dependency visualizations, and supported reports.

---

 Project Structure

```text
WorkBookX/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── tests/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── tests/
│   ├── server.js
│   └── package.json
│
├── sample-data/
│   ├── generate-samples.js
│   ├── Q3_Financial_Model_v1.xlsx
│   ├── Q3_Financial_Model_v2.xlsx
│   ├── Inventory_Forecast_Old.xlsx
│   ├── Inventory_Forecast_New.xlsx
│   ├── Simple_Budget_A.csv
│   └── Simple_Budget_B.csv
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

Getting Started

 Prerequisites

- Node.js 20 or later recommended
- npm 10 or later recommended
- Git

 1. Clone the Repository

```bash
git clone https://github.com/404RUPSAfound/WorkBookX.git
cd WorkBookX
```

 2. Install Backend Dependencies

```bash
cd server
npm install
```

 3. Install Frontend Dependencies

Open another terminal at the project root:

```bash
cd client
npm install
```

 4. Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as the reference.

Example configuration:

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MAX_FILE_SIZE_MB=15
```

Adjust configuration values according to your local environment.

 5. Start the Backend

From the project root:

```bash
npm run dev:server
```

The backend development server uses Node.js watch mode.

 6. Start the Frontend

Open a second terminal at the project root:

```bash
npm run dev:client
```

The Vite development server will provide the frontend URL, normally:

`http://localhost:5173`

The backend default local address is:

`http://127.0.0.1:5000`

---

 Testing

WorkbookX includes separate backend and frontend test suites.

### Backend Tests

Run from the project root:

```bash
npm run test:server
```

Or run directly:

```bash
cd server
npm test
```

 Frontend Tests

Run from the project root:

```bash
npm run test:client
```

Or run directly:

```bash
cd client
npm test
```

 Root Test Command

```bash
npm test
```

**Note:** The root `npm test` script runs the backend test suite only. Use both `test:server` and `test:client` to execute both suites.

 Production Build

Build the frontend:

```bash
npm run build:client
```

---

 API Overview

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check API health |
| POST | `/api/compare` | Compare uploaded spreadsheets |
| POST | `/api/compare-samples` | Run comparison using bundled sample files |
| POST | `/api/scenario/simulate` | Run supported What-If simulations |

Refer to the backend route definitions for the current request and response specifications.

---

 Sample Datasets

The `sample-data/` directory contains example spreadsheets for exploring comparison workflows.

- Financial model versions
- Inventory forecast versions
- CSV budget datasets

These datasets help demonstrate how WorkbookX identifies changes across different spreadsheet versions.

---

 Future Improvements

- Broader compatibility with advanced Excel formulas.
- Improved processing efficiency for large workbooks.
- Expanded dependency analysis and visualization.
- More comprehensive automated test coverage.
- Enhanced comparison and audit reporting.
- Additional spreadsheet validation capabilities.

---

 Author

**Rupsa Pandit**

B.Tech — Computer Science and Design

Interested in Software Development, Full-Stack Engineering, and Problem Solving.

- GitHub: [404RUPSAfound](https://github.com/404RUPSAfound)
- LinkedIn: [Rupsa Pandit](https://www.linkedin.com/in/rupsa-pandit-52a5a5329/)
- Email: [rupsapandit156@gmail.com](mailto:rupsapandit156@gmail.com)

---

 License

The repository package metadata specifies MIT licensing. Refer to the repository's license file for the applicable license terms.
