# Background Scheduler Overview

## Heroku Scheduler
https://devcenter.heroku.com/articles/scheduler

### Overview
- **Cost**: Free for experimentation on the development environment.
- **Dynos**: Utilizes [one-off dynos](https://devcenter.heroku.com/articles/one-off-dynos) similar to the `heroku run` command for job execution.
- **Environment**: All app environment variables, such as DATABASE_URL, are accessible.
- **Entry Point**: After installation, the entry point of the dyno is the user's script.
- **Integration with Datadog**: One-off dynos might not register correctly with Datadog, but this can be verified.

### Scheduling Options
- **Frequency**: Options include every 10 minutes, hourly, or daily.
  ![Scheduling UI](https://github.com/hicommonwealth/commonwealth/assets/4791635/492ef824-c5df-4389-bd9b-aa32db048608)

### Testing
- It's recommended to test on the Heroku Scheduler in the development environment before deploying to production.

### Deployment
- **UI Dependency**: Jobs can only be added through the UI.
- **Package Installation**: All required packages are installed automatically similarly to the main app dyno. Tasks can be executed using npm scripts, for example:
  ```
  yarn --cwd packages/commonwealth recompute-counts
  ```

## Cron To Go: An Alternative
https://devcenter.heroku.com/articles/crontogo
To overcome the limitations of the Heroku Scheduler, consider exploring alternatives like Cron To Go.

### Features
- **Dashboard**: Offers an extensive job history dashboard.
- **Monitoring**: Provides a grid to monitor job successes and failures, ensuring better visibility.
- **Scheduling Flexibility**: Supports shorter time intervals (as short as 1 minute) compared to Heroku's 10-minute minimum.
- **Migration**: Facilitates easy migration from Heroku Scheduler. However, since we only have one job, this might not be a significant advantage.
- **Granular Control**: Offers more detailed control over scheduling using cron syntax.

In conclusion, while Heroku Scheduler is a straightforward solution, Cron To Go offers more advanced features and flexibility. The choice between them depends on the specific needs and preferences of the project.