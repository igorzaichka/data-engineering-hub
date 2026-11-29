# Best Practices

- **Combine Tasks into Workflows**: Aggregate related tasks into cohesive workflows within Stonebranch UAC. This streamlines management and execution of dependent tasks. Set up dependencies within workflows to control the execution order, ensuring that each task is executed only after its prerequisites are completed successfully.

- **Parameterization and Variables Usage**: Use variables in workflows, tasks, and scripts to promote reusability across different workflows and scenarios, avoiding hard-coded values. Utilize global variables for components that change from one environment to another. Use workflow variables by assigning values via Action on Defined Status to make them available to all child components and to resolve nested variable usage (like ${var_name_${var_zone}}).

- **Trigger Configuration**: Use Skip condition 'Active by Trigger' setting to prevent a task from being triggered if it is still running from a previous trigger.
