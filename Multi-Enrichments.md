[Motivation](#motivation)

[Historic Data Structure](#historic-data-structure:-single-enrichment)

[Multi Enrichment](#multi-enrichment)

[Multi Enrichment Variants](#multi-enrichment-variants)

[Multi Enrichment Keys](#multi-enrichment-keys)

[Mapping Between Single and Multi Enrichment Format](#mapping-between-enrichment-formats)

## Motivation

In an effort to be intentional about the source of enrichment information, a new [`Transaction` model]() is replacing the old [`FlattenedTransaction` model](). `Transaction`s will store enrichment information in a `Map[String, Enrichment]` where the key represents the source of the enrichment, and [`Enrichment`] sub classes store the details. This change was motivated by the desire to answer the question "Where does the enrichment come from?". The new format will also allow us to preserve enrichments from multiple sources, provide a meaningful distinction between `memo` and `nickname`, determine if a `Rule` applied, and introduce an `EmptyEnrichment` as an explicit flag to indicate a service has been called without providing additional enrichment details.

Known `Enrichment` types will expand over time as more functionality is added to the system.

## Historic Data Structure: Single Enrichment

Historically, transactions entering the Geezeo backend were enriched by adding the following values to the 
[transaction dto]()
- `memo: Option[String]`, the scrubbed transaction memo
- `nickname: Option[String]`, the user-assigned transaction memo
- `tags: [Option[Map[String, BigDecimal]]`, the tags applied to the transaction
  - map of tags -> amount (sum of all amounts in map to equal the transaction total amount)
  - an empty map indicating a transaction was explicitly assigned no tags 
  - a value of `None` indicating a transaction that has not been tagged yet

This allowed for tags to be created, but tags were decoupled from their source and there was no way to know where the tags were added to the `Transaction`. 

## Multi Enrichment 

In order to capture the source of the enrichment as well as the enrichment details, the [`Transaction`]() data structure was updated to combine `memo`, `nickname` and `tags` fields from the previous model into a `Map[String, Enrichment]` indexed by a key describing the enrichment source.

The new model adds the following functionality:
- `enrichments` are indexed by their source, so it is always possible to tell where an enrichment came from 
- enrichments can be collected and persisted from different sources
- an empty enrichment map indicates the transaction has not yet been tagged
- maps can contain a key with a value of type `EmptyEnrichment` to indicate that a source was applied, but no enrichment was returned (i.e. `Map("tagger" -> EmptyEnrichment(...)` indicates that the transaction was sent to Tagger, but it was not passed to Naive Bayes and no tag was applied) 

### Multi Enrichment Variants 

[`Enrichment`s]() have multiple subtypes, the simplest subtype that captures the additional information should apply. 

Enrichment Subtype | Information Stored
------------------ | ------------------
`EmptyEnrichment` | intended use as a flag only; indicates the transaction has hit a certain enrichment source but no enrichment was provided
`NicknameEnrichment` | applies when a nickname is added to a transaction, nickname only, no tag 
`LegacyEnrichment`, `LegacyTagEnrichment`, `SplitTagEnrichment` | used to describe existing details when expanding `FlattenedTransaction`; `SplitTagEnrichment` can also come from user defined rules 
`CheckEnrichment` | created when `Transaction`s have a check number 
`RuleEnrichment` | user defined rule
`MerchantEnrichment` | tags that pertain to a certain merchant 
`UnknownEnrichment` | captures unrecognized enrichment types and stores the `json` they provide 

### Multi Enrichment Keys 

`Enrichment`s are stored in a `Map[String, Enrichment]` object, with the following keys indicating the source of the 
`Enrichment`

Key | Enrichment Source 
--- | ----------------- 
**"user"** | a user's manual enrichments 
**"memoRule"** | a stored user rule; `Jimmies` requests rules via `Pantry` and if a `Rule` applies to the transaction a `RuleEnrichment` is created with the rule formatted nickname, tag, and rule id 
**"historic"** | expanded `FlattenedTransactions` 
**"checkNumber"** | check enrichment 
**"globalMerchant"** | from `Tagger`, represents a global tag that applies to all merchants (not partner dependent) 
**"partnerMerchant"** | from `Tagger`, represents a parter specific tag (i.e. the merchant "Walmart" has a global tag of "Personal", but a given partner may prefer to see this tagged as "Groceries" 
**"scrubber"** | the nickname from the `scrubber` functionality in `Jimmies` as a `NicknameEnrichment`
**"naiveBayes"** | from `Tagger`, when the enrichment contains a `tag`, but no `nickname` 

### Mapping Between Enrichment Formats

#### Single to Multi Enrichment 

To translate a single enriched [`FlattenedTransaction`]() to a multi enriched [`Transaction`](), the `checkNumber`,`nickname` and`tags` fields from the `FlattenedTransaction` are used to create a `Map[String, Enrichment]`. These types will be mapped to the **"historic"** and/or **"checkNumber"** keys. 

**"historic"** enrichments:
- `NicknameEnrichment` if the old format contains a nickname, but no tags or an empty tag map
- `LegacyTagEnrichment` if the old format one tag 
- `SplitTagEnrichment` if the old format contains multiple tags

**"checkNumber"** enrichment:
- `CheckEnrichment` if the old format contains a check number

#### Multi to Single Enrichment 

To translate a multi enriched [`Transaction`]() to a single enriched [`FlattenedTransaction`](), a [resolution order]() is used to find the first key present and derive the `memo`, `nickname` and `tags` from that `Enrichment`. 

"user" and "memoRule" keys take the highest precedence as these represent user-defined behavior and should override system defaults. They can be applied after the other enrichments, and should not be erased.

"historic" key comes next as this is where values are placed when expanding transactions.

The remaining known keys ("checkNumber", "partnerMerchant", "globalMerchant", "scrubber", "naiveBayes") do 
not get added to transactions where enrichments already exist, therefore are lower in the resolution order.