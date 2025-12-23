# FHIR R5 Complete Guide

## Overview

DNHealth provides comprehensive support for FHIR R5 resources, including version-aware parsing, serialization, validation, REST API operations, and full resource manipulation. The implementation supports seamless coexistence with FHIR R4 resources through automatic version detection and routing.

## Table of Contents

1. [Resource Basics](#resource-basics)
2. [Version Detection](#version-detection)
3. [All 162+ R5 Resources](#all-162-r5-resources)
4. [Operations](#operations)
5. [REST API](#rest-api)
6. [FHIRPath](#fhirpath)
7. [Profile Validation](#profile-validation)
8. [Terminology Services](#terminology-services)
9. [Advanced Features](#advanced-features)
10. [Backward Compatibility](#backward-compatibility)
11. [Migration from R4](#migration-from-r4)

---

## Resource Basics

### Version-Aware Parsing

DNHealth automatically detects the FHIR version from resources. You can also explicitly specify the version if needed.

#### JSON Format with Automatic Detection

```python
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json
from dnhealth.dnhealth_fhir.version import detect_version_from_json
import json

# Parse a FHIR R5 resource (version detected automatically)
json_string = """{
    "resourceType": "Patient",
    "fhirVersion": "5.0.0",
    "id": "example",
    "name": [{
        "family": "Doe",
        "given": ["John"]
    }],
    "birthDate": "1980-01-01",
    "gender": "male"
}"""

# Version is automatically detected from fhirVersion field
patient = parse_fhir_json(json_string)
assert patient.name[0].family == "Doe"

# Check detected version
detected_version = detect_version_from_json(json.loads(json_string))
print(f"Detected version: {detected_version}")  # Output: 5.0.0
```

#### Explicit Version Specification

```python
# Explicitly specify R5 version
from dnhealth.dnhealth_fhir.version import FHIR_VERSION_R5

patient = parse_fhir_json(json_string, fhir_version=FHIR_VERSION_R5)

# Or use version string
patient = parse_fhir_json(json_string, fhir_version="5.0.0")
```

#### XML Format with Automatic Detection

```python
from dnhealth.dnhealth_fhir.parser_xml import parse_fhir_xml

patient_xml = """<?xml version="1.0" encoding="UTF-8"?>
<Patient xmlns="http://hl7.org/fhir">
    <fhirVersion value="5.0.0"/>
    <id value="example"/>
    <name>
        <family value="Doe"/>
        <given value="John"/>
    </name>
    <birthDate value="1980-01-01"/>
    <gender value="male"/>
</Patient>"""

# Version detected automatically from fhirVersion attribute
patient = parse_fhir_xml(patient_xml)
```

### Creating R5 Resources

```python
from dnhealth.dnhealth_fhir.r5.resources.patient import Patient
from dnhealth.dnhealth_fhir.r5.types import HumanName

# Create an R5 Patient
patient = Patient()
patient.resourceType = "Patient"
patient.id = "example"
patient.fhirVersion = "5.0.0"

# Add name
name = HumanName()
name.family = "Doe"
name.given = ["John"]
patient.name = [name]

# Set birth date
patient.birthDate = "1980-01-01"

# Set gender
patient.gender = "male"
```

### Serializing Resources

#### JSON Format

```python
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json

# Serialize with version included (default behavior)
json_output = serialize_fhir_json(patient)
print(json_output)  # Includes fhirVersion field

# Serialize without version field
json_output = serialize_fhir_json(patient, include_version=False)
```

#### XML Format

```python
from dnhealth.dnhealth_fhir.serializer_xml import serialize_fhir_xml

# Serialize with version included (default behavior)
xml_output = serialize_fhir_xml(patient)
print(xml_output)  # Includes fhirVersion attribute

# Serialize without version attribute
xml_output = serialize_fhir_xml(patient, include_version=False)
```

---

## Version Detection

### Detecting Version from JSON

```python
from dnhealth.dnhealth_fhir.version import detect_version_from_json
import json

json_data = json.loads(json_string)
detected_version = detect_version_from_json(json_data)

if detected_version == "5.0.0":
    print("This is an R5 resource")
elif detected_version == "4.0.1":
    print("This is an R4 resource")
else:
    print(f"Detected version: {detected_version}")
```

### Detecting Version from XML

```python
from dnhealth.dnhealth_fhir.version import detect_version_from_xml

detected_version = detect_version_from_xml(xml_string)
print(f"Detected version: {detected_version}")
```

### Version Constants

```python
from dnhealth.dnhealth_fhir.version import (
    FHIR_VERSION_R4,
    FHIR_VERSION_R5,
    normalize_version
)

# Use version constants
print(f"R4 version: {FHIR_VERSION_R4}")  # 4.0.1
print(f"R5 version: {FHIR_VERSION_R5}")  # 5.0.0

# Normalize version strings
normalized = normalize_version("5.0")  # Returns "5.0.0"
normalized = normalize_version("R5")    # Returns "5.0.0"
```

---

## All 162+ R5 Resources

### Complete Resource Coverage

DNHealth supports all 162+ FHIR R5 resources, including:

- **All R4 resources** with R5 enhancements and new elements
- **New R5 resources** including:
  - EvidenceReport
  - GenomicStudy
  - Citation
  - EncounterHistory
  - And more...

### Resource Categories

#### Clinical Resources (Enhanced in R5)
- Patient, Person, RelatedPerson, Group
- Encounter, EncounterHistory (new in R5)
- Observation, ObservationDefinition
- DiagnosticReport, ImagingStudy
- Condition, ClinicalImpression
- Procedure, ServiceRequest
- CarePlan, CareTeam, Goal
- AllergyIntolerance, AdverseEvent
- FamilyMemberHistory
- Specimen, SpecimenDefinition
- BodyStructure, Media
- DocumentReference, DocumentManifest

#### Administrative Resources
- Organization, OrganizationAffiliation
- HealthcareService, Location, Endpoint
- Practitioner, PractitionerRole
- Schedule, Slot
- Appointment, AppointmentResponse
- Account, Basic, Flag

#### Financial Resources
- Claim, ClaimResponse
- ExplanationOfBenefit
- Coverage, CoverageEligibilityRequest, CoverageEligibilityResponse
- InsurancePlan
- ChargeItem, ChargeItemDefinition
- Invoice, PaymentNotice, PaymentReconciliation

#### Medication Resources
- Medication, MedicationKnowledge
- MedicationRequest, MedicationDispense
- MedicationAdministration, MedicationStatement
- MedicinalProduct and related resources

#### Diagnostic & Laboratory Resources
- DiagnosticReport, ImagingStudy
- Specimen, SpecimenDefinition
- Observation, ObservationDefinition
- MolecularSequence
- TestReport, TestScript

#### Workflow Resources
- Task, Schedule, Slot
- Appointment, AppointmentResponse
- Communication, CommunicationRequest
- RequestGroup, List, Linkage
- EnrollmentRequest, EnrollmentResponse

#### Terminology Resources
- CodeSystem, ValueSet
- ConceptMap, NamingSystem
- TerminologyCapabilities

#### Conformance Resources
- StructureDefinition, StructureMap
- CapabilityStatement, OperationDefinition
- SearchParameter, CompartmentDefinition
- ImplementationGuide, MessageDefinition
- GraphDefinition

#### Research Resources
- ResearchStudy, ResearchSubject
- ResearchDefinition, ResearchElementDefinition
- Evidence, EvidenceVariable
- EffectEvidenceSynthesis, RiskEvidenceSynthesis

#### Quality & Safety Resources
- Measure, MeasureReport
- Library, ActivityDefinition, PlanDefinition
- GuidanceResponse, EventDefinition
- RiskAssessment

#### Public Health Resources
- Immunization, ImmunizationEvaluation
- ImmunizationRecommendation

#### New R5 Resources

##### EvidenceReport

```python
from dnhealth.dnhealth_fhir.r5.resources.evidencereport import EvidenceReport
from dnhealth.dnhealth_fhir.r5.types import CodeableConcept

# Create an EvidenceReport (new in R5)
evidence_report = EvidenceReport()
evidence_report.resourceType = "EvidenceReport"
evidence_report.fhirVersion = "5.0.0"
evidence_report.status = "draft"
evidence_report.type = CodeableConcept()
evidence_report.type.coding = [{
    "system": "http://terminology.hl7.org/CodeSystem/evidence-report-type",
    "code": "evidence-summary"
}]
```

##### GenomicStudy

```python
from dnhealth.dnhealth_fhir.r5.resources.genomicstudy import GenomicStudy

# Create a GenomicStudy (new in R5)
genomic_study = GenomicStudy()
genomic_study.resourceType = "GenomicStudy"
genomic_study.fhirVersion = "5.0.0"
genomic_study.status = "available"
genomic_study.type = CodeableConcept()
genomic_study.type.coding = [{
    "system": "http://terminology.hl7.org/CodeSystem/genomic-study-type",
    "code": "sequencing"
}]
```

##### EncounterHistory

```python
from dnhealth.dnhealth_fhir.r5.resources.encounter_history import EncounterHistory

# Create an EncounterHistory (new in R5)
encounter_history = EncounterHistory()
encounter_history.resourceType = "EncounterHistory"
encounter_history.fhirVersion = "5.0.0"
encounter_history.status = "completed"
```

---

## Operations

### R5-Specific Operations

All standard FHIR operations work with R5 resources:

```python
from dnhealth.dnhealth_fhir.operations import execute_operation

# Execute operation with version specification
result = execute_operation(
    resource_type="Patient",
    operation_name="$validate",
    parameters={"resource": patient},
    fhir_version="5.0.0"
)
```

### Supported Operations

- `$validate` - Resource validation
- `$validate-code` - Code validation
- `$expand` - ValueSet expansion
- `$lookup` - Code system lookup
- `$translate` - Concept map translation
- `$subsumes` - Code subsumption
- `$closure` - Closure table management
- `$everything` - Patient/Encounter everything
- `$document` - Document generation
- `$process-message` - Message processing
- `$stats` - Resource statistics
- `$meta` - Meta operations

---

## REST API

### Version-Aware REST Server

```python
from dnhealth.dnhealth_fhir.rest_server import FHIRRestServer

# Create REST server with R5 support
server = FHIRRestServer(base_path="/fhir")

# Server automatically handles both R4 and R5 resources
# Version can be specified via query parameter or header
# GET /fhir/Patient/123?fhirVersion=5.0.0
# GET /fhir/Patient/123 (auto-detects from resource)

server.run(host="0.0.0.0", port=8080)
```

### Version-Specific CapabilityStatement

```python
# Get R5 CapabilityStatement
capability_statement = server.get_capability_statement(fhir_version="5.0.0")

# Get R4 CapabilityStatement
capability_statement_r4 = server.get_capability_statement(fhir_version="4.0.1")
```

### REST Endpoints

**CRUD Operations:**
- `GET /fhir/Patient/123` - Read resource (auto-detects version)
- `POST /fhir/Patient` - Create resource
- `PUT /fhir/Patient/123` - Update resource
- `DELETE /fhir/Patient/123` - Delete resource

**Search:**
- `GET /fhir/Patient?name=Smith` - Search resources
- `GET /fhir/Patient?birthdate=gt1980-01-01` - Complex search

**History & Versioning:**
- `GET /fhir/Patient/123/_history` - Resource history
- `GET /fhir/Patient/123/_history/1` - Specific version

**Operations:**
- `GET /fhir/Patient/123/$everything` - Everything operation
- `POST /fhir/$validate` - System-level operation

**Compartments:**
- `GET /fhir/Patient/123/Patient` - Patient compartment

**Batch & Transaction:**
- `POST /fhir` - Batch or transaction bundle

---

## FHIRPath

FHIRPath expressions work seamlessly with R5 resources:

```python
from dnhealth.dnhealth_fhir.fhirpath import evaluate_fhirpath

# Simple path
result = evaluate_fhirpath(patient, "name.given.first()")

# Conditional expression
result = evaluate_fhirpath(observation, "valueQuantity.value > 100")

# Complex expression
result = evaluate_fhirpath(bundle, "entry.resource.ofType(Observation).where(status='final')")
```

---

## Profile Validation

### Basic Validation

```python
from dnhealth.dnhealth_fhir.validation import validate_resource

patient = parse_fhir_json(json_string)

# Validate with version detection
errors = validate_resource(patient, fhir_version="5.0.0")

if errors:
    for error in errors:
        print(f"Validation error: {error}")
else:
    print("Resource is valid!")
```

### Profile Validation

```python
from dnhealth.dnhealth_fhir.validation import validate_against_profile

# Validate against an R5 profile
is_valid, errors = validate_against_profile(
    patient,
    profile_url="http://hl7.org/fhir/StructureDefinition/Patient",
    fhir_version="5.0.0"
)

if not is_valid:
    for error in errors:
        print(f"Profile validation error: {error}")
```

---

## Terminology Services

### Code Validation

```python
from dnhealth.dnhealth_fhir.code_validation import validate_code_against_valueset

is_valid = validate_code_against_valueset(
    code="male",
    system="http://hl7.org/fhir/administrative-gender",
    valueset_url="http://hl7.org/fhir/ValueSet/administrative-gender",
    fhir_version="5.0.0"
)
```

### ValueSet Expansion

```python
from dnhealth.dnhealth_fhir.code_expansion import expand_valueset

codes = expand_valueset(
    "http://hl7.org/fhir/ValueSet/administrative-gender",
    fhir_version="5.0.0"
)
```

### Concept Mapping

```python
from dnhealth.dnhealth_fhir.conceptmap_resource import translate_code

result = translate_code(
    concept_map_url="http://hl7.org/fhir/ConceptMap/example",
    code="M",
    system="http://example.org/codes",
    fhir_version="5.0.0"
)
```

---

## Advanced Features

### Resource Registry

The resource registry automatically routes resources to the correct version implementation:

```python
from dnhealth.dnhealth_fhir.resource_registry import get_resource_class

# Get R5 resource class
r5_patient_class = get_resource_class("Patient", fhir_version="5.0.0")

# Get R4 resource class (fallback)
r4_patient_class = get_resource_class("Patient", fhir_version="4.0.1")

# Automatic version detection
patient_class = get_resource_class("Patient", fhir_version=None)  # Detects from context
```

### Bundles

```python
from dnhealth.dnhealth_fhir.r5.resources.bundle import Bundle, BundleEntry

# Create an R5 Bundle
bundle = Bundle()
bundle.resourceType = "Bundle"
bundle.fhirVersion = "5.0.0"
bundle.id = "bundle-example"
bundle.type = "collection"

# Add entries
entry1 = BundleEntry()
entry1.fullUrl = "http://example.org/Patient/example"
entry1.resource = patient

entry2 = BundleEntry()
entry2.fullUrl = "http://example.org/Observation/obs-example"
entry2.resource = observation

bundle.entry = [entry1, entry2]
```

### Extensions

```python
from dnhealth.dnhealth_fhir.types import Extension, CodeableConcept

# Add extension
patient.extension = [
    Extension(
        url="http://example.org/fhir/StructureDefinition/patient-ethnicity",
        valueCodeableConcept=CodeableConcept(...)
    )
]
```

### Contained Resources

```python
from dnhealth.dnhealth_fhir.contained import add_contained_resource

# Add contained resource
add_contained_resource(bundle, contained_patient)
```

### Reference Validation

```python
from dnhealth.dnhealth_fhir.reference_validation import validate_reference

is_valid = validate_reference(
    reference=patient_reference,
    bundle=bundle,
    resources=[patient, observation]
)
```

---

## Backward Compatibility

R5 resources can coexist with R4 resources seamlessly:

```python
# Parse R4 resource
r4_json = """{
    "resourceType": "Patient",
    "id": "r4-example",
    "name": [{"family": "Smith", "given": ["Jane"]}]
}"""
r4_patient = parse_fhir_json(r4_json)  # Detected as R4

# Parse R5 resource
r5_json = """{
    "resourceType": "Patient",
    "fhirVersion": "5.0.0",
    "id": "r5-example",
    "name": [{"family": "Doe", "given": ["John"]}]
}"""
r5_patient = parse_fhir_json(r5_json)  # Detected as R5

# Both work seamlessly in the same codebase
```

---

## Migration from R4

### Key Differences

1. **Version Field**: R5 resources include `fhirVersion` field
2. **New Resources**: R5 introduces new resources (EvidenceReport, GenomicStudy, etc.)
3. **Enhanced Resources**: Many R4 resources have new elements in R5
4. **Version Detection**: Automatic version detection handles both versions

### Migration Steps

1. **Update Resource Creation**: Add `fhirVersion = "5.0.0"` to new resources
2. **Use Version Detection**: Let DNHealth automatically detect versions
3. **Update Profiles**: Use R5 StructureDefinition profiles for validation
4. **Test Compatibility**: Ensure R4 and R5 resources work together

### Example Migration

```python
# R4 Patient (still works)
r4_patient = Patient(id="example", name=[...])

# R5 Patient (new)
r5_patient = Patient(id="example", fhirVersion="5.0.0", name=[...])

# Both can be used together
bundle = Bundle(entry=[
    BundleEntry(resource=r4_patient),
    BundleEntry(resource=r5_patient)
])
```

---

## Best Practices

1. **Always specify version explicitly** when you know the version to avoid ambiguity
2. **Use version detection** when parsing unknown resources
3. **Validate resources** against R5 profiles when available
4. **Handle version mismatches** gracefully (e.g., R4 resource in R5 context)
5. **Use version constants** instead of hardcoded version strings
6. **Test with both R4 and R5** resources to ensure compatibility
7. **Use resource registry** for version-aware resource class lookup
8. **Include fhirVersion field** in serialized resources for clarity

---

## CLI Tool: fhirtool

The `fhirtool` CLI works seamlessly with both R4 and R5 resources:

```bash
# Pretty-print FHIR JSON (auto-detects version)
fhirtool pretty patient.json

# Validate FHIR resource (auto-detects version)
fhirtool validate patient.json

# Convert JSON to XML
fhirtool to-xml patient.json

# Convert XML to JSON
fhirtool to-json patient.xml

# Specify version explicitly
fhirtool validate patient.json --fhir-version 5.0.0
```

---

*For more information, see the [Main Wiki](Home.md) and [FHIR R5 Technical Reference](FHIR-R5-Technical-Reference.md)*

