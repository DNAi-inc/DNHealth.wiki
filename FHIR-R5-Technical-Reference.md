# FHIR R5 Technical Reference

## Advanced Features

### Version Detection Infrastructure

#### Version Detection from JSON

```python
from dnhealth.dnhealth_fhir.version import detect_version_from_json
import json

# Detect version from JSON resource
json_data = json.loads(json_string)
detected_version = detect_version_from_json(json_data)

# Version detection checks:
# 1. Explicit fhirVersion field
# 2. meta.fhirVersion field
# 3. Resource-specific indicators
# 4. Falls back to R4 if not detected
```

#### Version Detection from XML

```python
from dnhealth.dnhealth_fhir.version import detect_version_from_xml

# Detect version from XML resource
detected_version = detect_version_from_xml(xml_string)
```

#### Version Normalization

```python
from dnhealth.dnhealth_fhir.version import normalize_version

# Normalize version strings
normalized = normalize_version("5.0")    # Returns "5.0.0"
normalized = normalize_version("R5")    # Returns "5.0.0"
normalized = normalize_version("4.0.1") # Returns "4.0.1"
```

### Resource Registry

The resource registry provides version-aware resource class lookup:

```python
from dnhealth.dnhealth_fhir.resource_registry import (
    get_resource_class,
    register_resource_class,
    get_all_resource_classes
)

# Get R5 resource class
r5_patient_class = get_resource_class("Patient", fhir_version="5.0.0")

# Get R4 resource class
r4_patient_class = get_resource_class("Patient", fhir_version="4.0.1")

# Automatic version detection
patient_class = get_resource_class("Patient", fhir_version=None)

# Register custom resource class
register_resource_class("CustomResource", custom_class, fhir_version="5.0.0")

# Get all resource classes for a version
all_r5_resources = get_all_resource_classes(fhir_version="5.0.0")
```

### Version-Aware Parsing

#### JSON Parser

```python
from dnhealth.dnhealth_fhir.parser_json import parse_fhir_json
from dnhealth.dnhealth_fhir.version import FHIR_VERSION_R5

# Automatic version detection
resource = parse_fhir_json(json_string)

# Explicit version specification
resource = parse_fhir_json(json_string, fhir_version=FHIR_VERSION_R5)

# With resource type hint
from dnhealth.dnhealth_fhir.r5.resources.patient import Patient
patient = parse_fhir_json(json_string, Patient, fhir_version="5.0.0")
```

#### XML Parser

```python
from dnhealth.dnhealth_fhir.parser_xml import parse_fhir_xml

# Automatic version detection
resource = parse_fhir_xml(xml_string)

# Explicit version specification
resource = parse_fhir_xml(xml_string, fhir_version="5.0.0")
```

### Version-Aware Serialization

#### JSON Serializer

```python
from dnhealth.dnhealth_fhir.serializer_json import serialize_fhir_json

# Serialize with version (default)
json_output = serialize_fhir_json(resource)

# Serialize without version field
json_output = serialize_fhir_json(resource, include_version=False)

# Pretty print
json_output = serialize_fhir_json(resource, pretty=True)
```

#### XML Serializer

```python
from dnhealth.dnhealth_fhir.serializer_xml import serialize_fhir_xml

# Serialize with version (default)
xml_output = serialize_fhir_xml(resource)

# Serialize without version attribute
xml_output = serialize_fhir_xml(resource, include_version=False)

# Pretty print
xml_output = serialize_fhir_xml(resource, pretty=True)
```

### R5 Code Generator

The R5 code generator automatically generates Python resource classes from FHIR R5 StructureDefinition profiles:

```python
from dnhealth.dnhealth_fhir.r5_generator.resource_generator import (
    generate_all_resources,
    generate_resource_from_profile
)
from pathlib import Path

# Generate all resources from profiles directory
results = generate_all_resources(
    profiles_dir=Path("docs/FHIR_R5"),
    output_dir=Path("src/dnhealth/dnhealth_fhir/r5/resources"),
    max_resources=None  # None = all resources
)

# Generate single resource
success = generate_resource_from_profile(
    profile_path=Path("docs/FHIR_R5/patient.profile.json"),
    output_dir=Path("src/dnhealth/dnhealth_fhir/r5/resources")
)
```

#### Code Generator Components

1. **Profile Parser**: Parses StructureDefinition JSON files
2. **Element Analyzer**: Analyzes element definitions and constraints
3. **Type Mapper**: Maps FHIR data types to Python types
4. **Code Generator**: Generates Python dataclass code
5. **Resource Generator**: Orchestrates the generation process

### Version-Aware REST API

#### REST Server

```python
from dnhealth.dnhealth_fhir.rest_server import FHIRRestServer

# Create REST server with R5 support
server = FHIRRestServer(base_path="/fhir")

# Server automatically handles both R4 and R5 resources
# Version can be specified via:
# - Query parameter: ?fhirVersion=5.0.0
# - HTTP header: X-FHIR-Version: 5.0.0
# - Resource fhirVersion field (auto-detected)

server.run(host="0.0.0.0", port=8080)
```

#### REST Client

```python
from dnhealth.dnhealth_fhir.rest_client import FHIRRestClient

# Create REST client
client = FHIRRestClient(base_url="http://fhir.example.com/fhir")

# Read resource (auto-detects version)
patient = client.read("Patient", "123")

# Read with explicit version
patient = client.read("Patient", "123", fhir_version="5.0.0")

# Search resources
results = client.search("Patient", {"name": "Smith"}, fhir_version="5.0.0")

# Create resource
new_patient = client.create(patient, fhir_version="5.0.0")

# Update resource
updated = client.update(patient, fhir_version="5.0.0")

# Delete resource
client.delete("Patient", "123", fhir_version="5.0.0")
```

### Version-Aware Operations

```python
from dnhealth.dnhealth_fhir.operations import execute_operation
from dnhealth.dnhealth_fhir.resources.parameters import Parameters, ParametersParameter

# Execute operation with version specification
result = execute_operation(
    resource_type="Patient",
    operation_name="$validate",
    parameters=Parameters(parameter=[
        ParametersParameter(name="resource", resource=patient)
    ]),
    fhir_version="5.0.0"
)

# All standard operations support version specification:
# - $validate
# - $validate-code
# - $expand
# - $lookup
# - $translate
# - $subsumes
# - $closure
# - $everything
# - $document
# - $process-message
# - $stats
# - $meta
```

### Version-Aware Validation

#### Resource Validation

```python
from dnhealth.dnhealth_fhir.validation import validate_resource

# Validate with version detection
errors = validate_resource(resource, fhir_version="5.0.0")

if errors:
    for error in errors:
        print(f"Validation error: {error.field_path} - {error.message}")
```

#### Profile Validation

```python
from dnhealth.dnhealth_fhir.validation import validate_against_profile

# Validate against R5 profile
is_valid, errors = validate_against_profile(
    resource,
    profile_url="http://hl7.org/fhir/StructureDefinition/Patient",
    fhir_version="5.0.0"
)

if not is_valid:
    for error in errors:
        print(f"Profile violation: {error}")
```

### Version-Aware Terminology Services

#### Code Validation

```python
from dnhealth.dnhealth_fhir.code_validation import validate_code_against_valueset

is_valid = validate_code_against_valueset(
    code="male",
    system="http://hl7.org/fhir/administrative-gender",
    valueset_url="http://hl7.org/fhir/ValueSet/administrative-gender",
    fhir_version="5.0.0"
)
```

#### ValueSet Expansion

```python
from dnhealth.dnhealth_fhir.code_expansion import expand_valueset

codes = expand_valueset(
    "http://hl7.org/fhir/ValueSet/administrative-gender",
    fhir_version="5.0.0"
)
```

#### Concept Mapping

```python
from dnhealth.dnhealth_fhir.conceptmap_resource import translate_code

result = translate_code(
    concept_map_url="http://hl7.org/fhir/ConceptMap/example",
    code="M",
    system="http://example.org/codes",
    fhir_version="5.0.0"
)
```

### Version Conversion

```python
from dnhealth.dnhealth_fhir.convert import convert_resource_version

# Convert R4 resource to R5
r4_patient = parse_fhir_json(r4_json_string, fhir_version="4.0.1")
r5_patient, warnings = convert_resource_version(
    resource=r4_patient,
    target_version="5.0.0",
    preserve_unknown_fields=True
)

# Check for warnings
if warnings:
    for warning in warnings:
        print(f"Warning: {warning}")

# Convert R5 resource to R4
r5_patient = parse_fhir_json(r5_json_string, fhir_version="5.0.0")
r4_patient, warnings = convert_resource_version(
    resource=r5_patient,
    target_version="4.0.1",
    preserve_unknown_fields=False
)
```

### Version-Aware Search

```python
from dnhealth.dnhealth_fhir.search_execution import SearchExecutor

# Create search executor
executor = SearchExecutor(storage=storage)

# Execute search with version specification
results = executor.execute_search(
    resource_type="Patient",
    search_params={"name": "Smith", "birthdate": "gt1980-01-01"},
    fhir_version="5.0.0"
)

# Search results include version information
for result in results.resources:
    print(f"Resource version: {result.fhirVersion}")
```

### Version-Aware FHIRPath

```python
from dnhealth.dnhealth_fhir.fhirpath import evaluate_fhirpath

# FHIRPath works seamlessly with R5 resources
result = evaluate_fhirpath(patient, "name.given.first()")

# Conditional expressions
result = evaluate_fhirpath(observation, "valueQuantity.value > 100")

# Complex expressions
result = evaluate_fhirpath(
    bundle,
    "entry.resource.ofType(Observation).where(status='final')"
)
```

### Version-Aware Bundles

```python
from dnhealth.dnhealth_fhir.r5.resources.bundle import Bundle, BundleEntry

# Create R5 Bundle
bundle = Bundle()
bundle.resourceType = "Bundle"
bundle.fhirVersion = "5.0.0"
bundle.type = "collection"

# Add entries (can mix R4 and R5 resources)
entry1 = BundleEntry()
entry1.fullUrl = "http://example.org/Patient/example"
entry1.resource = r5_patient  # R5 resource

entry2 = BundleEntry()
entry2.fullUrl = "http://example.org/Observation/obs-example"
entry2.resource = r4_observation  # R4 resource (still works)

bundle.entry = [entry1, entry2]
```

### Version-Aware Messaging

```python
from dnhealth.dnhealth_fhir.messaging import MessageProcessor, process_message

# Create message processor
processor = MessageProcessor()

# Process message bundle (handles both R4 and R5)
result = process_message(message_bundle, processor)

# Message processor automatically detects versions in bundle entries
```

### Version-Aware GraphQL

```python
from dnhealth.dnhealth_fhir.graphql import execute_graphql_query

# Execute GraphQL query (works with R5 resources)
query = """
{
  Patient(id: "123") {
    name {
      family
      given
    }
    birthDate
  }
}
"""

result = execute_graphql_query(
    query,
    resources=[patient],
    fhir_version="5.0.0"
)
```

### Version-Aware Security

```python
from dnhealth.dnhealth_fhir.security import (
    SecurityContext,
    validate_security_context,
    apply_security_policies
)

# Create security context
security = SecurityContext(
    user="doctor",
    roles=["practitioner"],
    scopes=["patient/*.read"],
    fhir_version="5.0.0"
)

# Validate security context
is_valid = validate_security_context(security, resource)

# Apply security policies
filtered_resource = apply_security_policies(resource, security)
```

### Version-Aware Subscription Engine

```python
from dnhealth.dnhealth_fhir.subscription_engine import SubscriptionEngine

# Create subscription engine
engine = SubscriptionEngine()

# Subscribe to resource changes (version-aware)
subscription = engine.subscribe(
    criteria="Patient?status=active",
    channel_type="rest-hook",
    endpoint="http://example.com/webhook",
    fhir_version="5.0.0"
)

# Process resource change
engine.notify_subscribers(patient, "create")
```

### Version-Aware History and Versioning

```python
from dnhealth.dnhealth_fhir.history import (
    get_resource_history,
    get_type_history,
    get_system_history
)

# Get resource history (version-aware)
history = get_resource_history("Patient", "123", fhir_version="5.0.0")

# Get type history
history = get_type_history("Patient", fhir_version="5.0.0")

# Get system history
history = get_system_history(fhir_version="5.0.0")
```

### Version-Aware Conditional Operations

```python
from dnhealth.dnhealth_fhir.conditional_operations import (
    conditional_create,
    conditional_update,
    conditional_delete
)

# Conditional create (version-aware)
result = conditional_create(
    patient,
    search_params={"identifier": "http://hospital.org|123456"},
    fhir_version="5.0.0"
)

# Conditional update
result = conditional_update(
    patient,
    search_params={"identifier": "http://hospital.org|123456"},
    fhir_version="5.0.0"
)

# Conditional delete
result = conditional_delete(
    "Patient",
    search_params={"identifier": "http://hospital.org|123456"},
    fhir_version="5.0.0"
)
```

### Version-Aware Compartments

```python
from dnhealth.dnhealth_fhir.compartments import (
    get_compartment_resources,
    add_to_compartment,
    remove_from_compartment
)

# Get compartment resources (version-aware)
resources = get_compartment_resources(
    "Patient",
    "123",
    "Patient",
    fhir_version="5.0.0"
)

# Add to compartment
add_to_compartment(observation, "Patient", "123", fhir_version="5.0.0")

# Remove from compartment
remove_from_compartment(observation, "Patient", "123", fhir_version="5.0.0")
```

### Version-Aware Patch Operations

```python
from dnhealth.dnhealth_fhir.patch import apply_patch

# Create patch operation
patch = [
    {"op": "replace", "path": "/name/0/family", "value": "Smith"},
    {"op": "add", "path": "/telecom/-", "value": {"system": "phone", "value": "555-1234"}}
]

# Apply patch (version-aware)
patched = apply_patch(patient, patch, fhir_version="5.0.0")
```

### Version-Aware Resource Diffing

```python
from dnhealth.dnhealth_fhir.diff import diff_resources

# Diff two resources (version-aware)
differences = diff_resources(patient1, patient2, fhir_version="5.0.0")

# Differences include version information
for diff in differences:
    print(f"Field: {diff.field_path}")
    print(f"  Old value: {diff.old_value}")
    print(f"  New value: {diff.new_value}")
```

### Version-Aware Resource Merging

```python
from dnhealth.dnhealth_fhir.merge import merge_resources

# Merge resources (version-aware)
merged = merge_resources(
    [patient1, patient2],
    merge_strategy="replace",
    fhir_version="5.0.0"
)
```

### Version-Aware Lazy Loading

```python
from dnhealth.dnhealth_fhir.lazy_loading import (
    LazyResourceLoader,
    lazy_load_reference
)

# Create lazy loader
loader = LazyResourceLoader(storage=storage)

# Lazy load reference (version-aware)
patient_ref = Reference(reference="Patient/123")
patient = lazy_load_reference(patient_ref, loader, fhir_version="5.0.0")
```

### Version-Aware Logical References

```python
from dnhealth.dnhealth_fhir.logical_reference import (
    resolve_logical_reference,
    create_logical_reference
)

# Resolve logical reference (version-aware)
resolved = resolve_logical_reference(
    Reference(identifier=Identifier(system="http://hospital.org", value="123456")),
    fhir_version="5.0.0"
)

# Create logical reference
logical_ref = create_logical_reference(
    system="http://hospital.org",
    value="123456",
    fhir_version="5.0.0"
)
```

### Version-Aware Canonical URLs

```python
from dnhealth.dnhealth_fhir.canonical import (
    resolve_canonical,
    create_canonical_reference
)

# Resolve canonical URL (version-aware)
resource = resolve_canonical(
    "http://hl7.org/fhir/StructureDefinition/Patient",
    fhir_version="5.0.0"
)

# Create canonical reference
canonical_ref = create_canonical_reference(
    url="http://hl7.org/fhir/StructureDefinition/Patient",
    version="5.0.0"
)
```

### Version-Aware Clinical Reasoning

```python
from dnhealth.dnhealth_fhir.clinical_reasoning import (
    evaluate_guideline,
    apply_guideline,
    generate_recommendations
)

# Evaluate guideline (version-aware)
result = evaluate_guideline(guideline, patient, fhir_version="5.0.0")

# Apply guideline
applied = apply_guideline(guideline, patient, fhir_version="5.0.0")

# Generate recommendations
recommendations = generate_recommendations(guideline, patient, fhir_version="5.0.0")
```

### Version-Aware Workflow

```python
from dnhealth.dnhealth_fhir.workflow import (
    execute_workflow,
    create_workflow_instance,
    get_workflow_status
)

# Execute workflow (version-aware)
result = execute_workflow(
    workflow_definition,
    inputs,
    fhir_version="5.0.0"
)

# Create workflow instance
instance = create_workflow_instance(
    workflow_definition,
    inputs,
    fhir_version="5.0.0"
)

# Get workflow status
status = get_workflow_status(instance_id, fhir_version="5.0.0")
```

### Version-Aware Resource Transformation

```python
from dnhealth.dnhealth_fhir.transform import transform_resource

# Transform resource (version-aware)
transformed = transform_resource(
    patient,
    transformation_rules=rules,
    fhir_version="5.0.0"
)
```

### Version-Aware Slicing

```python
from dnhealth.dnhealth_fhir.slicing import (
    slice_resource,
    validate_slicing
)

# Slice resource (version-aware)
slices = slice_resource(
    observation,
    slicing_definition,
    fhir_version="5.0.0"
)

# Validate slicing
is_valid = validate_slicing(resource, profile, fhir_version="5.0.0")
```

### Version-Aware Resource Caching

```python
from dnhealth.dnhealth_fhir.cache import (
    ResourceCache,
    cache_resource,
    get_cached_resource
)

# Create cache (version-aware)
cache = ResourceCache(max_size=1000, ttl=3600)

# Cache resource
cache_resource(cache, patient, fhir_version="5.0.0")

# Get cached resource
cached = get_cached_resource(
    cache,
    "Patient",
    "123",
    fhir_version="5.0.0"
)
```

### Version-Aware Batch Processing

```python
from dnhealth.dnhealth_fhir.batch import process_batch

# Process batch (version-aware)
results = process_batch(
    batch_request,
    fhir_version="5.0.0"
)
```

### CLI Tool Commands

#### fhirtool

```bash
# Pretty-print (auto-detects version)
fhirtool pretty resource.json

# Validate (auto-detects version)
fhirtool validate resource.json

# Convert JSON to XML
fhirtool to-xml resource.json

# Convert XML to JSON
fhirtool to-json resource.xml

# Search (version-aware)
fhirtool search Patient "name=Smith&birthdate=gt1980-01-01" --fhir-version 5.0.0

# Compare resources
fhirtool diff resource1.json resource2.json

# Merge resources
fhirtool merge resource1.json resource2.json

# Transform resource
fhirtool transform resource.json --rules rules.json --fhir-version 5.0.0

# Profile validation
fhirtool profile-validate resource.json --profile profile.json --fhir-version 5.0.0
```

---

*For basic usage, see [FHIR R5 Complete Guide](FHIR-R5-Complete-Guide.md)*

