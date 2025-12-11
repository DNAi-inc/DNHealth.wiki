# HL7 v2.x Technical Reference

## Complete Data Type Reference (133 Data Types)

DNHealth supports **133 HL7v2 data types** with full validation:

### Primitive Data Types
- **ST** - String
- **TX** - Text Data
- **FT** - Formatted Text
- **ID** - Coded Value for HL7 Defined Tables
- **IS** - Coded Value for User-Defined Tables
- **DT** - Date
- **TM** - Time
- **TS** - Time Stamp
- **DTM** - Date/Time
- **NM** - Numeric
- **SI** - Sequence ID
- **SN** - Structured Numeric

### Composite Data Types
- **AD** - Address
- **CE** - Coded Element
- **CF** - Coded Element with Formatted Values
- **CK** - Composite ID with Check Digit
- **CN** - Composite ID Number and Name
- **CNE** - Coded with No Exceptions
- **CWE** - Coded with Exceptions
- **CX** - Extended Composite ID with Check Digit
- **DLN** - Driver's License Number
- **DLT** - Delta
- **DR** - Date/Time Range
- **DTN** - Day Type and Number
- **ED** - Encapsulated Data
- **EI** - Entity Identifier
- **EIP** - Entity Identifier Pair
- **ERL** - Error Location
- **FC** - Financial Class
- **FN** - Family Name
- **GTS** - General Timing Specification
- **HD** - Hierarchic Designator
- **ICD** - Insurance Certification Definition
- **JCC** - Job Code/Class
- **LA1** - Location with Address Variation 1
- **LA2** - Location with Address Variation 2
- **MA** - Multiplexed Array
- **MO** - Money
- **MOC** - Money or Code
- **MOP** - Money or Percentage
- **MSG** - Message Type
- **NA** - Numeric Array
- **NDL** - Name with Date and Location
- **NR** - Numeric Range
- **OCD** - Occurrence Code and Date
- **OSD** - Order Sequence Definition
- **OSP** - Occurrence Span Code and Date
- **PL** - Person Location
- **PLN** - Practitioner License or Other ID Number
- **PN** - Person Name
- **PPN** - Performing Person Time Stamp
- **PRB** - Problem Details
- **PRC** - Pricing
- **PRL** - Parent Result Link
- **PRD** - Provider Data
- **PT** - Processing Type
- **PTH** - Pathway
- **PIP** - Practitioner Institutional Privileges
- **QAK** - Query Acknowledgment
- **QID** - Query Identification
- **QIP** - Query Input Parameter List
- **QPD** - Query Parameter Definition
- **QRD** - Query Definition
- **QRI** - Query Response Instance
- **RCD** - Row Column Definition
- **RFR** - Reference Range
- **RI** - Repeat Interval
- **RMC** - Room Coverage
- **RP** - Reference Pointer
- **SCV** - Scheduling Class Value Pair
- **SI** - Sequence ID
- **SN** - Structured Numeric
- **SPD** - Specialty Description
- **SPS** - Specimen Source
- **SRT** - Sort Order
- **TQ** - Timing/Quantity
- **UVC** - Value Code and Amount
- **VH** - Visiting Hours
- **VID** - Version Identifier
- **VR** - Value Range
- **WVI** - Channel Identifier
- **WVS** - Waveform Source
- **XAD** - Extended Address
- **XCN** - Extended Composite ID Number and Name
- **XON** - Extended Composite Name and ID Number for Organizations
- **XPN** - Extended Person Name
- **XTN** - Extended Telecommunication Number
- And many more...

### Usage Example

```python
from dnhealth.dnhealth_hl7v2.datatypes import (
    validate_dt, validate_tm, validate_ts, validate_nm,
    validate_pn, validate_ad, validate_ce, validate_cx
)

# Validate date
is_valid, error = validate_dt("20240101")

# Validate time
is_valid, error = validate_tm("120000")

# Validate timestamp
is_valid, error = validate_ts("20240101120000")

# Validate numeric
is_valid, error = validate_nm("123.45")

# Validate person name
is_valid, error = validate_pn("Doe^John^Middle")

# Validate address
is_valid, error = validate_ad("123 Main St^Apt 4^City^ST^12345")

# Validate coded element
is_valid, error = validate_ce("M^Male^HL70001")

# Validate extended composite ID
is_valid, error = validate_cx("123456^^^MRN^PI")
```

## Segment Definitions (181+ Segments)

DNHealth includes field definitions for **181+ segments**:

### Common Segments
- **MSH** - Message Header (20 fields)
- **PID** - Patient Identification (30+ fields)
- **PV1** - Patient Visit (52 fields)
- **OBX** - Observation/Result (44 fields)
- **ORC** - Common Order (21 fields)
- **OBR** - Observation Request (44 fields)
- **RXA** - Pharmacy/Treatment Administration (25 fields)
- **RXD** - Pharmacy/Treatment Dispense (25 fields)
- **RXO** - Pharmacy/Treatment Order (25 fields)
- And 170+ more segments...

### Usage Example

```python
from dnhealth.dnhealth_hl7v2.segment_definitions import (
    get_field_definition,
    validate_field_value,
    get_segment_fields,
    PID_FIELD_DEFINITIONS
)

# Get field definition
field_def = get_field_definition("PID", 5)  # Patient Name

# Validate field value
is_valid = validate_field_value("PID", 5, "Doe^John")

# Get all fields for segment
fields = get_segment_fields("PID")
```

## Async Parallel Processing

```python
from dnhealth.dnhealth_hl7v2.async_parallel import process_messages_async

import asyncio

async def process_message(msg):
    # Process message
    return result

# Process messages asynchronously
results = await process_messages_async(
    messages=[msg1, msg2, msg3],
    processor=process_message,
    max_concurrent=10
)
```

## Message Sequencing

```python
from dnhealth.dnhealth_hl7v2.sequencing import (
    sequence_messages,
    get_sequence_number,
    set_sequence_number
)

# Sequence messages
sequenced = sequence_messages(messages)

# Get sequence number
seq_num = get_sequence_number(message)

# Set sequence number
set_sequence_number(message, 5)
```

## ACK Processing

```python
from dnhealth.dnhealth_hl7v2.ack_processing import (
    process_ack,
    extract_ack_details,
    is_application_accept,
    is_application_error,
    is_application_reject
)

# Process acknowledgment
ack_result = process_ack(ack_message)

# Extract ACK details
details = extract_ack_details(ack_message)

# Check ACK status
if is_application_accept(ack_message):
    print("Message accepted")
elif is_application_error(ack_message):
    print("Application error")
elif is_application_reject(ack_message):
    print("Message rejected")
```

## Message Conversion

```python
from dnhealth.dnhealth_hl7v2.convert import (
    convert_message_simple,
    convert_message_version
)

# Simple conversion (preserve structure)
converted = convert_message_simple(message, target_version="2.9.1")

# Version conversion with validation
converted = convert_message_version(
    message,
    source_version="2.5",
    target_version="2.9.1"
)
```

## FTP Message Handling

```python
from dnhealth.dnhealth_hl7v2.ftp import (
    create_ftp_message,
    create_fhs_segment,
    create_fts_segment,
    extract_batches_from_ftp,
    serialize_ftp_message,
    validate_ftp_message
)

# Create FTP message wrapper
ftp_message = create_ftp_message(
    batches=[batch1, batch2],
    file_id="FILE001"
)

# Extract batches from FTP message
batches = extract_batches_from_ftp(ftp_message)

# Validate FTP message
is_valid = validate_ftp_message(ftp_message)
```

## Implementation Guides

```python
from dnhealth.dnhealth_hl7v2.implementationguide import (
    ImplementationGuide,
    Constraint,
    load_implementation_guide,
    save_implementation_guide
)

# Load implementation guide
guide = load_implementation_guide("guide.json")

# Create constraint
constraint = Constraint(
    segment="PID",
    field=5,
    required=True,
    table="0001"
)

# Add constraint to guide
guide.add_constraint(constraint)

# Save guide
save_implementation_guide(guide, "guide.json")
```

## Profile Support

```python
from dnhealth.dnhealth_hl7v2.profiles import (
    VersionProfile,
    get_profile,
    validate_message_against_profile
)

# Get version profile
profile = get_profile("2.9.1")

# Validate message against profile
errors = validate_message_against_profile(message, profile)
```

## JSON Schema Support

```python
from dnhealth.dnhealth_hl7v2.jsoncodec import (
    create_custom_json_schema,
    get_default_json_schema,
    validate_json_schema,
    validate_message_json
)

# Get default JSON schema
schema = get_default_json_schema()

# Create custom schema
custom_schema = create_custom_json_schema(
    include_optional_fields=False,
    validate_codes=True
)

# Validate JSON against schema
is_valid = validate_json_schema(json_data, schema)

# Validate message JSON
is_valid = validate_message_json(json_data)
```

---

*For basic usage, see [HL7v2 Complete Guide](HL7v2-Complete-Guide.md)*
