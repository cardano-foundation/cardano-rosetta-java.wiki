# Rosetta API for Cardano Blockchain

## Context

This solution is an implementation of the [Rosetta API](https://docs.cloud.coinbase.com/rosetta/docs/welcome) specification for Cardano Blockchain.

The specific changes in this implementation can be found in [cardano-specific-api-additions](https://github.com/cardano-foundation/cardano-rosetta-java/blob/main/docs/cardano-specific-api-additions.md)

To use this Rosetta API for Cardano you can build the project from source or use the pre-built docker image.
TODO -- insert link to docker image


The solution provides Construction API (mutation of data) and Data API (read data)  with  REST API that allows you to interact with the Cardano blockchain in a standard for Rosetta API way: 

Here and below we use [C4](https://en.wikipedia.org/wiki/C4_model) notation to describe the solution architecture.

**Figure 1. Context Diagram**

<img src="media/ContextDiagram.drawio.svg" width="324" height="324">


From the Rosetta API it is recommended to have only one container with all components packaged inside.
See detailed description here:  [Docker deployment](https://docs.cloud.coinbase.com/rosetta/docs/docker-deployment#dockerfile-expectations )

**Figure 2. Container Diagram**

<img src="media/PackageDiagram.drawio.svg" width="524" height="324">


## Implementation

The solution consist of the following four components: 

- Cardano Node
- Yaci Indexer App (extended from [yaci-store](https://github.com/bloxbean/yaci-store))
- Rosetta API App
- Postgres Database

This solution relies on the Cardano Node to provide the blockchain data. The Cardano Node is a full node that stores the entire history of the Cardano blockchain. The Cardano Node is used to query the blockchain data and to submit transactions to the blockchain.

Yaci Indexer App retrieves data on per block basis from the Cardano Node and stores it in a Postgres database. The data stored in efficient way that is only required by the Rosetta API.

Rosetta API App in case of [Data API](https://docs.cloud.coinbase.com/rosetta/docs/data-api-overview) read data from Postgres database and in case of [Construction API](https://docs.cloud.coinbase.com/rosetta/docs/construction-api-overview) it uses Cardano Node to submit transactions to the blockchain.

**Figure 3. Component Diagram**
<img src="media/ComponentDiagram.drawio.svg" width="524" height="524">


### Cardano Node
TODO
### Yaci Indexer App
TODO
### Rosetta API App
TODO
### Postgres Database
TODO


## Deployment

TODO: Helm chart / docker compose description (link)?

