# Google Cloud Budget & Alerts Configuration

This document contains the complete configuration and guides for setting up the **Professional Painters Budget Alert** for your Google Cloud Project. 

Since Google Cloud billing is managed at the billing account level and requires administrative IAM permissions, we have provided three distinct ways to implement this budget policy:
1. **Google Cloud Console Guide** (Recommended for immediate, secure setup via browser)
2. **`gcloud` CLI Script** (For command-line setup)
3. **Terraform Configuration** (For Infrastructure as Code workflows)

---

## 📋 Budget Policy Specifications
- **Budget Name:** `Professional Painters Budget Alert`
- **Scope:** All Google Cloud services in this project (including Cloud Run, Firebase Hosting, Firestore, Gemini AI, Cloud Storage, etc.)
- **Amount Type:** Specified Amount
- **Target Budget Amount:** ₹250.00 INR
- **Currency:** INR (Indian Rupee)
- **Alert Thresholds:** 
  - **50%** (₹125.00 spent) &rarr; Email notification
  - **90%** (₹225.00 spent) &rarr; Email notification
  - **100%** (₹250.00 spent) &rarr; Email notification
- **Notification Recipients:** Billing account administrators and users
- **Action Policy:** **Monitoring Only**. No services (Website, Firebase Hosting, Gemini API, Cloud Run, etc.) will be disabled, suspended, or stopped.

---

## 💻 Option 1: Step-by-Step Google Cloud Console Guide (Recommended)

Follow these simple steps in your web browser to securely activate your budget monitor:

1. **Navigate to Billing:**
   - Go to the [Google Cloud Console Billing Page](https://console.cloud.google.com/billing).
   - If prompted, select your active **Billing Account** linked to the Professional Painters project.

2. **Open Budgets & Alerts:**
   - In the left-hand navigation menu under **Billing**, select **Budgets & alerts**.
   - Click the **➕ Create budget** button at the top of the dashboard.

3. **Step 1: Set Scope:**
   - **Name:** Enter `Professional Painters Budget Alert`.
   - **Time period:** Select `Monthly`.
   - **Projects:** Select only your project (ensure the **Professional Painters** project is selected; if you want it to apply to all projects on this billing account, select all).
   - **Services:** Select **All services** (this will monitor Cloud Run, Firebase, Gemini AI, etc.).
   - Click **Next**.

4. **Step 2: Set Amount:**
   - **Budget type:** Select **Specified amount**.
   - **Target amount:** Enter `250` (ensure the currency indicator next to it is **INR**).
   - Click **Next**.

5. **Step 3: Set Actions (Alert Thresholds & Notifications):**
   - Under **Trigger alerts**, configure three threshold rules:
     - **Threshold 1:** `50%` of budget, Trigger: `Actual`, Spend Basis: `₹125.00`.
     - **Threshold 2:** `90%` of budget, Trigger: `Actual`, Spend Basis: `₹225.00`.
     - **Threshold 3:** `100%` of budget, Trigger: `Actual` or `Forecasted`, Spend Basis: `₹250.00`.
   - Under **Notifications**:
     - Check **Email alerts to billing admins and users** (this automatically sends alerts to the billing account administrator email).
     - **CRITICAL:** Leave **"Connect a Pub/Sub topic to this budget"** and any programmatic capping options **UNCHECKED**. This guarantees that no services are automatically disabled, stopped, or shut down when the budget is reached.
   - Click **Finish**.

---

## 🛠️ Option 2: `gcloud` CLI Command

If you have the Google Cloud SDK installed and authenticated, execute the following command in your terminal to create the budget programmatically.

> ⚠️ **Note:** Replace `YOUR_BILLING_ACCOUNT_ID` with your actual Google Cloud Billing Account ID (format: `XXXXXX-XXXXXX-XXXXXX`).

```bash
gcloud billing budgets create \
    --billing-account="YOUR_BILLING_ACCOUNT_ID" \
    --display-name="Professional Painters Budget Alert" \
    --budget-amount="250INR" \
    --threshold-rule=percent=0.5,basis=current-spend \
    --threshold-rule=percent=0.9,basis=current-spend \
    --threshold-rule=percent=1.0,basis=current-spend \
    --filter-projects="projects/professionalpain-6eac0"
```

---

## 🧱 Option 3: Terraform Configuration

If you use Terraform to manage your Google Cloud infrastructure, append the following code block to your Terraform configuration files (e.g., `main.tf` or `billing.tf`).

```hcl
# billing.tf

# Variable for Billing Account ID
variable "billing_account_id" {
  type        = string
  description = "The Google Cloud Billing Account ID"
  default     = "YOUR_BILLING_ACCOUNT_ID" # Replace with your Billing Account ID
}

# Variable for Project ID
variable "gcp_project_id" {
  type        = string
  description = "The GCP Project ID to apply the budget scope to"
  default     = "professionalpain-6eac0"
}

# Professional Painters Budget Alert Configuration
resource "google_billing_budget" "professional_painters_budget" {
  billing_account = var.billing_account_id
  display_name    = "Professional Painters Budget Alert"

  # Scope limited specifically to this project's services
  budget_filter {
    projects = ["projects/${var.gcp_project_id}"]
  }

  # Budget Target of ₹250 INR
  amount {
    specified_amount {
      currency_code = "INR"
      units         = "250"
    }
  }

  # Alert threshold at 50% (₹125 spent)
  threshold_rules {
    threshold_percent = 0.5
    spend_basis       = "CURRENT_SPEND"
  }

  # Alert threshold at 90% (₹225 spent)
  threshold_rules {
    threshold_percent = 0.9
    spend_basis       = "CURRENT_SPEND"
  }

  # Alert threshold at 100% (₹250 spent)
  threshold_rules {
    threshold_percent = 1.0
    spend_basis       = "CURRENT_SPEND"
  }

  # Sends standard email alerts to billing administrators and users
  all_updates_rule {
    disable_default_iam_recipients = false
  }
}
```

---

## 🛡️ Safety & Continuity Assurance
By default, creating a Google Cloud Billing Budget **only sets up monitoring and email notifications**. It **does not** automatically turn off services or shut down servers. 
- Your website, Firebase Hosting, Gemini AI backend integration, and Cloud Run services will **never** experience downtime or suspension due to this budget.
- You will receive clean email notifications from Google Cloud Billing once the threshold limits are reached.
