# Void Bot

## Restaurant void requests, with a manager in the loop

Void Bot is a project being developed to help restaurant managers review void requests and record their decisions. The proposed experience brings a request's context, an approval decision, and the resulting status into one conversation.

**Project status: planning and development.** This website describes the intended workflow. It is not a working approval service. Toast access, a messaging provider, and Apple Messages for Business eligibility and approval have not been confirmed.

[Explore the workflow](#proposed-void-approval-workflow) · [View integration status](#integration-status) · [Contact the project maintainer](#support-and-project-ownership)

---

## Who the project is for

The intended users are a small group of authorized restaurant managers, initially around three people. Messages would concern restaurant operations: a void awaiting review, a decision needing clarification, or confirmation of a completed action.

This is an internal management use case. It is not presented as a customer order support service. Any messaging channel must support the actual use case before it is connected.

## Proposed void approval workflow

1. **Create a request.** An authorized restaurant system would supply a request reference, location, amount, and reason. The integration must first confirm which information and actions are available through authorized Toast access.
2. **Route it for review.** The bot would send the relevant context to an authorized manager. Recipient identity and location permissions would need to be checked before disclosing operational information.
3. **Capture a decision.** The manager would approve, decline, or ask for clarification. A reply alone would not be sufficient authorization without the required identity and permission checks.
4. **Check the current state.** Before acting, the service would check that the request is still pending and has not already been processed. Expired or conflicting decisions would require a fresh review.
5. **Confirm the result.** A decision and an executed void are separate events. A completion message would be sent only after the connected system confirms the action. Failed actions would remain visibly unresolved.
6. **Record the outcome.** A proposed audit record would associate the request, reviewer, decision, time, and confirmed result. Storage access and retention rules must be defined before live use.

### Example request

> **Illustrative example only — no live transaction**
>
> Request DEMO-001 · Example location  
> Amount: $24.00  
> Reason: Duplicate item entered  
> Status: Awaiting manager review  
> Proposed choices: Approve · Decline · Ask for details

No approval controls on this website execute a void, issue a refund, or change a restaurant account.

## Integration status

| Component | Intended role | Current status |
| --- | --- | --- |
| Toast | Supply void context and, where authorized and supported, process the approved action | API permissions and supported actions require verification; not connected through this project |
| Apple Messages for Business | Provide a branded conversation in the Messages app | Proposed channel only; internal-use eligibility and approval unresolved |
| Messaging service provider | Deliver messages and route replies through an approved integration | No provider selected or connected |
| Homebase scheduling bot | A related future workflow for schedule review | Separate planned scope; no Homebase connection implemented here |
| This website | Explain the project and provide a public information page | Published on GitHub Pages |

Naming an integration does not imply a partnership, endorsement, certification, or access to that provider's systems. A published website does not establish Apple Messages for Business approval.

## Messaging preferences and human support

Before any messaging launch, the project needs a verified enrollment process, an explicit explanation of the notifications a participant will receive, and a way to change or stop them. The proposed controls include notification preferences and handling for STOP and UNSUBSCRIBE.

Those controls are requirements for the future service, not features currently running on this website. Human escalation, staffing, and response hours also need to be established before launch. There is no live agent chat or guaranteed response time here.

For an actual restaurant issue today, use the restaurant's existing authorized management process. Do not depend on this project page for time-sensitive approvals.

## Privacy and data handling

### Visiting this website

This is a static project information page hosted on GitHub Pages. It contains no bot sign-in, transaction submission form, or connection to Toast or Homebase. Visiting the page does not enroll you in messages or authorize restaurant actions.

GitHub operates the hosting platform and may process visitor information under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Following an external link takes you to that service's website and policies.

### Before operational data is used

The service operator, authorized data sources, access controls, storage locations, retention periods, deletion process, and provider data handling must be documented before a pilot handles real restaurant information. This page does not claim those arrangements are already implemented.

Public GitHub issues are visible to other people. Do not post customer or employee information, receipts, transaction details, passwords, access tokens, or private business records there. A verified private support route is needed before sensitive reports can be accepted.

## Support and project ownership

This repository is maintained through the GitHub account [Winter21-07](https://github.com/Winter21-07). General questions, website corrections, and non-sensitive project feedback can be raised in the [project issue tracker](https://github.com/Winter21-07/void-bot-business-messaging/issues).

The legal operating entity, verified business support contact, and authority to represent a restaurant brand have not been established on this page. Those details must be confirmed before the site is used to represent a business in a commercial messaging review.

## Before launch

The next milestones are to confirm the business operator and support details, verify authorized Toast capabilities, select a channel that accepts the real use case, implement permission checks and messaging preferences, document data handling, and test failures as well as successful approvals.

**No live messaging or restaurant action is available through this website.**

---

[View the project repository](https://github.com/Winter21-07/void-bot-business-messaging) · [Ask a non-sensitive project question](https://github.com/Winter21-07/void-bot-business-messaging/issues)
