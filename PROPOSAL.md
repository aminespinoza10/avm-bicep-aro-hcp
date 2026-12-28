# [Module Proposal]: `avm/res/red-hat-open-shift/hcp-open-shift-cluster`

> Draft, not yet submitted. The sections follow the [AVM module proposal form](https://aka.ms/AVM/ModuleProposal).

## Check for previous/existing GitHub issues/module proposals

Checked on 2026-12-28. No proposal was found for `HCPOpenShiftClusters`. Search again just before submitting.

Related: [Azure/Azure-Verified-Modules#3089](https://github.com/Azure/Azure-Verified-Modules/issues/3089) proposes a Bicep module for **classic** ARO (`openShiftClusters`). This proposal covers a different resource type.

## Check this module doesn't already exist in the module indexes

Checked on 2026-12-28. The Bicep and Terraform resource module indexes have no module for `hcpOpenShiftClusters`.

## Bicep or Terraform?

Bicep

## Module Classification?

Resource Module

## Module Name

`avm/res/red-hat-open-shift/hcp-open-shift-cluster`

Derived from `Microsoft.RedHatOpenShift/hcpOpenShiftClusters` using [RMNFR1](https://azure.github.io/Azure-Verified-Modules/spec/RMNFR1/). Proposal 3089 uses `red-hat-openshift` for the same resource provider, so the AVM core team should confirm one spelling for both modules.

## Module Details

**Resource:** `Microsoft.RedHatOpenShift/hcpOpenShiftClusters`, API version `2026-10-01`: Azure Red Hat OpenShift (ARO) with hosted control planes.

### Why this module

- ARO with hosted control planes became [generally available in November 2026](https://learn.microsoft.com/azure/openshift/azure-redhat-openshift-release-notes), and there is no AVM module for it.
- It is a separate resource type from classic ARO, with its own properties and child resources, so a classic ARO module does not cover it.
- A cluster needs separate managed identities for its control plane operators, data plane operators and service, each with its own role assignments. A tested module with working examples makes this easier to get right.

### Proposed scope

| Resource type | Role in the module |
| --- | --- |
| `hcpOpenShiftClusters` | Main resource |
| `hcpOpenShiftClusters/nodePools` | Child module |
| `hcpOpenShiftClusters/externalAuths` | Child module |

Main inputs:

- **API server and ingress:** API visibility, authorized CIDRs and ingress type
- **Networking:** worker subnet, VNet integration subnet, network security group, outbound type, and pod, service and machine CIDRs
- **Identity:** control plane, data plane and service managed identities
- **etcd encryption:** platform-managed keys, or customer-managed keys in Key Vault
- **Cluster settings:** version and channel group, autoscaling, image registry, image digest mirrors and node drain timeout
- **Node pools:** VM size, replicas or autoscaling, availability zone, OS disk, encryption at host, labels and taints
- **AVM interfaces:** tags, locks, role assignments and telemetry. Support for diagnostic settings still has to be confirmed.

### Out of scope

The virtual network, subnets, network security group, managed identities, their role assignments and the Key Vault stay with the consumer. The test dependencies will show the complete setup. A pattern module could bundle them later.

### Planned tests

| Test | Purpose |
| --- | --- |
| `defaults` | Minimum required inputs |
| `waf-aligned` | Private API server, customer-managed etcd encryption, encryption at host, and node pools across availability zones |
| `max` | Most parameters, including `externalAuths`, locks and role assignments |

### Test environment needs

From the [Microsoft quickstart](https://learn.microsoft.com/azure/openshift/quickstart-create-default-hosted-cluster):

- A quota of at least 20 cores for a default cluster
- Contributor and User Access Administrator, or Owner, on the resource group or subscription
- About 15 to 20 minutes per cluster deployment

On 2026-12-28 the resource provider listed these regions: Australia East, Brazil South, Canada Central, Central India, East Asia, East US 2, Sweden Central, Switzerland North, UK South and West Europe.

### Open questions for the AVM core team

1. Which resource provider spelling should be used: `red-hat-open-shift` or `red-hat-openshift`?
2. Should `nodePools` and `externalAuths` also be published as standalone child modules?
3. Can the AVM test subscription provide the quota and regions listed above?

## Do you want to be the owner of this module?

No, for now. AVM requires the owner to be a Microsoft FTE, or to have one as co-owner. This can change to "Yes" once an FTE agrees to co-own the module.

I would like to develop and help maintain the module as a contributor.

## Module Owner's GitHub Username (handle)

_Looking for a Microsoft FTE._

## (Optional) Secondary Module Owner's GitHub Username (handle)

_To be decided with the owner._
