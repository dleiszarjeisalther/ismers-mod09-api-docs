# ISMERS MOD-09 KPI Monitoring RESTful API Reference Manual

**System Scope**: Module 09 — Business Intelligence & Analytics System  
**Canonical Submodule**: `SUB-09-02` KPI Monitoring & Performance Tracking System  
**API Specification Version**: 2.1.0  
**Format Standard**: Standardized JSON Envelope (`{ "success": boolean, "data": mixed, "meta": object, "error": object|null }`)  
**HTTP Content-Type**: `application/json`

---

## 1. Global API Architecture & Conventions

### 1.1 Base URL & Environment Schemes
All API endpoints use clean, environment-agnostic relative RESTful URL paths. Client modules concatenate their base host domain or LAN IP address (`http://<your-domain-or-ip>`) with these relative endpoints:

- **System Health Check API**: `GET /api/v1/health`
- **List Master KPIs API**: `GET /api/kpi`
- **Module-Scoped KPI Cards API**: `GET /api/kpi/{moduleName}`
- **Update KPI Target Thresholds API**: `POST /api/v1/kpi/targets`

---

### 1.2 Mandatory Request Headers
Client modules MUST include the following HTTP headers with all API requests:

```http
Accept: application/json
Content-Type: application/json
```

---

### 1.3 Standardized Response Envelopes

All API endpoints return standardized JSON with explicit HTTP status codes (200 OK, 400 Bad Request, 404 Not Found, 422 Unprocessable Entity, 500 Server Error).

#### 1.3.1 Success Response Envelope:
```json
{
  "success": true,
  "data": {
    "current_value": 37.50,
    "previous_value": 32.00,
    "category": "Recruitment",
    "source": "bi_fact_recruitment"
  },
  "meta": {
    "category": "Recruitment",
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": null
}
```

#### 1.3.2 Error Response Envelope:
```json
{
  "success": false,
  "data": null,
  "meta": {
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": {
    "code": "INVALID_PARAMETER",
    "message": "The specified module endpoint 'invalid' was not found."
  }
}
```

---

### 1.4 Documented HTTP Status Code Mapping

| Status Code | Meaning | Cause / Scenario |
| :--- | :--- | :--- |
| **`200 OK`** | Success | Request processed successfully and data is returned in payload envelope. |
| **`400 Bad Request`** | Client Error | Missing required parameters or malformed request payload syntax. |
| **`404 Not Found`** | Resource Missing | Specified module name or `kpi_id` does not exist in `bi_kpis`. |
| **`422 Unprocessable`** | Validation Error | Out-of-bounds threshold values (e.g. `warning_threshold` < `critical_threshold`). |
| **`500 Server Error`** | System Fault | Database connection loss or internal engine failure. |

---

## 2. Published KPI Endpoint Catalog (`SUB-09-02`)

### 2.1 Module-Scoped KPI Telemetry (`GET /api/kpi/{moduleName}`)

#### Request Specification:
- **HTTP Method**: `GET`
- **Endpoint Path**: `/api/kpi/{moduleName}`
- **Description**: Returns clean, live metric attainment levels and historical baseline values for creating UI KPI cards on client dashboards.

#### Clean Module Route Reference Table:

| Target Client Module | Short Clean API Endpoint | Description |
| :--- | :--- | :--- |
| **`MOD-01` Client & Recruitment** | `GET /api/kpi/recruitment` | Returns applicant intake volume & stage conversion facts |
| **`MOD-02` HRIS & Operations** | `GET /api/kpi/hr` | Returns active workforce headcount & retention facts |
| **`MOD-04` Governance & Safety** | `GET /api/kpi/governance` | Returns audit compliance & service completion facts |
| **`MOD-05` Financial Management** | `GET /api/kpi/finance` | Returns collection efficiency & billing facts |
| **`MOD-06` Supply Chain & WMS** | `GET /api/kpi/inventory` | Returns stock audit accuracy & capacity utilization facts |
| **`MOD-07` Fleet & Transportation** | `GET /api/kpi/fleet` | Returns operational vehicle availability & maintenance facts |
| **`MOD-08` Facilities & Administration** | `GET /api/kpi/facilities` | Returns floor space utilization & facility facts |
| **`MOD-10` CRM System** | `GET /api/kpi/crm` | Returns Client Satisfaction (CSAT) index & growth rate facts |

#### cURL Command Example (`MOD-02` HRIS):
```bash
curl -X GET "http://<your-host>/api/kpi/hr"
```

#### Response Example (`200 OK`):
```json
{
  "success": true,
  "data": {
    "id": 3,
    "kpi_code": "REC-KPI-004",
    "kpi_name": "Applicant Stage Conversion Rate",
    "category": "Recruitment",
    "description": "Ratio of successfully screened and hired applicants against total intake candidates.",
    "calculation_method": "Hired Applicants / Total Applicants × 100",
    "target_value": "45.0000",
    "current_value": "37.5000",
    "previous_value": "3.6400",
    "warning_threshold": "30.0000",
    "critical_threshold": "20.0000",
    "measurement_unit": "%",
    "direction": "higher",
    "reporting_frequency": "Monthly",
    "status": "Critical",
    "is_active": 1,
    "is_automated": 1,
    "created_at": "2026-08-11 12:26:15",
    "updated_at": "2026-08-11 12:26:15"
  },
  "meta": {
    "category": "Recruitment",
    "module": "recruitment",
    "total_records": 1,
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": null
}
```

---

### 2.2 List Master KPIs (`GET /api/kpi`)

#### Request Specification:
- **HTTP Method**: `GET`
- **Endpoint Path**: `/api/kpi`
- **Description**: Fetches master list of all defined enterprise KPIs with target thresholds, calculation methods, and current status flags.

#### Response Example (`200 OK`):
```json
{
  "success": true,
  "data": [
    {
      "id": 4,
      "kpi_code": "OPS-KPI-901",
      "kpi_name": "Department Service Completion",
      "code": "OPS-KPI-901",
      "name": "Department Service Completion",
      "category": "Institutional Performance",
      "description": "Development KPI for demonstrating department-scoped performance access.",
      "data_source_id": null,
      "data_source": null,
      "calculation_method": null,
      "target_value": "95.0000",
      "current_value": "92.0000",
      "previous_value": "89.0000",
      "warning_threshold": "90.0000",
      "critical_threshold": "80.0000",
      "measurement_unit": "%",
      "direction": "higher",
      "reporting_frequency": "Monthly",
      "responsible_department_id": 1,
      "responsible_user_id": null,
      "status": "At Risk",
      "is_active": 1,
      "is_automated": 0,
      "created_by": null,
      "updated_by": null,
      "created_at": "2026-08-12 11:05:03",
      "updated_at": "2026-08-12 11:05:03",
      "source_name": null
    }
  ],
  "meta": {
    "total_records": 1,
    "current_page": 1,
    "per_page": 15,
    "total_pages": 1,
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": null
}
```

---

### 2.3 Update KPI Target Thresholds (`POST /api/v1/kpi/targets`)

#### Request Specification:
- **HTTP Method**: `POST`
- **Endpoint Path**: `/api/v1/kpi/targets`
- **Description**: Updates target value and threshold boundaries for a specific KPI.

#### Request Body Payload (`application/json`):

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `kpi_id` | `integer` | **Yes** | Primary key identifier of target KPI (Must be > 0) |
| `target_value` | `float` | **Yes** | Primary target attainment goal |
| `warning_threshold` | `float` | **Yes** | Amber warning alert boundary |
| `critical_threshold` | `float` | **Yes** | Red critical alert boundary |

#### Request Payload Example:
```json
{
  "kpi_id": 4,
  "target_value": 95.00,
  "warning_threshold": 90.00,
  "critical_threshold": 80.00
}
```

#### Response Example (`200 OK`):
```json
{
  "success": true,
  "data": {
    "kpi_id": 4,
    "target_value": 95.00,
    "warning_threshold": 90.00,
    "critical_threshold": 80.00,
    "updated_at": "2026-08-17T19:37:00+08:00"
  },
  "meta": {
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": null
}
```

---

### 2.4 System Health Check (`GET /api/v1/health`)

#### Request Specification:
- **HTTP Method**: `GET`
- **Endpoint Path**: `/api/v1/health`
- **Description**: Performs system infrastructure diagnostics and returns database connectivity, server environment status, and API version.

#### Response Example (`200 OK`):
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "database": "connected",
    "environment": "production",
    "submodule": "SUB-09-02",
    "version": "2.1.0"
  },
  "meta": {
    "timestamp": "2026-08-17T19:37:00+08:00"
  },
  "error": null
}
```

---

## 3. Enterprise KPI Preset Library (16 Presets)

| Preset Code | Category | KPI Name | Measurement Unit | Formula |
| :--- | :--- | :--- | :---: | :--- |
| **`FIN_COL`** | Finance | Collection Efficiency Rate | `%` | `SUM(collections) / SUM(invoice_amount) × 100` |
| **`FIN_OPX`** | Finance | Operating Expense Ratio | `%` | `SUM(operating_expenses) / SUM(gross_revenue) × 100` |
| **`FIN_REV`** | Finance | Monthly Billing Collection Target | `PHP` | `SUM(collections)` |
| **`REC_CONV`** | Recruitment | Applicant Stage Conversion Rate | `%` | `Hired Applicants / Total Applicants × 100` |
| **`REC_TTF`** | Recruitment | Recruitment Time-to-Fill SLA | `Days` | `AVG(DATEDIFF(created_at, applied_at))` |
| **`REC_VOL`** | Recruitment | Monthly Applicant Intake Target | `Applicants` | `COUNT(applicant_id)` |
| **`HR_RET`** | Human Resources | Active Headcount Retention Rate | `%` | `COUNT(active_employees) / Total Headcount × 100` |
| **`HR_ATT`** | Human Resources | Workforce Deployment Readiness | `%` | `Deployed Personnel / Total Personnel × 100` |
| **`FLT_AVL`** | Fleet | Fleet Operational Availability Rate | `%` | `COUNT(operational_vehicles) / Total Fleet × 100` |
| **`FLT_MNT`** | Fleet | Vehicle Maintenance Compliance | `%` | `Maintained Vehicles / Total Fleet × 100` |
| **`CLM_GRO`** | Client Mgmt | Client Portfolio Growth Rate | `%` | `(Current Active Clients - Prior Period) / Prior Period × 100` |
| **`CRM_CSAT`** | CRM | Client Satisfaction Index (CSAT) | `Points` | `AVG(survey_rating_score)` out of 100 |
| **`DEP_OON`** | Deployment | On-Time Guard Post Deployment Rate | `%` | `On-Time Arrivals / Total Deployments × 100` |
| **`INV_ACC`** | Inventory | Inventory Audit Accuracy Rate | `%` | `(Audited Items - Discrepancies) / Total Audited × 100` |
| **`FAC_UTL`** | Facilities | Facility Space Utilization | `%` | `Occupied Area / Total Floor Space × 100` |
| **`INS_AUD`** | Governance | Institutional Audit Compliance Pass Rate | `%` | `Passed Controls / Total Statutory Controls × 100` |

---
*Maintained by Lead Programmer & Capstone Systems Architect.*
