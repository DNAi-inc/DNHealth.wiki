# FHIR R4 Complete Guide

## Overview

DNHealth provides comprehensive support for FHIR R4, including 145+ resources, operations, REST API, FHIRPath, and terminology services.

## Table of Contents

1. [Resource Basics](#resource-basics)
2. [All 145+ Resources](#all-145-resources)
3. [Operations](#operations)
4. [REST API](#rest-api)
5. [FHIRPath](#fhirpath)
6. [Profile Validation](#profile-validation)
7. [Terminology Services](#terminology-services)
8. [Advanced Features](#advanced-features)

---

## Resource Basics

### Creating Resources

```python
from dnhealth.dnhealth_fhir.resources.patient import Patient
from dnhealth.dnhealth_fhir.types import HumanName, Identifier

# Create Patient resource
patient = Patient(
    id="example",
    identifier=[
        Identifier(
            system="http://hospital.example.org/patients",
            value="123456"
        )
    ],
    name=[
        HumanName(
            family="Doe",
            given=["John"]
        )
    ],
    birthDate="1980-01-01",
    gender="male"
)
```

### Parsing Resources

#### JSON Format
```python
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json

json_string = """{
    "resourceType": "Patient",
    "id": "example",
    "name": [{"family": "Doe", "given": ["John"]}]
}"""

patient = parse_fhir_json(json_string, Patient)
```

#### XML Format
```python
from dnhealth.dnhealth_fhir.parser_xml import parse_fhir_xml

xml_string = """<?xml version="1.0"?>
<Patient xmlns="http://hl7.org/fhir">
    <id value="example"/>
    <name>
        <family value="Doe"/>
        <given value="John"/>
    </name>
</Patient>"""

patient = parse_fhir_xml(xml_string, Patient)
```

### Serializing Resources

#### JSON Format
```python
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json

json_output = serialize_fhir_json(patient, pretty=True)
```

#### XML Format
```python
from dnhealth.dnhealth_fhir.serializer_xml import serialize_fhir_xml

xml_output = serialize_fhir_xml(patient, pretty=True)
```

---

## All 145+ Resources

### Clinical Resources

#### Patient
```python
from dnhealth.dnhealth_fhir.resources.patient import Patient

patient = Patient(
    name=[HumanName(family="Smith", given=["Jane"])],
    birthDate="1990-01-01",
    gender="female"
)
```

#### Observation
```python
from dnhealth.dnhealth_fhir.resources.observation import Observation
from dnhealth.dnhealth_fhir.types import Quantity, Reference

observation = Observation(
    status="final",
    code=CodeableConcept(
        coding=[Coding(
            system="http://loinc.org",
            code="718-7",
            display="Hemoglobin"
        )]
    ),
    valueQuantity=Quantity(value=14.5, unit="g/dL"),
    subject=Reference(reference="Patient/123")
)
```

#### Encounter
```python
from dnhealth.dnhealth_fhir.resources.encounter import Encounter

encounter = Encounter(
    status="finished",
    class_code="IMP",
    subject=Reference(reference="Patient/123")
)
```

#### Condition
```python
from dnhealth.dnhealth_fhir.resources.condition import Condition

condition = Condition(
    clinicalStatus=CodeableConcept(
        coding=[Coding(
            system="http://terminology.hl7.org/CodeSystem/condition-clinical",
            code="active"
        )]
    ),
    subject=Reference(reference="Patient/123")
)
```

#### Procedure
```python
from dnhealth.dnhealth_fhir.resources.procedure import Procedure

procedure = Procedure(
    status="completed",
    code=CodeableConcept(...),
    subject=Reference(reference="Patient/123")
)
```

### Administrative Resources

#### Organization
```python
from dnhealth.dnhealth_fhir.resources.organization import Organization

organization = Organization(
    name="Example Hospital",
    identifier=[Identifier(value="ORG001")]
)
```

#### Practitioner
```python
from dnhealth.dnhealth_fhir.resources.practitioner import Practitioner

practitioner = Practitioner(
    name=[HumanName(family="Smith", given=["Dr. John"])],
    identifier=[Identifier(
        system="http://hl7.org/fhir/sid/us-npi",
        value="1234567890"
    )]
)
```

#### Location
```python
from dnhealth.dnhealth_fhir.resources.location import Location

location = Location(
    name="Emergency Department",
    status="active",
    address=Address(
        line=["123 Main St"],
        city="Anytown",
        state="CA",
        postalCode="12345"
    )
)
```

### Financial Resources

#### Claim
```python
from dnhealth.dnhealth_fhir.resources.claim import Claim

claim = Claim(
    status="active",
    type=CodeableConcept(...),
    patient=Reference(reference="Patient/123"),
    billablePeriod=Period(start="2024-01-01", end="2024-01-31")
)
```

#### Coverage
```python
from dnhealth.dnhealth_fhir.resources.coverage import Coverage

coverage = Coverage(
    status="active",
    beneficiary=Reference(reference="Patient/123"),
    payor=[Reference(reference="Organization/insurer")]
)
```

### Medication Resources

#### MedicationRequest
```python
from dnhealth.dnhealth_fhir.resources.medicationrequest import MedicationRequest

medication_request = MedicationRequest(
    status="active",
    intent="order",
    medicationCodeableConcept=CodeableConcept(...),
    subject=Reference(reference="Patient/123")
)
```

#### MedicationDispense
```python
from dnhealth.dnhealth_fhir.resources.medicationdispense import MedicationDispense

medication_dispense = MedicationDispense(
    status="completed",
    medicationCodeableConcept=CodeableConcept(...),
    subject=Reference(reference="Patient/123")
)
```

### Complete Resource List

DNHealth supports all 145+ FHIR R4 resources including:

**Clinical**: Patient, Observation, Encounter, Condition, Procedure, AllergyIntolerance, AdverseEvent, ClinicalImpression, DiagnosticReport, ImagingStudy, Specimen, CarePlan, CareTeam, Goal, FamilyMemberHistory, and more...

**Administrative**: Organization, Practitioner, PractitionerRole, Person, Location, Schedule, Slot, Appointment, AppointmentResponse, HealthcareService, Endpoint, Account, and more...

**Financial**: Claim, ClaimResponse, Coverage, ExplanationOfBenefit, ChargeItem, ChargeItemDefinition, Invoice, PaymentNotice, PaymentReconciliation, and more...

**Medication**: Medication, MedicationRequest, MedicationDispense, MedicationAdministration, MedicationStatement, MedicationKnowledge, and more...

**Diagnostic**: DiagnosticReport, ImagingStudy, Specimen, SpecimenDefinition, ObservationDefinition, MolecularSequence, and more...

**Workflow**: Task, Appointment, AppointmentResponse, Schedule, Slot, RequestGroup, Communication, CommunicationRequest, and more...

**Terminology**: CodeSystem, ValueSet, ConceptMap, NamingSystem, TerminologyCapabilities, and more...

**Conformance**: StructureDefinition, CapabilityStatement, OperationDefinition, SearchParameter, CompartmentDefinition, ImplementationGuide, MessageDefinition, GraphDefinition, StructureMap, and more...

---

## Operations

### $validate

```python
from dnhealth.dnhealth_fhir.operations import execute_operation
from dnhealth.dnhealth_fhir.resources.parameters import Parameters, ParametersParameter

result = execute_operation("$validate", Parameters(parameter=[
    ParametersParameter(name="resource", resource=patient)
]))
```

### $validate-code

```python
result = execute_operation("$validate-code", Parameters(parameter=[
    ParametersParameter(name="url", valueString="http://hl7.org/fhir/ValueSet/administrative-gender"),
    ParametersParameter(name="code", valueString="male"),
    ParametersParameter(name="system", valueUri="http://hl7.org/fhir/administrative-gender")
]))
```

### $expand

```python
result = execute_operation("$expand", Parameters(parameter=[
    ParametersParameter(name="url", valueString="http://hl7.org/fhir/ValueSet/administrative-gender")
]))
```

### $lookup

```python
result = execute_operation("$lookup", Parameters(parameter=[
    ParametersParameter(name="system", valueUri="http://hl7.org/fhir/administrative-gender"),
    ParametersParameter(name="code", valueCode="male")
]))
```

### $translate

```python
result = execute_operation("$translate", Parameters(parameter=[
    ParametersParameter(name="url", valueUri="http://hl7.org/fhir/ConceptMap/example"),
    ParametersParameter(name="code", valueCode="M"),
    ParametersParameter(name="system", valueUri="http://example.org/codes")
]))
```

### $everything

```python
result = execute_operation("$everything", Parameters(parameter=[
    ParametersParameter(name="patient", valueReference=Reference(reference="Patient/123"))
]))
```

---

## REST API

### Starting the Server

```python
from dnhealth.dnhealth_fhir.rest_server import FHIRRestServer

server = FHIRRestServer(base_path="/fhir")
server.run(host="0.0.0.0", port=8080)
```

### CRUD Operations

```python
# Create
POST /fhir/Patient
Content-Type: application/fhir+json
{...}

# Read
GET /fhir/Patient/123

# Update
PUT /fhir/Patient/123
Content-Type: application/fhir+json
{...}

# Delete
DELETE /fhir/Patient/123
```

### Search

```python
# Simple search
GET /fhir/Patient?name=Smith

# Complex search
GET /fhir/Patient?birthdate=gt1980-01-01&gender=male

# Chained search
GET /fhir/Observation?subject.name=Smith

# Reverse chained search
GET /fhir/Patient?_has:Observation:subject:code=718-7
```

### History & Versioning

```python
# Resource history
GET /fhir/Patient/123/_history

# Specific version
GET /fhir/Patient/123/_history/1

# Type history
GET /fhir/Patient/_history

# System history
GET /fhir/_history
```

### Operations via REST

```python
# Instance-level operation
GET /fhir/Patient/123/$everything

# Resource-level operation
POST /fhir/Patient/$validate

# System-level operation
POST /fhir/$validate
```

---

## FHIRPath

### Basic Expressions

```python
from dnhealth.dnhealth_fhir.fhirpath import evaluate_fhirpath

# Simple path
result = evaluate_fhirpath(patient, "name.given.first()")

# Conditional
result = evaluate_fhirpath(observation, "valueQuantity.value > 100")

# Collection operations
result = evaluate_fhirpath(bundle, "entry.resource.ofType(Observation)")
```

### Advanced Expressions

```python
# Where clause
result = evaluate_fhirpath(bundle, "entry.resource.where(resourceType='Observation')")

# Select
result = evaluate_fhirpath(patient, "name.select(given)")

# Exists
result = evaluate_fhirpath(patient, "name.exists()")

# Count
result = evaluate_fhirpath(bundle, "entry.count()")
```

---

## Profile Validation

```python
from dnhealth.dnhealth_fhir.profile import validate_against_profile
from dnhealth.dnhealth_fhir.resources.structuredefinition import StructureDefinition

# Load profile
profile = StructureDefinition(...)

# Validate resource against profile
errors = validate_against_profile(patient, profile)

if errors:
    for error in errors:
        print(f"Profile violation: {error}")
```

---

## Terminology Services

### Code Validation

```python
from dnhealth.dnhealth_fhir.code_validation import validate_code_against_valueset

is_valid = validate_code_against_valueset(
    code="male",
    system="http://hl7.org/fhir/administrative-gender",
    valueset_url="http://hl7.org/fhir/ValueSet/administrative-gender"
)
```

### ValueSet Expansion

```python
from dnhealth.dnhealth_fhir.code_expansion import expand_valueset

codes = expand_valueset("http://hl7.org/fhir/ValueSet/administrative-gender")
```

### Concept Mapping

```python
from dnhealth.dnhealth_fhir.conceptmap_resource import translate_code

result = translate_code(
    concept_map_url="http://hl7.org/fhir/ConceptMap/example",
    code="M",
    system="http://example.org/codes"
)
```

---

## Advanced Features

### Extensions

```python
from dnhealth.dnhealth_fhir.types import Extension, CodeableConcept

patient.extension = [
    Extension(
        url="http://example.org/fhir/StructureDefinition/patient-ethnicity",
        valueCodeableConcept=CodeableConcept(
            coding=[Coding(
                system="http://hl7.org/fhir/v3/Ethnicity",
                code="2135-2"
            )]
        )
    )
]
```

### Contained Resources

```python
from dnhealth.dnhealth_fhir.contained import add_contained_resource

# Add contained resource to bundle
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

### Narrative Generation

```python
from dnhealth.dnhealth_fhir.narrative import generate_narrative

# Generate narrative for resource
narrative = generate_narrative(patient)
patient.text = narrative
```

### Document Generation

```python
from dnhealth.dnhealth_fhir.document_generation import DocumentGenerator

generator = DocumentGenerator()
document = generator.generate_document(
    composition=composition,
    resources=[patient, observation, encounter]
)
```

---

*For more information, see the [Main Wiki](Home.md)*
