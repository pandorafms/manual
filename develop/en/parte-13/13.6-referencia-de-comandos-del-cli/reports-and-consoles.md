# Reports and visual consoles

Report designs, pages, widgets, templates and data sources, plus graphs, dashboards and dashboard widgets.

## Entities

<div class="tabla-entidades" markdown>

| Entity | Summary | Commands |
|---|---|---|
| [`report-datasource`](#report-datasource) | Report data sources | 5 |
| [`report-datasource-agent`](#report-datasource-agent) | Agents attached to a report data source | 5 |
| [`report-datasource-group`](#report-datasource-group) | Groups attached to a report data source | 5 |
| [`report-design`](#report-design) | Report designs | 10 |
| [`report-design-page`](#report-design-page) | Pages of a report design | 5 |
| [`report-design-page-widget`](#report-design-page-widget) | Widgets on a report design page | 5 |
| [`report-design-report`](#report-design-report) | Report entries of a report design | 5 |
| [`report-design-template`](#report-design-template) | Templates of a report design | 5 |
| [`graph`](#graph) | Combined graphs | 5 |
| [`graph-source`](#graph-source) | Sources (modules) of a combined graph | 5 |
| [`dashboard`](#dashboard) | Dashboards | 5 |
| [`dashboard-widget`](#dashboard-widget) | Widgets placed on a dashboard | 5 |
| [`widget`](#widget) | Dashboard widgets | 2 |

</div>

### report-datasource { .cli-entity }

Report data sources

Aliases: `report-datasources`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-datasource list` | <span class="api-method api-post">POST</span> | `/report/dataSource/list` |
| `report-datasource get <idReportDataSource>` | <span class="api-method api-get">GET</span> | `/report/dataSource/{idReportDataSource}` |
| `report-datasource create` | <span class="api-method api-post">POST</span> | `/report/dataSource` |
| `report-datasource update <idReportDataSource>` | <span class="api-method api-put">PUT</span> | `/report/dataSource/{idReportDataSource}` |
| `report-datasource delete <idReportDataSource>` | <span class="api-method api-delete">DELETE</span> | `/report/dataSource/{idReportDataSource}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (10)"
    `allGroup`, `createdAt`, `description`, `groupsRecursion`, `idGroup`, `idReportDataSource`, `name`, `updatedAt`, `wildcardAgents`, `wildcardGroups`

    `--filter` additionally accepts every other field of the entity (13 in total).

### report-datasource-agent { .cli-entity }

Agents attached to a report data source

Aliases: `report-datasource-agents`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-datasource-agent list <idReportDataSource>` | <span class="api-method api-post">POST</span> | `/report/dataSource/{idReportDataSource}/agent/list` |
| `report-datasource-agent get <idReportDataSource> <idReportDataSourceAgent>` | <span class="api-method api-get">GET</span> | `/report/dataSource/{idReportDataSource}/agent/{idReportDataSourceAgent}` |
| `report-datasource-agent create <idReportDataSource>` | <span class="api-method api-post">POST</span> | `/report/dataSource/{idReportDataSource}/agent` |
| `report-datasource-agent update <idReportDataSource> <idReportDataSourceAgent>` | <span class="api-method api-put">PUT</span> | `/report/dataSource/{idReportDataSource}/agent/{idReportDataSourceAgent}` |
| `report-datasource-agent delete <idReportDataSource> <idReportDataSourceAgent>` | <span class="api-method api-delete">DELETE</span> | `/report/dataSource/{idReportDataSource}/agent/{idReportDataSourceAgent}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (3)"
    `idAgent`, `idReportDataSource`, `idReportDataSourceAgent`

    `--filter` additionally accepts every other field of the entity (5 in total).

### report-datasource-group { .cli-entity }

Groups attached to a report data source

Aliases: `report-datasource-groups`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-datasource-group list <idReportDataSource>` | <span class="api-method api-post">POST</span> | `/report/dataSource/{idReportDataSource}/group/list` |
| `report-datasource-group get <idReportDataSource> <idReportDataSourceGroup>` | <span class="api-method api-get">GET</span> | `/report/dataSource/{idReportDataSource}/group/{idReportDataSourceGroup}` |
| `report-datasource-group create <idReportDataSource>` | <span class="api-method api-post">POST</span> | `/report/dataSource/{idReportDataSource}/group` |
| `report-datasource-group update <idReportDataSource> <idReportDataSourceGroup>` | <span class="api-method api-put">PUT</span> | `/report/dataSource/{idReportDataSource}/group/{idReportDataSourceGroup}` |
| `report-datasource-group delete <idReportDataSource> <idReportDataSourceGroup>` | <span class="api-method api-delete">DELETE</span> | `/report/dataSource/{idReportDataSource}/group/{idReportDataSourceGroup}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (3)"
    `idGroup`, `idReportDataSource`, `idReportDataSourceGroup`

    `--filter` additionally accepts every other field of the entity (5 in total).

### report-design { .cli-entity }

Report designs

Aliases: `report-designs`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-design list` | <span class="api-method api-post">POST</span> | `/report/design/list` |
| `report-design get <idReportDesign>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}` |
| `report-design create` | <span class="api-method api-post">POST</span> | `/report/design` |
| `report-design update <idReportDesign>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}` |
| `report-design delete <idReportDesign>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}` |
| `report-design history get <idReportDesign>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}/history` |
| `report-design history list <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/history/list` |
| `report-design history push <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/history` |
| `report-design history move <idReportDesign>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}/history` |
| `report-design history clear <idReportDesign>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}/history` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (14)"
    `createdAt`, `description`, `idGroup`, `idReportDesign`, `isPdfCoverRender`, `isPdfFooterRender`, `isPdfHeaderRender`, `isPdfIndexRender`, `name`, `pagesDefaultDirection`, `pdfCover`, `pdfFooter`, `pdfHeader`, `updatedAt`

    `--filter` additionally accepts every other field of the entity (17 in total).

**Notes**

- `report-design history clear` — Four verbs on a collection with no {id}, outside the convention.

### report-design-page { .cli-entity }

Pages of a report design

Aliases: `report-design-pages`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-design-page list <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/page/list` |
| `report-design-page get <idReportDesign> <idReportDesignPage>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}` |
| `report-design-page create <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/page` |
| `report-design-page update <idReportDesign> <idReportDesignPage>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}` |
| `report-design-page delete <idReportDesign> <idReportDesignPage>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (6)"
    `createdAt`, `idReportDesign`, `idReportDesignPage`, `pagesDirection`, `position`, `updatedAt`

    `--filter` additionally accepts every other field of the entity (8 in total).

### report-design-page-widget { .cli-entity }

Widgets on a report design page

Aliases: `report-design-page-widgets`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-design-page-widget list <idReportDesign> <idReportDesignPage>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}/widget/list` |
| `report-design-page-widget get <idReportDesign> <idReportDesignPage> <idReportDesignPageWidget>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}/widget/{idReportDesignPageWidget}` |
| `report-design-page-widget create <idReportDesign> <idReportDesignPage>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}/widget` |
| `report-design-page-widget update <idReportDesign> <idReportDesignPage> <idReportDesignPageWidget>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}/widget/{idReportDesignPageWidget}` |
| `report-design-page-widget delete <idReportDesign> <idReportDesignPage> <idReportDesignPageWidget>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}/page/{idReportDesignPage}/widget/{idReportDesignPageWidget}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (5)"
    `idReportDesignPage`, `idReportDesignPageWidget`, `idWidget`, `options`, `position`

    `--filter` additionally accepts every other field of the entity (7 in total).

### report-design-report { .cli-entity }

Report entries of a report design

Aliases: `report-design-reports`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-design-report list <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/report/list` |
| `report-design-report get <idReportDesign> <idReportDesignReport>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}/report/{idReportDesignReport}` |
| `report-design-report create <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/report` |
| `report-design-report update <idReportDesign> <idReportDesignReport>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}/report/{idReportDesignReport}` |
| `report-design-report delete <idReportDesign> <idReportDesignReport>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}/report/{idReportDesignReport}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (21)"
    `completedAt`, `createdAt`, `dateRange`, `description`, `emailBody`, `emailSubject`, `emailTargets`, `errorMessage`, `fileName`, `idGroup`, `idReportDataSource`, `idReportDesign`, `idReportDesignReport`, `idReportDesignTemplate`, `notify`, `owner`, `progress`, `queuedAt`, `reportType`, `sendByEmail`, `status`

    `--filter` additionally accepts every other field of the entity (24 in total).

### report-design-template { .cli-entity }

Templates of a report design

Aliases: `report-design-templates`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `report-design-template list <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/template/list` |
| `report-design-template get <idReportDesign> <idReportDesignTemplate>` | <span class="api-method api-get">GET</span> | `/report/design/{idReportDesign}/template/{idReportDesignTemplate}` |
| `report-design-template create <idReportDesign>` | <span class="api-method api-post">POST</span> | `/report/design/{idReportDesign}/template` |
| `report-design-template update <idReportDesign> <idReportDesignTemplate>` | <span class="api-method api-put">PUT</span> | `/report/design/{idReportDesign}/template/{idReportDesignTemplate}` |
| `report-design-template delete <idReportDesign> <idReportDesignTemplate>` | <span class="api-method api-delete">DELETE</span> | `/report/design/{idReportDesign}/template/{idReportDesignTemplate}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (20)"
    `createdAt`, `dateRange`, `description`, `emailBody`, `emailSubject`, `emailTargets`, `enabled`, `idGroup`, `idReportDataSource`, `idReportDesign`, `idReportDesignTemplate`, `lastGenerationTimestamp`, `name`, `nextGenerationTimestamp`, `notify`, `owner`, `reportType`, `scheduled`, `sendByEmail`, `updatedAt`

    `--filter` additionally accepts every other field of the entity (23 in total).

### graph { .cli-entity }

Combined graphs

Aliases: `graphs`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `graph list` | <span class="api-method api-post">POST</span> | `/graph/list` |
| `graph get <idGraph>` | <span class="api-method api-get">GET</span> | `/graph/{idGraph}` |
| `graph create` | <span class="api-method api-post">POST</span> | `/graph` |
| `graph update <idGraph>` | <span class="api-method api-put">PUT</span> | `/graph/{idGraph}` |
| `graph delete <idGraph>` | <span class="api-method api-delete">DELETE</span> | `/graph/{idGraph}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (10)"
    `description`, `height`, `idDataTranslation`, `idGraph`, `idGraphTemplate`, `idGroup`, `idUser`, `name`, `period`, `width`

    `--filter` additionally accepts every other field of the entity (24 in total).

### graph-source { .cli-entity }

Sources (modules) of a combined graph

Aliases: `graph-sources`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `graph-source list <idGraph>` | <span class="api-method api-post">POST</span> | `/graph/{idGraph}/source/list` |
| `graph-source get <idGraph> <idGraphSource>` | <span class="api-method api-get">GET</span> | `/graph/{idGraph}/source/{idGraphSource}` |
| `graph-source create <idGraph>` | <span class="api-method api-post">POST</span> | `/graph/{idGraph}/source` |
| `graph-source update <idGraph> <idGraphSource>` | <span class="api-method api-put">PUT</span> | `/graph/{idGraph}/source/{idGraphSource}` |
| `graph-source delete <idGraph> <idGraphSource>` | <span class="api-method api-delete">DELETE</span> | `/graph/{idGraph}/source/{idGraphSource}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (7)"
    `fieldOrder`, `idAgentModule`, `idGraph`, `idGraphSource`, `idServer`, `label`, `weight`

    `--filter` additionally accepts every other field of the entity (13 in total).

### dashboard { .cli-entity }

Dashboards

Aliases: `dashboards`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `dashboard list` | <span class="api-method api-post">POST</span> | `/dashboard/list` |
| `dashboard get <idDashboard>` | <span class="api-method api-get">GET</span> | `/dashboard/{idDashboard}` |
| `dashboard create` | <span class="api-method api-post">POST</span> | `/dashboard` |
| `dashboard update <idDashboard>` | <span class="api-method api-put">PUT</span> | `/dashboard/{idDashboard}` |
| `dashboard delete <idDashboard>` | <span class="api-method api-delete">DELETE</span> | `/dashboard/{idDashboard}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (12)"
    `active`, `cells`, `cellsSlideshow`, `dateRange`, `groupName`, `idDashboard`, `idGroup`, `idUser`, `internal`, `name`, `userFullName`, `widgetCount`

    `--filter` additionally accepts every other field of the entity (18 in total).

### dashboard-widget { .cli-entity }

Widgets placed on a dashboard

Aliases: `dashboard-widgets`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `dashboard-widget list <idDashboard>` | <span class="api-method api-post">POST</span> | `/dashboard/{idDashboard}/widget/list` |
| `dashboard-widget get <idDashboard> <idDashboardWidget>` | <span class="api-method api-get">GET</span> | `/dashboard/{idDashboard}/widget/{idDashboardWidget}` |
| `dashboard-widget create <idDashboard>` | <span class="api-method api-post">POST</span> | `/dashboard/{idDashboard}/widget` |
| `dashboard-widget update <idDashboard> <idDashboardWidget>` | <span class="api-method api-put">PUT</span> | `/dashboard/{idDashboard}/widget/{idDashboardWidget}` |
| `dashboard-widget delete <idDashboard> <idDashboardWidget>` | <span class="api-method api-delete">DELETE</span> | `/dashboard/{idDashboard}/widget/{idDashboardWidget}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (8)"
    `idDashboard`, `idDashboardWidget`, `idWidget`, `options`, `order`, `position`, `propHeight`, `propWidth`

    `--filter` additionally accepts every other field of the entity (10 in total).

### widget { .cli-entity }

Dashboard widgets

Read-only; the API publishes no create, update or delete.

Aliases: `widgets`

<div class="tabla-comandos" markdown>

| Command | Method | Path |
| --- | --- | --- |
| `widget list` | <span class="api-method api-post">POST</span> | `/widget/list` |
| `widget get <idWidget>` | <span class="api-method api-get">GET</span> | `/widget/{idWidget}` |

</div>

??? abstract "Fields for `--where`, `--fields` and `--in` (9)"
    `category`, `className`, `description`, `idWidget`, `isDashboardsAvailable`, `isReportsAvailable`, `options`, `page`, `uniqueName`

    `--filter` additionally accepts every other field of the entity (11 in total).

*Generated automatically from `pandora-cli docs` (version `0.9.0`, branch `develop`, commit `4f61789e07`). Do not edit by hand; run `make cli-ref`.*
{: .ref-source }
