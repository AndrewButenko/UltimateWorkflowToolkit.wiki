There are 4 Bulk Operations in UWT at the moment:
1. [Cascade Status](/a33ik/UltimateWorkflowToolkit/wiki/Bulk-Operations---Cascade-Status)
2. Distribute Action
3. Distribute Workflow
4. Update Records

Here is their common part - defining of records' scope on which bulk operation is executed - there are 4 ways to define this set (choose one that fits your situation):
* Get records through relationship (1-N or N-N) related to record provided
* Get records from public view
* Get records from private view
* Get records from generic fetchxml query

To use first approach (through relationship) you have to pass [Record Reference](/a33ik/UltimateWorkflowToolkit/wiki/Record-Reference---polymorphic-lookup) to "Record" input, name of relationship between "Record" and related records to "Relationship Name". Optionally if you want to filter records you can add filter to "Additional Filter Xml" - this is part of standard filtering part of FetchXml.

[[Images/BulkOperations/RelationshipOperation.png]]

To use "Public View" or "Private View" all you need is just select correspond view in lookup window.

[[Images/BulkOperations/PublicView.png]]

To use "FetchXml Query" just enter created FetchXml into correspond input (to build FetchXml Query you can use either Advanced Find or [FetchXml Builder](https://fxb.xrmtoolbox.com/) plugin of XrmToolbox).