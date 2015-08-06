# API Documentation
This document contains information about usage of yagcil-server API.

## List of endpoints
* [/] (#---api-root) - List all available API endpoits
* [/organization](#Organization) - List all organizations
* [/organization/{name}/{year}](#Organization-Name-Year) - Get organization's data
* [/organization/{name}/{year}/rank](#Organization-Name-Year-Rank) - Get ranking for specified organization
* [/task](#Task) - List all tasks
* [/task/{id}](#Task-Id) - Get task's data

## / - API Root

### Methods allowed
* GET

### URL params
none

### Query params
none

### Result
A dictionary of all available API endpoints.

### Example
```json
{
    "organizationListUrl": "http://api-yagcil.rhcloud.com/organization{?year}", 
    "organizationUrl": "http://api-yagcil.rhcloud.com/organization/{name}/{year}", 
    "rankUrl": "http://api-yagcil.rhcloud.com/organization/{name}/{year}/rank", 
    "taskListUrl": "http://api-yagcil.rhcloud.com/task{?org,year,limit,offset}", 
    "taskUrl": "http://api-yagcil.rhcloud.com/task/{id}"
}
```

