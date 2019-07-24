## Employee Lifecycle

We defined _employee lifecycle_ as a series of stages that a worker advances through in an organization from the starting recruitment until their resignation, termination or retirement. The figure below illustrates the possible rotation in the lifecycle that we have extracted from analyzing the AMC-HR data set and applying the standardized terms for the work state. More details on the data analysis will be provided in the next sub-section.

!["Employee Lifecycle"](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/_Images/employee-lifecycle.png)

The description for each work state is given as follows:

1. **Work**. It is described as active work status.
2. **LOA**. It is short for “Leave of Absence”, which is described as a period of time that one must be away from one's primary job while maintaining the status of an employee.
3. **FMLA**. It is short for “Family and Medical Leave Act”, which is described as unpaid leave for qualified medical and family reasons, such as, pregnancy, personal or family illness, or military leave.
4. **STD**. It is short for “Short Term Disability”, which is described as to leave from work due to a temporary disability, such as pregnancy, accidental injuries, and illness.
5. **LTD**. It is short for “Long Term Disability”, which is described as to leave from work due to an extended illness or after a disabling accident.
6. **Suspend**. It is described as a period of time that one is asked to not engage any work at all due to medical or health reasons or as part of disciplinary action.
7. **Terminate**. It is described as a departure from a job or the end of an employee's duration with the employer.
8. **Retire**. It is described as a withdrawal from one's position or occupation, usually after reaching a certain age.


## Deciding a Work State

Four variables from the _[combined data set](https://github.com/AmericanManufacturingCohort/HR-CDM-Data-Transformation/wiki/Data-Harmonization)_ are used to create the decision tree for deciding the work state and they are: `empstats`, `action`, `reasoncd`, and `Elig`. The table below renders the tree in a tabular format where the path sequence (from the root to the bottom) is depicted by the first four columns from left to right, and the expected output is revealed in the last column. The '✕' character indicates a skip in the conditions, so for example, the first row states a rule that says if `empstats` equal to "2" then the `work_state`'s value will be "STD", skipping the need for checking the `action`, `reasoncd` and `Elig` variables.

<table>
    <thead>
        <tr>
            <th colspan="4">Input Variables</th>
            <th>Output</th>
        </tr>
        <tr>
            <th>empstats</th>
            <th>action</th>
            <th>reasoncd</th>
            <th>Elig</th>
            <th>work_state</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>2</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>STD</td>
        </tr>
        <tr>
            <td>3</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>LTD</td>
        </tr>
        <tr>
            <td rowspan="2">4, 5, 8, 9, D, T</td>
            <td>✕</td>
            <td>✕</td>
            <td>0</td>
            <td>Terminate</td>
        </tr>
        <tr>
            <td>✕</td>
            <td>✕</td>
            <td>1</td>
            <td>Retire</td>
        </tr>
        <tr>
            <td>6</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>LOA</td>
        </tr>
        <tr>
            <td rowspan="4">L, P</td>
            <td>
                Leave of Absence,<br>LEAVE OF ABSENCE,<br>Paid Leave of Absence
            </td>
            <td>
                FMLA,<br>Military,<br>MILIT
            </td>
            <td>✕</td>
            <td>FMLA</td>
        </tr>
        <tr>
            <td>
                Short Term Disability,<br>SHORT TERM DISABILITY
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>STD</td>
        </tr>
        <tr>
            <td>
                Long Term Disability,<br>LONG TERM DISABILITY
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>LTD</td>
        </tr>
        <tr>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>LOA</td>
        </tr>
        <tr>
            <td>7, Q, R</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>Retire</td>
        </tr>
        <tr>
            <td>A</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>Work</td>
        </tr>
        <tr>
            <td>S</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>Suspend</td>
        </tr>
        <tr>
            <td>I</td>
            <td>New Status</td>
            <td>✕</td>
            <td>✕</td>
            <td>Work</td>
        </tr>
        <tr>
            <td>N</td>
            <td>
                Position Name,<br>Transferred,<br>Lateral
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Work</td>
        </tr>
        <tr>
            <td rowspan="7">O</td>
            <td>
                Leave - Personal/Paid,<br>Leave - Workers Comp,<br>Leave - Educational,<br>Leave - Union
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>LOA</td>
        </tr>
        <tr>
            <td>
                New Position,<br>In Range Incr,<br>Leave Layoff,<br>Business Unit,<br>Position Eval,<br>Position Change,<br>Performance,<br>New Status,<br>New Position,<br>Job Category,<br>Audit Review,<br>Hrly Pos Reeval,<br>Audit Change??,<br>Contract Change,<br>Audit Change Only,<br>Salary Adj,<br>BU Name,<br>Special Adjust
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Work</td>
        </tr>
        <tr>
            <td>
                Leave - Military,<br>Leave - Family (FMLA)
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>FMLA</td>
        </tr>
        <tr>
            <td>
                Layoff - Separation
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Suspend</td>
        </tr>
        <tr>
            <td>
                Layoff - Hourly: Benefits Expi,<br>Layoff - Temporary/Regular,<br>Layoff - Permanent (Obsolete 1,<br>Layoff - Dept Shutdown,<br>Layoff - Disciplinary,<br>Layoff - Plant Shutdown
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Terminate</td>
        </tr>
        <tr>
            <td>
                Leave - Disability
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>STD</td>
        </tr>
        <tr>
            <td>
                Leave - Long Term Disability
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>LTD</td>
        </tr>
        <tr>
            <td>0, J, X</td>
            <td>✕</td>
            <td>✕</td>
            <td>✕</td>
            <td>Unknown</td>
        </tr>
        <tr>
            <td rowspan="8">NULL</td>
            <td>
                Leave of Absence Education,<br>Paid Leave,<br>Leave of Absence Unpaid,<br>Leave of Absence Union,<br>Leave of Absence Worker&#39;s Compensation,<br>Leave of Absence Union Business Agent
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>LOA</td>
        </tr>
        <tr>
            <td>
                Hire,<br>Active Assignment,<br>Active Probation
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Work</td>
        </tr>
        <tr>
            <td>
                Leave of Absence FMLA,<br>Leave of Absence Military,<br>Paid Leave Military
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>FMLA</td>
        </tr>
        <tr>
            <td>
                Layoff Legacy,<br>Suspended Disciplinary,<br>Layoff Separation
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>Suspend</td>
        </tr>
        <tr>
            <td rowspan="2">Terminated,<br>Layoff Plant Shut Down Union Only Use SBE,<br>Layoff Union Use Only SBE,<br>Layoff Special ISP,<br>Layoff SBE,<br>Layoff Plant Shut Down no SBE,<br>Layoff Plant Shut Down SBE,<br>Layoff Department Shut Down,<br>Layoff Benefit Expired,<br>Layoff No SBE</td>
            <td>✕</td>
            <td>1</td>
            <td>Retire</td>
        </tr>
        <tr>
            <td>✕</td>
            <td>0</td>
            <td>Terminate</td>
        </tr>
        <tr>
            <td>
                Leave of Absence STD
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>STD</td>
        </tr>
        <tr>
            <td>
                Leave of Absence LTD,<br>Leave of Absence Legacy
            </td>
            <td>✕</td>
            <td>✕</td>
            <td>LTD</td>
        </tr>
    </tbody>
</table>