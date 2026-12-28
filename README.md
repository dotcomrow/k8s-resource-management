# k8s-resource-management

Manifests related to Kubernetes resource management (Kyverno policies, quotas, and
VPA recommendation export tooling).

## Status

The core autosizing stack (VPA CRDs/components, Goldilocks, and the Kyverno
policies that label namespaces and generate VPAs/LimitRanges/PDBs) has been
migrated into the platform bootstrap (`tf-k8s-cluster-infra` cloud-init) so it
runs early in cluster build.

This repo now mainly holds optional add-ons (for example `base/vpa-exporter` and
`base/vault-policy`) and any remaining standalone policies.

## License

Original work in this repository is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Third-party materials and files with separate license notices retain their own terms.
