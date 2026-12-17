<!--
name: "Data: Marketplace synthetic manifest name field"
description: "Documents the name used when settings supply a synthetic marketplace manifest."
ccVersion: "2.1.350"
-->
Marketplace name. Must match the extraKnownMarketplaces key (enforced); the synthetic manifest is written under this name. Same validation as PluginMarketplaceSchema plus reserved-name rejection — validateOfficialNameSource runs after the disk write, too late to clean up.
