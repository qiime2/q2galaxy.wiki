
# Overview

We need a way to automate testing of Galaxy and q2galaxy integration. Creating a usage syntax in the plugin API will allow us to create test-cases for our testing plugin.

Main challenges include:
  - Registration (what does it look like)
  - Specific syntax (what is registered)
  - Data (where does it come from)
  - Expected output (how to describe for a test, in a galaxy-compatible way)

## Registration and Syntax

Unknown. However, initial prototypes of this only need to involve the framework and this repo, so we can iteratively design this as needed before making it "production ready".

## Input/output data for usage
  
### Data-free usage

### Data-enabled usage

## Potential Reuse

This registration could be used for:
* Automated framework integration tests per-plugin
* Documentation

This syntax could be re-used:
* as a backing structure for parsed provenance.
* as a description of user-generated workflows (non-pipeline)
* as interface agnostic tutorial commands (provided a interface-specific driver exists)