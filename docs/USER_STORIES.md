# User Stories and Acceptance Criteria

## Story 1 — View tasks

As a user, I want to see my tasks so I can understand what I need to do.

### Acceptance criteria

- Given tasks exist, when I open the application, then I can see the task list.
- Given no tasks exist, when I open the application, then I see an empty state.
- While the list is loading, a loading state is shown.
- If the list request fails, an error state is shown and I can retry.

## Story 2 — Create a task

As a user, I want to add a task so I can track work I need to do.

### Acceptance criteria

- I can submit a title and optional description.
- A whitespace-only title is rejected.
- Validation feedback is visible and associated with the relevant input.
- On successful creation, the task is visible in the list.
- The form resets after successful creation.
- If creation fails, the user receives feedback and their entered content is not silently discarded.

## Story 3 — Edit a task

As a user, I want to update a task so I can correct or clarify it.

### Acceptance criteria

- I can open an editing interface for an existing task.
- Existing values are populated.
- A whitespace-only title is rejected.
- Successful changes appear in the task list.
- If saving fails, the user receives feedback.

## Story 4 — Complete or reopen a task

As a user, I want to change a task's completion status so I can track progress.

### Acceptance criteria

- Pending tasks can be marked completed.
- Completed tasks can be reopened.
- The change persists after refreshing the application.
- The status control has an accessible name.

## Story 5 — Delete a task

As a user, I want to delete a task I no longer need.

### Acceptance criteria

- I can initiate deletion of a task.
- An appropriate confirmation is presented before deletion.
- Confirming removes the task.
- Cancelling leaves the task unchanged.
- If deletion fails, feedback is shown.

## Story 6 — Basic usability and accessibility

As a user, I want to use the task manager comfortably across devices and with assistive technology.

### Acceptance criteria

- The layout works on narrow and wide viewports.
- Interactive controls can be operated using a keyboard.
- Inputs have accessible labels.
- Feedback and validation are not communicated only through color.
- Buttons have meaningful accessible names.
