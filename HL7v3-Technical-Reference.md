# HL7 v3 Technical Reference

## Complete Data Type Reference (182 Data Types)

DNHealth supports **182 HL7v3 data types**:

### Primitive Types
- **ANY** - Any type
- **BL** - Boolean
- **BN** - Boolean Non-Null
- **BAG** - Bag
- **LIST** - List
- **SET** - Set
- **ST** - String
- **ED** - Encapsulated Data
- **BIN** - Binary
- **TEL** - Telecommunication Address
- **URL** - Uniform Resource Locator
- **II** - Instance Identifier
- **INT** - Integer Number
- **REAL** - Real Number
- **RTO** - Ratio
- **MO** - Money
- **PQ** - Physical Quantity
- **TS** - Point in Time
- **IVL_TS** - Interval of Time
- **PIVL_TS** - Periodic Interval of Time
- **EIVL_TS** - Event-related Periodic Interval
- **GTS** - General Timing Specification
- **CS** - Coded Simple Value
- **CV** - Coded Value
- **CE** - Coded with Equivalents
- **CD** - Concept Descriptor
- **SC** - Coded String
- **CO** - Coded Ordinal
- **CR** - Coded Ratio
- **HXIT** - History Item
- **IVL_PQ** - Interval of Physical Quantity
- **PQR** - Physical Quantity Ratio
- **UVP** - Uncertainty Value Probability
- **URG** - Uncertainty Range
- **UVC** - Uncertainty Value Code
- **UUID** - Universally Unique Identifier
- **ANYNonNull** - Any Non-Null
- **UVN_TS** - Uncertainty Value Null Flavor Time Stamp

### Complex Types
- **AD** - Address
- **ADXP** - Address Part
- **EN** - Entity Name
- **ENXP** - Entity Name Part
- **PN** - Person Name
- **ON** - Organization Name
- **TN** - Trivial Name
- **IVL** - Interval
- **PIVL** - Periodic Interval
- **EIVL** - Event-related Periodic Interval
- **QTY** - Quantity
- **RTO** - Ratio
- **And 150+ more complex types...**

### Usage Example

```python
from dnhealth.dnhealth_hl7v3.datatypes import (
    TS, II, PN, AD, CD, PQ, IVL_TS, MO, RTO
)

# Create timestamp
timestamp = TS(value="20240101120000")

# Create instance identifier
identifier = II(root="1.2.3.4.5", extension="12345")

# Create person name
person_name = PN(
    given=["John"],
    family="Doe"
)

# Create address
address = AD(
    streetAddressLine=["123 Main St"],
    city="Anytown",
    state="CA",
    postalCode="12345"
)

# Create concept descriptor
concept = CD(
    code="M",
    codeSystem="2.16.840.1.113883.5.1",
    displayName="Male"
)

# Create physical quantity
quantity = PQ(value=70, unit="kg")

# Create interval of time
time_interval = IVL_TS(
    low=TS(value="20240101000000"),
    high=TS(value="20240131235959")
)

# Create money
money = MO(value=100.50, currency="USD")

# Create ratio
ratio = RTO(numerator=PQ(value=1), denominator=PQ(value=2))
```

## RIM (Reference Information Model) Classes

### Core RIM Classes (6 Classes)

#### Entity
```python
from dnhealth.dnhealth_hl7v3.rim import Entity

entity = Entity(
    class_code="PSN",  # Person
    determiner_code="INSTANCE",
    id="1.2.3.4.5",
    name="John Doe"
)
```

#### Role
```python
from dnhealth.dnhealth_hl7v3.rim import Role

role = Role(
    class_code="PAT",  # Patient
    id="1.2.3.4.5.6"
)
```

#### Act
```python
from dnhealth.dnhealth_hl7v3.rim import Act

act = Act(
    class_code="PCPR",  # Patient Care Procedure
    mood_code="EVN",  # Event
    id="1.2.3.4.5.7"
)
```

#### Participation
```python
from dnhealth.dnhealth_hl7v3.rim import Participation

participation = Participation(
    type_code="PRF",  # Performer
    role=role,
    act=act
)
```

#### ActRelationship
```python
from dnhealth.dnhealth_hl7v3.rim import ActRelationship

act_relationship = ActRelationship(
    type_code="COMP",  # Component
    source_act=act1,
    target_act=act2
)
```

#### RoleLink
```python
from dnhealth.dnhealth_hl7v3.rim import RoleLink

role_link = RoleLink(
    type_code="REL",  # Related
    source_role=role1,
    target_role=role2
)
```

### RIM Helper Functions

```python
from dnhealth.dnhealth_hl7v3.rim import (
    create_entity_role_relationship,
    create_role_act_participation,
    create_act_relationship,
    create_role_link
)

# Create entity-role relationship
entity_role = create_entity_role_relationship(entity, role)

# Create role-act participation
participation = create_role_act_participation(role, act, "PRF")

# Create act relationship
act_rel = create_act_relationship(act1, act2, "COMP")

# Create role link
role_lnk = create_role_link(role1, role2, "REL")
```

## Interaction Patterns (54+ Interactions)

### PRPA (Patient Registry) Interactions
- **PRPA_IN201301UV02** - Find Candidates Query
- **PRPA_IN201302UV02** - Get Demographics Query
- **PRPA_IN201303UV02** - Add Patient Record
- **PRPA_IN201304UV02** - Update Patient Record
- **PRPA_IN201305UV02** - Merge Patient Records
- **PRPA_IN201306UV02** - Link Patient Records

### POLB (Laboratory) Interactions
- **POLB_IN224200UV** - Laboratory Order
- **POLB_IN224201UV** - Laboratory Result
- **POLB_IN224202UV** - Laboratory Order Status
- **POLB_IN224203UV** - Laboratory Result Status

### PORX (Pharmacy) Interactions
- **PORX_IN060100UV** - Pharmacy Order
- **PORX_IN060200UV** - Pharmacy Dispense
- **PORX_IN060300UV** - Pharmacy Administration
- **PORX_IN060400UV** - Pharmacy Statement

### MCCI (Message Control) Interactions
- **MCCI_IN000001UV** - Acknowledgment
- **MCCI_IN000002UV** - Application Acknowledgment

### RAD (Radiology) Interactions
- **RAD_IN000001UV** - Radiology Order
- **RAD_IN000002UV** - Radiology Result
- **RAD_IN000003UV** - Radiology Order Status
- **RAD_IN000004UV** - Radiology Result Status

### And 40+ more interaction patterns...

### Usage Example

```python
from dnhealth.dnhealth_hl7v3.interactions import (
    PRPA_IN201305UV02,
    parse_interaction_type,
    create_interaction_from_rim
)

# Create interaction
interaction = PRPA_IN201305UV02(
    id="1.2.3.4.5",
    control_act_process=control_act
)

# Parse interaction type
interaction_type = parse_interaction_type(message)

# Create interaction from RIM
interaction = create_interaction_from_rim(rim_objects)
```

## Message Control & Envelope

### Control Act Wrapper

```python
from dnhealth.dnhealth_hl7v3.control_act import (
    ControlActProcess,
    create_control_act_wrapper
)

# Create control act process
control_act = ControlActProcess(
    class_code="CACT",
    mood_code="EVN",
    code=CodeableConcept(code="PRPA_TE201305UV02")
)

# Create wrapper
wrapped_message = create_control_act_wrapper(message, control_act)
```

### Message Envelope

```python
from dnhealth.dnhealth_hl7v3.envelope import (
    MessageEnvelope,
    create_message_envelope
)

# Create envelope
envelope = create_message_envelope(
    message=message,
    id="1.2.3.4.5",
    timestamp="20240101120000"
)
```

### Message Control

```python
from dnhealth.dnhealth_hl7v3.message_control import (
    MessageControl,
    create_message_control
)

# Create message control
control = create_message_control(
    message_id="1.2.3.4.5",
    version_id="1",
    creation_time="20240101120000"
)
```

### Transmission Wrapper

```python
from dnhealth.dnhealth_hl7v3.transmission import (
    TransmissionWrapper,
    create_transmission_wrapper
)

# Create transmission wrapper
wrapper = create_transmission_wrapper(
    message=message,
    id="1.2.3.4.5",
    interaction_id="PRPA_IN201305UV02"
)
```

## Infrastructure Classes

```python
from dnhealth.dnhealth_hl7v3.infrastructure import (
    InfrastructureRoot,
    create_infrastructure_root
)

# Create infrastructure root
infra_root = create_infrastructure_root(
    class_code="OBS",
    mood_code="EVN"
)
```

## XPath Navigation

```python
from dnhealth.dnhealth_hl7v3.xpath import find_by_xpath, get_xpath

# Find elements by XPath
elements = find_by_xpath(
    message,
    "//controlActProcess/subject/registrationEvent/id[@root='1.2.3.4.5']"
)

# Get XPath for element
xpath = get_xpath(element)
```

## Schema Validation

```python
from dnhealth.dnhealth_hl7v3.schema import (
    SchemaValidator,
    validate_against_schema,
    is_valid_against_schema
)

# Create validator
validator = SchemaValidator(schema_path="schema.xsd")

# Validate message
is_valid = is_valid_against_schema(message, "schema.xsd")

# Validate with detailed errors
errors = validate_against_schema(message, "schema.xsd")
```

## Specification Compliance

```python
from dnhealth.dnhealth_hl7v3.specification_compliance import (
    verify_data_type_specification_compliance,
    verify_interaction_specification_compliance
)

# Verify data type compliance
result = verify_data_type_specification_compliance("TS")

# Verify interaction compliance
result = verify_interaction_specification_compliance("PRPA_IN201305UV02")
```

## Data Type Verification

```python
from dnhealth.dnhealth_hl7v3.datatype_verification import (
    verify_data_type_completeness,
    verify_all_data_types_completeness
)

# Verify single data type
result = verify_data_type_completeness("TS")

# Verify all data types
results = verify_all_data_types_completeness()
```

## RIM Verification

```python
from dnhealth.dnhealth_hl7v3.rim_verification import (
    verify_rim_class_completeness,
    verify_all_rim_classes_completeness
)

# Verify single RIM class
result = verify_rim_class_completeness("Entity")

# Verify all RIM classes
results = verify_all_rim_classes_completeness()
```

---

*For basic usage, see [Main Wiki](Home.md)*
