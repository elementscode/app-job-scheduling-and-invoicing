![Job Scheduling and Invoicing: The scheduled jobs grouped by work day, with the totals for booked ahead, awaiting payment and collected.](.github/job-scheduling-and-invoicing.png)

# Job Scheduling and Invoicing

An open source job scheduling and invoicing app for a lawn care business, with customer bookings, a queue of scheduled jobs, comment threads and invoices paid by card. Use the job scheduling and invoicing app as it is, or ask an AI agent such as Claude Code for each change your business needs.

**[Run the job scheduling and invoicing app on your machine](https://elements.dev/apps/job-scheduling-and-invoicing)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Online booking.** A customer picks a service, a weekday and a start time inside business hours, and adds notes about the property. The booking lands in the company's queue.
- **Job queue.** The company sees every scheduled job grouped by work day, soonest first, with the amount booked ahead at the top of the page.
- **Complete and invoice.** A crew member marks a job complete and confirms. The customer gets an invoice by email at the service's price.
- **Card payments.** The customer pays the invoice by card on Stripe Checkout. The job moves to Paid when the payment is confirmed.
- **Comments.** The customer and the crew write to each other on the job. The other side gets an email for each comment.
- **Payment totals.** The company page shows the amount booked ahead, the amount awaiting payment and the amount collected. The Completed tab filters jobs by paid and unpaid.

## Elements

You continue building the job scheduling and invoicing app with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This job scheduling and invoicing app is built with these parts of Elements:

- **Live tables.** Jobs and comments update on every open page when the customer or the crew changes them.
- **Sign-in and sessions.** Customer accounts and company accounts, with each page showing only the jobs the signed-in person may see.
- **Jobs.** A background job sends each invoice, and another sends each comment email.
- **Email.** The invoice email with its payment link, and the new comment email.
- **RPC functions.** The browser calls server functions directly to book a job, mark it complete and send an invoice.
- **Migrations.** SQL files define the tables and the sample data, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
