### AppDynamics Beginner Guide

- _This guide outlines key concepts and functionalities in AppDynamics for monitoring and managing applications. Below is a structured overview of its features and configurations._
---
#### 1. Agent and Controller
- **Agent** sends performance data to the **Controller** for analysis and visualization.
---
#### 2. Business Transaction (BT)
- Identified by a unique **GUID** number to track specific transactions.
---
#### 3. Application Dashboard
- Displays three default graphs:
  1. **Load**
  2. **Response Time**
  3. **Errors**
- **Baseline** can be applied based on:
  - **Daily Trend - Last 30 Days** for the **Flow Map** and graphs.
  - Configurable manually as **Daily**, **Weekly**, or **Monthly**.
---
#### 4. Transaction Snapshots
- Collected during:
  1. **Slow, Very Slow, and Error** transactions.
  2. **Diagnostic** sessions.
  3. **Periodically** (default every 10 minutes).
---
#### 5. Metric Browser
- Shows graphical data for any collected metric over a selected time range.
- Apply **Baseline** (e.g., last 30 days) to spot outliers.
---
#### 6. Running Diagnostic Transactions
Three methods to initiate diagnostic sessions:
1. **Manually**:
   - Navigate: **Application → BT → Select a BT → Right-click → Start Diagnostic Session**.
   - Collects **N (10/20)** transactions at a rate of **X (5/10)** transactions per minute.
2. **Based on Threshold**:
   - Navigate: **Application → Configuration (bottom left) → Slow Transaction Thresholds → Diagnostic Session Settings**.
3. **Based on Policy**:
   - Navigate: **Application → Alert & Respond (bottom left) → Action → Create → Start a Diagnostic Session** on selected BT.
---
#### 7. Development Level Monitoring (Lower Environment Only)
- Enable via: **Application → Configuration (bottom left) → Development Level Monitoring → Enable**.
- Node is treated as a development node with default thresholds (e.g., 500 calls/min, 90% heap usage).
- Disable after collecting enough **Transaction Snapshots**.
---
#### 8. Node-Level Dashboard
- Access via: **Application → Tier & Nodes**.
- Displays details for **Server**, **JVM**, **JMX**, **MBean**, or **Agent**.
---
#### 9. Error Transactions
- Types include:
  1. Unhandled transactions.
  2. HTTP error codes (400–505).
  3. Handled exceptions logged as **Error** or **Fatal**.
  4. Handled exceptions during a call or exit point.
- Configure custom error detection for **Java**, **.NET**, **PHP**, **Node.js**, or **Python**:
  - Navigate: **Application → Troubleshoot (bottom left) → Error → Error Transactions → Configure**.
---
#### 10. Exceptions
- Code log messages outside the context of a Business Transaction.
- View via: **Application → Troubleshoot (bottom left) → Error → Exception**.
---
#### 11. Renaming and Managing BTs
- **Rename**: Prefix with a number (e.g., `01_Login`) for priority sorting.
- **Delete**: Removes a BT but does not prevent similar transactions from being rediscovered.
- **Exclude**: Deletes a BT and prevents similar transactions from future discovery.
---
#### 12. BT Thresholds
- Defined as:
  1. Greater than **N milliseconds**.
  2. Greater than **N%** slower than the average of the last 2 hours.
  3. Greater than **N standard deviations** from the average of the last 2 hours.

#### 13. Live Preview for BT Discovery
- Automatically detects many BTs, but use **Live Preview** for others:
  - Navigate: **Application → BT → Configure → Live Preview → Start Discovery Session**.
  - Search by **Class & Method Name**, then **Include/Exclude** and name the BT.
  - End session and apply rule changes.
---
#### 14. Service Endpoints (SE)
- Focus on metrics (**Load**, **Response Time**, **Errors**) for a single service, not the entire BT.
- Do not appear on the **Application Dashboard Flow Map**.
- Access via: **Left Pane → Service Endpoint**.
- If not auto-detected, create manually:
  - Navigate: **Configure → Custom Service Endpoint → Select Tier → Entry Point Rule (e.g., Servlet) → HTTP Request Match Criteria (e.g., URI contains 'rating') → Save**.
  - Displays only if data exists for the selected time range.
---
#### 15. Information Points
- Collect performance data or custom metrics outside a BT (e.g., Total Revenue).
- Configure via: **Application → More (bottom left) → Information Points → Use Getter Chain**.
- Data rollup as **AVG** or **SUM**.
---
#### 16. Data Collectors
- Pull **contextual data** (e.g., code data, parameter values) for troubleshooting.
- Two types:
  1. **Method Invocation (MIDC)**: Collects code data (e.g., method arguments, variables, return values).
  2. **HTTP**: Collects HTTP data (e.g., URLs, headers, parameters, cookies).
- **Security Note**: Data collectors can capture sensitive data (e.g., credit card inputs); restrict to authorized users.
- Configure via: **Application → Configuration (bottom left) → Instrumentation → Data Collector → Select BT**.
- View data in: **BT → Transaction Snapshot (full call-graph icon, blue page) → Data Collectors tab**.
---
#### 17. JMX Metrics and MBeans
- AppDynamics uses **JMX** to monitor Java applications via **MBeans**.
- A **JMX metric** consists of one or more MBean attributes.
- Create custom JMX metrics as needed.
---
#### 18. Backend and Exit Points
- **Backends**: Databases and backend services.
- **Exit Point**: The location of an outbound call to an instrumented node.
- To instrument a missing backend (e.g., Custom Mail Gateway):
  - Navigate: **Application → Configuration (bottom left) → Instrumentation → Backend Detection**.
  - Create a **Custom Detection Rule** with details from the code developer.
  - Appears in the **Flow Map** after some time.
---
#### 19. Event Detection
- Automatically detects events like:
  - Health rule violations
  - Slow transactions
  - Code problems
  - Server crashes
  - Synthetic availability/performance
  - Discovery events
---
#### 20. Policies
- A **Policy** combines a **Health Rule**, **Event**, or **Custom Event** with an **Action**.
---
#### 21. Reports
- **Custom Reports**: Export data from **Metric Browser** as CSV.
- **Scheduled Reports**: Configure via **Dashboards & Reports**.
---
#### 22. War Room
- Created via an **Event → Action**.
- Add participants with a shared URL (no AppDynamics login required).
- Automatically ends after 20 minutes of inactivity.
---
