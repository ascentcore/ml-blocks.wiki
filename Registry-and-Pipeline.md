Registry - a single block node to which all blocks in the ecosystem report their presence. The registry will be queried be queried by the UI application and will be used as a proxy to trigger action for blocks.

Each block will use the `REGISTRY` environment variable (host) to register itself and its upstream dependencies.

The registration process and data pipeline functionality are required to satisfy the following case:

```mermaid
graph TD;
  Registry---Root_Block;
  Root_Block-->Filter_Block;
  Filter_Block-->Process_Block_1(Process_Block);
  Filter_Block-->Process_Block_2(Process_Block);
  Filter_Block-->Statistics_Block
  Process_Block_1(Process_Block)-->Training_Block;
  Process_Block_2(Process_Block)-->Training_Block;
```

- Each block in the diagram will have the same `REGISTRY` environment variable pointing to the `Registry` block host.
- All lines in the presented graph represent just data dependencies. 

Block initialization logic:

1. If `REGISTRY` variable defined then try to register itself
- Case **Registry Unavailable**: wait for 5 seconds and retry for 3 times. If the registration process failed exit runtime
- Case **Registry Available**: call `/api/v1/registry/register` with block identifier and host (host can also be read by registry if is safer). The call will also contain a body with `data dependencies` and `block info` (not necessary for Bender)
Block starts a schedule a heartbeat with the registry every minute to recreate the registration if any of the blocks crash (Registry, Current Block)


2. Registry receives a register request for `Filter_Block` with upstream dependency `Root_Block`
- Case **Root_Block** initialized. The `/api/v1/registry/register` request will get a response with all the upstream blocks that are already initialized
- Case **Root_Block** not yet initialized. The registry looks into the already registered block, identifies `Root_Block` was not registered, and stores the dependency. When `Root_Block` registers, the registry calls `/api/v1/pipeline/upstream_present` on the Requesting `Filter_Block` host letting this know that an upstream dependency had become available. 

3. Current block receives the upstream blocks that are already initialized or a request to `/api/v1/pipeline/upstream_present`. In addition, the current block will make a request to `/api/v1/pipeline/register_downstream` with the current block identifier and host to let the upstream block know that there is a downstream block that depends on its data. 
For the case presented above where `Filter_Block` has three downstream dependencies: 2 `Process_Block` and 1 `Statistics_Block`, the block will store 2 data dependencies for but have 2 hosts for the `Process_Block`. Therefore, when multiple blocks with the same identifier register to an upstream block, the latter will be required to send different data to the two blocks. This will be the case where one can decide to spawn multiple processing or training blocks to execute the same task in parallel and aggregate the results.


When new data is available at the `Root_Block` level (1000 items) the block will request from all registered downstream blocks (in this case is just one: `Filter_Block`) the amount of items it can process at once `[GET] /api/v1/pipeline/ingest`. Considering that the `Filter_Block` is capable of processing 100 rows at once it will send back to the upstream a body `{ count: 100 }`. The upstream dependency is responsible for keeping a cursor to the last item that was sent to a specific downstream identifier. This is important when one block has two (or more) downstream blocks having the same identifier (`Filter_Block -> Process_Block`). In this case, when each of the downstream blocks finishes the processing and is required to ask for more data the upstream block should not send the same items. 

```mermaid
sequenceDiagram
Filter_Block->>Process_Block_1: what is your processing power?
Process_Block_1->>Filter_Block: 100
Filter_Block->>Process_Block_2: what is your processing power?
Process_Block_1->>Filter_Block: 10
Filter_Block->>Statistics_Block: what is your processing power?
Statistics_Block->>Filter_Block: 10000
Filter_Block->>Process_Block_1: start from item 0
Filter_Block->>Process_Block_2: start from item 100
Filter_Block->>Statistics_Block: start from item 0
Process_Block_1->>Filter_Block: give me 100 starting with 0
Process_Block_2->>Filter_Block: give me 10 starting with 100
Statistics_Block->>Filter_Block: give me 10000 starting with 0
Process_Block_2->>Filter_Block: done
Filter_Block->>Process_Block_2: start from item 110
Process_Block_2->>Filter_Block: give me 10 starting with 110
```

