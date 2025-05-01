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
Before you begin, ensure the following prerequisites are met:

1. **Node.js**: Ensure Node.js is installed on your system. The action uses Node.js version 18.

2. **Salesforce CLI (SF CLI)**: The workflow installs Salesforce CLI, but you can also have it pre-installed if needed.

3. **GitHub Secrets**: Set up the required secrets in your repository:
   - JWT_TOKEN: Your Salesforce JWT token.
   - CLIENT_ID: The client ID of your Salesforce connected app.
   - USERNAME: The Salesforce username.
   - INSTANCE_URL: The Salesforce instance URL (e.g., https://login.salesforce.com).

4. Familiarize yourself with the [Smock-It Templates](https://github.com/concretios/smock-it/wiki/Templates) for generating data.

### Adding Smock-It GitHub Action

1. **Adding Smock-It to an Existing Workflow**

   To integrate Smock-It into an existing GitHub Actions workflow, follow these steps:
   
   1. Open your workflow file located in .github/workflows/.
   2. Add the following job to your workflow configuration:

```
  jobs:
    generate-data:
      runs-on: ubuntu-latest
      steps:
      - name: Checkout Repo
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18

      - name: Install Salesforce CLI
        run: |
          npm install -g @salesforce/cli
          echo "SF CLI Installed."

      - name: Create Server-Key File from Stored Secrets
        run: |
          echo "${{ secrets.JWT_TOKEN }}" > server.key 

      - name: Connect Your Org Using JWT
        run: |
          sf org login jwt --client-id ${{ secrets.CLIENT_ID }} --jwt-key-file server.key --username ${{ secrets.USERNAME }} -r ${{ secrets.INSTANCE_URL }} --alias ${{ inputs.org-alias }}

      - name: Generate Data Using Smock-It
        uses: concretios/smock-it@main
        with:
          templates: ${{ inputs.templates }}
          org-alias: ${{ inputs.org-alias }}

      - name: Upload Smock-It Output
        uses: actions/upload-artifact@v4
        with: 
          name: SmockItOutputFiles
          path: data_gen/output/
          retention-days: 15
          if-no-files-found: warn
```
   &nbsp;&nbsp;iii. Commit the updated workflow to your repository.

### More content will be deployed soon! Stay tuned.