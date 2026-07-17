# Data Dictionary

## Projects

| Field | Description |
|---|---|
| ProjectID | Numeric key used to connect projects to deliverables and weekly tasks |
| System Name | Sanitized project or system name |
| Department | Business function responsible for the project |
| Project Lead | Validation or project lead |
| BPO | Business process owner |
| Release Date | Planned business or production release date |
| Project End Date | Expected project close date |
| Status | Portfolio status such as On Track, At Risk, or Hold |
| Percent Complete | Overall project completion percentage |
| Validation Phase | Planning, Authoring, Execution, or Closeout |
| Risks Issues Dependencies | Combined project narrative |
| CC Task Due | Change-control task due date |

## Deliverables

| Field | Description |
|---|---|
| ProjectID | Foreign key to Projects |
| Doc Type | Validation deliverable type |
| Doc ID_Version | Fictional document identifier and version |
| Doc Status | Draft, review, approval, or approved status |
| Due Date Status | Scheduled or TBD |
| Due Date | Target date for the deliverable |
| ECQ Owner | Responsible validation owner |
| QA Reviewer | Quality reviewer |
| BPO | Business process owner |

## Weekly Tasks

| Field | Description |
|---|---|
| ProjectID | Foreign key to Projects |
| TaskName | Weekly action or completed activity |
| TaskType | Upcoming or Recently Completed |
| Task Date | Task-specific date |
| AssignedTo | Responsible project lead |
| WeekOf | Reporting week |

## Qualification Tracker

Asset-level fields cover project information, non-validation activities, document authoring, protocol execution, validation closeout, planned-versus-actual progress, release dates, risk status, and release type.

## Retirement Tracker

Asset-level fields cover retirement planning, final maintenance/calibration, records updates, decontamination, physical removal, data backup, repository activities, retirement closeout, progress, target dates, and risk status.
