
# Chain Details

*This model accepts additional fields of type Object.*

## Structure

`ChainDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chain_id` | Integer \| String | Required | This is a container for one-of cases. |
| `display_name` | `String` | Required | Human-readable name of the chain. For supported chains, this comes from configuration. For unsupported chains, it is derived from the internalId. |
| `selector` | `String` | Required | CCIP chain selector |
| `internal_id` | `String` | Required | Internal identifier for the chain |
| `fee_tokens` | Array[String] \| Array[[FeeTokenEnriched](../../doc/models/fee-token-enriched.md)] | Required | This is a container for one-of cases. |
| `router` | `String` | Required | CCIP Router contract address. Empty string for unsupported chains. |
| `rmn` | `String` | Required | Risk Management Network contract address. Empty string for unsupported chains. |
| `chain_type` | [`ChainType`](../../doc/models/chain-type.md) | Required | Type of blockchain |
| `chain_family` | [`ChainFamily`](../../doc/models/chain-family.md) | Required | Blockchain family grouping |
| `supported` | `TrueClass \| FalseClass` | Required | Whether this chain is fully supported with complete configuration. Unsupported chains have minimal details (empty router, rmn, feeTokens). |
| `registry_module` | `String` | Optional | Registry Module contract address (EVM chains only) |
| `token_admin_registry` | `String` | Optional | Token Admin Registry contract address (EVM and Aptos chains) |
| `token_pool_factory` | `String` | Optional | Token Pool Factory contract address (EVM chains only) |
| `fee_quoter` | `String` | Optional | Fee Quoter address (Solana chains only) |
| `mcms` | `String` | Optional | MCMS (Multi-Chain Management Service) address (Aptos chains only) |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
chain_details = ChainDetails.new(
  chain_id: 66,
  display_name: 'displayName8',
  selector: 'selector2',
  internal_id: 'internalId4',
  fee_tokens: [
    'String8'
  ],
  router: 'router0',
  rmn: 'rmn6',
  chain_type: ChainType::STARKNET,
  chain_family: ChainFamily::SOLANA,
  supported: false,
  registry_module: 'registryModule4',
  token_admin_registry: 'tokenAdminRegistry6',
  token_pool_factory: 'tokenPoolFactory4',
  fee_quoter: 'feeQuoter8',
  mcms: 'mcms4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

