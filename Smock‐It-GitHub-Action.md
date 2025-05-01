The **Smock-It GitHub Action** helps automate synthetic test data generation for Salesforce environments. This guide provides prerequisites, setup instructions, and steps to integrate Smock-It into your workflows.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Adding Smock-It GitHub Action](#adding-smock-it-github-action)
   - [Adding Smock-It to an Existing Workflow](#1-adding-smock-it-to-an-existing-workflow)
   - [Adding Smock-It to a New Workflow](#2-adding-smock-it-to-a-new-workflow)
3. [Workflow Inputs](#workflow-inputs)
4. [Example Usage](#example-usage)
   - [Triggering the Workflow Manually](#triggering-the-workflow-manually)
5. [Output Artifacts](#output-artifacts)
6. [Benefits of using smock-it's GitHub Action](#benefits-of-using-smock-its-github-action-in-your-cicd)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure the following prerequisites are met:

1. **Node.js**: Ensure Node.js is installed on your system. The action uses Node.js version `18`.
2. **Salesforce CLI (SF CLI)**: The workflow installs Salesforce CLI, but you can also have it pre-installed if needed.
3. **GitHub Secrets**: Set up the following secrets in your repository:
   - `JWT_TOKEN`: Your Salesforce JWT token.
   - `CLIENT_ID`: The client ID of your Salesforce connected app.
   - `USERNAME`: The Salesforce username.
   - `INSTANCE_URL`: The Salesforce instance URL (e.g., `https://login.salesforce.com`).
4. (Optional) Familiarize yourself with the [Smock-It Templates](https://github.com/concretios/smock-it/wiki/Template-Init-Command) for generating data.

---

## Adding Smock-It GitHub Action

### 1. Adding Smock-It to an Existing Workflow

To integrate Smock-It into an existing GitHub Actions workflow, follow these steps:

1. Open your workflow file located in `.github/workflows/`.
2. Add the following job to your workflow configuration:

   ```yaml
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

3. Commit the updated workflow to your repository.

### 2. Adding Smock-It to a New Workflow

If you're starting from scratch, follow these steps to create a new workflow:

1. **Create a New Workflow File:**
   - Go to `.github/workflows/` in your repository.
   - Create a new file, e.g., `smock-it.yml`.
2. **Add the Workflow Configuration: Copy and paste the following workflow configuration into the new file:**

   ```yaml
   name: Smock-it Data Generation (Skeleton)

   on:
   workflow_dispatch:
    inputs:
      templates:
        description: "Provide comma-separated template name(s) present in data_gen/templates"
        required: true
        type: string
      org-alias:
        description: "Set a common alias for the org"
        required: true
        type: string
        default: "smockit"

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

3. **Save the File:**
   - Commit and push the new workflow file to your repository.

---

## Workflow Inputs

The `workflow_dispatch` trigger allows you to manually trigger the workflow with the following inputs:

1. **templates**: (Required) Comma-separated template names to use for data generation. These templates should be available in `data_gen/templates`.
   - Example: `template1,template2`

2. **org-alias**: (Optional) The alias for your Salesforce org. Defaults to `smockit`.
   - Example: `my-org-alias`

---

## Example Usage

### Triggering the Workflow Manually

1. Navigate to the **Actions** tab in your GitHub repository.
2. Locate the "Smock-it Data Generation (Skeleton)" workflow from the list of available workflows.
3. Click on the **Run workflow** button.
4. Provide the required inputs:
   - **templates**: Enter the template names as a comma-separated list (e.g., `account,contact,opportunity`).
   - **org-alias**: Optionally, set a custom alias for your Salesforce org (e.g., `my-org-alias`). If not provided, it defaults to `smockit`


---

## Output Artifacts

The workflow generates synthetic test data and uploads the output files as artifacts, which can be downloaded from the workflow run page.

- **Artifact Name**: `SmockItOutputFiles`
- **Location**: Files are stored in the `data_gen/output/` directory.
- **Retention Period**: Artifacts are retained for **15 days**.
- **Behavior if No Files Found**: A warning is issued, but the workflow does not fail.

### How to Access Output Artifacts

1. Go to the **Actions** tab in your GitHub repository.
2. Open the specific workflow run from which you want to retrieve artifacts.
3. Scroll down to the **Artifacts** section.
4. Download the artifact named `SmockItOutputFiles`.
---

## Benefits of using smock-it's GitHub Action in your CI/CD

⚙️ **Fully Automated**: Trigger test data generation directly from GitHub Actions.

🔄 **CI/CD Friendly**: Seamlessly integrates with GitHub Actions for automatic data generation before test execution

🌐 **Universal Org Compatibility**: Works with scratch orgs, sandboxes, UAT, and staging.

📈 **Customizable & Scalable**: Templates tailor data to your precise business requirements.

👩‍💻 **Rapid Developer Onboarding**: Instantly provision configured environments for new team members.

🔐 **Compliance Assured**: Synthetic test data eliminates privacy concerns, adhering strictly to GDPR and similar regulations.

---
## Troubleshooting

Here are some common issues you might encounter while using the Smock-It GitHub Action and their resolutions:

### 1. SF CLI Login Errors
- **Issue**: The workflow fails during the "Connect Your Org Using JWT" step.
- **Possible Causes**:
  - The `JWT_TOKEN`, `CLIENT_ID`, `USERNAME`, or `INSTANCE_URL` secrets are not correctly configured.
  - The server key file (`server.key`) is not created properly.
- **Solution**:
  - Verify that all required secrets are added to your GitHub repository under **Settings > Secrets and variables > Actions**.
  - Ensure the `JWT_TOKEN` is valid and matches the expected format.

### 2. Missing Templates
- **Issue**: The workflow fails during the "Generate Data Using Smock-It" step with errors indicating missing templates.
- **Possible Causes**:
  - The specified template names do not exist in the `data_gen/templates` directory.
- **Solution**:
  - Confirm that the provided template names in the `templates` input match exactly with the filenames in `data_gen/templates` (case-sensitive).
  - Double-check the directory path and ensure that the templates are committed to the repository.

### 3. File Upload Issues
- **Issue**: The workflow completes, but the output files are not uploaded as artifacts.
- **Possible Causes**:
  - The `data_gen/output/` directory does not contain any generated files.
  - The directory path is incorrect in the workflow configuration.
- **Solution**:
  - Verify that the Smock-It action generated files in the `data_gen/output/` directory.
  - Check the workflow configuration to ensure the correct path is specified under the `upload-artifact` step.

### 4. Workflow Dispatch Not Working
- **Issue**: Unable to manually trigger the workflow from the **Actions** tab.
- **Possible Causes**:
  - The workflow file is not correctly configured for `workflow_dispatch`.
- **Solution**:
  - Ensure the `on: workflow_dispatch` trigger is correctly defined in your workflow file.
  - Check for syntax errors in the workflow YAML file.

### 5. General Debugging Tips
- Use the **Logs**:
  - Navigate to the **Actions** tab in your repository.
  - Open the specific workflow run and review the logs for detailed error messages.
- Add Debugging Steps:
  - Insert additional `run` steps in the workflow to print environment variables or intermediate outputs for debugging purposes.
    ```yaml
    - name: Debugging Step
      run: |
        echo "Templates: ${{ inputs.templates }}"
        echo "Org Alias: ${{ inputs.org-alias }}"
    ```

If you continue to encounter issues, refer to the [Smock-It Documentation](https://github.com/concretios/smock-it/wiki) or [GitHub Actions Documentation](https://docs.github.com/en/actions).