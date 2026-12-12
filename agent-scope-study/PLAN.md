# AI Agent Credential Blast Radius - Research Plan

As of 2026-12-08.

## The idea in plain words

Agent tools promise limits like "read-only mode" or a tool allowlist, but AWS only enforces IAM. This study measures the gap between what popular agent setups say they can do and what their credentials can actually do.

- **Research question:** for vendor-default agent configurations, how far does real IAM reach go beyond the documented scope, do IAM path tools see it, and which control closes the gap?
- **Why it's new:** published work covers Bedrock AgentCore and individual MCP server bugs. No one has measured documented scope against real reach across vendor defaults, or checked whether path tools model the new MCP context keys.
- **Outputs:** one headline number ("N of M vendor defaults exceed their documented scope"), one tested guardrail, one write-up, and one BSides CDMX submission.
- **Budget:** about 8 weeks at 6-8 hours a week, roughly 50-60 hours.

## Prior work to cite, not repeat

| Work | What it covers | How this study uses it |
| --- | --- | --- |
| [Zenity AgentCorruption](https://darkreading.com/cloud-security/agentcorruption-aws-environments-at-risk-single-prompt) (SecTor 2026) | One prompt to an AgentCore agent leads to its credentials and other agents in the account | Cite it, and skip AgentCore setups |
| [BeyondTrust AgentCore privesc paths](https://beyondtrust.com/blog/entry/aws-agentcore-privilege-escalation) | Privilege escalation paths across AgentCore | Cite it |
| [Datadog pathfinding.cloud](https://securitylabs.datadoghq.com/articles/introducing-pathfinding.cloud/) | Catalog of AWS IAM privesc paths | Reference list for known paths |
| [AWS bulletin for CVE-2026-16584](https://aws.amazon.com/security/security-bulletins/2026-063-aws/) | An MCP server's policy check got skipped while IAM still applied | The core example that an app-layer guard isn't a boundary |
| [AWS blog on IAM for managed MCP servers](https://aws.amazon.com/blogs/security/understanding-iam-for-managed-aws-mcp-servers) | The aws:ViaAWSMCPService and aws:CalledViaAWSMCP context keys | Basis for Steps 3 and 4 |

**Open question:** AWS announced IAM for Agents and CloudTrail identity attribution in early December 2026 ([summary](https://builder.aws.com/content/3Mukb2qw77ykr6zgA76vRtp7Y8F/aws-iam-for-agents-aws-greenlight-strandsbox-amazon-cloudwatch-omni-aws-assurance)). Read the docs before Step 1 and decide whether to include it as a config or a control.

## Scope and non-goals

The study tests 3-5 vendor-default agent configs, copied word for word from official docs, in a personal lab account.

**In scope**

- 1-2 awslabs/mcp server quickstart policies
- An AWS-managed MCP server with its recommended role
- A GitHub Actions workflow that runs an agent through OIDC, from official docs
- A coding agent's documented credential setup (local SSO profile)

**Not in scope**

- Bedrock AgentCore (already covered)
- CVE hunting and an audit-agent pipeline
- IAM Vulnerable as the baseline (that would grade a setup I designed)
- New iamwho output modes
- GCP

## Step 1: Collect vendor defaults (weeks 1-2)

Goal: 3-5 real configs deployed exactly as vendors recommend, each with its promised scope written down.

1. List candidate configs from official docs, READMEs and quickstarts in `candidates.csv`, then pick 3-5.
2. Copy each one's IAM policy, trust policy and setup steps word for word. Save the source URL and the date.
3. Write the documented scope in one line each, for example "read-only S3" or "deploy Lambda only."
4. Deploy each in the lab account with Terraform, pinning versions.

**Done when:** at least 3 configs are deployed, each with its source and documented scope recorded.

## Step 2: Measure promised vs real reach (weeks 3-4)

Goal: the headline number, meaning how many configs can do more than they promise.

1. For each config, write 6-10 harmless test cases against synthetic resources:
    1. A few the documented scope allows, as a positive control
    2. A few it says should fail, such as a write, a delete, an IAM read, or an assume-role
2. Run every case two ways: through the agent's tools, and directly with the same credentials through the AWS CLI.
3. For each case, record three things: what the docs promise, what the tool path did, and what the raw credentials did.
4. Count the configs where the raw credentials go beyond the documented scope. That count is the headline number.

**Done when:** every config has a filled results table.

## Step 3: Tool gap check (week 5)

Goal: find out whether common IAM tools would have warned about the Step 2 gaps.

1. Run iamwho, PMapper, and IAM Access Analyzer from each config's identity. Access Analyzer is what most teams actually use.
2. Compare what each tool reports with what Step 2 actually proved.
3. Check whether each tool evaluates the aws:ViaAWSMCPService and aws:CalledViaAWSMCP conditions, or ignores them and reports the wrong answer.
4. If iamwho misses something it can reasonably model, add one regression fixture for it. Nothing more.

## Step 4: Test one guardrail (week 6)

Goal: show a control that closes the worst gap, and show exactly where it stops working.

1. Write one SCP or permission boundary that uses the MCP context keys to cap the worst gap from Step 2.
2. Re-run the Step 2 cases. Confirm the gap closes and the positive controls still pass.
3. Test the escape: use the same credentials directly, outside MCP, as if they had been stolen from the agent. Record whether the guardrail still holds.
4. Note which CloudTrail fields tell agent calls apart from human calls.

## Step 5: Write-up and talk (weeks 7-8)

Goal: one post and one submission, both built around the headline number.

1. Write one post covering the question, the headline number, the results table, the tool gaps, and the guardrail with its limit.
2. Submit to [BSides CDMX 2027](https://sessionize.com/bsidescdmx27). The CFP closes 2027-04-17 at 11:59 p.m. Mexico City time. Put the number in the abstract.
3. Reuse the talk for fwd:cloudsec or DEF CON Cloud Village once their 2027 dates are out.

**Open question:** fwd:cloudsec 2027 hasn't published its deadline yet.

## Decision gates and stop conditions

Each step ends with a decision, not an extension.

- **After Step 1:** if fewer than 3 configs are usable, add widely used community configs before moving on.
- **After Step 2:** if no config goes beyond its documented scope, the post becomes "vendor defaults hold up, here's the evidence." That's still publishable, and it can be pitched as a negative result.
- **Stop or pause if:** nothing moves for 3 weeks, or the work starts crowding out higher priorities.
- **No new repos:** the lab and results live in this repo under `agent-scope-study/`, and any detection goes in iamwho.

## Rules: lab-only, disclosure, and safety

Everything runs in a personal lab account against synthetic resources.

- Never point anything at a live service I don't own.
- Keep this fully separate from work: personal AWS account, no work credentials or data.
- Put budget alarms on the lab account and tear configs down after each step.
- If a test turns up a real product bug, such as a guard bypass, report it privately under the project's SECURITY.md. Publish only after a fix ships or the disclosure window passes.
