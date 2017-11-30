# Version 3.0 Release Migration Guide

This guide will highlight the major changes in the SDK and how to update your code accordingly. **All changes in this guide are breaking changes unless otherwise specified.**

In this major release, several services are being generated programmatically. Furthermore, the language has changed from **NodeJS** to **TypeScript** for these services.

The following services are now being generated programmatically:
 * Conversation
 * Discovery
 * Language Translator
 * Natural Language Classifier
 * Natural Language Understanding
 * Personality Insights
 * Text to Speech
 * Tone Analyzer
 * Speech to Text
 * Visual Recognition

It's important to note that with so many of the services being moved to automated generation, there are many minor changes to class organization, naming, etc. **Therefore, this list is not exhaustive.** However, we hope that this new approach will result in more consistent, maintainable code going forward.

## Adapters

Adapters are provided to ensure your old code will not break. These are named for example for discovery: v1.ts
Generated files follow the convention v1-generated.ts

These adapters should not be relied on and will not be supported for future versions and your code should be migrated to use the generated code.

# Breaking changes in specific services

## Conversation

**getIntents**
 * `getIntents` method renamed to `listIntents`

**getDialogNode**
 * optional `export` parameter removed

**getExamples**
 * `getExamples` method renamed to `listEntities`

**getValues**
 * `getValues` method renamed to `listValues`

**getSynonym**
 * optional `export` parameter removed

**getSynonyms**
 * `getSynonyms` method renamed to `listSynonyms`

**getDialogNodes**
 * `getDialogNodes` method renamed to `listDialogNodes`
 * optional `export` parameter removed

**getLogs**
 * `getLogs` method renamed to `listLogs`

**getCounterExamples**
 * `getCounterExamples` method renamed to `listCounterExamples`

**updateIntent**
 * parameter `old_intent` renamed to `intent`
 * parameter `intent` renamed to `new_intent`
 * parameter `description`renamed to `new_description`
 * parameter `examples` renamed to `new_examples`

**updateEntity**
 * parameter `old_entity` renamed to `entity`
 * parameter `entity` renamed to `new_entity`
 * parameter `description` renamed to `new_description`
 * parameter `metadata` renamed to `new_metadata`
 * parameter `fuzzy_match` renamed to `new_fuzzy_match`
 * parameter `values` renamed to `new_values`

**updateValue**
 * parameter `old_value` renamed to `value`
 * parameter `value` renamed to `new value`
 * parameter `metadata` renamed to `new_metadata`
 * parameter `synonyms` renamed to `new_synonyms`

**updateSynonym**
 * parameter `old_synonym` renamed to `synonym`
 * parameter `synonym` renamed to `new_synonym`

**updateDialogNode**
 * parameter `old_dialog_node` renamed to `dialog_node`
 * parameter `dialog_node` renamed to `new_dialog_node`
 * parameter `description` renamed to `new_description`
 * parameter `conditions` renamed to `new_conditions`
 * parameter `parent` renamed to `new_parent`
 * parameter `previous_sibling` renamed to `new_previous_sibling`
 * parameter `output` renamed to `new_output`
 * parameter `context` renamed to `new_context`
 * parameter `metadata` renamed to `new_metadata`
 * parameter `next_step` renamed to `new_next_step`
 * parameter `title` renamed to `new_title`
 * parameter `type` renamed to `new_type`
 * parameter `event_name` renamed to `new_event_name`
 * parameter `variable` renamed to `new_variable`
 * parameter `actions` renamed to `new_action`

#### updateCounterExample
 * parameter `old_text` renamed to `text`
 * parameter `text` renamed to `new_text`


## Discovery

**getEnvironments**
 * `getEnvironments` method renamed to `listEnvironments`
 * parameter added `name`

**getConfigurations**
 * `getConfigurations` method renamed to `listConfigurations`
 * parameter added `name`

**getCollectionFields**
 * `getCollectionFields` method renamed to `listCollectionFields`

**getCollections**
 * `getCollections` method renamed to `listCollections`
 * parameter added `name`

**createConfiguration**
 * required parameter added `name`
 * parameter `file` removed
 * parameters added `description`, `conversions`, `enrichments`, `normalizations`

**updateConfiguration**
 * required parameter added `name`
 * parameter `file` removed
 * parameters added `description`, `conversions`, `enrichments`, `normalizations`

**createCollection**
 * parameter `language_code` renamed to `language`

**updateCollection**
 * parameter `collection_name` renamed to `name`
 * parameter `language_code` removed

**addDocument**
 * parameter `metadata` renamed to `file_content_type`

**query**
 * parameter `collection_id` changed to `collection_ids` which is a string array

## Breaking Changes in Language Translator

### Method Name Changes
 * getModels renamed to listModels

### Parameter Name Changes
 * in listModels, default renamed to default_models

## Breaking Changes in Visual Recognition

### Parameter Name Changes
 * classify now encapsulates url, classifier_ids, owners and threshold as a JSON object in a parameter called parameters
 * detectFaces now encapsulates url as JSON in a parameter called parameters

### Method Name Changes
 * retrainClassifier renamed to updateClassifier

### Method Removal Changes
 * recognizeText is no longer a supported method

## Breaking Changes in Natural Language Classifier

### Method Name Changes
 * create renamed to createClassifier
 * status renamed to getClassifier
 * list renamed to listClassifiers
 * remove renamed to deleteClassifier

### New Parameter Changes
 * createClassifier now has a new required parameter called metadata


######################
NATURAL LANGUAGE UNDERSTANDING

################

## Breaking Changes in Personality Insights

### Parameter Name Changes
 * in profile, the required parameters changed from either text or content_items to content

### New Parameter Changes
 * in profile, content_type is now a required new parameter


## Breaking Changes in Text to Speech

### Method Name Changes
 * synthesize renamed to postSynthesize
 * voice renamed to voicesByID
 * createCustomization renamed to postCustomizations
 * updateCustomization renamed to postCustomizationByID
 * getCustomization renamed to getCustomizationByID
 * deleteCustomization renamed to deleteCustomizationByID
 * addWords renamed to postCustomizationByIDWords
 * addWord renamed to putCustomizationByIDWord
 * getWords renamed to getCustomizationByIDWords
 * getWord renamed to getCustomizationByIDWord
 * deleteWord renamed to deleteCustomizationByIDWord


## Breaking Changes in Tone Analyzer

### Method Name Changes
 * tone_chat renamed to toneChat

### New Parameter Changes
 * in tone, content_type is now a new required parameter

### Parameter Name Changes
 * in tone, the required parameter text renamed to tone_input

#########

SPEECH TO TEXT

#########

VISUAL RECOGNITION

###########