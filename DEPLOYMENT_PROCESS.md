# TAEC Deployment Process

## 1. Pre-Deployment (Staging Validation)

-   Confirm latest code is merged into the **main/release branch** in
    GitHub
-   Ensure CI pipeline in Azure DevOps has successfully built the
    solution
-   Confirm deployment to **Staging environment** is completed via
    pipeline or manual release

### Validation checklist: - Validate all new features and bug fixes on
staging
- Perform regression testing on critical flows
- Confirm no console or UI errors
- Check Sitefinity backend (CMS) functionality if impacted
- Review application logs (App Insights / file logs / event viewer)
- Verify: - Dynamic modules - Widgets - Templates - Personalization
rules (if applicable)

### Configuration checks: - Confirm all config transforms are correct
(Web.config, appsettings, etc.)
- Verify connection strings, API endpoints, and keys
- Ensure static assets (CSS/JS/images) are included

------------------------------------------------------------------------

## 2. Approval to Release

-   Confirm internal QA sign-off
-   Confirm stakeholder/client approval (email, ticket, or DevOps
    approval gate)
-   Ensure release is approved in **Azure DevOps Release Pipeline**
-   Confirm deployment window (avoid peak traffic if required)

------------------------------------------------------------------------

## 3. Release Package

### Contents:

-   Compiled Sitefinity application (DLLs, bin folder)
-   Updated frontend assets (CSS, JS, images)
-   MVC widgets / Razor views
-   Any updated Sitefinity configuration files
-   Database scripts (if applicable)

### Requirements:

-   Clearly versioned (e.g., `v2026.04.03.1`)
-   Tagged in GitHub repository
-   Include deployment notes or changelog

### Config Changes:

-   Document any changes in:
    -   `web.config`
    -   Environment-specific transforms
    -   Third-party integrations

⚠️ Ensure the package represents the **complete set of changes**, not
partial updates.

------------------------------------------------------------------------

## 4. Production Deployment Steps

### P01 Deployment

1.  Remove P01 from load balancer (if applicable)
2.  Backup existing files
3.  Deploy release package
4.  Apply configuration updates (if required)
5.  Restart IIS App Pool
6.  Validate directly on P01

------------------------------------------------------------------------

### P02 Deployment

1.  Confirm P01 is stable
2.  Remove P02 from load balancer
3.  Backup existing files
4.  Deploy the same release package
5.  Apply configuration updates
6.  Restart IIS App Pool
7.  Validate directly on P02

------------------------------------------------------------------------

## 5. Post-Deployment Validation

-   Re-enable load balancing
-   Test via public URL

### Checklist: - Verify critical user journeys
- Validate Sitefinity CMS functionality
- Check logs (App Insights / IIS logs)
- Confirm performance stability

------------------------------------------------------------------------

## 6. Rollback Plan

### Backup Location:

-   Production server backups (P01 & P02)

### Steps:

1.  Remove node from load balancer
2.  Restore backup files
3.  Restore config
4.  Restart IIS
5.  Validate

------------------------------------------------------------------------

## 7. Notes / Known Issues

### Special Handling:

-   Clear Sitefinity cache if needed
-   App pool restart may cause warm-up delay

### Known Risks:

-   Config mismatches
-   Missing dependencies
-   Load balancer issues

### Environment Considerations:

-   Validate environment configs
-   Verify external integrations
