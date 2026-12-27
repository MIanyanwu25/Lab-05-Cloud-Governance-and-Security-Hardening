# Lab 05: Implementing Governance and Security Hardening

**Author:** Jhante Charles
**Estimated Time:** 60 to 75 minutes
**Difficulty:** Beginner
**Cloud Platform:** Microsoft Azure
**Framework:** NIST Cybersecurity Framework (CSF)
**Topics:** RBAC, Azure Policy, Cost Management
**Walkthrough Video:** [Watch the Loom walkthrough](INSERT_LOOM_LINK)

---

## Overview

Cloud governance is the set of rules, roles and guardrails that keep a cloud environment from turning into a mess. It answers three questions:

1. **Who is allowed to do what?**
2. **What configurations are we allowed to deploy?**
3. **How much are we allowed to spend, and who finds out when we get close to the limit?**

In this lab I built a control for each one. I restricted a test user to view-only access with RBAC, enforced a policy that blocks expensive VM sizes and set up a budget with alerts that warn me before spending gets out of hand. Then I tested each control by deliberately trying to break it.

The whole lab is organized around the NIST Cybersecurity Framework, so every phase maps to one of its functions.

## What This Lab Covers

- Creating a lab resource group to scope every control to a single boundary
- Creating a test user in Microsoft Entra ID and assigning the Reader role on that resource group
- Verifying the restriction by logging in as that user and attempting to create a resource
- Assigning an Azure Policy that only allows two VM sizes
- Testing the policy in both directions, with a blocked size and an allowed size
- Creating a monthly budget with an actual spend alert and a forecasted spend alert
- Cleaning up the resource group and the test user

## Architecture

```
┌─────────────────────────────── Azure Subscription ───────────────────────────────┐
│                                                                                  │
│  ┌──────────────────┐        ┌───────────────────────────┐                       │
│  │ Cloud Admin (me) │ create │ Microsoft Entra ID        │                       │
│  │ Owner role       │───────▶│ junior-dev-[yourname]     │                       │
│  └──────────────────┘        └───────────────────────────┘                       │
│          │                                  │                                    │
│          │ assigns Reader role              │ signs in                           │
│          │ assigns policy                   ▼                                    │
│          │                   ┌──────────────────────────────────────────┐        │
│          └──────────────────▶│ rg-lab05-gov-[yourname]                  │        │
│                              │                                          │        │
│                              │  RBAC: Reader for Junior Developer       │        │
│                              │  Policy: Restrict-VM-Sizes (Deny)        │        │
│                              │                                          │        │
│                              │  VM deployment attempt                   │        │
│                              │    Standard_B1s    -> ALLOWED            │        │
│                              │    Standard_D2s_v3 -> BLOCKED            │        │
│                              └──────────────────────────────────────────┘        │
│                                                                                  │
│  ┌────────────────────────────────────────────────────────────────────────┐      │
│  │ Cost Management: Monthly-Lab-Budget ($50)                              │      │
│  │   Alert at 80% actual spend   |   Alert at 100% forecasted spend       │      │
│  │   Notifies by email. Does NOT stop or delete anything.                 │      │
│  └────────────────────────────────────────────────────────────────────────┘      │
└──────────────────────────────────────────────────────────────────────────────────┘
```

The arrows show the direction of control. The admin creates the user, assigns the role and applies the policy. The junior developer can only view, and when they try to create a resource Azure blocks it. The budget alert runs on its own and fires automatically when a threshold is crossed.

## How This Lab Maps to the NIST Cybersecurity Framework

| NIST Function | Plain English | Where It Appears in This Lab |
|---|---|---|
| **Identify** | Know what you have, who has access and what the risks are | Creating the user in Microsoft Entra ID before assigning any permissions |
| **Protect** | Put controls in place to limit what can go wrong | The Reader role (RBAC) and the VM size policy (Azure Policy) |
| **Detect** | Know when something abnormal is happening | The budget alert, since a spending spike can signal a misconfiguration or a compromised account |
| **Respond** | Have a plan for when something goes wrong | Receiving the budget alert and investigating it |
| **Recover** | Restore normal operations after an incident | Cleaning up the test user and resource group to return to a known good state |

## Skills Demonstrated

| Skill | Where It Shows Up |
|---|---|
| Least privilege access | Reader role scoped to one resource group |
| Identity management | Creating and removing a user in Microsoft Entra ID |
| Preventive governance | Azure Policy with the Deny effect |
| Verification mindset | Testing every control, including the allowed path and the blocked path |
| Cost awareness | Actual and forecasted budget alerts |
| Security framework alignment | Mapping each control to a NIST CSF function |

## Key Concepts

### Role-Based Access Control (RBAC)
RBAC controls **who** can do **what**. It bundles permissions into named roles and assigns them to people at a specific scope.

| Role | What It Can Do |
|---|---|
| Owner | Everything, including granting access to others |
| Contributor | Create, modify and delete resources, but cannot grant access |
| Reader | View everything, but cannot create, modify or delete anything. Used in this lab |
| Custom roles | Exactly the permissions you define. Common in enterprise environments |

Azure starts everyone with zero permissions, so access has to be granted explicitly. That is called deny by default.

### Azure Policy
RBAC controls who can act. Azure Policy controls what **configurations** are allowed, no matter who is acting.

| Concept | Meaning |
|---|---|
| Policy definition | The rule itself, for example "only allow these VM sizes" |
| Policy assignment | Applying a definition to a scope. A definition does nothing until it is assigned |
| Scope | The boundary the policy applies to. Here, one resource group |
| Effect | What happens on a violation. Deny blocks it, Audit logs it, Append adds settings |
| Evaluation | Happens at deployment time, before the resource is created |

A Deny policy blocks even the account that created it. Unlike RBAC, you can't work around it by elevating your own permissions.

### Cost Management and Budgets
A budget is a monitoring and alerting tool. **It does not stop spending, delete resources or prevent new deployments.** When a threshold is crossed it sends a notification, and what happens next is up to you.

| Concept | Meaning |
|---|---|
| Budget | A spending limit for a scope over a time period |
| Reset period | How often the budget restarts. Billing month resets on the first of each month |
| Actual alert | Fires when money has already been spent past the threshold |
| Forecasted alert | Fires when Azure projects you will exceed the budget by the end of the period |
| Action group | Optional. Lets an alert send a text, call a webhook or trigger a function instead of only sending an email |

## Naming Convention

Replace `[yourname]` with your first name, lowercase, no spaces.

| Variable | Value |
|---|---|
| Resource Group | `rg-lab05-gov-[yourname]` |
| Test User principal name | `junior-dev-[yourname]@[yourtenant].onmicrosoft.com` |
| Test User display name | `Junior Developer` |
| Policy Assignment Name | `Restrict-VM-Sizes` |
| Budget Name | `Monthly-Lab-Budget` |
| Budget Amount | `$50` |
| Region | East US |

## Prerequisites

- An active Azure subscription
- Week 5 video modules completed
- An Incognito or Private browser window available, to sign in as the test user without logging out of the admin account
- About 10 to 30 minutes of patience after the policy assignment, because Azure Policy takes time to propagate

## Lab Phases

### Phase 1: Create the Lab Resource Group
Create `rg-lab05-gov-[yourname]` in East US. This is the container that every role assignment, policy and budget in the lab is scoped to, so nothing else in the subscription is affected.

### Phase 2: RBAC, Create a User and Restrict Their Access
1. In Microsoft Entra ID, create the user `junior-dev-[yourname]` with the display name Junior Developer and a password you will remember
2. Open the resource group, go to Access control (IAM) and add a role assignment
3. Choose the **Reader** role and select Junior Developer as the member

Creating the user grants no access on its own. The Reader assignment is what gives the user view-only access, and only inside this resource group.

### Phase 3: Verify Access with the Permission Denied Test
1. Open an Incognito or Private window and sign in as the Junior Developer
2. Confirm that only `rg-lab05-gov-[yourname]` is visible
3. Try to create a Storage Account inside the resource group

The expected result is an `AuthorizationFailed` error or a message saying you do not have permission. That is the control working.

### Phase 4: Azure Policy, Prevent Expensive Configurations
1. Open the Policy service and go to Assignments, then Assign policy
2. Set the scope to the lab resource group
3. Choose the built-in definition **Allowed virtual machine size SKUs**
4. Name the assignment `Restrict-VM-Sizes`
5. On the Parameters tab, allow only `Standard_B1s` and `Standard_B1ms`

Policy can take 10 to 30 minutes to take effect after assignment.

### Phase 5: Test the Policy
1. Start creating a VM in the resource group and choose `Standard_D2s_v3`, which is not on the allowed list
2. Review and create. Validation should fail with a policy check error naming `Restrict-VM-Sizes`
3. Change the size to `Standard_B1s`. Validation should now pass

Testing both directions proves the policy blocks violations and permits approved configurations. You do not need to finish the deployment.

### Phase 6: Cost Management, Set Up a Budget and Alerts
1. In the resource group, open Budgets under Cost Management and create `Monthly-Lab-Budget` for $50 with a billing month reset
2. Add an **Actual** alert at 80 percent, which fires at $40 spent
3. Add a **Forecasted** alert at 100 percent, which fires early if the trend points to going over $50
4. Add your email address as the alert recipient

## How the Three Controls Work Together

| Scenario | Control That Catches It |
|---|---|
| A junior developer accidentally tries to delete a production database | **RBAC.** Reader access has no write permissions, so Azure returns AuthorizationFailed before anything is touched |
| An engineer deploys a 32-core VM by mistake | **Azure Policy.** The Deny effect blocks it at validation, before any resource exists or any cost is incurred |
| A load balancer is forgotten over a long weekend and cost spikes | **Budget alert.** An email fires at 80 percent of actual spend so the engineer can find and delete it |
| An attacker compromises an account and spins up VMs to mine crypto | **Policy and budget together.** Policy blocks expensive sizes, and the budget alert fires if spending spikes using allowed sizes |

Each control works independently of the others and none of them requires a person to be watching.

## Verification Checklist

- [ ] Junior Developer user exists in Microsoft Entra ID
- [ ] Reader role appears under the resource group's Access control (IAM) role assignments
- [ ] Incognito test showed AuthorizationFailed when creating a Storage Account
- [ ] `Restrict-VM-Sizes` appears under Policy Assignments, scoped to the resource group
- [ ] Creating a VM with `Standard_D2s_v3` failed validation with a policy error
- [ ] Creating a VM with `Standard_B1s` passed validation
- [ ] `Monthly-Lab-Budget` exists with a $50 limit
- [ ] The 80 percent Actual alert and 100 percent Forecasted alert are both configured
- [ ] The alert recipient shows my email address

## Troubleshooting

| Issue | Root Cause | Resolution |
|---|---|---|
| Junior Developer can still create resources | Role was assigned at the wrong scope, such as the subscription | Check the resource group's Access control (IAM) role assignments. If the Reader assignment is not there, add it at the resource group level |
| Policy is not blocking the VM | Policy has not finished propagating | Wait 15 minutes and try again. If it still fails after 30 minutes, confirm the assignment and scope under Policy, then Assignments |
| Cannot find Budgets in the resource group menu | Cost Management is not visible for all subscription types | Search for Cost Management + Billing and open Budgets from there |
| Incognito login asks to set up an authenticator app | Microsoft Entra ID requires MFA setup on first sign-in | Complete the MFA setup. This is normal and is the Protect function working |
| Policy definition not found | Search term is slightly off | Search for "virtual machine size" without quotes and pick the definition about allowed sizes or SKUs |
| Budget creation fails with a permissions error | The account lacks Cost Management write permissions | Check the subscription's Access control (IAM) for the Cost Management Contributor or Owner role |

## Interview Talking Points

**What is RBAC and why does it matter?**
It's how you enforce least privilege in Azure. People get the minimum permissions they need and nothing more, so the blast radius of any mistake is limited to what that person is allowed to do.

**How is Azure Policy different from RBAC?**
RBAC controls who can act. Policy controls what configurations are allowed regardless of who is acting. Even an Owner is blocked by a Deny policy. RBAC is about identity and Policy is about configuration, and a mature governance model uses both.

**How does governance relate to the NIST Cybersecurity Framework?**
Creating users is Identify, RBAC and Policy are Protect, budget alerts are Detect, responding to an alert is Respond and cleaning up is Recover.

**Does an Azure budget stop spending when the limit is reached?**
No. It's a monitoring and alerting tool. To automate a response, pair it with an action group that triggers a function or webhook. The budget is the smoke detector and you still have to call the fire department.

**What's the difference between an actual and a forecasted alert?**
Actual fires after money has been spent and gives you ground truth. Forecasted fires when the current trend projects you will exceed the budget, which gives you time to act.

## Clean Up Resources

1. Delete the resource group `rg-lab05-gov-[yourname]`. This removes the policy assignment and the budget scoped to it
2. Delete the test user `junior-dev-[yourname]` from Microsoft Entra ID. Unused identities add to your attack surface
3. Confirm both are gone before ending the session

## What I Would Do Differently

I built every control by clicking through the portal. That works, but settings that were clicked into place have no history. Nobody can review them before they change and nobody can roll them back. If a role gets assigned at the wrong scope, which is the first row of my own troubleshooting table, there is no pull request to catch it.

Terraform can manage role assignments, policy assignments and budgets. Next time I would put all three in version control so every change to who can do what, what is allowed and when alerts fire shows up as a reviewable diff.

## Repository Structure

```
.
├── README.md
├── Lab05-Governance-Security-SOP.pdf
├── architecture/
│   └── lab05-architecture.png
└── screenshots/
    └── (add your lab screenshots here)
```

### A Note on Screenshots

Portal screenshots can expose your tenant name, subscription ID and email address. Blur or crop those before committing anything to a public repository.

## About This Series

This lab is part of a structured series I am working through to build the skills of a cloud engineer. Each lab focuses on a skill the role depends on, and I document every one so others on a similar path can follow along.

Feedback is welcome. If you spot something I should be doing better, open an issue or leave a comment.

---

*Lab 05 | Implementing Governance and Security Hardening | Author: Jhante Charles*
