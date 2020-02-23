
DataSource is IEnumerable, and is i.e. the IQueryable of an Database Table.


Simple example

```html
<MGrid DataSource="Model">
    <MGridColumns>
        <MGridColumn Property="Name" HeaderText="Person" />
    </MGridColumns>
    <MGridPager />
</MGrid>
```

More complex example

```html
<MGrid DataSource="Model"
           EnableEditing="mUserPermissions.CanEdit" EnableDeleting="mUserPermissions.CanEdit" EnableUserSorting="true" EnableFilterRow="true" EnableExport="true"
           ToolbarItems="ToolbarItem.Add">

        <MGridColumns>
            <MGridColumn Property=@($"{nameof(WorkTime.Tenure)}.{nameof(WorkTime.Tenure.Person)}.{nameof(WorkTime.Tenure.Person.Display)}") HeaderText="Person" />

            <MGridColumn Property=@nameof(WorkTime.StartTime) HeaderText="Start" />
            <MGridColumn Property=@nameof(WorkTime.EndTime) HeaderText="End" />
            <MGridColumn Property=@nameof(WorkTime.TipIncluded) HeaderText="Trinkgeldpauschale" />

            <MGridColumn Property=@nameof(WorkTime.HoursAtWork) HeaderText="Hours" Attributes="new[] { new ReadOnlyAttribute()}" EnableFilter="false" />

            <MGridComplexPropertyColumn Identifier="job" T="WorkTime" TProperty="Job" Property=@nameof(WorkTime.Job) >
                <FormTemplate Context="templContext">
                    <MSelect T="Job"
                             id=@templContext.InputId
                             class="form-control"
                             Property="@nameof(Job.Name)"
                             Options="session.Query<Job>().OrderBy(j => j.Name).ToArray()"
                             Value="templContext.Value"
                             ValueChanged="templContext.ValueChanged"
                             ValueExpression="templContext.ValueExpression"
                             NullValueDescription=@("\u200b") />
                </FormTemplate>
                <CellTemplate Context="cellContext">
                    @cellContext.Job?.Name
                </CellTemplate>
            </MGridComplexPropertyColumn>

            <MGridColumn Property=@nameof(WorkTime.YearsWorked) HeaderText="Dienstjahre"></MGridColumn>
            <MGridActionColumn T="WorkTime" class="table-content-fit" HeaderText="Aktionen" Identifier="Actions"></MGridActionColumn>
        </MGridColumns>

        <MGridPager />

        <MGridEvents T=WorkTime OnBeginEdit="OnBeginEdit" OnBeginAdd="OnBeginAdd" OnAfterDelete="OnAfterDelete" />
    </MGrid>
```
