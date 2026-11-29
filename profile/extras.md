# Other repositories

## Ledger tooling and storage providers

| Repository | CI | |
|:--|:--|:--|
| [veracity][veracity] | [![status][veracity-ci-badge]][veracity-ci] | ledger inspection and diagnosis CLI |
| [go-merklelog-fs][go-merklelog-fs] | [![status][go-merklelog-fs-ci-badge]][go-merklelog-fs-ci] | file system storage provider, pitched at replication and local receipts |
| [go-merklelog-azure][go-merklelog-azure] | [![status][go-merklelog-azure-ci-badge]][go-merklelog-azure-ci] | Azure blob storage provider |
| [go-merklelog-provider-testing][go-merklelog-provider-testing] | | common Go test facilities for merklelog storage providers |

## DataTrails legacy packages

Inherited dependencies that Forestrie is working to remove (see
[acknowledgements](./acknowledgements.md)).

| Repository | |
|:--|:--|
| [go-datatrails-common][go-datatrails-common] | DataTrails shared utilities |
| [go-datatrails-simplehash][go-datatrails-simplehash] | a DataTrails‑specific pre‑image scheme |
| [go-datatrails-serialization][go-datatrails-serialization] | DataTrails‑specific serialization and pre‑image support |

[veracity]: https://github.com/forestrie/veracity
[veracity-ci-badge]: https://github.com/forestrie/veracity/actions/workflows/ci.yml/badge.svg
[veracity-ci]: https://github.com/forestrie/veracity/actions/workflows/ci.yml
[go-merklelog-fs]: https://github.com/forestrie/go-merklelog-fs
[go-merklelog-fs-ci-badge]: https://github.com/forestrie/go-merklelog-fs/actions/workflows/ci.yml/badge.svg
[go-merklelog-fs-ci]: https://github.com/forestrie/go-merklelog-fs/actions/workflows/ci.yml
[go-merklelog-azure]: https://github.com/forestrie/go-merklelog-azure
[go-merklelog-azure-ci-badge]: https://github.com/forestrie/go-merklelog-azure/actions/workflows/ci.yml/badge.svg
[go-merklelog-azure-ci]: https://github.com/forestrie/go-merklelog-azure/actions/workflows/ci.yml
[go-merklelog-provider-testing]: https://github.com/forestrie/go-merklelog-provider-testing
[go-datatrails-common]: https://github.com/robinbryce/go-datatrails-common
[go-datatrails-simplehash]: https://github.com/datatrails/go-datatrails-simplehash
[go-datatrails-serialization]: https://github.com/datatrails/go-datatrails-serialization
