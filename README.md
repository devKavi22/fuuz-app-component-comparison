# App Component Comparison Screen

> A Fuuz/MFGx package for comparing application components across environments — identify missing artifacts, version gaps, and deployment drift at a glance.

![Version](https://img.shields.io/badge/version-0.0.3-blue)
![Platform](https://img.shields.io/badge/platform-Fuuz%202026.7.0-green)
![Module](https://img.shields.io/badge/module-Application%20Lifecycle%20Management-orange)

---

## Overview

The **App Component Comparison Screen** lets you compare two Fuuz environments side-by-side and surface differences across all component types. Whether you're promoting changes from a build environment to production, auditing a deployment, or validating a release, this package gives you a structured, filterable view of exactly what differs.

### What it compares

| Component Type | Version Diff | Missing | Extra | Active Flag |
|---|---|---|---|---|
| Data Flows | ✅ | ✅ | ✅ | ✅ |
| Data Models | ✅ | ✅ | ✅ | ✅ |
| Screens | ✅ | ✅ | ✅ | ✅ |
| Saved Transforms | ✅ | ✅ | ✅ | ✅ |
| Document Designs | ✅ | ✅ | ✅ | ✅ |
| Data Mappings | ✅ | ✅ | ✅ | ✅ |
| Saved Queries | — | ✅ | ✅ | ✅ |
| Sequences | — | ✅ | ✅ | ✅ |
| Data Model Custom Fields | — | ✅ | ✅ | — |

---

## Package Contents

### Screen — `Application Component Version Comparison` (v0.0.10)

A single-tab screen (`Compare`) with a rich component tree. Key UI elements:

- **Environment selectors** — choose source and target environments via dropdowns
- **Search / trigger button** — initiates the comparison flow
- **Summary section** — high-level counts: missing, version differences, extra, active flag mismatches
- **Detail table** — filterable row-by-row breakdown with columns for artifact ID, type, name, category, source version, target version, and diff direction
- **Switch filters** — toggle visibility by diff category per component type
- **Copy Query button** — copies the `GetTenantDeployments` GraphQL query directly to clipboard, so you can use it in any environment's API Explorer without needing to locate the saved query manually
- **Dark theme** support

### Data Flow — `Version Comparison Flow` (v0.0.4)

An Integration-type flow with three nodes:

```
Receive Comparison Request  →  Compare Versions  →  Return Results
      (request)               (javascriptTransform)    (response)
```

**Input payload:**
```json
{
  "source": { "data": { "dataFlow": { "edges": [...] }, "screen": { "edges": [...] }, ... } },
  "target": { "data": { ... } }
}
```

**Output payload:**
```json
{
  "summary": {
    "totalMissing": 3,
    "totalVersionDiff": 7,
    "totalExtra": 1,
    "totalActiveDiff": 0,
    "byType": {
      "dataFlow": { "label": "Data Flow", "missing": 1, "versionDiff": 4, "extra": 0, "activeDiff": 0 },
      ...
    }
  },
  "details": [
    {
      "id": "dataFlow::VersionDifference::myFlowId",
      "artifactId": "myFlowId",
      "type": "Data Flow",
      "name": "My Flow",
      "category": "Version Difference",
      "direction": "Source Ahead",
      "sourceVersion": "0.0.5",
      "targetVersion": "0.0.3",
      "active": true
    }
  ],
  "generatedAt": "2026-06-05T10:00:00.000Z"
}
```

**Diff categories returned:**

| Category | Meaning |
|---|---|
| `Missing from Target` | Component exists in source, not in target |
| `Extra in Target` | Component exists in target, not in source |
| `Version Difference` | Both have it, but versions differ |
| `Active Flag Difference` | Both have it, but active/inactive state differs |

**Direction values for version differences:** `Source Ahead`, `Target Ahead`, `Source Not Deployed`, `Target Not Deployed`, `Unknown`

### Saved Query — `GetTenantDeployments`

Bundled GraphQL query that fetches the latest deployed versions of all component types across a Fuuz environment. Used internally by the comparison flow as its data source.

As of v0.0.3, this query is also accessible directly from the screen via the **Copy Query** clipboard button — useful for running it manually in the API Explorer or integrating it into custom flows.

```graphql
{
  dataFlow {
    edges {
      node {
        id
        active
        name
        effectiveDeployment {
          dataFlowVersion { id number }
        }
      }
    }
  }
  dataModel {
    edges {
      node {
        id
        name
        currentDeployment {
          dataModelVersion { id number }
        }
      }
    }
  }
  screen {
    edges {
      node {
        id
        active
        name
        currentDeployment {
          screenVersion { id number }
        }
      }
    }
  }
  savedTransform {
    edges {
      node {
        id
        active
        name
        currentDeployment {
          savedTransformVersion { id number }
        }
      }
    }
  }
  documentDesign {
    edges {
      node {
        id
        active
        name
        currentDeployment {
          documentDesignVersion { id number }
        }
      }
    }
  }
  dataMapping {
    edges {
      node {
        id
        active
        name
        currentDeployment {
          dataMappingVersion { id number }
        }
      }
    }
  }
  savedQuery { edges { node { id name } } }
  sequence { edges { node { id name type } } }
  dataModelCustomField {
    edges {
      node { id label dataModelName apiFieldName }
    }
  }
}
```

---

## Installation

1. Download `App Component Comparison Screen@0.0.3.fuuz`
2. In your Fuuz environment, go to **App Management → Packages**
3. Click **Import Package** and select the `.fuuz` file
4. The screen, data flow, and saved query will be imported under the **Application Lifecycle Management** module

> **Requirements:** Fuuz platform version `2026.7.0` or later

---

## Usage

1. Navigate to the **Application Component Version Comparison** screen
2. Select your **Source** environment from the dropdown
3. Select your **Target** environment from the dropdown
4. Click **Compare** (Search Button)
5. Review the summary cards at the top for high-level counts
6. Use the detail table to drill into specific differences
7. Use the per-type switches to filter categories (e.g. show only "Missing from Target")

**Tip:** Click the **Copy Query** button on the screen to copy the `GetTenantDeployments` GraphQL query to your clipboard. You can then paste it directly into the API Explorer of any environment to inspect its deployments without leaving the screen.

### Reading the detail table

| Column | Description |
|---|---|
| **Type** | Component type (Data Flow, Screen, etc.) |
| **Name** | Display name of the artifact |
| **Category** | Type of difference found |
| **Direction** | Which environment is ahead (for version diffs) |
| **Source Version** | Deployed version in source env |
| **Target Version** | Deployed version in target env |
| **Active** | Whether the artifact is active |

---

## Changelog

### v0.0.3
- **New:** Bundled `GetTenantDeployments` saved query — now included in the package for easy import
- **New:** Copy Query button on the screen copies `GetTenantDeployments` to clipboard directly, eliminating the need to navigate to Saved Queries or API Explorer
- **Platform:** Updated to Fuuz 2026.7.0
- Screen updated to v0.0.10

### v0.0.2
- Initial release
- Screen v0.0.9 (dark theme support)
- Version Comparison Flow v0.0.4 (sequence comparison logic)

---

## Versioning

| Component | Version | Notes |
|---|---|---|
| Package | 0.0.3 | — |
| Screen | 0.0.10 | Copy Query clipboard button added |
| Version Comparison Flow | 0.0.4 | Unchanged |
| GetTenantDeployments (Saved Query) | — | Newly bundled |

---

## Contributing

1. Fork this repository
2. Import the `.fuuz` package into your Fuuz build environment
3. Make changes to the screen or data flow
4. Export the updated package: **App Management → Packages → Export**
5. Replace the `.fuuz` file in the repo and open a pull request

Please include in your PR description:
- What changed and why
- Which Fuuz platform version was used for testing
- Updated version numbers for any modified components

---

## License

MIT — see [LICENSE](./LICENSE) for details.
