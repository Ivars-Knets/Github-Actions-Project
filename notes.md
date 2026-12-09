# GitHub Actions
GitHub actions - CI/CD (Continuous Integration/Continuous Deployment) tool.
YAML - serialization language;

## Event - Workflow Run - Work - Cleanup - Exit

    Event - activity that triggers a workflow;
        can have multiple activity types; more @ (https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
        Webhooks - response to GitHub events, queuing up specific actions to be performed automatically after a specific event occurs; sends back metadata about the event;

    Workflow - configurable process that will run 1+ jobs;
        the ".github/workflows" folder can not contain subdirectories;
        a workflow file should contain only one workflow definition;
        Workflow Filters - dictating exactly when a workflow should be executed, based on specific criteria like branches or paths; types: "branches", "tags", "paths" and a "*-ignore" variant for each;
        can have expressions ( written in ${{  }} ), js functions, and if conditions to workflow steps and fields;
        Contexts - provide crucial runtime information about workflow runs, variables, runner environments, jobs, and steps.
        Reusables - a workflow that can be called by another workflow;
            called WF - defined with "workflow_call" under "on" field;
            caller WF - calls the called WF with "uses" field under "jobs" field;
            composite actions - sharing a custom made action; 
                defined in a separate file / repository;
                imported into a workflow with "uses" field under "steps" field;
        Caching - you can store some data between runs, like dependencies that need to be installed every time; "actions/cache"; 
            define under a steps "with" field with a "path" and a "key" fields;
        Artifacts - you can store some data between jobs, like build results; "actions/upload-artifact" and "actions/download-artifact";
            define under a steps "with" field with a "name" and a "path" fields;

    Job - workflow steps executed on the same runner;

    Actions - GitHub Actions app that does something;
        types:
            - JavaScript - runs in Node.js environment;
            - Docker - runs in a container;
            - Composite - runs multiple actions in a single action;
        can be found at https://github.com/marketplace?type=actions

    Runner - a server that runs a single workflow when triggered;
        Runner creates a VM connection that can run different OSs - Linux, Windows macOS with M1 support;
        Runner software can be found at actions/runner-images; written in C#;
        Runner servers are limited for free version, and have payed versions.




    Congruency Groups - 
        Terms: 
            Concurrency - involves managing multiple tasks at once, with tasks overlapping in time but not necessarily running simultaneously.
            Parallelism - refers to the simultaneous execution of multiple tasks, making it a special case of concurrency.
        Keep in mind:
            To prevent chaotic deployments, concurrency controls ensure only one deployment process occurs at a time to a specific target.
            For cost-effective resource use in continuous integration (CI) workflows, concurrency helps avoid unnecessary parallel runs when the underlying code or conditions haven't changed, saving time and resources without compromising on testing outcomes.






# Final Project:
    Create a new GitHub Actions workflow called deploy.yaml. This workflow should at least:

        1. Trigger a workflow run when changes are pushed to the main branch and only the main branch. All pushes to other branches should be ignored
            a. Do no trigger a run when any of these files have been changed:
                - .gitignore
                - README.md
                - CONTRIBUTING.md
                - LICENSE

        2. Trigger a workflow run when for every pull_request created again the main branch only. All pull requests created against other branches should be ignored

        3. In case of an emergency, you'll want the option to trigger a force deployment. Your workflow should include that option

        4. Your workflow should have a maximum of 1 run at all times. If other runs are queued, the older runs should be canceled

        5. Your workflow should have at least 3 jobs:
            test:
                1. Checkout the repository
                2. Setup Node (version 18+)
                3. Install all the dependencies needed. Use the cache to speed up the process
                4. Run all the linters
                5. Run all the scripts in the folder script/**
                6. You should define and use a repository variable named URL_CHECKER_TIMEOUT to configure the timeout value for the script/url-checker.js script
                7. Use any reasonable value (in seconds)
                8. The job should fail if any of its steps fail.
            build:
                1. Make sure that the test job ran and succeeded
                2. Checkout the repository
                3. Setup pages using actions/configure-pages@v4
                4. Setup Node (version 18+)
                5. Install all the dependencies needed. Use the cache to speed up the process
                6. Build the static pages
                    a. In order for 11ty to build your site successfully, it requires an environment variable PATH_PREFIX to be set and to have the value of the name of your repository
                    b. The PATH_PREFIX should be of the following format: /repository name/. Make sure that the repository name does not include the repository owner! Do not forget the / at the start and end
                    c. Run eleventy:prod to build the production build.
                7. Upload all the content of the built _site as an artifact
                8. The job should fail if any of its steps fail.
            deploy:
                1. Never deploy changes if any of the previous jobs (test, build) fail
                2. The deploy job must have a download built site step before the deployment step.
                3. Deploy your site to GitHub pages
                4. Using the GitHub CLI, authenticate to GitHub with GITHUB_TOKEN and create an issue that reports the status of the deployment. The issue should have:
                    a. Title: <date> - Deployment: <status>
                        Make sure to replace <date> with today's date
                        Make sure to replace <status> with the outcome of the deployment (succeeded or failed)
                    b. Body: URL: <url>
                        Make sure to replace <url> with the link to the knowledge base
                5. The job should fail if any of its steps fail.

        6. Your workflow should run fast, it should not take more than 2 minutes (120 seconds) (on average) to run all the jobs

        7. You must adopt the security best practices discussed in the course and outlined in the documentation(https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions).