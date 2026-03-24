# Claude Usage Analysis: SSAP Installation Project

## Executive Summary

**Time Spent**: ~1 day
**Result**: Successful installation, but same duration as doing it manually
**Key Issue**: Inefficient prompting led to trial-and-error approach instead of strategic execution

---

## What Went Wrong: Timeline of Issues

### 1. Initial Prompt Was Too Vague
**Your prompt:**
> "I have the tar.gz for the plugins for self service portal. install using that in the namespace skestwal-ssp."

**What happened:**
- I didn't know this was the official SSAP Helm chart installation
- I didn't know you had an existing AAP instance
- I installed the wrong thing (RHDH Backstage CR instead of SSAP)
- Wasted ~30 minutes going down wrong path

**What Claude needed:**
- What is "self service portal"? (SSAP 2.1 for AAP 2.5)
- What's the installation method? (Helm chart: `openshift-helm-charts/redhat-rhaap-portal`)
- What resources already exist? (AAP running in namespace X, OAuth app, etc.)
- What's the end goal? (Connect SSAP to existing AAP with OAuth login)

---

### 2. Context Provided Reactively, Not Proactively
**What happened:**
- Documentation URL came AFTER first failure
- AAP namespace mentioned AFTER wrong installation
- OAuth credentials provided AFTER login errors
- API token issues discovered AFTER "unauthorized" errors

**Impact:**
- Each piece of missing context triggered a new error
- Claude had to guess and fail, then correct
- You became the error handler instead of the architect

---

### 3. Missing Critical Information Upfront

**Information that came late:**

| What | When It Came | When It Was Needed | Time Lost |
|------|-------------|-------------------|-----------|
| AAP URL | After OAuth errors | Before Helm values creation | 15 min |
| OAuth Client ID/Secret | After login failed | Before Helm install | 20 min |
| Grant type (authorization-code) | After multiple OAuth failures | Before creating OAuth app | 30 min |
| API Token permissions | After "unauthorized" error | Before creating token | 20 min |
| SSL certificate issues | After fetch failures | Before configuration | 25 min |
| Existing AAP namespace | After wrong install | In initial prompt | 30 min |

**Total avoidable time lost**: ~2.5 hours

---

## How a Better Prompt Would Look

### ❌ Your Actual First Prompt
```
I have the tar.gz for the plugins for self service portal.
install using that in the namespace skestwal-ssp.
```

**Problems:**
- No context about what SSAP is
- No mention of existing AAP instance
- No architecture overview
- No documentation reference
- No endpoints/URLs
- No credentials information

---

### ✅ Optimal First Prompt

```
I need to install Red Hat Ansible Automation Platform Self-Service Automation
Portal (SSAP) version 2.1 on OpenShift.

CONTEXT:
- I have AAP 2.5 already running in namespace: skestwal-aap
- AAP URL: https://my-aap-skestwal-aap.apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com
- AAP uses self-signed certificates (SSL verification needs to be disabled)
- I have the plugin tar.gz: self-service-automation-portal-plugins-2.1.1.tar.gz
- Target namespace for SSAP: skestwal-ssp
- Cluster router base: apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com

REQUIREMENTS:
- Install using official Helm chart: openshift-helm-charts/redhat-rhaap-portal
- Configure OAuth authentication to connect SSAP → AAP
- Load the 4 Ansible plugins from the tar.gz file
- Expected SSAP route: ssap-skestwal-ssp.apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com

DOCUMENTATION:
- Reference: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html-single/installing_self-service_automation_portal/index

QUESTIONS:
1. What OAuth application settings do I need to create in AAP?
2. What secrets/credentials will I need?
3. What's the recommended way to serve the plugin files?
4. Can you provide the complete Helm values file with all necessary configurations?

Let's plan this out step-by-step before executing any commands.
```

**Why this is better:**
- ✅ Clear objective and technology versions
- ✅ Complete context about existing infrastructure
- ✅ All URLs and namespaces provided upfront
- ✅ Documentation reference included
- ✅ SSL certificate issue flagged proactively
- ✅ Asks for planning before execution
- ✅ Specific questions about unknowns

**Estimated time saved**: 2-3 hours

---

## Pattern Analysis: Your Prompting Mistakes

### Mistake #1: "Just Do It" Approach
**What you did:**
- Gave minimal instruction: "install this"
- Expected Claude to figure out the details
- Corrected errors as they appeared

**Why it failed:**
- Claude doesn't have context about your environment
- Missing information leads to assumptions (wrong ones)
- Error-driven development is slow

**Better approach:**
- Provide full context upfront
- Ask Claude to create a plan first
- Review plan before execution

---

### Mistake #2: Treating Claude Like a Search Engine
**What you did:**
- Short, imperative commands
- No background information
- Reactive corrections

**Better approach:**
- Treat Claude like a consultant you're briefing
- Provide context like you're explaining to a new team member
- Share what you know, what you have, what you want

---

### Mistake #3: Not Leveraging Claude's Planning Abilities
**What you did:**
- Jump straight to execution
- Fix issues one by one as they appear
- No overall strategy discussion

**What you should do:**
```
Before we start installation, help me:
1. Identify all prerequisites and verify we have them
2. Create a step-by-step plan with decision points
3. Identify potential issues (SSL, OAuth, permissions)
4. Prepare all configurations before applying anything
```

---

### Mistake #4: Incremental Information Sharing
**Pattern:**
```
You: Install plugin X
Claude: [installs wrong way]
You: No, it should be via Helm chart
Claude: [creates Helm install]
You: Login fails with OAuth error
Claude: [fixes OAuth]
You: Now fails with SSL error
Claude: [fixes SSL]
You: Now fails with permissions
Claude: [fixes permissions]
```

**Better pattern:**
```
You: [Provides complete context about SSAP, AAP, OAuth, SSL issues, all URLs]
Claude: Based on this, here's what we need to do:
  1. AAP OAuth app with authorization-code grant
  2. API token with Write scope
  3. Helm values with checkSSL=false
  4. Plugin HTTP server setup
  Do you want to review this plan?
You: Yes, looks good
Claude: [Executes full plan]
```

---

## Specific Prompt Improvements

### For Installation Tasks

**❌ Bad:**
```
Install SSAP in namespace X
```

**✅ Good:**
```
I need to install SSAP with the following environment:

INFRASTRUCTURE:
- OpenShift version: 4.x
- Existing AAP 2.5 in namespace: Y
- Target namespace for SSAP: X
- Cluster domain: apps.example.com

COMPONENTS:
- Plugin files: [location]
- Installation method: Helm chart [chart name]
- Documentation: [URL]

INTEGRATION POINTS:
- AAP URL: https://...
- SSL certificates: self-signed (need to disable verification)
- Authentication: OAuth 2.0 to AAP

CONSTRAINTS:
- Cannot use ConfigMaps >3MB
- Need plugins accessible via HTTP
- Must support OAuth authorization-code flow

Please create:
1. Complete installation plan
2. All YAML configurations
3. Helm values file
4. Prerequisites checklist
5. Verification steps

Let's review the plan before executing.
```

---

### For Troubleshooting Tasks

**❌ Bad:**
```
Login failed with error X
```

**✅ Good:**
```
Login is failing with error: [exact error message]

ENVIRONMENT:
- SSAP version: 2.1
- AAP version: 2.5
- Current configuration: [relevant config]
- Recent changes: [what was done]

WHAT I'VE CHECKED:
- Pod logs show: [relevant log lines]
- OAuth app settings: [current settings]
- Secret values: [non-sensitive verification]

EXPECTED BEHAVIOR:
- User clicks login → redirects to AAP
- User authorizes → redirects back with token
- SSAP creates user and logs in

ACTUAL BEHAVIOR:
- [what's actually happening]

Help me:
1. Identify root cause
2. Explain what's wrong
3. Provide fix with explanation
4. Suggest prevention for similar issues
```

---

## The "Context-First" Framework

Use this template for ANY Claude interaction:

```
OBJECTIVE:
[What you want to achieve in one sentence]

CONTEXT:
- Current state: [what exists now]
- Technology stack: [versions, tools, platforms]
- Environment: [dev/staging/prod, cloud/on-prem]
- Constraints: [limitations, requirements]

BACKGROUND:
- What I've tried: [previous attempts]
- Known issues: [SSL certs, permissions, etc.]
- Available resources: [files, docs, credentials]

SPECIFIC REQUEST:
1. [First thing you need]
2. [Second thing]
3. [Third thing]

EXPECTED OUTPUT:
[What success looks like]

QUESTIONS FOR CLAUDE:
[What you're unsure about]
```

---

## Why This Matters: Time Analysis

### Your Approach (Reactive):
```
1. Give minimal prompt (2 min)
2. Claude makes assumptions (5 min)
3. Claude produces wrong solution (10 min)
4. You identify error (5 min)
5. You provide missing context (3 min)
6. Claude corrects approach (10 min)
7. New error appears (5 min)
8. Repeat steps 4-7 multiple times (2 hours)

Total: ~2.5-3 hours of back-and-forth
```

### Optimal Approach (Proactive):
```
1. Gather all context (10 min)
2. Write comprehensive prompt (10 min)
3. Claude analyzes and creates plan (5 min)
4. You review plan (5 min)
5. Claude executes complete solution (15 min)
6. Minor adjustments if needed (10 min)

Total: ~55 minutes
```

**Time saved: 60-70%**

---

## Practical Tips for Better Prompting

### 1. Start with "Explain My Goal"
```
I want to achieve: [clear objective]
Current situation: [where you are]
Blockers/unknowns: [what you need help with]
```

### 2. Use the "Briefing Document" Pattern
```
Create a briefing like you're bringing a senior engineer onto the project:
- What we're building
- Why we're building it
- What we have
- What we need
- What might go wrong
```

### 3. Ask for Plans Before Execution
```
Instead of: "Install X"
Say: "Create a detailed plan to install X, considering [context].
      Let me review before we execute."
```

### 4. Provide Documentation Upfront
```
"I'm following this guide: [URL]
We're at step: [X]
Here's my environment: [details]
Help me adapt the guide to my specific setup"
```

### 5. Share Your Mental Model
```
"I think we need to:
1. [your understanding]
2. [your understanding]
3. [your understanding]

Am I missing anything? Is this the right approach?"
```

### 6. Use Templates for Recurring Tasks
Create prompt templates for common patterns:
- Installing Helm charts
- Debugging Kubernetes issues
- Creating configurations
- Troubleshooting auth problems

---

## Real Example: Your OAuth Issue

### What You Did (5 rounds of back-and-forth):
```
Round 1:
You: "Login failed with redirect error"
Claude: [fixes redirect URL]

Round 2:
You: "Now it says provide code or refreshToken"
Claude: [investigates OAuth flow]

Round 3:
You: "What's the difference between password and authorization grant?"
Claude: [explains and you create new OAuth app]

Round 4:
You: "Now it fails with fetch failed"
Claude: [fixes SSL]

Round 5:
You: "Now unauthorized error"
Claude: [fixes token permissions]

Time: ~90 minutes
```

### What You Could Have Done (1 round):
```
You: "I need to set up OAuth authentication from SSAP to AAP.

CURRENT SITUATION:
- SSAP installed and running
- AAP has self-signed certs
- Need to create OAuth application in AAP
- Login should use authorization code flow (not password flow)

QUESTIONS:
1. What OAuth grant type should I use?
2. What redirect URL format is needed?
3. What permissions does the API token need?
4. How do I handle self-signed certificates?
5. What are common OAuth pitfalls to avoid?

Provide:
- Step-by-step OAuth app creation in AAP
- Complete Helm values for SSAP OAuth config
- Secret creation commands
- How to verify it's working
- Troubleshooting checklist

Reference: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html-single/installing_self-service_automation_portal/index"

Claude: [Provides complete OAuth solution with all configs upfront]

Time: ~15 minutes
```

---

## Key Takeaways

### 1. **More Context = Less Time**
- 10 minutes writing a detailed prompt saves 2 hours of debugging
- Upfront context prevents Claude from making wrong assumptions
- Think of it as "measure twice, cut once"

### 2. **Plan Before Execute**
- Always ask Claude to create a plan first
- Review the plan to catch issues early
- Executing a good plan is 10x faster than fixing a bad approach

### 3. **You're the Expert on Your Environment**
- Claude doesn't know your infrastructure
- Claude doesn't know your constraints
- Claude doesn't know your history
- **You must provide this context**

### 4. **Treat Claude Like a Consultant**
- Would you tell a consultant "just install X" and expect success?
- No - you'd brief them on your environment, requirements, constraints
- Give Claude the same context you'd give a human expert

### 5. **Documentation is Your Friend**
- Always include relevant doc URLs in prompts
- Claude can reference official guides
- Reduces wrong assumptions

---

## Challenge: Rewrite Your Initial Prompt

**Your original prompt:**
> "I have the tar.gz for the plugins for self service portal. install using that in the namespace skestwal-ssp."

**Rewrite it using the Context-First Framework:**

```
OBJECTIVE:
Install Red Hat Ansible Automation Platform Self-Service Automation Portal
(SSAP) 2.1 on OpenShift, connecting it to existing AAP 2.5 instance with
OAuth authentication.

CONTEXT:
- OpenShift cluster: rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com
- Cluster router base: apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com
- AAP 2.5 running in namespace: skestwal-aap
- AAP URL: https://my-aap-skestwal-aap.apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com
- AAP has self-signed certificates
- Target namespace for SSAP: skestwal-ssp
- I have plugin tar.gz: self-service-automation-portal-plugins-2.1.1.tar.gz

BACKGROUND:
- This is SSAP 2.1 (Ansible's self-service portal built on Red Hat Developer Hub)
- Must be installed via Helm chart: openshift-helm-charts/redhat-rhaap-portal
- Requires 4 dynamic plugins loaded from the tar.gz
- Authentication via OAuth 2.0 to AAP
- Documentation: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5/html-single/installing_self-service_automation_portal/index

SPECIFIC REQUEST:
1. What OAuth app settings do I need in AAP (grant type, redirect URI, etc.)?
2. What API tokens/permissions are needed?
3. How should I serve the plugin files (ConfigMap won't work - too large)?
4. Provide complete Helm values file with:
   - OAuth configuration
   - SSL cert handling for self-signed certs
   - Plugin loading configuration
   - All required secrets
5. Step-by-step installation plan

EXPECTED OUTPUT:
- SSAP accessible at: ssap-skestwal-ssp.apps.rhdh-perf-hunt.rhdh-perfscale.devcluster.openshift.com
- Users can log in via AAP OAuth
- All 4 Ansible plugins loaded and functional

QUESTIONS:
- What are common pitfalls in SSAP→AAP OAuth integration?
- How do we handle the 3MB ConfigMap size limit for plugins?
- What's the correct OAuth grant type (I see both "password" and "authorization-code" mentioned)?

Please create a complete installation plan before we execute anything.
```

**Time difference:**
- Original: Led to 1 day of trial-and-error
- Rewritten: Would have taken ~1-2 hours total

---

## Action Items for Your Next Claude Session

**Before your next prompt, ask yourself:**

1. ✅ **What's the objective?** (one clear sentence)
2. ✅ **What context does Claude need?** (environment, versions, URLs, constraints)
3. ✅ **What do I have?** (files, credentials, existing resources)
4. ✅ **What do I know?** (documentation, past attempts, known issues)
5. ✅ **What do I NOT know?** (specific questions for Claude)
6. ✅ **What does success look like?** (expected outcome)

**Template checklist:**
```markdown
## Objective
[ ] Stated clearly in one sentence

## Context
[ ] Environment details provided
[ ] Technology versions specified
[ ] All URLs/endpoints included
[ ] Existing resources described
[ ] Constraints listed

## Background
[ ] Documentation links included
[ ] Known issues flagged
[ ] Previous attempts described

## Request
[ ] Specific, numbered list of needs
[ ] Asked for plan before execution

## Expected Output
[ ] Success criteria defined clearly
```

---

## Summary

**Why it took 1 day:**
- Vague initial prompt
- Missing context provided reactively
- Trial-and-error instead of planning
- Each error revealed missing information

**How to make it take 1-2 hours:**
- Comprehensive initial prompt with full context
- Ask for plan before execution
- Provide all known information upfront
- Anticipate issues (SSL, OAuth, permissions)
- Include documentation references

**The Golden Rule:**
> "Spend 10 minutes crafting a detailed prompt to save 2 hours of debugging."

**Your new mantra:**
> "Context-first, plan second, execute last."
