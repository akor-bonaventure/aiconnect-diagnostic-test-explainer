# Diagnostic Test Explainer — an AI Connect demo

An educational, single-page demo that shows why prevalence changes what a diagnostic test result means. It combines:

- a browser-only predictive-value calculator (prevalence, sensitivity and specificity in; positive and negative predictive values, likelihood ratios and expected counts per 1,000 tested out); and
- a [TensorPass AI Connect](https://github.com/tensorpass/aiconnect) inline chat whose local `tools` property exposes the same calculator and a small glossary to the visitor's own connected AI account, with no backend and no MCP server.

**Live demo:** https://akor-bonaventure.github.io/aiconnect-diagnostic-test-explainer/

> Educational only. This project does not diagnose, treat, assess risk for or advise any individual, and its figures describe hypothetical populations under stated assumptions. Discuss personal test results with a qualified clinician.

## Why local tools?

Language models are unreliable at arithmetic they do in their heads. The chat's system instructions therefore require it to call `calculate_predictive_values` for every numerical calculation and `explain_term` for definitions. Both tools are plain JavaScript in [`index.html`](index.html) and run in the visitor's browser.

Worked example: at 1% prevalence, a test with 95% sensitivity and 95% specificity has a positive predictive value of about 16.1% — most positive results are false positives in that hypothetical population.

## Run it

Open `index.html` in a browser, or serve the folder with any static file server. The calculator works offline once the page has loaded; the chat loads the AI Connect Web Components script from jsDelivr:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js" defer></script>
```

## Site key

This demo ships without a TensorPass site key, so the free answers, Sign in with TensorPass and Explore listing that a key enables are not active here. To deploy your own copy with those features, register the site with TensorPass and add its key to the script tag:

```html
<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js" data-site-key="tpk_..." defer></script>
```

See the [AI Connect Web Components documentation](https://tensorpass.app/docs/modules/web-components) for the element attributes and the local-tools API used here.

## Status and limitations

- The calculator and page rendering were checked on GitHub Pages after deployment.
- The chat element and its tool definitions follow the documented Web Components API, but an end-to-end conversation through a connected AI Wallet or OpenRouter account, and the site-key features above, have not been verified in this demo.
- Inputs must be greater than 0% and less than 100%; the calculator rejects values outside that range rather than returning infinite likelihood ratios.

## Disclosure

Built with AI assistance (Muse Spark) as a small integration demo for TensorPass AI Connect. Review the single file before reusing it.
