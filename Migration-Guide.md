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

# Breaking changes in specific services

## Conversation

### Method Name Changes
 * `getIntents` renamed to `listIntents`
 * `getExamples` renamed to `listEntities`
 * `getValues` renamed to `listValues`
 * `getSynonyms` renamed to `listSynonyms`
 * `getDialogNodes` renamed to `listDialogNodes`
 * `getLogs` renamed to `listLogs`
 * `getCounterExamples` renamed to `listCounterExamples`

### Parameter Changes

### Removed Parameter Changes
- getSynonym doesn't have the optional export parameter anymore
- getDialogNode doesn't have the optional export parameter anymore
- listDialogNodes doesn't have the optional export parameter that getDialogNodes had

### Parameter Name Changes

#### updateIntent
- old_intent is now called intent
- intent is now called new_intent
- description is now called new_description
- examples is now called new_examples

#### updateEntity
- old_entity is now called entity
- entity is now called new_entity
- description is now called new_description
- metadata is now called new_metadata
- fuzzy_match is now called new_fuzzy_match
- values is now called new_values

#### updateValue
- old_value is now called value
- value is now called new value
- metadata is now called new_metadata
- synonyms is now called new_synonyms

#### updateSynonym
- old_synoym is now called synonym
- synonym is now called new_synonym

#### updateDialogNode
- old_dialog_node is now called dialog_node
- dialog_node is now called new_dialog_node
- description is now called new_description
- conditions is now called new_conditions
- parent is now called new_parent
- previous_sibling is now called new_previous_sibling
- output is now called new_output
- context is now called new_context
- metadata is now called new_metadata
- next_step is now called new_next_step
- title is now called new_title
- type is now called new_type
- event_name is now called new_event_name
- variable is now called new_variable
- actions is now called new_action

#### updateCounterExample
- old_text is now called text
- text is now called new_text


## Breaking Changes in Discovery

### Method Name Changes
- getEnvironments is now called listEnvironments
- getConfigurations is now called listConfigurations
- getCollectionFields is now called listCollectionFields
- getCollections is now called listCollections


### Parameter Changes
- name is now a required parameter for createConfiguration
- name is now a required parameter for updateConfiguration
- collection_id is now a string array called collection_ids in query

## Breaking Changes in Language Translator

### Method Name Changes
- getModels is now called listModels

### Parameter Name Changes
- in listModels, default is now called default_models

## Breaking Changes in Visual Recognition

### Parameter Name Changes
- classify now encapsulates url, classifier_ids, owners and threshold as a JSON object in a parameter called parameters
- detectFaces now encapsulates url as JSON in a parameter called parameters

### Method Name Changes
- retrainClassifier is now called updateClassifier

### Method Removal Changes
- recognizeText is no longer a supported method

## Breaking Changes in Natural Language Classifier

### Method Name Changes
- create is now called createClassifier
- status is now called getClassifier
- list is now called listClassifiers
- remove is now called deleteClassifier

### New Parameter Changes
- createClassifier now has a new required parameter called metadata


######################
NATURAL LANGUAGE UNDERSTANDING

################

## Breaking Changes in Personality Insights

### Parameter Name Changes
- in profile, the required parameters changed from either text or content_items to content

### New Parameter Changes
- in profile, content_type is now a required new parameter


## Breaking Changes in Text to Speech

### Method Name Changes
- synthesize is now called postSynthesize
- voice is now called voicesByID
- createCustomization is now called postCustomizations
- updateCustomization is now called postCustomizationByID
- getCustomization is now called getCustomizationByID
- deleteCustomization is now called deleteCustomizationByID
- addWords is now called postCustomizationByIDWords
- addWord is now called putCustomizationByIDWord
- getWords is now called getCustomizationByIDWords
- getWord is now called getCustomizationByIDWord
- deleteWord is now called deleteCustomizationByIDWord


## Breaking Changes in Tone Analyzer

### Method Name Changes
- tone_chat is now called toneChat

### New Parameter Changes
- in tone, content_type is now a new required parameter

### Parameter Name Changes
- in tone, the required parameter text is now called tone_input

#########

SPEECH TO TEXT

#########

VISUAL RECOGNITION

###########