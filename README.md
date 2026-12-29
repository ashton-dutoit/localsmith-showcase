# Localsmith

Automations for the admin that small businesses still do by hand.

**Try it: [ashton-dutoit.github.io/localsmith-site](https://ashton-dutoit.github.io/localsmith-site/)**

![Localsmith home page](images/home.png)

## Demos you can try

All four run in your browser on made-up data.

| Automation | What it does |
|---|---|
| [Client setup](https://ashton-dutoit.github.io/localsmith-site/client-setup/) | One form creates the new client's folder, task list and welcome email |
| [Enquiry replies](https://ashton-dutoit.github.io/localsmith-site/enquiry-replies/) | Drafts a proper reply and sends anything odd to a person |
| [Proposals](https://ashton-dutoit.github.io/localsmith-site/proposals/) | Turns notes into a proposal, priced from the business's own price list |
| [Monthly reports](https://ashton-dutoit.github.io/localsmith-site/monthly-reports/) | Adds up the ad numbers and writes a report for a person to check |

![The client setup demo](images/client-setup.png)

## How they are designed

```mermaid
flowchart LR
    A[Something arrives] --> B[Read the details]
    B --> C{Does it pass the checks?}
    C -- Yes --> D[Prepare the work]
    C -- No --> E[Send it to a person]
```

- **Rules check the AI.** Prices come from the business's price list. If the AI writes a price of its own, the proposal is held for a person.
- **Odd cases go to a person.** The automation stops and asks when something doesn't look right.
- **Every workflow is drawn on the page,** so a business owner can see each step before paying for anything.

![The monthly reports demo](images/monthly-reports.png)

## Built with

n8n for the workflows, JavaScript for the rules and tests, and GitHub Pages for the site.

## Where it stands

The four marketing agency automations above have working demos. The ones for trades, clinics and salons are designed and marked "not built yet" on the site.

## About the code

The working source is private.

Built by [Ashton](https://github.com/ashton-dutoit). All rights reserved.
