# ERP User Access Control Review

A practice assessment of user access in the ERP system of a fictional company. All names and data are made up.

## Company
Baobab Components (Pvt) Ltd is a fictional mid-sized manufacturer with Finance, Procurement, Stores, HR and IT departments. This first version reviews 5 ERP users.

## Objective
To check whether each user's access matches their job and employment status.

## Scope
User accounts, roles, permissions and segregation of duties, as at 31 December 2026. Network security, system configuration and transaction testing are not covered.

## Methodology
1. Match each account to the person's employment status.
2. Compare each role's permissions with the job it serves.
3. Test each user against the segregation of duties rules.
4. Rate each risk and recommend a fix.

## Files
- `data/users.csv`: user access register
- `data/role_permissions.csv`: roles and permissions matrix
- `data/sod_rules.csv`: duties that one person should not hold together

## Findings
Finding 1: Former employee's account still active (High)

Finding: U04, an HR Officer, left on 30 September 2026. The account was still active at the review date and was last used on 12 November 2026.

Risk: Because the account stayed active, someone could view or change employee records, leading to privacy breaches or financial loss.

Recommendation: Disable the account immediately. Investigate what was viewed, changed or downloaded after 30 September. HR should notify IT before an employee's last day so that access is removed on that day.

Finding 2: Finance Officer can create suppliers and approve payments (High)

Finding: The Finance role, held by U01, can both create suppliers and approve payments. This breaks segregation of duties rule SOD01. No evidence of misuse was identified, and transactions were not tested.

Risk: Because one person controls both steps, a false supplier could be created and paid, leading to financial loss. The role can also post journals, which could be used to hide this.

Recommendation: Remove supplier creation from the Finance role and give it to someone who cannot approve payments. Until then, a manager should review new suppliers and payments regularly.

## Limitations
The data is synthetic and small, so the results do not describe any real organisation.
