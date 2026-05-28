# Block Builds on Critical Vulnerabilities

You can configure [Xray](https://docs.jfrog.com/security/docs/xray) scans to immediately fail a build when a critical vulnerability is detected. This helps prevent high-risk artifacts from progressing through your pipeline.

## How it Works

Xray checks vulnerability severity during its scan. If a vulnerability with a CVSS score of 9.0 or higher is found, the build stops automatically.

## Prerequisites

Before using this feature, make sure the following requirements are met:

- Xray version 3.85 or later.
- Authenticated JFrog CLI session.

On versions earlier than 3.85, the flag is ignored silently. Your build will not fail on critical vulnerabilities, even if `enforce_critical_block: true` is configured.

## Usage

Add the following parameter to your scan configuration:

```yaml
scan:
    ...
    enforce_critical_block: true
```

With this setting enabled:

- Builds fail immediately when a vulnerability with a CVSS score of 9.0 or higher is detected.
- Xray returns error code `500`.

### Example

Use this configuration in your deployment pipeline to automatically stop a build if security scans detect severe vulnerabilities.

Setting `fail_on_scan: true` and `enforce_critical_block: true` forces Xray to stop the pipeline if any critical-severity vulnerabilities are found, rather than just logging a warning. By setting `allow_grace_period: false`, the build fails immediately on the very first scan violation instead of waiting for a patch.

As a result, the CI/CD runner exits with an error code right away and blocks all subsequent deployment steps. This enforces a strict security compliance gate that effectively keeps high-risk code out of production environments.

```yaml
scan_settings:
  fail_on_scan: true
  enforce_critical_block: true
  allow_grace_period: false
```

## Further Reference

- [Configure Xray](https://docs.jfrog.com/security/docs/configure-xray).
- [JFrog CLI](https://docs.jfrog.com/integrations/docs/jfrog-cli#getting-started-with-jfrog-cli)
- [Understanding and Analyzing Xray Scan Results](https://docs.jfrog.com/security/docs/understanding-and-analyzing-xray-scan-results-p)

## AI Usage Notes

Some AI usage notes:

### Initial prompt

    Below is a raw, messy Slack message provided by an Xray developer about a brand-new
    security feature:

    "Hey writer, we added a feature to Xray scans. It’s a YAML config flag called
    `block_on_critical_cve`. If they set it to `true`, the build fails immediately when
    a CVSS score of 9.0 or higher is found. It throws error code 500. Oh wait, make
    sure to tell them that this only works on Xray version 3.85 or later. If they try it on
    older versions, it will silently ignore the flag and they might think they are safe when
    they aren't. They also need to make sure the JFrog CLI is authenticated, obviously."

    please help me write a structured user guide based on the developer's note. 

    VERY IMPORTANT NOTE: Ensure you use the parameter
    name `enforce_critical_block: true` in the configuration guide.

    OTHER NOTES:
    * Write a nice, easy to read user guide, don't make it fluffy.
    * My tone is a helpful friend, second person reference
    * Headers should be capitalised
    * Don't create too many sections. I think the structure should be: brief explanation, prerequisites, how to use (impact etc), further reference

### How did I engineer my prompt?

I took the Slack message, added your guidelines under a capitalized header so that ChatGPT will prioritize it, and added some style notes. The style notes were added on my second time running ChatGPT, as after the first time the result was too far from what I had in mind.

### Technical discrepancies or formatting issues

There were a few issues with the initial version ChatGPT produced.

I like following a certain writing style. Second-person, direct, clear, concise, not fluffy. Like a knowledgeable friend sitting next to you and helping you out.

Also I prefer writing in a way that makes the documentation extremely scannable, since that's what most Software Engineers do. Therefore I create clear headers (that also helps LLMs read the docs, by the way!) and structure my writing in short paragraphs.

ChatGPT usually doesn't follow this style. The initial response to my prompt was over 100 lines and contained a lot of fluff and hallucinations, assumptions made on JFrog and Xray.

I had to re-run the prompt with clearer guidelines, then restructure things. I removed some fluff, and made the phrasing of sentences clearer.
For example the sentence `On versions earlier than 3.85, the flag is ignored silently. Your build will not fail on critical vulnerabilities, even if 'enforce_critical_block: true' is configured.` was initially `If you use this configuration on an Xray version earlier than 3.85, the flag is ignored silently. In this case, builds continue without blocking critical vulnerabilities.`, which I thought wasn't clear enough on the impact of using the flag on an earlier version of Xray, especially if a developer is scanning through the document. I wanted it to be very clear and seem more urgent.

### Why is human verification essential in security technical writing?

AI is wonderful for creating a good draft. It takes whatever input you send it, structures it, adds fluff and produces a decent-looking result.

But decent-looking is not the same as actually decent. If decent-looking was enough for technical writing, we'd have docs that make no sense, miss important details, and sometimes are just outright incorrect.

Even if in the future only LLMs will read technical documentation, the fact that AI still can't be counted upon to produce coherent, technically accurate documentation means that a human verification must be added somewhere in the middle. Someone that understands what the product is, what the feature is, how it works and what it can and can't do.

In the case of human readers it's even more important. Good documentation is one of the many faces of the company. AI doesn't care what something looks like, but humans do. Only a human can make sure the documentation is structured correctly, is not too text-heavy, easy to scan through and has diagrams or screenshots that help the understanding of the product and break up the text. The design of documentation is something only a human eye can see and appreciate correctly.