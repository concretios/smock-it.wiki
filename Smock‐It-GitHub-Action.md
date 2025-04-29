Smock-it’s GitHub Action addresses below pain points by **automating test data generation** directly within your Salesforce GitHub workflows.

* Missing test records, causing inconsistent test results. 
* Unavailable test data cause frequent CI/CD pipeline disruptions.
* Repeated manual data setups across sandboxes or scratch orgs. 
* Data conflicts in collaborative developer teams. 
* Difficulty managing complex Salesforce relationships (Accounts, Opportunities, Cases). 
* Compliance risks associated with using real customer data.

## Benefits of using smock-it's GitHub Action in your CI/CD

⚙️ **Fully Automated**: Trigger test data generation directly from GitHub Actions.

🔄 **CI/CD Friendly**: Seamlessly integrates with GitHub Actions for automatic data generation before test execution

🌐 **Universal Org Compatibility**: Works with scratch orgs, sandboxes, UAT, and staging.

📈 **Customizable & Scalable**: Templates tailor data to your precise business requirements.

👩‍💻 **Rapid Developer Onboarding**: Instantly provision configured environments for new team members.

🔐 **Compliance Assured**: Synthetic test data eliminates privacy concerns, adhering strictly to GDPR and similar regulations.

## Setup Guide

### Prerequisites

- GitHub Action should be enabled for your repository.
- GitHub Secrets [for Org Authorization using JWT](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_auth_jwt_flow.htm)

  - **JWT_TOKEN** - Salesforce Private Key.
  - **CLIENT_ID** - Salesforce Connected App Client ID

### Steps For Existing GitHub Action

### More content will be deployed soon! Stay tuned.