# Known Issues and Behaviors

Links:

- [known-issues](https://docs.informatica.com/integration-cloud/data-integration/current-version/release-notes/known-issues.html)
- [fixed-issues](https://docs.informatica.com/integration-cloud/data-integration/current-version/release-notes/fixed-issues.html)

1. Implementing complex solutions such as full parametrization and metadata validation can lead to confusion and issues at various levels:

   - Taskflows may fail metadata validation if a data task with the same name but located in a different folder has been updated. It appears that Taskflows do not link related mapping tasks by ID.
   - Default parameters can be overwritten at the Job Payload level, but in the Monitor of the mapping task, the value of the object parameter (in the Runtime Parameters and In-Out parameters section) is displayed as the default value of the mapping task.
   - For fully parametrized mappings with SQL blocks, modifications can lead to errors such as lost links between columns. To avoid this, you need to de-parametrize the mapping, make the modification, and then re-parametrize the mapping.
