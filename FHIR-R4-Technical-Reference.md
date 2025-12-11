# FHIR R4 Technical Reference

## Advanced Features

### GraphQL Support

```python
from dnhealth.dnhealth_fhir.graphql import (
    execute_graphql_query,
    parse_graphql_query
)

# Execute GraphQL query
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

result = execute_graphql_query(query, resources=[patient])
```

### Search Execution

```python
from dnhealth.dnhealth_fhir.search_execution import (
    execute_search,
    SearchExecutor
)

# Execute search
executor = SearchExecutor(storage=storage)
results = executor.execute_search(
    resource_type="Patient",
    search_params={"name": "Smith", "birthdate": "gt1980-01-01"}
)
```

### Search Results

```python
from dnhealth.dnhealth_fhir.search_results import (
    SearchResult,
    create_search_result
)

# Create search result
result = create_search_result(
    resources=[patient1, patient2],
    total=2,
    links=[{"relation": "self", "url": "/fhir/Patient?name=Smith"}]
)
```

### REST Client

```python
from dnhealth.dnhealth_fhir.rest_client import FHIRRestClient

# Create REST client
client = FHIRRestClient(base_url="http://fhir.example.com/fhir")

# Read resource
patient = client.read("Patient", "123")

# Search resources
results = client.search("Patient", {"name": "Smith"})

# Create resource
new_patient = client.create(patient)

# Update resource
updated = client.update(patient)

# Delete resource
client.delete("Patient", "123")
```

### REST Storage

```python
from dnhealth.dnhealth_fhir.rest_storage import RESTResourceStorage

# Create REST storage
storage = RESTResourceStorage(base_url="http://fhir.example.com/fhir")

# Save resource
storage.save(patient)

# Get resource
patient = storage.get("Patient", "123")

# Search resources
results = storage.search("Patient", {"name": "Smith"})
```

### Security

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
    scopes=["patient/*.read"]
)

# Validate security context
is_valid = validate_security_context(security, resource)

# Apply security policies
filtered_resource = apply_security_policies(resource, security)
```

### Subscription Engine

```python
from dnhealth.dnhealth_fhir.subscription_engine import SubscriptionEngine

# Create subscription engine
engine = SubscriptionEngine()

# Subscribe to resource changes
subscription = engine.subscribe(
    criteria="Patient?status=active",
    channel_type="rest-hook",
    endpoint="http://example.com/webhook"
)

# Process resource change
engine.notify_subscribers(patient, "create")
```

### Tagging

```python
from dnhealth.dnhealth_fhir.tagging import (
    add_tag,
    remove_tag,
    get_tags,
    filter_by_tag
)

# Add tag
add_tag(patient, system="http://example.org/tags", code="confidential")

# Remove tag
remove_tag(patient, system="http://example.org/tags", code="confidential")

# Get tags
tags = get_tags(patient)

# Filter resources by tag
filtered = filter_by_tag(resources, system="http://example.org/tags", code="confidential")
```

### Versioning

```python
from dnhealth.dnhealth_fhir.versioning import (
    create_version,
    get_version,
    list_versions,
    restore_version
)

# Create version
version = create_version(patient)

# Get specific version
old_version = get_version("Patient", "123", version_id="1")

# List all versions
versions = list_versions("Patient", "123")

# Restore version
restored = restore_version("Patient", "123", version_id="1")
```

### History

```python
from dnhealth.dnhealth_fhir.history import (
    get_resource_history,
    get_type_history,
    get_system_history
)

# Get resource history
history = get_resource_history("Patient", "123")

# Get type history
history = get_type_history("Patient")

# Get system history
history = get_system_history()
```

### Conditional Operations

```python
from dnhealth.dnhealth_fhir.conditional_operations import (
    conditional_create,
    conditional_update,
    conditional_delete
)

# Conditional create
result = conditional_create(
    patient,
    search_params={"identifier": "http://hospital.org|123456"}
)

# Conditional update
result = conditional_update(
    patient,
    search_params={"identifier": "http://hospital.org|123456"}
)

# Conditional delete
result = conditional_delete(
    "Patient",
    search_params={"identifier": "http://hospital.org|123456"}
)
```

### Compartments

```python
from dnhealth.dnhealth_fhir.compartments import (
    get_compartment_resources,
    add_to_compartment,
    remove_from_compartment
)

# Get compartment resources
resources = get_compartment_resources("Patient", "123", "Patient")

# Add to compartment
add_to_compartment(observation, "Patient", "123")

# Remove from compartment
remove_from_compartment(observation, "Patient", "123")
```

### Patch Operations

```python
from dnhealth.dnhealth_fhir.patch import (
    apply_patch,
    create_patch_operation
)

# Create patch operation
patch = [
    {"op": "replace", "path": "/name/0/family", "value": "Smith"},
    {"op": "add", "path": "/telecom/-", "value": {"system": "phone", "value": "555-1234"}}
]

# Apply patch
patched = apply_patch(patient, patch)
```

### Resource Diffing

```python
from dnhealth.dnhealth_fhir.diff import (
    diff_resources,
    create_diff
)

# Diff two resources
differences = diff_resources(patient1, patient2)

# Create diff
diff = create_diff(patient1, patient2)
```

### Resource Merging

```python
from dnhealth.dnhealth_fhir.merge import (
    merge_resources,
    merge_strategy
)

# Merge resources
merged = merge_resources(
    [patient1, patient2],
    strategy=merge_strategy.PREFER_NON_NULL
)
```

### Lazy Loading

```python
from dnhealth.dnhealth_fhir.lazy_loading import (
    LazyResourceLoader,
    lazy_load_reference
)

# Create lazy loader
loader = LazyResourceLoader(storage=storage)

# Lazy load reference
patient_ref = Reference(reference="Patient/123")
patient = lazy_load_reference(patient_ref, loader)
```

### Logical References

```python
from dnhealth.dnhealth_fhir.logical_reference import (
    resolve_logical_reference,
    create_logical_reference
)

# Resolve logical reference
resolved = resolve_logical_reference(
    Reference(identifier=Identifier(system="http://hospital.org", value="123456"))
)

# Create logical reference
logical_ref = create_logical_reference(
    system="http://hospital.org",
    value="123456"
)
```

### Canonical URLs

```python
from dnhealth.dnhealth_fhir.canonical import (
    resolve_canonical,
    create_canonical_reference
)

# Resolve canonical URL
resource = resolve_canonical("http://hl7.org/fhir/StructureDefinition/Patient")

# Create canonical reference
canonical_ref = create_canonical_reference(
    url="http://hl7.org/fhir/StructureDefinition/Patient",
    version="4.0.1"
)
```

### Clinical Reasoning

```python
from dnhealth.dnhealth_fhir.clinical_reasoning import (
    evaluate_guideline,
    apply_guideline,
    generate_recommendations
)

# Evaluate guideline
result = evaluate_guideline(guideline, patient)

# Apply guideline
applied = apply_guideline(guideline, patient)

# Generate recommendations
recommendations = generate_recommendations(guideline, patient)
```

### Workflow

```python
from dnhealth.dnhealth_fhir.workflow import (
    execute_workflow,
    create_workflow_instance,
    get_workflow_status
)

# Execute workflow
result = execute_workflow(workflow_definition, inputs)

# Create workflow instance
instance = create_workflow_instance(workflow_definition, inputs)

# Get workflow status
status = get_workflow_status(instance_id)
```

### Transform

```python
from dnhealth.dnhealth_fhir.transform import (
    transform_resource,
    apply_transformation
)

# Transform resource
transformed = transform_resource(
    patient,
    transformation_rules=rules
)

# Apply transformation
result = apply_transformation(resource, "transformation_id")
```

### Slicing

```python
from dnhealth.dnhealth_fhir.slicing import (
    slice_resource,
    validate_slicing
)

# Slice resource
slices = slice_resource(observation, slicing_definition)

# Validate slicing
is_valid = validate_slicing(resource, profile)
```

### Array Extensions

```python
from dnhealth.dnhealth_fhir.array_extensions import (
    extend_array,
    filter_array,
    map_array
)

# Extend array
extended = extend_array(patient.name, additional_names)

# Filter array
filtered = filter_array(patient.name, lambda n: n.use == "official")

# Map array
mapped = map_array(patient.name, lambda n: n.family)
```

### Cache

```python
from dnhealth.dnhealth_fhir.cache import (
    ResourceCache,
    cache_resource,
    get_cached_resource
)

# Create cache
cache = ResourceCache(max_size=1000, ttl=3600)

# Cache resource
cache_resource(cache, patient)

# Get cached resource
cached = get_cached_resource(cache, "Patient", "123")
```

### Batch Processing

```python
from dnhealth.dnhealth_fhir.batch import (
    process_batch,
    create_batch_request
)

# Create batch request
batch = create_batch_request([
    {"method": "GET", "url": "Patient/123"},
    {"method": "POST", "url": "Patient", "body": patient_json}
])

# Process batch
results = process_batch(batch)
```

### Messaging

```python
from dnhealth.dnhealth_fhir.messaging import (
    MessageProcessor,
    process_message,
    create_message
)

# Create message processor
processor = MessageProcessor()

# Process message
result = process_message(message_bundle, processor)

# Create message
message = create_message(
    message_header=header,
    resources=[patient, observation]
)
```

### Search Verification

```python
from dnhealth.dnhealth_fhir.search_verification import (
    verify_search_parameter_types,
    verify_search_parameter_completeness
)

# Verify search parameter types
result = verify_search_parameter_types()

# Verify search parameter completeness
result = verify_search_parameter_completeness("Patient")
```

### Search Parameter Parsing

```python
from dnhealth.dnhealth_fhir.search import (
    SearchParameter,
    SearchParameters,
    parse_search_string,
    build_search_string
)

# Parse search string
search_params = parse_search_string("name=Smith&birthdate=gt1980-01-01")

# Access parameters
for param in search_params.parameters:
    print(f"{param.name}={param.value}")
    if param.modifier:
        print(f"  Modifier: {param.modifier}")
    if param.prefix:
        print(f"  Prefix: {param.prefix}")

# Build search string
search_string = build_search_string(search_params)
```

### Resource Version Conversion

```python
from dnhealth.dnhealth_fhir.convert import convert_resource_version

# Convert resource to different FHIR version
converted, warnings = convert_resource_version(
    resource=patient,
    target_version="5.0.0",
    preserve_unknown_fields=True
)

# Check for warnings
if warnings:
    for warning in warnings:
        print(f"Warning: {warning}")
```

### Code Systems

```python
from dnhealth.dnhealth_fhir.codesystems import (
    CODE_SYSTEMS,
    get_code_system_codes,
    is_code_in_system,
    validate_code_against_system
)

# Get codes from code system
codes = get_code_system_codes("http://hl7.org/fhir/administrative-gender")

# Check if code exists in system
is_valid = is_code_in_system(
    code="male",
    system="http://hl7.org/fhir/administrative-gender"
)

# Validate code against system
is_valid = validate_code_against_system(
    code="male",
    system="http://hl7.org/fhir/administrative-gender"
)
```

### Value Sets

```python
from dnhealth.dnhealth_fhir.valuesets import (
    VALUE_SETS,
    get_valueset_codes,
    is_code_in_valueset,
    validate_code_against_valueset
)

# Get codes from value set
codes = get_valueset_codes("http://hl7.org/fhir/ValueSet/administrative-gender")

# Check if code exists in value set
is_valid = is_code_in_valueset(
    code="male",
    valueset="http://hl7.org/fhir/ValueSet/administrative-gender"
)

# Validate code against value set
is_valid = validate_code_against_valueset(
    code="male",
    valueset="http://hl7.org/fhir/ValueSet/administrative-gender"
)
```

### Logical References

```python
from dnhealth.dnhealth_fhir.logical_reference import (
    is_logical_reference,
    resolve_logical_reference,
    create_logical_reference,
    find_resources_by_identifier
)

# Check if reference is logical
is_logical = is_logical_reference(reference)

# Resolve logical reference
resolved = resolve_logical_reference(
    reference=logical_ref,
    resources=[patient1, patient2],
    bundle=bundle
)

# Create logical reference
logical_ref = create_logical_reference(
    identifier=Identifier(
        system="http://hospital.org/patients",
        value="123456"
    ),
    resource_type="Patient"
)

# Find resources by identifier
matching = find_resources_by_identifier(
    identifier=Identifier(system="http://hospital.org/patients", value="123456"),
    resources=[patient1, patient2]
)
```

### Resource Merging

```python
from dnhealth.dnhealth_fhir.merge import (
    merge_resources,
    merge_resources_into_bundle,
    MergeStrategy
)

# Merge resources
merged = merge_resources(
    resources=[patient1, patient2, patient3],
    merge_strategy="replace",  # or "keep-first", "combine"
    merge_lists="append"  # or "replace", "unique"
)

# Merge into bundle
bundle = merge_resources_into_bundle(
    resources=[patient, observation, encounter],
    bundle_type="collection"
)
```

### CLI Tool Commands

#### hl7v2tool

```bash
# Pretty-print
hl7v2tool pretty message.hl7

# Convert to JSON
hl7v2tool json message.hl7

# Validate
hl7v2tool validate message.hl7

# Round-trip test
hl7v2tool roundtrip message.hl7

# Compare messages
hl7v2tool diff message1.hl7 message2.hl7

# Merge messages
hl7v2tool merge message1.hl7 message2.hl7

# Convert version
hl7v2tool convert message.hl7 --target-version 2.9.1

# Generate ACK
hl7v2tool ack message.hl7
```

#### hl7v3tool

```bash
# Pretty-print
hl7v3tool pretty message.xml

# Convert to JSON
hl7v3tool json message.xml

# Validate
hl7v3tool validate message.xml

# XPath query
hl7v3tool xpath message.xml "//id[@root='1.2.3.4.5']"
```

#### fhirtool

```bash
# Pretty-print
fhirtool pretty resource.json

# Validate
fhirtool validate resource.json

# Convert JSON to XML
fhirtool to-xml resource.json

# Convert XML to JSON
fhirtool to-json resource.xml

# Search
fhirtool search Patient "name=Smith&birthdate=gt1980-01-01"

# Compare resources
fhirtool diff resource1.json resource2.json

# Merge resources
fhirtool merge resource1.json resource2.json

# Transform resource
fhirtool transform resource.json --rules rules.json

# Profile validation
fhirtool profile-validate resource.json --profile profile.json
```

---

*For basic usage, see [FHIR R4 Complete Guide](FHIR-R4-Complete-Guide.md)*
