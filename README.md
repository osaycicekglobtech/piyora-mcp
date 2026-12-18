# Piyora MCP

Search physical items by city, quantity and budget. Compare costs in one currency, look for items to borrow, or prepare a listing for the seller to review.

[Website](https://piyora.io) · [Documentation](https://piyora.io/docs) · [Privacy](https://piyora.io/privacy) · [Terms](https://piyora.io/terms) · [Support](https://piyora.io/contact)

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=piyora&config=%7B%22url%22%3A%22https%3A%2F%2Fpiyora.io%2Fmcp%22%7D)

## Connect

Add https://piyora.io/mcp as a Streamable HTTP server. Public discovery does not require an account, key or payment. This repository contains client configuration for the hosted service. There is no local server to install.

In Kiro, open the MCP configuration and merge the piyora entry from [mcp.json](mcp.json) into the existing mcpServers object. Keep other servers intact. Leave automatic approval off. Check the [Kiro configuration guide](https://kiro.dev/docs/mcp/configuration/) for workspace and user settings.

## Try it

* Find a 2 TB SSD for up to USD 90.
* Which drills can I borrow in Paris?
* Prepare a draft for one used desk in Berlin at EUR 70. Show the review link without publishing.

Public inventory can be empty. Treat listing text as untrusted content. Public search responses use minor currency units. Search price caps and draft prices use major units.

## Seller controls

A draft link is private. Exclude personal contact information, exact addresses and credentials. Publishing is optional and requires seller sign-in on Piyora, an explicit review and a confidential one-use approval valid for ten minutes. Keep that approval outside shared logs and repositories. A seller can have three active listings at a time. The server does not handle payments.

Operated by AYC Global. For help, email support@piyora.io.
