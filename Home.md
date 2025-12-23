# DNHealth Wiki

Welcome to the DNHealth Wiki! This comprehensive guide covers all features, capabilities, and usage patterns of the DNHealth library.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [HL7 v2.x Guide](#hl7-v2x-guide)
4. [HL7 v3 Guide](#hl7-v3-guide)
5. [FHIR R4 Guide](#fhir-r4-guide)
6. [FHIR R5 Guide](#fhir-r5-guide)
7. [Cross-Standard Mapping](#cross-standard-mapping)
8. [Utilities & Infrastructure](#utilities--infrastructure)
9. [API Reference](#api-reference)
10. [Best Practices](#best-practices)
11. [Troubleshooting](#troubleshooting)

### Technical Reference Guides

- [HL7v2 Complete Guide](HL7v2-Complete-Guide.md) - Comprehensive HL7v2 usage guide
- [HL7v2 Technical Reference](HL7v2-Technical-Reference.md) - Complete technical reference (133 data types, 181+ segments)
- [HL7v3 Technical Reference](HL7v3-Technical-Reference.md) - Complete technical reference (182 data types, RIM classes, interactions)
- [FHIR R4 Complete Guide](FHIR-R4-Complete-Guide.md) - Comprehensive FHIR R4 usage guide
- [FHIR R4 Technical Reference](FHIR-R4-Technical-Reference.md) - Complete technical reference (advanced features)
- [FHIR R5 Complete Guide](FHIR-R5-Complete-Guide.md) - Comprehensive FHIR R5 usage guide with version-aware features
- [FHIR R5 Technical Reference](FHIR-R5-Technical-Reference.md) - Complete technical reference (R5-specific features and advanced capabilities)
- [Utilities Complete Reference](Utilities-Complete-Reference.md) - All utility modules (error handling, logging, validation, retry, recovery, routing, transformation, queue, database, memory, profiling, audit, I/O, network, documentation generator, official validation)
- [Complete Feature Index](Complete-Feature-Index.md) - Comprehensive checklist of all features and capabilities

---

## Overview

DNHealth is a production-grade, pure-Python library suite for healthcare integration standards. It provides complete support for **HL7 v2.x**, **HL7 v3**, **FHIR R4**, and **FHIR R5**, enabling seamless interoperability between different healthcare messaging formats.

### Key Features

- **Pure Python**: Minimal dependencies (standard library + optional `lxml` for XML)
- **Complete Coverage**: Full structural representation of all message elements
- **Round-trip Guarantee**: Parse → serialize preserves structure (or fails clearly)
- **Type Hints**: Full type coverage throughout the codebase
- **CLI Tools**: Command-line utilities for each standard
- **Robust Error Handling**: Clear exception hierarchy with actionable error messages
- **Tolerant Parsing**: Handles real-world quirks while maintaining spec correctness

### Current Coverage

- **HL7 v2.x**: ~95% complete (618 tables, 237 segments)
- **HL7 v3**: ~90% complete (6 RIM classes, 182 data types, 54+ interactions)
- **FHIR R4**: ~98% complete (146 resources, 38 operations)
- **FHIR R5**: ~98% complete (162+ resources, version-aware parsing, automatic version detection)

---

## Installation

### Installation from GitHub

DNHealth is available directly from GitHub. Install it using:

```bash
git clone https://github.com/DNAi-inc/DNHealth.git
cd DNHealth
pip install -e .
```

### With XML Support

For HL7v3 and FHIR XML support (recommended), ensure you have `lxml` installed:

```bash
pip install lxml
```

Or install it along with the package:

```bash
git clone https://github.com/DNAi-inc/DNHealth.git
cd DNHealth
pip install -e ".[xml]"
```

---

## HL7 v2.x Guide

### Quick Start

```python
from dnhealth.dnhealth_hl7v2.parser import parse_hl7v2
from dnhealth.dnhealth_hl7v2.serializer import serialize_hl7v2

# Parse an HL7 v2 message
text = "MSH|^~\\&|SendingApp|SendingFacility|ReceivingApp|ReceivingFacility|20240101120000||ADT^A01|12345|P|2.5\rPID|||123456^^^MRN||DOE^JOHN||19800101|M"
msg = parse_hl7v2(text)

# Access message elements
pid = msg.segments["PID"][0]
patient_id = pid.field(3).component(1).value
patient_name = pid.field(5).component(1).value

# Serialize back to ER7
serialized = serialize_hl7v2(msg)
```

### Complete Feature Set

#### Core Parsing & Serialization
- **ER7 Format**: Full support for pipe-delimited ER7 messages
- **Version Support**: HL7 v2.3 through v2.9.1
- **Structural Elements**: Segments, fields, components, subcomponents, repetitions
- **Escape Sequences**: Complete handling of escape sequences (\\F\\, \\S\\, \\T\\, \\R\\, \\E\\)

#### Table Definitions
- **618 Table Definitions**: Comprehensive code table support
- **Official HL7 Codes**: Validated against official HL7 specifications
- **Table Validation**: Automatic validation of codes against table definitions

#### Message Processing
- **Batch Messages**: Support for BHS/BTS batch message wrappers
- **ACK Generation**: Automatic acknowledgment message generation
- **Message Correlation**: Track and correlate related messages
- **Query Support**: HL7 query message handling

#### Advanced Features
- **Streaming Parser**: Memory-efficient parsing for large message files
- **JSON Codec**: Convert messages to/from JSON format
- **FTP Integration**: Built-in FTP client for message exchange
- **Parallel Processing**: Multi-threaded message processing
- **Message Diffing**: Compare messages and identify differences
- **Message Merging**: Intelligently merge multiple messages
- **Implementation Guides**: Support for HL7 Implementation Guides
- **Profiles**: Custom profile support for specialized use cases

#### Validation
- **Structural Validation**: Validate message structure against segment definitions
- **Table Code Validation**: Validate codes against official HL7 tables
- **Specification Compliance**: Official validation against HL7 specifications

### CLI Tool: hl7v2tool

```bash
# Pretty-print a message
hl7v2tool pretty message.hl7

# Convert to JSON
hl7v2tool json message.hl7

# Validate structure
hl7v2tool validate message.hl7

# Round-trip test
hl7v2tool roundtrip message.hl7
```

---

## HL7 v3 Guide

### Quick Start

```python
from dnhealth.dnhealth_hl7v3.parser import parse_hl7v3
from dnhealth.dnhealth_hl7v3.serializer import serialize_hl7v3

# Parse an HL7 v3 XML message
xml_string = """<?xml version="1.0" encoding="UTF-8"?>
<PRPA_IN201305UV02 xmlns="urn:hl7-org:v3">
    <id root="1.2.3.4.5"/>
    <controlActProcess>
        <subject>
            <registrationEvent>
                <id root="1.2.3.4.5.6"/>
            </registrationEvent>
        </subject>
    </controlActProcess>
</PRPA_IN201305UV02>"""

msg = parse_hl7v3(xml_string)

# Access elements
root_id = msg.root.get_attribute("root")

# Serialize back to XML
serialized = serialize_hl7v3(msg)
```

### Complete Feature Set

#### Core Parsing & Serialization
- **XML Format**: Complete XML parsing and serialization
- **Namespace Support**: Full namespace handling and preservation
- **Structural Preservation**: Complete structural integrity maintained

#### RIM (Reference Information Model)
- **6 RIM Classes**: Complete RIM class support
- **RIM Navigation**: Navigate RIM structures programmatically

#### Data Types
- **30+ Data Types**: Comprehensive HL7v3 data type implementation
- **Type Validation**: Automatic data type validation

#### Interactions
- **54+ Interactions**: Support for standard HL7v3 interaction patterns
- **Interaction Patterns**: Complete interaction pattern support

#### Message Control
- **Control Act Wrapper**: Support for control act wrappers
- **Envelope Handling**: Message envelope support
- **Transmission Wrapper**: MCCI message transmission wrapper support

#### Advanced Features
- **XPath Support**: Navigate and query XML structures using XPath
- **Schema Validation**: XML schema validation against HL7v3 schemas
- **Infrastructure Classes**: Complete infrastructure layer support

#### Validation
- **Structural Validation**: Validate XML structure
- **Schema Validation**: Validate against HL7v3 XML schemas
- **Specification Compliance**: Official validation against HL7v3 specifications

### CLI Tool: hl7v3tool

```bash
# Pretty-print HL7 v3 XML
hl7v3tool pretty message.xml

# Convert to JSON representation
hl7v3tool json message.xml

# Validate structure
hl7v3tool validate message.xml
```

---

## FHIR R4 Guide

### Quick Start

```python
from dnhealth.dnhealth_fhir.resources.patient import Patient
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json

# Parse a FHIR Patient resource
json_string = """{
    "resourceType": "Patient",
    "id": "example",
    "name": [{
        "family": "Doe",
        "given": ["John"]
    }],
    "birthDate": "1980-01-01",
    "gender": "male"
}"""

patient = parse_fhir_json(json_string, Patient)

# Access resource elements
assert patient.name[0].family == "Doe"
assert patient.name[0].given[0] == "John"

# Serialize back to JSON
serialized = serialize_fhir_json(patient)
```

---

## FHIR R5 Guide

### Quick Start

DNHealth provides comprehensive support for FHIR R5 with automatic version detection and seamless coexistence with R4 resources.

```python
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json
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

# Check detected version
detected_version = detect_version_from_json(json.loads(json_string))
print(f"Detected version: {detected_version}")  # Output: 5.0.0

# Access resource elements (same API as R4)
assert patient.name[0].family == "Doe"

# Serialize back to JSON (includes fhirVersion by default)
serialized = serialize_fhir_json(patient)
```

### Key Features

- **162+ R5 Resources**: Complete FHIR R5 resource coverage including new resources (EvidenceReport, GenomicStudy, Citation, etc.)
- **Version-Aware Parsing**: Automatic version detection from JSON/XML resources
- **Backward Compatibility**: Seamless coexistence with R4 resources
- **Dual Format Support**: Full JSON and XML parsing/serialization
- **R5-Specific Operations**: Support for R5-specific FHIR operations
- **Profile Validation**: Validate resources against R5 StructureDefinition profiles

**For complete FHIR R5 documentation, see [FHIR R5 Complete Guide](FHIR-R5-Complete-Guide.md)**

### Complete Resource Coverage (146 Resources)

All 146 FHIR R4 resources are fully supported. Complete alphabetical list:

**Account**, **ActivityDefinition**, **AdverseEvent**, **AllergyIntolerance**, **Appointment**, **AppointmentResponse**, **AuditEvent**, **Basic**, **Binary**, **BiologicallyDerivedProduct**, **BodyStructure**, **Bundle**, **CapabilityStatement**, **CarePlan**, **CareTeam**, **CatalogEntry**, **ChargeItem**, **ChargeItemDefinition**, **Claim**, **ClaimResponse**, **ClinicalImpression**, **CodeSystem**, **Communication**, **CommunicationRequest**, **CompartmentDefinition**, **Composition**, **ConceptMap**, **Condition**, **Consent**, **Contract**, **Coverage**, **CoverageEligibilityRequest**, **CoverageEligibilityResponse**, **DetectedIssue**, **Device**, **DeviceDefinition**, **DeviceMetric**, **DeviceRequest**, **DeviceUseStatement**, **DiagnosticReport**, **DocumentManifest**, **DocumentReference**, **EffectEvidenceSynthesis**, **Encounter**, **Endpoint**, **EnrollmentRequest**, **EnrollmentResponse**, **EpisodeOfCare**, **EventDefinition**, **Evidence**, **EvidenceVariable**, **ExampleScenario**, **ExplanationOfBenefit**, **FamilyMemberHistory**, **Flag**, **Goal**, **GraphDefinition**, **Group**, **GuidanceResponse**, **HealthcareService**, **ImagingStudy**, **Immunization**, **ImmunizationEvaluation**, **ImmunizationRecommendation**, **ImplementationGuide**, **InsurancePlan**, **Invoice**, **Library**, **Linkage**, **List**, **Location**, **Measure**, **MeasureReport**, **Media**, **Medication**, **MedicationAdministration**, **MedicationDispense**, **MedicationKnowledge**, **MedicationRequest**, **MedicationStatement**, **MedicinalProduct**, **MedicinalProductAuthorization**, **MedicinalProductContraindication**, **MedicinalProductIndication**, **MedicinalProductIngredient**, **MedicinalProductInteraction**, **MedicinalProductManufactured**, **MedicinalProductPackaged**, **MedicinalProductPharmaceutical**, **MedicinalProductUndesirableEffect**, **MessageDefinition**, **MessageHeader**, **MolecularSequence**, **NamingSystem**, **NutritionOrder**, **Observation**, **ObservationDefinition**, **OperationDefinition**, **OperationOutcome**, **Organization**, **OrganizationAffiliation**, **Parameters**, **Patient**, **PaymentNotice**, **PaymentReconciliation**, **Person**, **PlanDefinition**, **Practitioner**, **PractitionerRole**, **Procedure**, **Provenance**, **Questionnaire**, **QuestionnaireResponse**, **RelatedPerson**, **RequestGroup**, **ResearchDefinition**, **ResearchElementDefinition**, **ResearchStudy**, **ResearchSubject**, **RiskAssessment**, **RiskEvidenceSynthesis**, **Schedule**, **SearchParameter**, **ServiceRequest**, **Slot**, **Specimen**, **SpecimenDefinition**, **StructureDefinition**, **StructureMap**, **Subscription**, **Substance**, **SubstanceNucleicAcid**, **SubstancePolymer**, **SubstanceProtein**, **SubstanceReferenceInformation**, **SubstanceSourceMaterial**, **SubstanceSpecification**, **SupplyDelivery**, **SupplyRequest**, **Task**, **TerminologyCapabilities**, **TestReport**, **TestScript**, **ValueSet**, **VerificationResult**, **VisionPrescription**

#### Resource Categories

- **Clinical** (28): Patient, Person, RelatedPerson, Group, Encounter, EpisodeOfCare, Observation, ObservationDefinition, DiagnosticReport, ImagingStudy, Condition, ClinicalImpression, DetectedIssue, Procedure, ServiceRequest, CarePlan, CareTeam, Goal, RequestGroup, AllergyIntolerance, AdverseEvent, FamilyMemberHistory, Specimen, SpecimenDefinition, BodyStructure, Media, DocumentReference, DocumentManifest

- **Administrative** (14): Organization, OrganizationAffiliation, HealthcareService, Location, Endpoint, Practitioner, PractitionerRole, Schedule, Slot, Appointment, AppointmentResponse, Account, Basic, Flag

- **Financial** (12): Claim, ClaimResponse, ExplanationOfBenefit, Coverage, CoverageEligibilityRequest, CoverageEligibilityResponse, InsurancePlan, ChargeItem, ChargeItemDefinition, Invoice, PaymentNotice, PaymentReconciliation

- **Medication** (16): Medication, MedicationKnowledge, MedicationRequest, MedicationAdministration, MedicationDispense, MedicationStatement, MedicinalProduct, MedicinalProductAuthorization, MedicinalProductContraindication, MedicinalProductIndication, MedicinalProductIngredient, MedicinalProductInteraction, MedicinalProductManufactured, MedicinalProductPackaged, MedicinalProductPharmaceutical, MedicinalProductUndesirableEffect

- **Diagnostic & Laboratory** (8): DiagnosticReport, ImagingStudy, Specimen, SpecimenDefinition, Observation, ObservationDefinition, MolecularSequence, TestReport, TestScript

- **Workflow** (12): Task, Schedule, Slot, Appointment, AppointmentResponse, Communication, CommunicationRequest, RequestGroup, List, Linkage, EnrollmentRequest, EnrollmentResponse

- **Terminology** (5): CodeSystem, ValueSet, ConceptMap, NamingSystem, TerminologyCapabilities

- **Conformance** (10): StructureDefinition, StructureMap, CapabilityStatement, TerminologyCapabilities, OperationDefinition, SearchParameter, CompartmentDefinition, ImplementationGuide, MessageDefinition, MessageHeader, GraphDefinition

- **Research** (7): ResearchStudy, ResearchSubject, ResearchDefinition, ResearchElementDefinition, Evidence, EvidenceVariable, EffectEvidenceSynthesis, RiskEvidenceSynthesis

- **Quality & Safety** (6): Measure, MeasureReport, Library, ActivityDefinition, PlanDefinition, GuidanceResponse, EventDefinition, RiskAssessment

- **Public Health** (3): Immunization, ImmunizationEvaluation, ImmunizationRecommendation

- **Substance** (7): Substance, SubstanceSpecification, SubstanceNucleicAcid, SubstancePolymer, SubstanceProtein, SubstanceReferenceInformation, SubstanceSourceMaterial

- **Other** (18): AuditEvent, Consent, Contract, Provenance, Questionnaire, QuestionnaireResponse, Composition, CatalogEntry, ExampleScenario, VerificationResult, VisionPrescription, NutritionOrder, SupplyRequest, SupplyDelivery, BiologicallyDerivedProduct, Binary, Bundle, Parameters, OperationOutcome

### Dual Format Support

#### JSON Format
```python
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json

patient = parse_fhir_json(json_string, Patient)
serialized = serialize_fhir_json(patient)
```

#### XML Format
```python
from dnhealth.dnhealth_fhir.parser_xml import parse_fhir_xml
from dnhealth.dnhealth_fhir.serializer_xml import serialize_fhir_xml

patient = parse_fhir_xml(xml_string, Patient)
serialized = serialize_fhir_xml(patient)
```

### FHIR Operations

#### $validate - Resource Validation
```python
from dnhealth.dnhealth_fhir.operations import execute_operation
from dnhealth.dnhealth_fhir.resources.parameters import Parameters, ParametersParameter

result = execute_operation("$validate", Parameters(parameter=[
    ParametersParameter(name="resource", resource=patient_resource)
]))
```

#### $validate-code - Code Validation
```python
result = execute_operation("$validate-code", Parameters(parameter=[
    ParametersParameter(name="url", valueString="http://hl7.org/fhir/ValueSet/administrative-gender"),
    ParametersParameter(name="code", valueString="male")
]))
```

#### $expand - ValueSet Expansion
```python
result = execute_operation("$expand", Parameters(parameter=[
    ParametersParameter(name="url", valueString="http://hl7.org/fhir/ValueSet/administrative-gender")
]))
```

#### $lookup - Code System Lookup
```python
result = execute_operation("$lookup", Parameters(parameter=[
    ParametersParameter(name="system", valueUri="http://hl7.org/fhir/administrative-gender"),
    ParametersParameter(name="code", valueCode="male")
]))
```

#### $translate - Concept Map Translation
```python
result = execute_operation("$translate", Parameters(parameter=[
    ParametersParameter(name="url", valueUri="http://hl7.org/fhir/ConceptMap/example"),
    ParametersParameter(name="code", valueCode="M"),
    ParametersParameter(name="system", valueUri="http://example.org/codes")
]))
```

#### $everything - Patient/Encounter Everything
```python
result = execute_operation("$everything", Parameters(parameter=[
    ParametersParameter(name="patient", valueReference=patient_reference)
]))
```

#### Additional Operations
- `$subsumes` - Code subsumption testing
- `$closure` - Closure table management
- `$document` - Document generation
- `$process-message` - Message processing
- `$stats` - Resource statistics
- `$meta` operations - Meta management

### REST API Server

#### Starting the Server
```python
from dnhealth.dnhealth_fhir.rest_server import FHIRRestServer

server = FHIRRestServer(base_path="/fhir")
server.run(host="0.0.0.0", port=8080)
```

#### REST Endpoints

**CRUD Operations:**
- `GET /fhir/Patient/123` - Read resource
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

### FHIRPath

```python
from dnhealth.dnhealth_fhir.fhirpath import evaluate_fhirpath

# Simple path
result = evaluate_fhirpath(patient, "name.given.first()")

# Conditional expression
result = evaluate_fhirpath(observation, "valueQuantity.value > 100")

# Complex expression
result = evaluate_fhirpath(bundle, "entry.resource.ofType(Observation).where(status='final')")
```

### Profile Validation

```python
from dnhealth.dnhealth_fhir.profile import validate_against_profile
from dnhealth.dnhealth_fhir.resources.structuredefinition import StructureDefinition

profile = StructureDefinition(...)  # Load profile
errors = validate_against_profile(patient, profile)
```

### Terminology Services

#### Code Validation
```python
from dnhealth.dnhealth_fhir.code_validation import validate_code_against_valueset

is_valid = validate_code_against_valueset(
    code="male",
    system="http://hl7.org/fhir/administrative-gender",
    valueset_url="http://hl7.org/fhir/ValueSet/administrative-gender"
)
```

#### ValueSet Expansion
```python
from dnhealth.dnhealth_fhir.code_expansion import expand_valueset

codes = expand_valueset("http://hl7.org/fhir/ValueSet/administrative-gender")
```

#### Concept Mapping
```python
from dnhealth.dnhealth_fhir.conceptmap_resource import translate_code

result = translate_code(
    concept_map_url="http://hl7.org/fhir/ConceptMap/example",
    code="M",
    system="http://example.org/codes"
)
```

### Extensions

```python
from dnhealth.dnhealth_fhir.types import Extension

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

### CLI Tool: fhirtool

```bash
# Pretty-print FHIR JSON
fhirtool pretty patient.json

# Validate FHIR resource
fhirtool validate patient.json

# Convert JSON to XML
fhirtool to-xml patient.json

# Convert XML to JSON
fhirtool to-json patient.xml
```

---

## Cross-Standard Mapping

### HL7v2 ↔ FHIR

#### ADT to Patient/Encounter
```python
from dnhealth.mapping import convert_adt_to_patient, convert_adt_to_encounter

# Convert HL7v2 ADT to FHIR Patient
hl7v2_message = parse_hl7v2(adt_text)
patient = convert_adt_to_patient(hl7v2_message)

# Convert HL7v2 ADT to FHIR Encounter
encounter = convert_adt_to_encounter(hl7v2_message)
```

#### Patient/Encounter to ADT
```python
from dnhealth.mapping import convert_patient_to_adt, convert_encounter_to_adt

# Convert FHIR Patient to HL7v2 ADT
adt_message = convert_patient_to_adt(patient, message_type="A08")

# Convert FHIR Encounter to HL7v2 ADT
adt_message = convert_encounter_to_adt(encounter)
```

#### ORU to Observation
```python
from dnhealth.mapping import convert_oru_to_observation

observations = convert_oru_to_observation(hl7v2_oru_message)
```

#### ORM to ServiceRequest
```python
from dnhealth.mapping import convert_orm_to_servicerequest

service_requests = convert_orm_to_servicerequest(hl7v2_orm_message)
```

#### MDM to DocumentReference
```python
from dnhealth.mapping import convert_mdm_to_documentreference

document_reference = convert_mdm_to_documentreference(hl7v2_mdm_message)
```

### HL7v3 ↔ FHIR

#### PRPA to Patient
```python
from dnhealth.mapping import convert_prpa_to_patient

patient = convert_prpa_to_patient(hl7v3_prpa_message)
```

#### POLB to Observation/ServiceRequest
```python
from dnhealth.mapping import convert_polb_to_observation, convert_polb_to_servicerequest

observation = convert_polb_to_observation(hl7v3_polb_message)
service_request = convert_polb_to_servicerequest(hl7v3_polb_message)
```

#### PORX to MedicationRequest/MedicationDispense
```python
from dnhealth.mapping import convert_porx_to_medicationrequest, convert_porx_to_medicationdispense

medication_request = convert_porx_to_medicationrequest(hl7v3_porx_message)
medication_dispense = convert_porx_to_medicationdispense(hl7v3_porx_message)
```

### Custom Mapping Rules

```python
from dnhealth.mapping.rules import MappingRule, apply_mapping_rules

# Create custom mapping rule
rule = MappingRule(
    source_path="HL7v2.PID.5",
    target_path="FHIR.Patient.name",
    transform=lambda value: {"family": value.split("^")[0]}
)

# Apply mapping rules
result = apply_mapping_rules(source_data, [rule])
```

---

## Utilities & Infrastructure

### Validation Pipeline

```python
from dnhealth.util.validation_pipeline import ValidationPipeline, ValidationRule

# Create validation pipeline
pipeline = ValidationPipeline()

# Add validation rules
pipeline.add_rule(ValidationRule(
    name="required_fields",
    validate=lambda resource: check_required_fields(resource)
))

# Run validation
results = pipeline.validate(resource)
```

### Error Enhancement

```python
from dnhealth.util.error_enhancement import enhance_error_message

try:
    # Your code
    pass
except Exception as e:
    enhanced_error = enhance_error_message(e, context={...})
    print(enhanced_error)
```

### Logging

```python
from dnhealth.util.logging import setup_logging

# Setup logging
logger = setup_logging(level="INFO")

# Use logger
logger.info("Processing message")
logger.error("Error occurred", exc_info=True)
```

### Profiling

```python
from dnhealth.util.profiling import profile_function

@profile_function
def process_message(message):
    # Your code
    pass
```

### Retry Logic

```python
from dnhealth.util.retry import retry_with_backoff

@retry_with_backoff(max_attempts=3, backoff_factor=2)
def send_message(message):
    # Your code
    pass
```

### Memory Optimization

```python
from dnhealth.util.memory_optimization import optimize_memory_usage

# Optimize resource memory usage
optimized_resource = optimize_memory_usage(resource)
```

### Audit Trail

```python
from dnhealth.util.audit import audit_log

# Log audit event
audit_log(
    action="read",
    resource_type="Patient",
    resource_id="123",
    user="system"
)
```

### Database Integration

```python
from dnhealth.util.database import DatabaseStorage

# Create database storage
storage = DatabaseStorage(connection_string="...")

# Store resource
storage.save(patient)

# Retrieve resource
patient = storage.get("Patient", "123")
```

### Queue Management

```python
from dnhealth.util.queue import MessageQueue

# Create message queue
queue = MessageQueue()

# Enqueue message
queue.enqueue(message)

# Dequeue message
message = queue.dequeue()
```

### Routing

```python
from dnhealth.util.routing import MessageRouter

# Create router
router = MessageRouter()

# Add route
router.add_route(
    pattern="ADT^A01",
    handler=handle_patient_admission
)

# Route message
router.route(message)
```

### Transformation

```python
from dnhealth.util.transformation import MessageTransformer, TransformationRule

# Create transformer
transformer = MessageTransformer()

# Add transformation rule
transformer.add_rule(TransformationRule(
    name="normalize_dates",
    condition=lambda msg: msg.message_type == "ADT",
    transform_func=normalize_date_fields
))

# Transform message
transformed = transformer.transform(message)
```

### Recovery

```python
from dnhealth.util.recovery import ErrorRecovery, recover_from_error

# Create recovery handler
recovery = ErrorRecovery()

# Recover from error
try:
    result = risky_operation()
except Exception as e:
    recovered = recover_from_error(e, recovery)
```

### Configuration

```python
from dnhealth.util.config import Config, get_config

# Create config
config = Config()
config.set("database.url", "sqlite:///dnhealth.db")

# Get global config
global_config = get_config()
```

### I/O Utilities

```python
from dnhealth.util.io import read_text_file, write_text_file, read_json_file, write_json_file

# Read/write files
content = read_text_file("message.hl7")
write_text_file("output.hl7", content)

data = read_json_file("config.json")
write_json_file("output.json", data)
```

### Network Utilities

```python
from dnhealth.util.net import download_file, download_with_cache

# Download file
content = download_file("https://example.com/test-data.hl7")

# Download with cache
cached = download_with_cache("https://example.com/test-data.hl7", cache_dir="./cache")
```

### Documentation Generator

```python
from dnhealth.util.documentation_generator import APIDocumentationGenerator

# Generate API documentation
generator = APIDocumentationGenerator(
    source_dir="./src/dnhealth",
    output_dir="./docs/api"
)
generator.generate()
```

### Official Validation

```python
from dnhealth.validation import run_all_official_validations

# Run all official validations
results = run_all_official_validations()
```

**For complete utilities documentation, see [Utilities Complete Reference](Utilities-Complete-Reference.md)**

---

## API Reference

### Core Modules

#### HL7v2
- `dnhealth.dnhealth_hl7v2.parser` - ER7 parsing
- `dnhealth.dnhealth_hl7v2.serializer` - ER7 serialization
- `dnhealth.dnhealth_hl7v2.model` - Message models (Message, Segment, Field, Component, Subcomponent)
- `dnhealth.dnhealth_hl7v2.message_validation` - Message validation (29+ ADT message type validators: ADT_A01 through ADT_A29, plus get_message_type)
- `dnhealth.dnhealth_hl7v2.segment_validation` - Segment validation (19+ segment validators: MSH, MSA, EVN, PID, PD1, PV1, OBX, OBR, ORC, NTE, AL1, DG1, PR1, UB1, UB2, PDA, ROL, CTD, RMI, and more)
- `dnhealth.dnhealth_hl7v2.tables` - Code tables (618 tables)
- `dnhealth.dnhealth_hl7v2.segment_definitions` - Segment field definitions (181+ segments)
- `dnhealth.dnhealth_hl7v2.datatypes` - Data type validation (133 data types)
- `dnhealth.dnhealth_hl7v2.batch` - Batch processing (BHS/BTS)
- `dnhealth.dnhealth_hl7v2.ack` - Acknowledgments
- `dnhealth.dnhealth_hl7v2.ack_processing` - ACK processing utilities
- `dnhealth.dnhealth_hl7v2.streaming_parser` - Streaming parser for large files
- `dnhealth.dnhealth_hl7v2.jsoncodec` - JSON codec (convert to/from JSON)
- `dnhealth.dnhealth_hl7v2.ftp` - FTP message handling (FHS/FTS)
- `dnhealth.dnhealth_hl7v2.parallel` - Parallel processing
- `dnhealth.dnhealth_hl7v2.async_parallel` - Async parallel processing
- `dnhealth.dnhealth_hl7v2.diff` - Message diffing
- `dnhealth.dnhealth_hl7v2.merge` - Message merging
- `dnhealth.dnhealth_hl7v2.convert` - Message conversion utilities
- `dnhealth.dnhealth_hl7v2.correlation` - Message correlation
- `dnhealth.dnhealth_hl7v2.query` - Query message handling
- `dnhealth.dnhealth_hl7v2.sequencing` - Message sequencing
- `dnhealth.dnhealth_hl7v2.version_utils` - Version utilities
- `dnhealth.dnhealth_hl7v2.profiles` - Profile support
- `dnhealth.dnhealth_hl7v2.implementationguide` - Implementation guide support
- `dnhealth.dnhealth_hl7v2.specification_compliance` - Specification compliance validation
- `dnhealth.dnhealth_hl7v2.cli` - Command-line tool

#### HL7v3
- `dnhealth.dnhealth_hl7v3.parser` - XML parsing
- `dnhealth.dnhealth_hl7v3.serializer` - XML serialization
- `dnhealth.dnhealth_hl7v3.model` - Message models (Message, ElementNode)
- `dnhealth.dnhealth_hl7v3.rim` - RIM classes (Entity, Role, Act, Participation, ActRelationship, RoleLink)
- `dnhealth.dnhealth_hl7v3.datatypes` - Data types (182 data types)
- `dnhealth.dnhealth_hl7v3.interactions` - Interactions (54+ interaction patterns)
- `dnhealth.dnhealth_hl7v3.xpath` - XPath navigation
- `dnhealth.dnhealth_hl7v3.schema` - Schema validation
- `dnhealth.dnhealth_hl7v3.control_act` - Control act wrapper
- `dnhealth.dnhealth_hl7v3.envelope` - Message envelope
- `dnhealth.dnhealth_hl7v3.message_control` - Message control
- `dnhealth.dnhealth_hl7v3.transmission` - Transmission wrapper
- `dnhealth.dnhealth_hl7v3.infrastructure` - Infrastructure classes
- `dnhealth.dnhealth_hl7v3.convert` - Conversion utilities
- `dnhealth.dnhealth_hl7v3.datatype_verification` - Data type verification
- `dnhealth.dnhealth_hl7v3.rim_verification` - RIM verification
- `dnhealth.dnhealth_hl7v3.specification_compliance` - Specification compliance validation
- `dnhealth.dnhealth_hl7v3.cli` - Command-line tool

#### FHIR R4
- `dnhealth.dnhealth_fhir.resources` - All FHIR R4 resources (146 resources)
- `dnhealth.dnhealth_fhir.parser_json` - JSON parsing
- `dnhealth.dnhealth_fhir.parser_xml` - XML parsing
- `dnhealth.dnhealth_fhir.serializer_json` - JSON serialization
- `dnhealth.dnhealth_fhir.serializer_xml` - XML serialization
- `dnhealth.dnhealth_fhir.types` - FHIR types (primitive and complex types)
- `dnhealth.dnhealth_fhir.validation` - Validation framework
- `dnhealth.dnhealth_fhir.operations` - FHIR operations (38 operations)
- `dnhealth.dnhealth_fhir.rest_server` - REST API server

#### FHIR R5
- `dnhealth.dnhealth_fhir.r5.resources` - All FHIR R5 resources (162+ resources)
- `dnhealth.dnhealth_fhir.version` - Version detection and management (R4/R5)
- `dnhealth.dnhealth_fhir.resource_registry` - Version-aware resource registry
- `dnhealth.dnhealth_fhir.parser_json` - Version-aware JSON parsing (auto-detects R4/R5)
- `dnhealth.dnhealth_fhir.parser_xml` - Version-aware XML parsing (auto-detects R4/R5)
- `dnhealth.dnhealth_fhir.serializer_json` - Version-aware JSON serialization
- `dnhealth.dnhealth_fhir.serializer_xml` - Version-aware XML serialization
- `dnhealth.dnhealth_fhir.r5_generator` - R5 code generator for automatic resource generation
- All R4 modules work seamlessly with R5 resources through version-aware infrastructure
- `dnhealth.dnhealth_fhir.rest_client` - REST API client
- `dnhealth.dnhealth_fhir.rest_storage` - REST storage backend
- `dnhealth.dnhealth_fhir.fhirpath` - FHIRPath evaluation
- `dnhealth.dnhealth_fhir.profile` - Profile validation
- `dnhealth.dnhealth_fhir.structuredefinition` - StructureDefinition support
- `dnhealth.dnhealth_fhir.search` - Search parameter parsing
- `dnhealth.dnhealth_fhir.search_execution` - Search execution
- `dnhealth.dnhealth_fhir.search_results` - Search results
- `dnhealth.dnhealth_fhir.search_verification` - Search verification
- `dnhealth.dnhealth_fhir.code_validation` - Code validation
- `dnhealth.dnhealth_fhir.code_expansion` - ValueSet expansion
- `dnhealth.dnhealth_fhir.codesystem_resource` - CodeSystem resource
- `dnhealth.dnhealth_fhir.codesystems` - Code system definitions
- `dnhealth.dnhealth_fhir.valueset_resource` - ValueSet resource
- `dnhealth.dnhealth_fhir.valuesets` - Value set definitions
- `dnhealth.dnhealth_fhir.conceptmap_resource` - ConceptMap resource
- `dnhealth.dnhealth_fhir.terminology_service` - Terminology service
- `dnhealth.dnhealth_fhir.extension` - Extension support
- `dnhealth.dnhealth_fhir.contained` - Contained resources
- `dnhealth.dnhealth_fhir.reference_validation` - Reference validation
- `dnhealth.dnhealth_fhir.logical_reference` - Logical references
- `dnhealth.dnhealth_fhir.polymorphic_types` - Polymorphic types
- `dnhealth.dnhealth_fhir.narrative` - Narrative generation
- `dnhealth.dnhealth_fhir.document_generation` - Document generation
- `dnhealth.dnhealth_fhir.messaging` - Messaging support
- `dnhealth.dnhealth_fhir.graphql` - GraphQL support
- `dnhealth.dnhealth_fhir.compartments` - Compartments
- `dnhealth.dnhealth_fhir.conditional_operations` - Conditional operations
- `dnhealth.dnhealth_fhir.lazy_loading` - Lazy loading
- `dnhealth.dnhealth_fhir.diff` - Resource diffing
- `dnhealth.dnhealth_fhir.merge` - Resource merging
- `dnhealth.dnhealth_fhir.canonical` - Canonical URLs
- `dnhealth.dnhealth_fhir.clinical_reasoning` - Clinical reasoning
- `dnhealth.dnhealth_fhir.workflow` - Workflow support
- `dnhealth.dnhealth_fhir.transform` - Resource transformation
- `dnhealth.dnhealth_fhir.slicing` - Slicing support
- `dnhealth.dnhealth_fhir.array_extensions` - Array extensions
- `dnhealth.dnhealth_fhir.cache` - Resource caching
- `dnhealth.dnhealth_fhir.batch` - Batch processing
- `dnhealth.dnhealth_fhir.patch` - Patch operations
- `dnhealth.dnhealth_fhir.history` - History and versioning
- `dnhealth.dnhealth_fhir.versioning` - Versioning utilities
- `dnhealth.dnhealth_fhir.security` - Security context and policies
- `dnhealth.dnhealth_fhir.subscription_engine` - Subscription engine
- `dnhealth.dnhealth_fhir.tagging` - Resource tagging
- `dnhealth.dnhealth_fhir.convert` - Resource version conversion
- `dnhealth.dnhealth_fhir.cli` - Command-line tool

#### Mapping
- `dnhealth.mapping.hl7v2_to_fhir` - HL7v2 to FHIR conversion
- `dnhealth.mapping.hl7v3_to_fhir` - HL7v3 to FHIR conversion
- `dnhealth.mapping.fhir_to_hl7v2` - FHIR to HL7v2 conversion
- `dnhealth.mapping.fhir_to_hl7v3` - FHIR to HL7v3 conversion
- `dnhealth.mapping.config` - Mapping configuration
- `dnhealth.mapping.rules` - Mapping rules

#### Utilities
- `dnhealth.util.logging` - Logging infrastructure
- `dnhealth.util.config` - Configuration management
- `dnhealth.util.validation_pipeline` - Validation pipeline
- `dnhealth.util.retry` - Retry logic
- `dnhealth.util.recovery` - Error recovery
- `dnhealth.util.routing` - Message routing
- `dnhealth.util.transformation` - Message transformation
- `dnhealth.util.queue` - Queue management
- `dnhealth.util.database` - Database integration
- `dnhealth.util.memory_optimization` - Memory optimization
- `dnhealth.util.profiling` - Performance profiling
- `dnhealth.util.audit` - Audit logging
- `dnhealth.util.io` - I/O utilities
- `dnhealth.util.net` - Network utilities
- `dnhealth.util.documentation_generator` - Documentation generator
- `dnhealth.util.error_enhancement` - Error enhancement

#### Validation
- `dnhealth.validation.official_validation` - Official HL7/FHIR validation

#### Errors
- `dnhealth.errors` - Exception hierarchy

---

## Best Practices

### Performance Optimization

1. **Use Streaming Parsers** for large files
2. **Enable Caching** for validation and terminology operations
3. **Use Lazy Loading** for large datasets
4. **Parallel Processing** for batch operations

### Error Handling

1. **Always catch specific exceptions** from DNHealth
2. **Use error enhancement** for better error messages
3. **Implement retry logic** for network operations
4. **Log errors** with appropriate context

### Code Quality

1. **Use type hints** throughout your code
2. **Validate resources** before processing
3. **Follow FHIR best practices** for resource design
4. **Test round-trip** conversions

### Security

1. **Validate all inputs** before processing
2. **Sanitize user input** in REST API endpoints
3. **Use HTTPS** for all network communications
4. **Implement proper authentication** for REST APIs

---

## Troubleshooting

### Common Issues

#### Parsing Errors
- **Issue**: Message fails to parse
- **Solution**: Check message format and encoding
- **Debug**: Enable verbose logging

#### Validation Errors
- **Issue**: Resource fails validation
- **Solution**: Check required fields and cardinality
- **Debug**: Review validation error messages

#### Performance Issues
- **Issue**: Slow processing
- **Solution**: Use streaming parsers and caching
- **Debug**: Enable profiling

### Getting Help

- **Documentation**: Check the user guides and developer guides
- **Issues**: Report issues on GitHub
- **Community**: Join the DNHealth community

---

## License

Copyright 2025 DNAi inc.

Dual-licensed under the DNAi Free License v1.1 and the DNAi Commercial License v1.1.
See the LICENSE files in the project root for details.

---

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

---

*Last Updated: December 23, 2025*
