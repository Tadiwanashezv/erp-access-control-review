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

## Rating scale
- **High:** could cause serious financial loss, data exposure or false records, or there are signs the access has been used. Act immediately.
- **Medium:** could cause loss, but another control limits the harm. Act within an agreed period.
- **Low:** minor weakness with limited effect. Fix during routine work.

## Findings

### Summary

Five tests were performed: one leaver test and four segregation of duties tests. Four found exceptions (three High, one Medium) and one found none.

| No. | Finding | User | Rating |
|---|---|---|---|
| 1 | Former employee's account still active | U04 | High |
| 2 | One user can create suppliers and approve payments | U01 | High |
| 3 | One user can raise and approve purchase orders | U02 | Medium |
| 4 | IT Administrator can manage users and post journals | U05 | High |
| SOD03 | Recording goods and approving payments | None | No exception |

**Priority:** disable U04's account first and review its activity, then remove the conflicting permissions from the IT Admin and Finance roles.

Finding 1: Former employee's account still active (High)

Finding: U04, an HR Officer, left on 30 September 2026. The account was still active at the review date and was last used on 12 November 2026.

Risk: Because the account stayed active, someone could view or change employee records, leading to privacy breaches or financial loss.

Recommendation: Disable the account immediately. Investigate what was viewed, changed or downloaded after 30 September. HR should notify IT before an employee's last day so that access is removed on that day.

Finding 2: Finance Officer can create suppliers and approve payments (High)

Finding: The Finance role, held by U01, can both create suppliers and approve payments. This breaks segregation of duties rule SOD01. No evidence of misuse was identified, and transactions were not tested.

Risk: Because one person controls both steps, a false supplier could be created and paid, leading to financial loss. The role can also post journals, which could be used to hide this.

Recommendation: Remove supplier creation from the Finance role and give it to someone who cannot approve payments. Until then, a manager should review new suppliers and payments regularly.

### Finding 3: Procurement Officer can raise and approve purchase orders (Medium)

**Finding:** The Procurement role, held by U02 (Procurement Officer), can both raise and approve purchase orders. This breaks segregation of duties rule SOD02, shown by comparing `role_permissions.csv` with `users.csv`. No evidence of misuse was identified, and past purchase orders were not tested.

**Risk:** Because no second person has to approve an order, U02 could buy goods the company does not need, accept inflated prices, favour a particular supplier or receive kickbacks. This could lead to financial loss and unfair supplier selection. The rating is Medium because U02 cannot also approve the payment.

**Recommendation:** The department that needs the goods should submit a request. Procurement should obtain quotations and raise the purchase order, and a separate manager should approve it. The ERP should block users from approving their own orders. Past orders raised and approved by U02 should be reviewed to confirm they were needed and fairly priced.

### Test with no exception: recording goods and approving payments (SOD03)

No role can both record goods received and approve payments. The Stores role records goods, and the Finance role approves payments. This result covers access permissions only; transactions were not tested.

### Finding 4: IT Administrator can manage users and post journals (High)

**Finding:** The IT Admin role, held by U05 (IT Administrator), can both manage user accounts and post journals. This breaks segregation of duties rule SOD04, shown by comparing `role_permissions.csv` with `users.csv`. No evidence of misuse was identified, and journal entries and activity logs were not tested.

**Risk:** One person controls who gets into the ERP and can also change its financial records, so they could carry out a fraud and conceal it without help. U05 could create a dummy user or give an account extra permissions, post false or altered entries under that identity and then remove the access.

**Possible impact:**
- **Financial:** money or assets could be taken, with the loss hidden by false entries.
- **Reporting:** financial statements could be wrong, leading management to make decisions on false figures.
- **Audit and compliance:** auditors may be unable to rely on the ERP records, leading to extra testing, a qualified audit opinion or penalties.
- **Accountability:** actions taken through a dummy account may not be traceable to the person responsible, and innocent staff could be suspected.
- **Reputation:** owners, lenders and suppliers could lose confidence in the company.

**Rating:** High. The access allows serious harm, and if administrators can also edit or delete activity logs, misuse might never be detected. Log access was not tested.

**Recommendation:**
1. Remove journal posting from the IT Admin role immediately.
2. Have someone in Finance, independent of IT, review journals posted by U05.
3. Require written approval for new accounts and permission changes.
4. Have a manager outside IT review the user list and administrator activity every month.
5. Store activity logs where administrators cannot edit or delete them.

## Conclusion
User access at Baobab Components was not adequately controlled as at 31 December 2026. A former employee's account remained active and had been used, and three roles held conflicting permissions. The company should deal with the leaver account first, then separate the conflicting duties and introduce regular access reviews.

## Limitations
The data is synthetic and small, so the results do not describe any real organisation.
