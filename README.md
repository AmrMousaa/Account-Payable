# AP Planning & Configuration

A standalone Power Platform code app split out of the Cash Flow App (`Finance-Account-Payable`). Contains only the **AP Planning** section (AP Supervision, Payment Plan, Payment Plan SC View, Advance Payments, Treasury) and the **Configuration** screen (Role Access, SLA & Escalation).

## What's included

- **Pages** (`src/App.tsx`, `src/components/Sidebar.tsx`): `ap`, `pp`, `pp-sc`, `adv`, `treasury`, `config`
- **Components**: `ApAgingTab`, `PaymentPlanTab`, `PaymentPlanSC`, `AdvancePayments`, `TreasuryTab`, `TreasuryBudgetPanel`, `BudgetRequestPanel`, `Budgetrequestmodal`, `CreateDecisionModal`, `AssigneeLookup`, `Configuration`, `RoleAccessConfig`, `SlaConfig`, `SlaTracking`
- **Lib**: `apAgingService`, `apPaymentPlanService`, `advancePaymentService`, `apBudgetRequestService`, `treasuryBudgetService`, `treasuryService`, `scPriorityService`, `slaService`, `roleAccessService`, `decisionSla`, `xlsExport`, plus shared contexts (`ToastContext`, `CurrentUserContext`, `GlobalRegionContext`)
- **Dataverse tables**: `cfm_finance_aps`, `cfm_paymentplans`, `cfm_amounthistories`, `cfm_scpriorities`, `cfm_advancedpayments`, `cfm_insurancecompanies`, `cfm_requestbudgets`, `cfm_rolesecurities`, `cfm_slas`, `cfm_slatrackings`, `cfm_tmshandoffs`, `systemusers`

Cash Flow Statement and TMS Hand Off (and their exclusive tables — `cfm_cashflowcategories`, `cfm_cashflownetmeasureses`, `cfm_revenuetargets`, `appmodules`) were intentionally left out; they still live in the original `Finance-Account-Payable` app, which is unchanged.

## Before deploying

`power.config.json` has a **placeholder `appId`** (`REPLACE_WITH_NEW_APP_ID`). This is a brand-new Power Platform code app and needs to be registered before it can be pushed:

```bash
npm install
pac code init   # or pac code add-data-source, depending on your CLI version — registers the app and fills in the real appId
pac code push   # deploys once registered
```

`environmentId` and the Dataverse connection reference were carried over from the original app since both apps talk to the same environment/connection — update them if this app should live in a different environment.

## Local development

```bash
npm install
npm run dev
```
