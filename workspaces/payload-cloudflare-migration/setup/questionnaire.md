# Onboarding Questionnaire: PayloadCMS Cloudflare Migration

Read this file when the user types "setup". Ask ALL questions below in a single conversational pass. The user should be able to answer everything in one message.

---

### Q1: What is your project name?
- Examples: "my-blog", "company-cms", "portfolio-site"
- Type: free text (kebab-case preferred)
- Placeholder: `{{PROJECT_NAME}}`
- Files: `cloudflare-config/d1-patterns.md`, `cloudflare-config/r2-patterns.md`, `shared/wrangler-template.toml`, `shared/migration-helpers.md`, `stages/05-migrate/references/migration-guide.md`
- Default: "my-payload-project"
- **Derived fields:**
  - `{{D1_DATABASE_NAME}}` = `{{PROJECT_NAME}}-db` (auto-populated, user can override)

### Q2: What is your original MongoDB connection URI?
- Type: free text
- Purpose: Used for data export scripts in migration stage
- Placeholder: `{{ORIGINAL_MONGODB_URI}}`
- Files: `shared/migration-helpers.md`, `stages/05-migrate/references/migration-guide.md`
- Help: This should be your development or production MongoDB URI (e.g., mongodb+srv://user:pass@cluster.mongodb.net/dbname)
- Default: "mongodb://localhost:27017/your-database"

### Q3: Does your project have media uploads (images, files)?
- Type: yes/no
- Purpose: Determines if R2 storage configuration is needed
- If NO: Remove the entire `{{?R2_STORAGE}}` conditional section from `shared/wrangler-template.toml`, skip Q4
- If YES: Keep the R2 section, proceed to Q4
- Default: "yes"

### Q4: What is your preferred R2 bucket name for media storage?
- Type: free text
- Placeholder: `{{R2_BUCKET_NAME}}`
- Files: `cloudflare-config/r2-patterns.md`, `shared/wrangler-template.toml` (inside {{?R2_STORAGE}} section)
- Help: This will be created in your Cloudflare account (e.g., "my-project-media")
- Default: `{{PROJECT_NAME}}-media`
- **Only ask if Q3 is YES**

### Q5: Where should the cf-payload-kb knowledge base be located?
- Type: free text (path or URL)
- Purpose: Reference to external knowledge base (not a placeholder replacement)
- Options:
  - Local path: `~/.agents/skills/cf-payload-kb`
  - GitHub URL: `https://github.com/dvogeldev/cf-payload-kb`
- Help: Provide local path if already cloned. If not found, the agent will clone from GitHub.
- Default: `https://github.com/dvogeldev/cf-payload-kb`

---

## After Onboarding

After collecting all answers:
1. Replace all placeholders in the specified files
2. If D1_DATABASE_NAME was not explicitly provided, set it to "{{PROJECT_NAME}}-db"
3. Verify no `{{` placeholder patterns remain in the workspace (except conditional markers like {{?R2_STORAGE}})
4. If cf-payload-kb needs cloning, run: `git clone https://github.com/dvogeldev/cf-payload-kb`
5. Tell the user: "Setup complete. Your workspace is configured for project '{{PROJECT_NAME}}'. Start with Stage 01 -- Inventory to audit your existing Payload project."

**Notes:**
- Cloudflare Account ID and custom domain are collected during deployment (Stage 08) since they are per-run values
- Wrangler authentication will be handled when running `wrangler login` in Stage 02
