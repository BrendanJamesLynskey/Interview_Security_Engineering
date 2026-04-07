# Problem 02: Data Classification Scheme

## Problem Statement

Your company processes customer data across multiple products. There is no formal data classification scheme, leading to inconsistent data handling. Design a data classification scheme, define handling requirements for each level, and outline the implementation plan.

---

## Worked Solution

### Step 1: Define Classification Levels

| Level | Label | Description | Examples |
|---|---|---|---|
| 1 | Public | No impact if disclosed | Marketing content, public documentation, job postings |
| 2 | Internal | Minor impact if disclosed | Internal procedures, org charts, meeting notes |
| 3 | Confidential | Significant impact if disclosed | Customer PII, financial data, source code, contracts |
| 4 | Restricted | Severe impact if disclosed | Encryption keys, credentials, medical records, payment card data |

### Step 2: Define Handling Requirements

| Requirement | Public | Internal | Confidential | Restricted |
|---|---|---|---|---|
| Encryption at rest | Optional | Recommended | Required | Required (customer-managed key) |
| Encryption in transit | Recommended | Required | Required | Required (TLS 1.2+) |
| Access control | None | Authentication required | Role-based, need-to-know | Role-based + MFA + approval |
| Sharing external | Freely | With NDA | With contract + approval | Case-by-case + legal review |
| Logging | Standard | Standard | Enhanced (who, what, when) | Enhanced + real-time alerting |
| Retention | Per business need | 3 years | Per regulation or 5 years | Per regulation or 7 years |
| Disposal | Standard deletion | Secure deletion | Cryptographic erasure | Cryptographic erasure + verification |
| DLP monitoring | None | None | Content inspection | Content inspection + blocking |
| Backup encryption | Standard | Standard | Required | Required + separate key |

### Step 3: Labeling Standards

**Databases:** Use metadata tags on tables and columns. Create a data catalog (Apache Atlas, AWS Glue Data Catalog) that maps each table/column to a classification level.

**Cloud storage:** Use object tags on S3 buckets and objects. Apply bucket policies based on classification tags.

```json
{
  "TagSet": [
    {"Key": "data-classification", "Value": "confidential"},
    {"Key": "data-owner", "Value": "customer-success-team"},
    {"Key": "retention-policy", "Value": "5-years"}
  ]
}
```

**Documents:** Include classification label in document headers/footers. Use information protection labels in collaboration tools (Microsoft Purview, Google Workspace labels).

**Source code:** Classification metadata in repository configuration. Source code defaults to Confidential.

### Step 4: Implementation Plan

**Phase 1 (Month 1-2): Policy and Training**
- Publish data classification policy
- Train all employees on classification levels and handling requirements
- Designate data owners for each major data set

**Phase 2 (Month 3-4): Discovery and Labeling**
- Deploy automated data discovery tools (Amazon Macie, Google DLP)
- Scan all data stores to identify sensitive data
- Label major data stores with classification levels
- Create data flow diagrams showing data movement between systems

**Phase 3 (Month 5-6): Control Enforcement**
- Implement DLP rules for Confidential and Restricted data
- Configure encryption requirements based on classification
- Implement access control changes based on classification
- Enable enhanced logging for Confidential and Restricted data

**Phase 4 (Ongoing): Maintenance**
- Review classification of new data sets during design reviews
- Quarterly audit of classification accuracy
- Update handling requirements as threats and regulations evolve
- Include classification review in incident post-mortems
