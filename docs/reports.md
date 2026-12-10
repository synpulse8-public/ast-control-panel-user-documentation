# Reports
Every scheduled run of a test case produces a log and a set of reports. This page describes where you can find them in the control panel, how to read the execution report of a run, which report formats are available and how to customize them.

!!! info
    [Trial runs](test_case_repository.md#trial-run-vs-schedule) do not produce reports. Their log is shown only in the [trial run window](test_case_repository.md#trial-run-window).

## Where to find reports

| Where                                                   | What you see                                                                                                          |
|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Tests** → right panel of an open test case            | The [last run and run history](test_case_repository.md#run-history) of that test case, with the reports of each run |
| **Test Sets** → [Summary tab](test_sets.md#summary-tab) | The latest result of each test case in the test set                                                                  |
| **Test Sets** → [Reports tab](test_sets.md#reports-tab) | All executions of the test set. Click an execution to open its [execution report](#execution-report)                 |
| **[Executions](executions.md)**                         | All executions. Click an execution to open its [execution report](#execution-report)                                 |
| **[Analytics](analytics.md)**                           | CSV exports of historical execution data and of the latest result of every test case                                 |

## Execution report

The execution report shows the results of one execution: every test case it contains, their status and their reports.
To open it, click a running or finished execution in the [Executions](executions.md) tab or in the [Reports tab](test_sets.md#reports-tab) of a test set. Clicking a scheduled execution opens the dialog to [modify or cancel it](executions.md#execution-details) instead.

![ast_scheduling_detail.png](assets/UserDocumentationM/ast_scheduling_detail.png)
<figcaption>Execution report with the status summary, the table of test cases and the report formats</figcaption>

The report is updated automatically while it is open, so you can follow a running execution.

### Summary and status filter

At the top of the report you can see the **AST Execution ID** and, if the results are sent to Xray, the **External Xray ID** of the execution.

Next to them, badges show how many test cases of the execution ended with each status:

| Badge     | Test cases that                                                                                                                                  |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Success   | finished successfully                                                                                                                            |
| Failed    | finished but a verification failed                                                                                                               |
| Error     | did not finish, usually because of a technical problem                                                                                           |
| Skipped   | were not started because a preceding test case failed with [Stop if fail](test_sets.md#stop-execution-on-failure) or the execution was cancelled |
| Cancelled | were stopped by a user while running                                                                                                             |
| Scheduled | have not finished yet, because they are waiting or still running                                                                                 |

Click a badge to hide the test cases with that status, and click it again to show them. Hidden statuses are shown dimmed. The filter is reset when you open another execution.

The **Summary HTML Report** button downloads an HTML report of the whole execution.

### Test cases of the execution

The table lists the test cases of the execution:

| Column                            | Description                                                                                                                                                                                                  |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Step                              | The [execution step](test_sets.md#sequence-of-execution) of the test case, i.e. its position in the sequence of execution. Test cases executed in parallel share the same execution step. Not to be confused with the test steps inside the test script. |
| Test Case                         | Name and version of the test case. Click the name to open the test case in the [Tests](test_case_repository.md) view.                                                                                       |
| Stop if fail                      | A check mark if [Stop if fail](test_sets.md#stop-execution-on-failure) was enabled for the test case when the execution was scheduled, a dash otherwise.                                                    |
| Execution Status                  | Status icon of the test case. **Log** opens its log. While the test case is running, **Stop** stops only this test case.                                                                                     |
| Start, End                        | When the test case started and finished.                                                                                                                                                                     |
| Reports                           | Menu to download the reports of the test case, see [Downloading reports](#downloading-reports).                                                                                                              |
| Xray Sync Status, ALM Sync Status | Shown only when the [Jira Xray](jira_xray.md) or [HP ALM](alm.md) integration is enabled. The status and time of the latest synchronization of the result. **View sync logs** opens the log of the synchronization. |

#### Downloading reports

Click **Reports** in the row of a test case and select the format:

- **HTML**, **Log**, **XML** and **Excel**: see [Report formats](#report-formats). Only the formats that were generated for the run are listed.
- **Xray JSON** and **ALM JSON**: the data sent to Xray or ALM. Listed only when the integration is enabled and the test case finished without a technical error.

If no report is available, the **Reports** button is not shown.

#### Sorting the execution report table

The execution report table can be sorted by clicking a column header. The following columns are sortable:

- **Step**: sorted by the execution step number.
- **Test Case**: sorted alphabetically by the test case name (including its version).
- **Execution Status**: sorted alphabetically by the displayed status (Cancelled, Error, Failed, Processing, Scheduled, Skipped, Success).
- **Start** and **End**: sorted chronologically.
- **Xray Sync Status** and **ALM Sync Status**: sorted alphabetically by the displayed sync status.

The first click sorts the column in ascending order and the second click in descending order. Only one column can be sorted at a time. Rows without a value in the sorted column (for example, test cases that have not started yet) are always shown at the bottom. Sorting works together with the status filter badges and resets when you open a different execution.

### Actions

Select test cases with the checkbox next to their name, or use **Select all** to select all test cases that are visible with the current status filter. The buttons at the bottom of the report work with the selected test cases:

| Button         | Description                                                                                                                                         |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Schedule       | Schedules the selected test cases again, see [Scheduling test cases again from the report](#scheduling-test-cases-again-from-the-report).           |
| Resend to Xray | Sends the results of the selected test cases to Xray again. Shown only when the Xray integration is enabled and the execution has an External Xray ID. |
| Resend to ALM  | Sends the results of the selected test cases to ALM again. Shown only when the ALM integration is enabled and the execution sends its results to ALM. |
| Stop Execution | Stops the whole execution after a confirmation. Shown only while a test case of the execution is running. Does not need a selection.                |
| Close          | Closes the report.                                                                                                                                  |

A running execution can also be stopped with the stop icon at the end of its row in the [Executions](executions.md) tab or in the Reports tab of the test set.

#### Scheduling test cases again from the report

You can schedule test cases from an execution report again, for example to repeat the test cases that failed:

1. Open the execution report.
2. Select one or more test cases in the report table. The `Schedule` button is enabled only when at least one test case is selected.
3. Click `Schedule`. The *Schedule execution* dialog opens with the selected test cases.

The dialog is prefilled with values from the execution you opened:

- **Execution name**: the name of the execution.
- **Avaloq instance**: the instance the execution ran on, even if a different instance is selected in the header. This way the test cases are run again on the same instance by default.

If the instance of the execution is no longer available, the instance selected in the header is used instead. If that instance is not available either, the first available instance is used.

You can change any of the prefilled values before you schedule the execution. When you schedule from the Tests or Test Sets screens, the instance selected in the header is still used as the default.

## Report formats

### Log

The log records every test step and operation of the run as it happens. You can open it with **Log** in the [execution report](#test-cases-of-the-execution) or download it from the **Reports** menu.

### XML Report
!!! info
    AST generates a detailed XML report for every test run. 

This report is the central source of information about a test's execution and the foundation for all other report formats, such as HTML and Excel. It is machine-readable, so it can also be used as a data source for your own reports. Its structure is defined by the *out.xsd* schema file.

### HTML report
!!! info
    The HTML report provides a user-friendly, web-based view of your test execution results.

![ast_html_report.png](assets/UserDocumentationM/ast_html_report.png)
<figcaption>Snippet of the HTML test report clearly distinguishing between successful (green) and failed (red) test steps</figcaption>

It is generated automatically from the master XML report after the test run is complete.

#### Key Features

- **User-Friendly Format**: The HTML format offers a clear, web-based display of test results, making it easy to review the success and failure of test steps.
- **Source Generation**: The HTML report is generated from the comprehensive XML report using an XSL Transformation (XSLT).


#### Configuration

The specific style and content of the HTML report are controlled by a stylesheet defined in your AST property file (*ast.properties*):

|Property Name|Example Value|Description|
|---|---|---|
|ast.report.xslt|report_summary.xsl|Specifies the path and name of the XSLT file used to transform the XML report into the final HTML output.|

By modifying the referenced XSLT file, you can customize the appearance and level of detail presented in the final HTML report.


### Excel Report

The Excel report is generated from an XML test run file using XPath expressions embedded inside the Excel template.

Each sheet in the template contains expressions that extract data from the XML and populate the report.

The expressions are evaluated by the AST report generator when creating the Excel report.

For more information, see the [Excel Report Template](#excel-template-and-xpath-expressions) section.

## Customizing Reports

You can customize the content and format of Excel reports by using an Excel template and embedding **XPATH expressions**. When a test run is complete, AST enriches your template by replacing cell contents with data pulled directly from the **XML Report** using these expressions.

### Configuration and Templates

The process relies on defining the necessary files in your configuration:

- **XML Report**: This is the base data source generated after every test run. The Excel customization process uses data from this file.
- **Excel Template**: This is the Excel file (.xls or .xlsx) you design with your desired layout.
- **HTML Template**: This is the HTML template you can design with your desired layout.

The template files can be uploaded in the [Configuration](admin.md#configuration) section. Admin role is required to upload these files.

### Excel template and XPATH expressions

The Excel template supports three expression formats:

##### 1. Single Value Expression

=== "Syntax"
    ```
    [xpath]
    ```
=== "Example"
    ```
    [testrun/@status]
    ```

This returns a single value from the XML and writes it into the cell.

=== "Example XML"

    ```xml
    <testrun status="ok">
    ```

=== "Result in Excel"

    ```
    ok
    ```

---

##### 2. Multi-value Expression

=== "Syntax"

    ```
    [[xpath]]
    ```

=== "Example"

    ```
    [[//testcase/@status]]
    ```

This returns all matching nodes and writes them vertically into the column.

=== "Example XML"

    ```xml
    <testcases>
      <testcase status="ok"/>
      <testcase status="ok"/>
      <testcase status="error"/>
    </testcases>
    ```

=== "Result in Excel"

    ```
    ok
    ok
    error
    ```

Each value is written into a new row.

---

##### 3. Row-based Expression

=== "Syntax"

    ```
    [[[nodeset_xpath;relative_xpath]]]
    ```

=== "Example"

    ```
    [[[//testcase;@status]]]
    ```

Meaning of the example:

1. Select all nodes using `testcase`
2. For each selected node evaluate `status`
3. Write results row-by-row in the sheet

#### Test Cases Sheet

The **Test Cases** sheet contains all executed test cases.

Default expressions used in the template:

| Column | Expression |
|------|------|
| Status | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/../../@status]]` |
| Test Case ID | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/@value]]` |
| Description  | `[[//testcase/arguments/argument[@name="DESCRIPTION"]/@value]]` |
| Test Script | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/../../testscript]]` |
| Test Data | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/../../testdata]]` |
| Data Index | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/../../index]]` |

Rows are generated from the `testcase` nodes in the XML.


!!! warning "Important"
    Expressions that depend on optional fields may behave differently.

    For example:
    
    ```
    [[//testcase/arguments/argument[@name="TESTCASE_ID"]/@value]]
    ```
    
    This expression only returns nodes that contain `TESTCASE_ID`.
    
    If some testcases do not contain this argument, those rows will not appear in the result.
    
    Be aware that the names are case-sensitive, so `TESTCASE_ID` and `testcase_id` are considered different arguments.


!!! example "Setup"

    To be able to see the TESTCASE_ID to be populated in the report it has to be set up in the test data excel and in the test case.

    === "Test data excel"

        ![excel-test-data.png](assets/UserDocumentationM/excel-test-data.png)
    
    === "Test case"
    
        ```xml
        <testcase version="1.0" user="$ast_user1" bu="$ast_bu1" name="IF_ELSE_TEST_WITH_EXCEL_DATA_ARGUMENTS">

        <argument name="customer" />
        <argument name="asset" />
        <argument name="counterparty"/>
        <argument name="price"/>
        <argument name="qty" />
        <argument name="TESTCASE_ID" />
        
        <verify>
            <value select="$price" value="20"/>
        
        </verify>
        
        
        </testcase>
        ```

    === "Result in Excel Report"
        ![excel-report-result.png](assets/UserDocumentationM/excel-report-result.png)


#### Alternative Pattern

To ensure that **all testcases appear in the report**, rows should always be anchored on the `testcase` node.

Other fields can then extract values relative to that testcase.

Example:

| Column       | Expression |
|--------------|------|
| Status       | `[[//testcase[@status="ok"]/@status]]` |
| Test Case ID | `[[//testcase/arguments/argument[@name="TESTCASE_ID"]/@value]]` |
| Description  | `[[//testcase/arguments/argument[@name="DESCRIPTION"]/@value]]` |
| Test Script  | `[[//testcase[@status="ok"]/testscript]]` |
| Test Data    | `[[//testcase[@status="ok"]/testdata]]` |
| Data Index   | `[[//testcase[@status="ok"]/index]]` |

Typical AST XML structure:

```xml
<testrun>
  <testcases>
    <testcase status="ok" name="TEST_A">
      <arguments>
        <argument name="TESTCASE_ID" value="TEST_A_1"/>
      </arguments>
      <testscript>test_a.xml</testscript>
      <testdata>data.xls</testdata>
      <index>0</index>
    </testcase>
  </testcases>
</testrun>
```