# FEMR Pipeline Details
This document is a comprehensive guide that explains the entire pipeline we use in the Shahlab to train foundation models on structured EHR data. 

## Table of Contents
1. [What is FEMR?](#what-is-femr)
2. [Data Flow and Processes](#data-flow-and-processes)
3. [Differences Between FEMR v1 and FEMR v2](#differences-between-femr-v1-and-femr-v2)
4. [Alternatives to FEMR](#alternatives-to-femr)

## What is Femr?

## Data Flow and Processes

### ETL Process
1. **Source Extraction**
    - Cardio 
    - Source
2. **Transformation**
    - BMAP-COMP-EP
    - EDI
3. **Loading**
    - S3
    - GCS

### Vectorization
- Data vectorization process steps

### Labeling
- Labeling the data

### Combined View
- Join tables
    - Person
    - Events
    - Observations

## Data Structure and Tables

### Table Types
- Person
- Events
- Observations

### Table Details
- **Person:**
    - Patient ID
    - Gender
    - Age
    - Other attributes
- **Events:**
    - Event ID
    - Timestamp
    - Event type
    - Details
- **Observations:**
    - Observation ID
    - Measurement
    - Timestamp
    - Value

### Additional Notes
- Tokenization: Process to tokenize the data
- Patient table structure
- ETL Process: Extract, Transform, Load
- MEDS: Medications information

## Case Study and Example

### Example Case
- Token-based range model application
- Sample patient profiles
    - Gender: M/F
    - Age groups
    - Case of study: Specific medical cases

### Specific Data Fields
- **ETL:**
    - Extraction steps
    - Transformation rules
    - Loading targets
- **MEDS:**
    - Medications list
    - Dosage information
- **Observations:**
    - Measurements and results
- **Events:**
    - Event logs
    - Event details

### Diagrams
- Process flow diagrams
- Data structure charts
- Example tables
    - Join table examples
    - Combined view illustration

## Summary
- Steps to create combined views from source data
- Token-based range model usage and applications
- Patient data structure and key fields
- Examples and case studies to illustrate the process
